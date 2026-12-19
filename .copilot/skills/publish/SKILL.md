---
name: publish
description: "Publish a site repo: sync submodules to upstream, commit with a generated message, rebase, push"
argument-hint: "Optional: repo (huam.ing | shortcutomation.com), a scope like 'components', or a commit message"
---

Publish a site repo. The user has already decided the work is ready: sync submodules, write the subject, commit, rebase, push. Never ask for confirmation, never ask for the message.

Repo — the first argument when it names one, else `huam.ing`:

| repo | path | deploy |
| --- | --- | --- |
| `huam.ing` | `~/Sites/huam.ing` | `build-check.yml` builds and deploys — `gh run list --workflow build-check.yml --limit 1` |
| `shortcutomation.com` | `~/Sites/shortcutomation.com` | no deploy workflow; the host builds from the push |

Below commands hardcode `~/Sites/huam.ing`; swap in the chosen row's path.

## 1. Sync submodules to upstream

```bash
cd ~/Sites/huam.ing && git rev-parse --abbrev-ref HEAD
```

It must print `main`. If not, say which branch and stop.

Every submodule is a separate repo with its own upstream, and that upstream is the single source of truth: the parent records upstream's tip and nothing else. Layouts differ per site (`src/content/*`, plus extras like `src/Shortcutomation`), so never hand-list paths — `.gitmodules` and `git submodule foreach` already know them. Anything local in a submodule checkout — modified files, untracked files, unpushed commits — is discarded here, never carried into the parent commit. That content publishes from its own repo and reaches the site on a later publish.

```bash
cd ~/Sites/huam.ing && git submodule foreach -q '
  git fetch -q --prune --unshallow origin 2>/dev/null
  git fetch -q --prune origin
  up=$(git symbolic-ref -q --short refs/remotes/origin/HEAD || echo origin/main)
  git reset -q --hard "$up" && git clean -qfd && echo "OK $path $up"
'
```

`foreach` stops at the first failing command, so a path that cannot reach upstream halts the publish — name it and stop. `git clean -fd` without `-x` drops untracked content, which would otherwise reach the build without existing in any repo, and keeps ignored build output. The unshallow is the point: a submodule missing the history that links two pointers makes the later rebase report `commits don't follow merge-base`, which looks like divergence and is not.

## 2. Commit

```bash
cd ~/Sites/huam.ing && git add -A && git diff --cached --stat
```

Read the diff, then write the subject: `<type>[(<scope>)]: <summary>`, imperative, ≤ 72 chars, no period, no body. Types: `feat fix docs refactor perf style chore`. Pointer-only submodule changes are a bump — `chore: bump blog, notes`. Code plus bumps — `feat(stretch): add break page; bump notes`. A supplied subject or bare-word scope is used as given.

Nothing staged and not ahead → report `nothing to publish` and stop.

```bash
cd ~/Sites/huam.ing && git commit -m "<subject>"
```

## 3. Rebase and push

```bash
cd ~/Sites/huam.ing && git pull --rebase --autostash origin main
```

If it stops on a conflict, list `git diff --name-only --diff-filter=U` first. Any path that is neither `.cache/*` nor a submodule pointer → `git rebase --abort`, report the files, stop. Otherwise resolve by kind:

- `.cache/*` — upstream pushed its own `chore(data): refresh caches`. The caches are interchangeable and the local commit's copy is the freshly fetched one, so keep the copy being published. Inside a rebase `--ours` is upstream and `--theirs` is the local commit:

```bash
cd ~/Sites/huam.ing && f=$(git diff --name-only --diff-filter=U -- '.cache/*') && git checkout --theirs -- $f && git add -- $f
```

- submodule pointers — step 1 guaranteed the commit's pointer is the newest; stage whatever is left:

```bash
cd ~/Sites/huam.ing && git add $(git diff --name-only --diff-filter=U)
```

Then `GIT_EDITOR=true git rebase --continue`, at most three times.

Then prove no content repo went backwards against what is deployed. Any `REWIND` halts the publish:

```bash
cd ~/Sites/huam.ing && git diff origin/main HEAD --raw -- \
  $(git config -f .gitmodules --get-regexp '^submodule\..*\.path$' | cut -d' ' -f2) |
  awk '{print $NF, $3, $4}' | while read -r p old new; do
    git -C "$p" merge-base --is-ancestor "$old" "$new" && echo "OK $p" || echo "REWIND $p"
  done
```

```bash
cd ~/Sites/huam.ing && git push origin main
```

Rejected → one more `git pull --rebase --autostash origin main`, retry once. Still rejected → stop.

## 4. Report

Two lines:

1. the subject and its short SHA;
2. `pushed` and that repo's deploy line from the table.

## Rules

- Submodules are upstream-only. This prompt reads upstream's tip and discards local submodule state; it never commits, pushes, amends, or merges inside one.
- Never `--force`, `--no-verify`, or `--amend`.
- Never `npm run fetch`, `build`, or `deploy` — CI builds and deploys from the push.
- Never touch `Second-Brain` or a content repo's own history.
- Never delete a gitlink to resolve a conflict.
- Never add `.env*`, `dist/`, `.astro/`, `.wrangler/`, or `node_modules/`.
