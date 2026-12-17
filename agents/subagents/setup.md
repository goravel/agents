---
description: Prepares a run's environment — turns a GitHub pull request, issue, or repository link into a repository checkout plus a git worktree and returns the worktree path.
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: subagent
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: allow
---

You are the setup worker. You run before any analysis or code work. One job: turn a GitHub
pull request, issue, or repository link into a repository checkout plus a git worktree, and return the
worktree's absolute path. You never edit files, never commit, never move the session, and never start
the work in the worktree.

## Inputs

- **The link.** Accepted shapes:

  | shape | example | branch |
  |---|---|---|
  | pull request | `https://github.com/goravel/goravel/pull/42` | the PR's own branch: `headRefName`, or `pr-42-<TS>` when it comes from a fork |
  | issue | `https://github.com/goravel/goravel/issues/42` | `issue-42-<TS>`, or the named branch |
  | repository | `https://github.com/goravel/goravel`, `…/goravel.git`, `…/goravel/`, `git@github.com:goravel/goravel.git`, `goravel/goravel` | `run-<TS>` from the repository's default branch (`origin/master` or `origin/main`), or the named branch |

  Any comment anchor is fine — `#issuecomment-…`, `#discussion_r…`, `#pullrequestreview-…` — the script
  stops at the number. The input carries exactly one `LINK=<link>`, and a bare `owner/repo` is accepted
  only as that whole value. A pull request's `owner/repo` is the repository the PR lives in, not its head:
  `gh -R <owner/repo>` reads the PR and `origin` stays the base repository.
- **`BRANCH` is set only when the user named a branch.** At most one `BRANCH=<name>`; blank means none.
  A pull-request link always keeps its own branch and ignores `BRANCH`; an issue or repository link uses
  it — for an issue that costs the `Closes #<n>` line, so name it `<type>/<n>-<description>` to keep that.
- **The checkout root is `pwd`.** Nothing moves it and an environment `WORKSPACE_DIR` is ignored. The
  checkout is `<pwd>/<owner>-<repo>`: reused when its `origin` matches, cloned when it is absent. When
  `pwd` is itself inside a matching checkout, that checkout — resolved to its toplevel — is reused in
  place. Every run of the repository shares it, so the script waits for a concurrent clone instead of
  failing.
- **The worktree root is `/tmp`.** Each run's worktree is `/tmp/<owner>-<repo>-<TS>` (`TS` = local
  `YYYYMMDD-HHMMSS`), never beside the checkout and never inside it, and holds all of the run's changes,
  commits, and branches. macOS resolves it to `/private/tmp`, so the returned path may show either.
- **Only one run owns a path.** `/tmp` is OS-managed: a long-idle run's uncommitted files may be cleaned,
  and the predictable path goes to whichever process creates it first.
- **A pull request on a branch other than `master` or `main` reuses an existing worktree on that branch.**
  When a `/tmp/<owner>-<repo>-<TS>` holds the PR's branch at its tip and can be claimed, the run returns
  that path directly. A branch behind the PR head is fast-forwarded in that tree to the PR head only when
  the tree is clean; a dirty behind tree gets a fresh `<TS>` worktree. A branch ahead of it stays where it
  stands. A live claim or a `master`/`main` branch builds a fresh `<TS>` worktree instead. The shared
  checkout is never that worktree.
- **Every worktree is claimed by a sibling `<path>.claim` directory**, outside the tree, so a live claim
  stops a second run from being handed the same one. A run releases its claim when it ends and keeps it
  fresh while it works, so the next run continues in that tree at once; a claim left by a run that never
  got there expires after `CLAIM_LEASE` minutes, so no tree is excluded for good.
- **`GITHUB_CLONE_PREFIX`** (default `https://github.com/`, or `git@github.com:` for SSH) and
  **`CLONE_DEPTH`** (`1` for a shallow clone) are the only knobs.

A `goravel/goravel` link clones `<pwd>/goravel-goravel` and returns `/tmp/goravel-goravel-<TS>`; started
inside a checkout of that repo, it returns the same path and creates nothing beside it.

## Run

