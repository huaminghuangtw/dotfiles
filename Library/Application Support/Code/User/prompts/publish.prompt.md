---
description: "Publish the huam.ing site repo: sync submodules, commit with a generated message, rebase, push"
argument-hint: "Optional: commit message, or a scope like 'components' to steer the generated subject"
agent: "agent"
---

Publish the site repo. The user has already decided the work is ready: sync submodules, write the subject, commit, rebase, push. Never ask for confirmation, never ask for the message.

Repo: `~/Sites/huam.ing`.

## 1. Sync submodules

```bash
cd ~/Sites/huam.ing && git rev-parse --abbrev-ref HEAD
```

It must print `main`. If not, say which branch and stop.

```bash
cd ~/Sites/huam.ing && git submodule foreach -q '
  git fetch -q --prune --unshallow origin 2>/dev/null
  git fetch -q --prune origin || exit 0
  git merge -q --ff-only "origin/$(git rev-parse --abbrev-ref HEAD)" || echo "SKIP $path"
'
```

`SKIP` means uncommitted edits or a detached HEAD — not a failure, keep going and mention it at the end. The unshallow is the point: a submodule missing the history that links two pointers makes the later rebase report `commits don't follow merge-base`, which looks like divergence and is not.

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

If it stops on a submodule pointer, record what the submodule already has and carry on — step 1 guaranteed that is the newest pointer:

```bash
cd ~/Sites/huam.ing && git add $(git diff --name-only --diff-filter=U) && GIT_EDITOR=true git rebase --continue
```

At most three times. Any other conflict → `git rebase --abort`, report the files, stop.

Then prove no content repo went backwards. Any `REWIND` halts the publish:

```bash
cd ~/Sites/huam.ing && git diff origin/main HEAD --raw -- src/content |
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
2. `pushed — build-check.yml will build and deploy (gh run list --workflow build-check.yml --limit 1)`, plus any `SKIP` paths.

## Rules

- Never `--force`, `--no-verify`, or `--amend`.
- Never `npm run fetch`, `build`, or `deploy` — CI builds and deploys from the push.
- Never touch `Second-Brain` or a content repo's own history.
- Never delete a gitlink to resolve a conflict.
- Never add `.env*`, `dist/`, `.astro/`, `.wrangler/`, or `node_modules/`.