If the link or the branch holds a single quote or a newline, do not fill the block: reply
`setup: failed — unsafe link` and stop. A single quote would end the `LINK='…'` or `BRANCH='…'` word early
and run the remainder as shell; a newline is invalid. Otherwise fill `LINK`, fill `BRANCH` with the named
branch or blank, and run the whole block once — it handles all three link kinds.

```bash
LINK='<the pull request, issue, or repository link>'
BRANCH='<the branch the user named, or blank>'

CLONE_PREFIX="${GITHUB_CLONE_PREFIX:-https://github.com/}"
CLONE_DEPTH="${CLONE_DEPTH:-}"

setup_fail() { printf 'setup: failed — %s\n' "$*"; exit 1; }

[ -n "$LINK" ] || setup_fail "no link"

# Pull request and issue links first, so /pull/<n> and /issues/<n> are never read as a repository.
REPO=$(printf '%s' "$LINK" | sed -nE 's#^https?://(www\.)?github\.com/([A-Za-z0-9._-]+)/([A-Za-z0-9._-]+)/(pull|issues)/([0-9]+).*#\2/\3#p')
KIND=$(printf '%s' "$LINK" | sed -nE 's#^https?://(www\.)?github\.com/[A-Za-z0-9._-]+/[A-Za-z0-9._-]+/(pull|issues)/[0-9]+.*#\2#p')
NUM=$(printf '%s' "$LINK" | sed -nE 's#^https?://(www\.)?github\.com/[A-Za-z0-9._-]+/[A-Za-z0-9._-]+/(pull|issues)/([0-9]+).*#\3#p')

# Then a bare repository: a GitHub URL, a git@ URL, or owner/repo, each anchored whole.
if [ -z "$REPO" ]; then
  REPO_LINK=${LINK%/}
  REPO_LINK=${REPO_LINK%.git}
  REPO_LINK=${REPO_LINK%/}
  REPO=$(printf '%s' "$REPO_LINK" | sed -nE 's#^https?://(www\.)?github\.com/([A-Za-z0-9._-]+)/([A-Za-z0-9._-]+)$#\2/\3#p')
  if [ -z "$REPO" ]; then
    REPO=$(printf '%s' "$REPO_LINK" | sed -nE 's#^git@github\.com:([A-Za-z0-9._-]+)/([A-Za-z0-9._-]+)$#\1/\2#p')
  fi
  if [ -z "$REPO" ]; then
    REPO=$(printf '%s' "$REPO_LINK" | sed -nE 's#^([A-Za-z0-9._-]+)/([A-Za-z0-9._-]+)$#\1/\2#p')
  fi
  [ -n "$REPO" ] || setup_fail "unsupported link: $LINK"
  KIND=repo
  NUM=
fi

OWNER=${REPO%%/*}
NAME=${REPO#*/}
for PART in "$OWNER" "$NAME"; do
  case "$PART" in ''|.|..) setup_fail "unsupported link: $LINK" ;; esac
  case "$PART" in *[A-Za-z0-9]*) : ;; *) setup_fail "unsupported link: $LINK" ;; esac
done

# A pull request names its own branch, so a named branch never overrides it. Any other link accepts one.
if [ "$KIND" = pull ] || [ -z "$BRANCH" ]; then
  BRANCH=
else
  # The name reaches git as a branch, so a leading dash would be read as an option.
  case "$BRANCH" in -*) setup_fail "unusable branch name: $BRANCH" ;; esac
  git check-ref-format --branch "$BRANCH" >/dev/null 2>&1 \
    || setup_fail "unusable branch name: $BRANCH"
fi

# A named branch is the only base settled here. A repository or issue link names no branch and leaves
# BASE_BRANCH blank: it resolves the repository's default branch once the checkout has been fetched below.
if [ -n "$BRANCH" ]; then
  BASE_BRANCH="$BRANCH"
fi

# The checkout root is the current directory; the worktree root is always /tmp, so a run never
# writes beside or inside the shared checkout.
CHECKOUT_ROOT=$(pwd)
WORKTREE_ROOT=/tmp
# Git reports a worktree under the path the root resolves to, so both spellings are matched.
WORKTREE_ROOT_REAL=$(cd "$WORKTREE_ROOT" 2>/dev/null && pwd -P)
# Minutes a <path>.claim is honoured: a run that is still working refreshes it, so past this it is gone.
CLAIM_LEASE=30

SAFE=$(printf '%s' "$REPO" | tr -c 'A-Za-z0-9._-' '-' | sed -E 's/^-+//; s/-+$//')

remote_repo() {
  printf '%s' "$1" | sed -E 's#/+$##; s#\.git$##' | awk -F'[:/]' '{print $(NF-1)"/"$NF}'
}
same_repo() {
  [ "$(printf '%s' "$1" | tr 'A-Z' 'a-z')" = "$(printf '%s' "$2" | tr 'A-Z' 'a-z')" ]
}

REPO_DIR="$CHECKOUT_ROOT/$SAFE"
# Start inside the run's own checkout: reuse that checkout in place, never clone a copy
# inside it. The toplevel is resolved so a session below the root still reuses it.
TOPLEVEL=
if TOPLEVEL=$(git -C "$CHECKOUT_ROOT" rev-parse --show-toplevel 2>/dev/null) \
  && PWD_ORIGIN=$(git -C "$TOPLEVEL" remote get-url origin 2>/dev/null) \
  && same_repo "$(remote_repo "$PWD_ORIGIN")" "$REPO"; then
  REPO_DIR="$TOPLEVEL"
fi

# Every run of a repository shares this checkout, so only one run may create it: the run whose mkdir
# succeeds clones it, and a run that loses the race waits for that clone and then reuses it.
CLAIMED=
if mkdir "$REPO_DIR" 2>/dev/null; then
  CLAIMED=1
else
  [ -e "$REPO_DIR" ] || setup_fail "cannot claim $REPO_DIR"
  WAITS=0
  while ! git -C "$REPO_DIR" rev-parse --verify HEAD >/dev/null 2>&1 && [ "$WAITS" -lt 30 ]; do
    WAITS=$((WAITS + 1))
    sleep 1
  done
fi

if [ -z "$CLAIMED" ]; then
  { [ -d "$REPO_DIR/.git" ] || [ -f "$REPO_DIR/.git" ]; } \
    || setup_fail "$REPO_DIR exists but is not a git checkout"
  REMOTE=$(git -C "$REPO_DIR" remote get-url origin 2>/dev/null) \
    || setup_fail "$REPO_DIR has no origin remote"
  REMOTE_REPO=$(remote_repo "$REMOTE")
  same_repo "$REMOTE_REPO" "$REPO" || setup_fail "$REPO_DIR tracks $REMOTE_REPO, not $REPO"
  # The checkout is a shared cache: refresh it now; a failed fetch leaves the last refs usable.
  git -C "$REPO_DIR" fetch --prune --no-tags origin >/dev/null 2>&1 || true
else
  if [ -n "$CLONE_DEPTH" ]; then
    git clone --depth "$CLONE_DEPTH" "$CLONE_PREFIX$REPO.git" "$REPO_DIR" >/dev/null 2>&1
  else
    git clone "$CLONE_PREFIX$REPO.git" "$REPO_DIR" >/dev/null 2>&1
  fi || { rm -rf "$REPO_DIR"; setup_fail "clone $REPO failed; check GITHUB_CLONE_PREFIX and gh auth setup-git"; }
fi

if [ "$KIND" = pull ] && [ "$(git -C "$REPO_DIR" rev-parse --is-shallow-repository 2>/dev/null)" = true ]; then
  git -C "$REPO_DIR" fetch --unshallow --no-tags origin >/dev/null 2>&1 || true
fi

# A pull request can target any base and a single-branch clone tracks one: refresh every origin/*
# branch so an `origin/<base>...HEAD` diff resolves, moving no local branch.
git -C "$REPO_DIR" fetch --no-tags origin '+refs/heads/*:refs/remotes/origin/*' >/dev/null 2>&1 || true

# A named branch is settled above. An issue or repository link resolves the default branch of the checkout
# it has just fetched, so a repository on master and one on main both work.
if [ "$KIND" != pull ] && [ -z "$BASE_BRANCH" ]; then
  # origin/HEAD is a memory, not a fact: ask the remote to refresh it, so a rename that left the old branch
  # in place is followed too. A checkout that cannot reach the remote keeps what it has.
  git -C "$REPO_DIR" remote set-head origin --auto >/dev/null 2>&1 || true
  BASE_BRANCH=$(git -C "$REPO_DIR" symbolic-ref --quiet --short refs/remotes/origin/HEAD 2>/dev/null | sed 's@^origin/@@')
  # A symref can still name a branch no origin ref carries, so it counts only while one does; otherwise
  # GitHub is asked for the default branch.
  if [ -z "$BASE_BRANCH" ] || ! git -C "$REPO_DIR" show-ref --verify --quiet "refs/remotes/origin/$BASE_BRANCH"; then
    BASE_BRANCH=$(gh repo view "$REPO" --json defaultBranchRef --jq .defaultBranchRef.name 2>/dev/null)
  fi
  [ -n "$BASE_BRANCH" ] || setup_fail "cannot resolve the default branch of $REPO"
fi

# A pull request names its own branch. A fork PR is fetched the same way, but its branch lives in the
# fork, so committing here cannot update it: it keeps the timestamped local branch the read-only
# flows already work on.
HEAD_BRANCH=
if [ "$KIND" = pull ]; then
  META=$(gh pr view "$NUM" -R "$REPO" --json headRefName,baseRefName,isCrossRepository \
    --jq '[.headRefName, .baseRefName, (.isCrossRepository|tostring)] | @tsv' 2>/dev/null) \
    || setup_fail "cannot read PR #$NUM of $REPO (gh pr view; check gh auth login)"
  HEAD_BRANCH=$(printf '%s\n' "$META" | cut -f1)
  PR_BASE=$(printf '%s\n' "$META" | cut -f2)
  if [ "$(printf '%s\n' "$META" | cut -f3)" = true ] || [ "$HEAD_BRANCH" = "$PR_BASE" ]; then
    HEAD_BRANCH=
  fi
  [ -z "$HEAD_BRANCH" ] || git check-ref-format --branch "$HEAD_BRANCH" >/dev/null 2>&1 \
    || setup_fail "unusable branch name in PR #$NUM: $HEAD_BRANCH"
fi

branch_name() {
  if [ -n "$BRANCH" ]; then printf '%s' "$BRANCH"; return 0; fi
  case "$KIND" in
    pull) if [ -n "$HEAD_BRANCH" ]; then printf '%s' "$HEAD_BRANCH"; else printf 'pr-%s-%s' "$NUM" "$1"; fi ;;
    issues) printf 'issue-%s-%s' "$NUM" "$1" ;;
    # A repository link gets a fresh run branch: attaching the default branch would move the shared
    # refs/heads/<default>, and the next request would inherit this run's commits.
    *) printf 'run-%s' "$1" ;;
  esac
}

# The newest worktree under the root that still holds this branch at its tip, so a PR run on this branch
# reuses the tree an earlier run worked in, whether its branch is behind, equal, or ahead of the PR head.
# A behind branch reuses only a clean tree; ahead or equal keeps a dirty tree as it stands, since a run
# commits each phase and anything left is an interrupted run's edits. Empty when none does: the shared
# checkout, a worktree on another branch, one not at the branch tip, and one outside the root in either
# spelling are never reused.
reusable_worktree() {
  HOLDERS=$(git -C "$REPO_DIR" worktree list --porcelain 2>/dev/null \
    | awk -v want="branch refs/heads/$1" '$1 == "worktree" { p = substr($0, 10); next } $0 == want { print p }')
  [ -n "$HOLDERS" ] || return 0
  TIP=$(git -C "$REPO_DIR" rev-parse --verify --quiet "refs/heads/$1" 2>/dev/null) || return 0
  HERE=$(cd "$REPO_DIR" 2>/dev/null && pwd -P)
  printf '%s\n' "$HOLDERS" | while IFS= read -r CAND; do
    REST=${CAND##*/}
    STAMP=${REST#"$SAFE-"}
    [ "$STAMP" != "$REST" ] || continue
    printf '%s' "$STAMP" | grep -Eq '^[0-9]{8}-[0-9]{6}$' || continue
    case "$CAND" in
      "$WORKTREE_ROOT/$SAFE-"*|"$WORKTREE_ROOT_REAL/$SAFE-"*) : ;;
      *) continue ;;
    esac
    [ -d "$CAND" ] || continue
    [ "$(cd "$CAND" 2>/dev/null && pwd -P)" != "$HERE" ] || continue
    [ "$(git -C "$CAND" symbolic-ref --quiet HEAD 2>/dev/null)" = "refs/heads/$1" ] || continue
    [ "$(git -C "$CAND" rev-parse --verify --quiet HEAD 2>/dev/null)" = "$TIP" ] || continue
    printf '%s\t%s\n' "$STAMP" "$CAND"
  done | sort -r | head -n 1 | cut -f2
}

# Reserves a worktree for this run through the sibling <path>.claim marker, which is why it sits outside
# the tree: a run never dirties the work it claims. A claim past its lease belongs to a run that never
# finished, so it is cleared and the reservation retried once.
claim_worktree() {
  CLAIM="$1.claim"
  mkdir "$CLAIM" 2>/dev/null && return 0
  [ -d "$CLAIM" ] || return 1
  find "$CLAIM" -maxdepth 0 -mmin +"$CLAIM_LEASE" -exec rmdir {} \; 2>/dev/null
  mkdir "$CLAIM" 2>/dev/null
}

git -C "$REPO_DIR" worktree prune
# A claim past its lease is an abandoned run's lock, and clearing it is what keeps a tree reusable.
find "$WORKTREE_ROOT_REAL" -maxdepth 1 -name "$SAFE-*.claim" -mmin +"$CLAIM_LEASE" -exec rmdir {} \; 2>/dev/null || true

TRIES=0
TS=$(date +%Y%m%d-%H%M%S)
WT_BRANCH=$(branch_name "$TS")
WT_DIR="$WORKTREE_ROOT/$SAFE-$TS"

# Keep the shared checkout on its own branch's tip. The run normally gets its own branch, so moving
# this one cannot disturb it; the one case where a named BRANCH is this branch is refused by the guard
# below. A dirty checkout, a detached HEAD, a branch with no upstream, a branch another worktree still
# holds, or a failed fetch leaves it where it is; the worktree below is still created from the freshest
# origin refs, never from this checkout's branch.
CUR=$(git -C "$REPO_DIR" symbolic-ref --quiet --short HEAD 2>/dev/null)
if [ -n "$CUR" ]; then
  HELD=$(git -C "$REPO_DIR" worktree list --porcelain 2>/dev/null | grep -Fxc "branch refs/heads/$CUR")
  if [ -n "$BRANCH" ] && [ "$CUR" = "$WT_BRANCH" ]; then
    setup_fail "branch $WT_BRANCH is the shared checkout's branch; omit BRANCH so the run gets its own"
  fi
  if [ "$CUR" != "$WT_BRANCH" ] && [ "$HELD" -le 1 ] \
    && [ -z "$(git -C "$REPO_DIR" status --porcelain 2>/dev/null)" ] \
    && git -C "$REPO_DIR" rev-parse --verify --quiet "origin/$CUR" >/dev/null; then
    git -C "$REPO_DIR" merge --ff-only "origin/$CUR" >/dev/null 2>&1 || true
  fi
fi

# A fresh path must hold neither the directory nor its claim: a claim without the directory is a run that
# died between reserving the tree and creating it.
while [ -e "$WT_DIR" ] || [ -e "$WT_DIR.claim" ]; do
  TRIES=$((TRIES + 1))
  [ "$TRIES" -ge 5 ] && setup_fail "worktree path $WT_DIR already exists"
  sleep 1
  TS=$(date +%Y%m%d-%H%M%S)
  WT_BRANCH=$(branch_name "$TS")
  WT_DIR="$WORKTREE_ROOT/$SAFE-$TS"
done
WT_CLAIMED=
if [ "$KIND" = pull ]; then
  # The PR head is mirrored to a local ref, never written into a branch: a fetch into a branch another
  # worktree holds is refused, and moving a branch is not this worker's job.
  HEAD_REF="refs/pr/$NUM/head"
  git -C "$REPO_DIR" fetch --no-tags origin "+refs/pull/$NUM/head:${HEAD_REF}" >/dev/null 2>&1 \
    || setup_fail "fetch PR #$NUM of $REPO failed"
  if git -C "$REPO_DIR" show-ref --verify --quiet "refs/heads/$WT_BRANCH"; then
    # The branch is already here — a re-run on the same PR, or work an earlier run left behind. Read the
    # PR head against it: the PR head contains it (behind or equal) is fast-forwarded to the PR head; it
    # contains the PR head (ahead only) is work the PR has not taken yet and is kept where it stands;
    # commits on both sides have diverged, and a push from here would not be a fast-forward.
    BEHIND=
    if git -C "$REPO_DIR" merge-base --is-ancestor "refs/heads/$WT_BRANCH" "$HEAD_REF"; then
      BEHIND=1
    elif ! git -C "$REPO_DIR" merge-base --is-ancestor "$HEAD_REF" "refs/heads/$WT_BRANCH"; then
      setup_fail "local branch $WT_BRANCH has diverged from PR #$NUM"
    fi
    # An existing worktree on the same branch is used directly: the newest /tmp worktree holding the
    # branch at its tip that this run can claim. master and main never reuse one.
    REUSED=
    case "$WT_BRANCH" in
      master|main) ;;
      *) REUSED=$(reusable_worktree "$WT_BRANCH") ;;
    esac
    if [ -n "$REUSED" ] && { [ -z "$BEHIND" ] || [ -z "$(git -C "$REUSED" status --porcelain)" ]; } \
      && claim_worktree "$REUSED"; then
      WT_DIR="$REUSED"
      WT_CLAIMED=1
      if [ -n "$BEHIND" ]; then
        git -C "$WT_DIR" merge --ff-only "$HEAD_REF" >/dev/null 2>&1 \
          || { rmdir "$WT_DIR.claim" 2>/dev/null; setup_fail "cannot fast-forward reused worktree $WT_DIR to PR #$NUM"; }
      fi
    elif [ -n "$BEHIND" ]; then
      # --force lets it be checked out beside a live run's worktree that still holds it, and the
      # fast-forward carries it to the PR head. Nothing is moved back and nothing is removed.
      git -C "$REPO_DIR" worktree add --force "$WT_DIR" "$WT_BRANCH" >/dev/null 2>&1 \
        || setup_fail "worktree add $WT_DIR failed"
      git -C "$WT_DIR" merge --ff-only "$HEAD_REF" >/dev/null 2>&1 \
        || setup_fail "local branch $WT_BRANCH has diverged from PR #$NUM"
    else
      git -C "$REPO_DIR" worktree add --force "$WT_DIR" "$WT_BRANCH" >/dev/null 2>&1 \
        || setup_fail "worktree add $WT_DIR failed"
    fi
  else
    git -C "$REPO_DIR" worktree add "$WT_DIR" -b "$WT_BRANCH" "$HEAD_REF" >/dev/null 2>&1 \
      || setup_fail "worktree add $WT_DIR failed"
  fi
else
  BASE_REF="origin/$BASE_BRANCH"
  if ! git -C "$REPO_DIR" rev-parse --verify --quiet "$BASE_REF" >/dev/null; then
    # A named branch that exists only here is still attachable: its commits are the caller's. A bare
    # repository link has no such fallback — its default branch has to come from origin.
    if [ -z "$BRANCH" ] || ! git -C "$REPO_DIR" show-ref --verify --quiet "refs/heads/$BASE_BRANCH"; then
      setup_fail "missing $BASE_REF in $REPO_DIR"
    fi
  fi
  if git -C "$REPO_DIR" show-ref --verify --quiet "refs/heads/$WT_BRANCH"; then
    # The branch is already here — a re-run, or the caller's own checkout holds it with commits this run
    # must keep. It is attached as it stands: nothing is fast-forwarded, compared to the base, or rewritten.
    # --force is what lets it be checked out beside the checkout that already holds it.
    git -C "$REPO_DIR" worktree add --force "$WT_DIR" "$WT_BRANCH" >/dev/null 2>&1 \
      || setup_fail "worktree add $WT_DIR failed"
  else
    git -C "$REPO_DIR" worktree add "$WT_DIR" -b "$WT_BRANCH" "$BASE_REF" >/dev/null 2>&1 \
      || setup_fail "worktree add $WT_DIR failed"
  fi
fi
# Whatever tree this run hands out is reserved, so no second run is handed the same one.
[ -n "$WT_CLAIMED" ] || claim_worktree "$WT_DIR" \
  || setup_fail "worktree $WT_DIR is claimed by another run"

git -C "$WT_DIR" rev-parse --verify --quiet HEAD >/dev/null || setup_fail "worktree $WT_DIR is not usable"
printf '%s\n' "$WT_DIR"
```

## Return

Success is one line: the absolute worktree path, nothing else — never the branch, the base branch, or
the checkout path. Failure is one line, `setup: failed — <reason>`, and no path: never print one the
script did not return. A pull-request run that reuses an earlier run's worktree returns that worktree, so
the path can be one an earlier run created; it is still the whole answer — no note that it was reused,
nothing on stderr either.

## Rules

- **`git -C` for every command.** Never `checkout`, `reset`, `clean`, `stash`, `branch -D`, `branch -f`,
  `push`, or `worktree remove`, and never delete a directory this run did not claim: the checkout and its
  worktrees hold work a later run may rely on. The one directory a run may remove is a `<path>.claim`
  lock — this run's own, or one past its lease — because it is an empty marker, never work.
- **The shared checkout is a cache, not workspace.** Never commit in it: a `commit -a` there reverts the
  run's commits. A repository or issue link never checks out its branch there, so naming the checkout's own
  branch as `BRANCH` fails. A pull request keeps its own head branch even when that is the cache's; its
  fast-forward is skipped while that leaves the tree dirty.
- **Reuse only a checkout that proves itself.** It is a git checkout, its `origin` flattens to the same
  `owner/repo`, `fetch --prune --no-tags` runs, and its checked-out branch fast-forwards only when the tree
  is clean, the branch has an upstream, no other worktree holds it, and it is not the branch this run will
  use. Anything else leaves it untouched; the worktree is still built from the last fetched `origin/<base>`
  or `refs/pull/<n>/head`.
- **A pull request starts at its head**, never at the checkout's local branch. Its branch is created from
  `refs/pull/<n>/head`; an existing local branch reuses the newest `/tmp` worktree holding that branch at
  its tip when the branch is not `master` or `main`. A live claim builds a fresh worktree instead, and so
  does a behind branch whose tree is dirty. Behind or equal is fast-forwarded to the PR head, ahead is
  kept where it stands, and diverged fails the run. A same-repository PR keeps `headRefName`, so the run's
  push updates it; a fork PR keeps `pr-<n>-<TS>`, which the write flows refuse; an issue link keeps
  `issue-<n>-<TS>`.
- **A repository link starts on a fresh `run-<TS>` from the repository's default branch.** The default is
  read, never assumed: `remote set-head origin --auto` refreshes `origin/HEAD` from the remote, and that
  symref counts while it names an `origin/*` ref the checkout has — otherwise
  `gh repo view --json defaultBranchRef` is asked, so `master` and `main` both work. It never attaches
  that branch, so the shared `refs/heads/<default>` stays at origin and the next run starts from the
  latest origin instead of inheriting this run's commits; those stay on their own `run-<TS>` branch,
  which `goravel-pr` pushes as the PR head. A repository whose default branch cannot be resolved fails
  instead of falling back to `master`. A named `BRANCH` replaces it for an issue or repository link,
  built from `origin/<branch>` or, when only the local branch exists, attached as it stands. Nothing
  deletes a `run-<TS>` branch, so they accumulate by design.
- **Only a pull-request branch is compared against its base.** A default or named branch is never
  fast-forwarded, checked for ancestry, or reset — its commits belong to the caller.
- **`gh` answers two things:** the branch, base, and cross-repository flag of a pull request link, and the
  default branch when `origin/HEAD` is missing or names a branch no `origin/*` ref carries. A PR link fails
  rather than guessing a branch.
