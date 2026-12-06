# agent-gate guide

How a solo developer lets AI agents commit code without ever giving them write access to their own
repositories, on GitHub Free. The `agent-gate` script automates §4–§5; this guide explains what it
does, so you can do it by hand or adapt it.

RFC 2119 keywords (MUST, SHOULD, MAY) mark requirements.

---

## 1 Model

```
  agent (cloud or local)                    you
  ──────────────────────                    ───
  push task branch,  ──► BOT repo ◄──────── review PR, merge it on GitHub
  open pull request      <bot>/<repo>       (merge commit = the review record)
                            │ main
                            └── fetch ──► your clone ── fast-forward, push ──► OWNER repo
                                          (agent-gate sync)                     <owner>/<repo>
```

Two GitHub accounts, two private repositories, trust in one direction. You read the bot's
repository; nothing the agent holds can write to yours. The gate is **account separation**.
Branch protection and required reviews, the paid features on private repos, only restrict accounts
that already have write access. Here the agent has none, so they would add nothing.

### 1.1 Two routes

| | Private route (default) | Public route |
|---|---|---|
| Owner repository | private | public |
| Bot repository | independent private repository, **not a fork** | **fork** of the owner repository |
| Changes arrive as | pull requests in the bot repository (or branches you merge locally) | pull requests to the owner repository (or branches you fetch) |
| Bot can read owner repository | no | yes, as can anyone |

Why the private route avoids forks: a fork of a private repository is deleted when access to its
parent is removed, and forking one requires the bot to have access in the first place. Neither
applies to a public repository. There a bot fork plus pull request is the ordinary open-source
flow, and it keeps the same guarantee: the bot writes only to its fork, and only you merge.
`agent-gate repo --public` sets this up; `agent-gate check` recognizes either route.

## 2 Invariants

1. The owner repository has **no collaborators**.
2. The bot account **owns nothing but bot repositories** (its own repositories and forks) and has no
   write access to any owner repository; on the private route, no read access either. Every
   credential issued to it is scoped to disposable copies.
3. Only bot credentials go to agent infrastructure.
4. Agents push **task branches only**, to the bot repository, and MAY open pull requests there.
   They MUST NOT push `main`, merge a pull request, or enable auto-merge. On GitHub Free nothing
   enforces this (no branch protection on private repositories, and the bot account can merge its
   own repository's pull requests), so it lives in the project's agent instructions.
5. Only the owner merges, **as the owner's own account**, with a merge commit (one per accepted
   branch). The merge is the review record. On the private route the owner is therefore a
   collaborator (write) on the bot repository; access in that direction costs the gate nothing
   (2 is about the bot's access to yours), and it is what tells your merges from the bot's.
6. The owner repository's `main` moves only by **fast-forward** to the bot repository's `main`
   after a merge there, or by the owner's own commits, which the owner then pushes to the bot
   repository too. Either way the two `main`s end equal, so the next branch starts from current
   code.

`agent-gate check` verifies 1; the identities behind 3; per route, the visible part of 2 (private:
the bot cannot read the owner repository and its repository is not a fork; public: the bot
repository is a fork of the owner repository); and 6 (the bot's `main` matches yours, and if not,
which side to move); on the private route, the visible part of 5 (you are a collaborator on the bot
repository, which allows merge commits only and deletes head branches on merge).

## 3 When to use what

| Work | Where it runs | Path to `main` |
|---|---|---|
| Agent session in the cloud | Sourced from the **bot** repository only | Task branch → pull request in bot repository → you merge → `sync` |
| Agent with no repository access (chat) | No clone | `git format-patch` series against a named base → `git am -3` onto a local branch → review, merge |
| Agent run locally | A **separate clone whose only remote is the bot repository**, in a shell with the bot's `GH_CONFIG_DIR` | As for cloud |
| Your own edits | Your clone | Commit → `git push origin main` → `git push bot main` (after `sync`, so both are fast-forwards) |

MUST NOT:
- **Run an agent inside your own clone.** It inherits your SSH agent and `gh` login, and the gate
  is gone.
- **Add the bot as a collaborator on your repository.** On personal repositories every collaborator
  has write access; there is no read-only role.
- **Attach two same-named repositories to one cloud session** (Claude Code). The checkouts collide;
  use one session per repository.

## 4 Setup by hand

What `agent-gate setup` and `agent-gate repo` do. Placeholders: `<owner>`, `<bot>`, `<repo>`, SSH
host alias `<alias>`, key `~/.ssh/<botkey>`.

**4.1 Bot account.** A separate GitHub account with its own email address. It owns only bot
repositories.

**4.2 SSH key and host alias** (`~/.ssh/config`):
```
Host <alias>
    User git
    HostName github.com
    IdentityFile ~/.ssh/<botkey>
    IdentitiesOnly yes
    ForwardX11 no
```
`IdentitiesOnly yes` is REQUIRED. Without it ssh offers your SSH agent's keys first, and if one of
yours signs, the push authenticates **as you**. Add the public key to the bot account. Check:
`ssh -T <alias>` prints `Hi <bot>!`.

`IdentitiesOnly` is not enough on its own: `IdentityFile` **accumulates** across every matching
`Host` block. A `Host *` block with `IdentityFile ~/.ssh/id_ed25519` still offers your key to the
alias, and your agent signs with it, behind a confirmation prompt if you use `ssh-add -c`.
Exclude the alias there:
```
Host * !<alias>
    IdentityFile ~/.ssh/id_ed25519
```
Check the effective settings with `ssh -G <alias> | grep -E '^identit'`: one `identityfile` line,
the bot's key, and `identitiesonly yes`. `agent-gate check` tests exactly this.

**4.3 Separate `gh` login for the bot:**
```sh
GH_CONFIG_DIR=~/.config/gh-<bot> gh auth login -h github.com -p ssh --skip-ssh-key \
    -s workflow,admin:public_key --insecure-storage
alias ghbot='GH_CONFIG_DIR=~/.config/gh-<bot> gh'
```
`--insecure-storage` is REQUIRED. The system keyring is shared between `GH_CONFIG_DIR`s, so a
keyring-stored bot token can answer for your own login: `gh auth status` reports one account while
`gh api user` returns the other. With the flag, the token lives in that config directory, mode 600.
Check: `gh api user --jq .login` → `<owner>`; `ghbot api user --jq .login` → `<bot>`.
`admin:public_key` is needed only to upload the key with `gh ssh-key add`.

**4.4 Repositories.** *Private route:* both private, and the bot repository created fresh, **not
as a fork** (§1.1).
```sh
gh    repo create <owner>/<repo> --private
ghbot repo create <bot>/<repo> --private
git remote add origin git@github.com:<owner>/<repo>.git
git remote add bot    git@<alias>:<bot>/<repo>.git
git push origin main && git push bot main
ghbot api -X PATCH repos/<bot>/<repo> -F allow_merge_commit=true -F allow_squash_merge=false \
      -F allow_rebase_merge=false -F delete_branch_on_merge=true
ghbot api -X PUT repos/<bot>/<repo>/collaborators/<owner> -f permission=push
gh api user/repository_invitations --jq '.[] | "\(.id) \(.repository.full_name)"'
gh api -X PATCH user/repository_invitations/<id>      # accept it
```
You fetch from the bot repository with the bot's own SSH key; the collaborator invitation is so
you merge its pull requests as yourself (invariant 5). Never the other way round: the bot is never
a collaborator on yours.

*Public route:* the owner repository must have at least one commit before it can be forked.
```sh
gh repo create <owner>/<repo> --public
git remote add origin git@github.com:<owner>/<repo>.git && git push -u origin main
ghbot repo fork <owner>/<repo> --clone=false
git remote add bot git@<alias>:<bot>/<repo>.git
```

**4.5 Agent credential.** Give the agent the bot's credential and nothing else.
- **Claude Code (cloud sessions):** in a shell with the bot's `GH_CONFIG_DIR` set
  (`eval "$(agent-gate env)"`), run `claude` and then `/web-setup`. It sends that shell's `gh`
  token to your Claude account. If a session can't clone, install the Claude GitHub App on **the bot
  repository only**.
- **Other agents:** a fine-grained personal access token on the bot account, limited to the bot
  repositories, or the bot's SSH key. Never one of yours.

Your agent account holds one GitHub connection. While it's the bot's, cloud sessions reach only bot
repositories, which is the point.

## 5 Review and merge

**Pull requests in the bot repository** (private route, default). At the end of a task the agent
opens a pull request in the bot repository from its branch to `main`, or to the branch it is
stacked on (GitHub retargets it to `main` when that base merges). CI in the bot repository runs on
every push, so the pull request shows its checks.
```sh
agent-gate prs                      # open bot PRs: head -> base, check counts, title, URL;
                                    # then bot branches with no open PR that main lacks
agent-gate review <branch>          # git fetch bot; git log main..bot/<branch>; diffstat
agent-gate review <branch> -p       # the full diff (through your pager); add -- PATH... to narrow
agent-gate review <branch> --by-commit   # each commit with its own diff, oldest first
# merge on GitHub: "Create a merge commit" (never squash or rebase: the merge commit is the record)
agent-gate sync                     # fetch; fast-forward main to bot/main; AG_TEST_CMD; push origin main
```
`sync` refuses to run off `main`, with a dirty tree, or with `main` out of step with
`origin/main`, and refuses anything but a fast-forward: if the two `main`s have diverged, nothing
changes and it says how to look. If `AG_TEST_CMD` (in `~/.config/agent-gate/config`) fails on the
result, `main` is put back and nothing is pushed.

*Who merges: you, as yourself.* `agent-gate repo` makes you a collaborator on the bot's repository
and accepts the invitation, so you merge on GitHub signed in as your own account, or with your own
`gh pr merge <n> --merge -R <bot>/<repo>`. The merge commit then records that you, not the bot,
accepted the branch, which is what an automated sync can check (§5.1). It also sets the bot
repository to merge commits only (squash and rebase off: they leave no merge commit) and to delete
head branches on merge. Re-run `agent-gate repo` in an existing clone to apply all of this to an
existing pair; `agent-gate check` fails until it is in place.

**Local merge, no pull request.** `agent-gate land <branch> -m "..."` does the review merge on your
machine instead: `merge --no-ff --no-commit`, `AG_TEST_CMD`, commit, `push origin main`,
`push bot main`, delete `bot/<branch>`. It has the same preconditions as `sync`, and if the tests
fail the merge is aborted. Use it when the agent cannot open pull requests, or to merge a branch
that has none.

**Public route.** The agent pushes `<branch>` to its fork; a pull request from `<bot>:<branch>` to
`<owner>:main` is then opened, either by the agent where its platform allows it, or by you from
GitHub's compare page (`https://github.com/<owner>/<repo>/compare/main...<bot>:<repo>:<branch>`).
Review and merge it on GitHub, then `git pull` and `git push bot main` to keep the fork's `main`
current. `agent-gate prs` lists the open pull requests from the bot's fork in your repository, and
for branches without one, the compare link that opens it. `agent-gate land` works on the public
route too, if you prefer merging locally.

### 5.1 Option: let the owner repository fast-forward itself

`sync` is one command after each merge. To drop even that, a scheduled workflow **in the owner
repository** can fetch the bot's `main` and fast-forward its own. A ready-to-copy example is in
[sync-from-bot.yml](sync-from-bot.yml); agent-gate does not install it. What it takes and costs:

- **A read token for the bot repository**, stored as a secret of the owner repository: a
  fine-grained personal access token of the bot account, repository access only `<bot>/<repo>`,
  permission *Contents: read*. Agents cannot read it: owner-repository secrets reach only
  owner-repository workflows, and agents cannot push there.
- **Never the reverse.** Do not put any owner credential in the bot repository's secrets (for
  example, to push from the bot side or send a `repository_dispatch`). Every branch an agent pushes
  runs the bot repository's workflows with that repository's secrets, so an agent could read it,
  and the gate is gone.
- **It removes your last look.** Run by hand, `sync` shows you what it takes. Automated, the owner
  repository takes whatever is on the bot's `main`, so invariant 4, which only the agents'
  instructions enforce, becomes all that stands between an agent and your `main`. The example
  therefore checks each first-parent commit it would take: it must be a two-parent merge made on
  GitHub (committer `web-flow`, signature verified) by **you** (author `<owner>`). That works only
  because you merge as yourself (§5, *Who merges*); a merge made with the bot's credential, which
  agents also hold, is refused.
- **Workflow files.** The default `GITHUB_TOKEN` cannot push commits that add or change files under
  `.github/workflows/`; such a fast-forward is refused, and the run fails. Run `agent-gate sync`
  for those, or give the workflow a token with *Workflows: write* on the owner repository.
- **Minutes.** Private repositories on Free have a monthly Actions allowance, and each run bills
  at least a minute: hourly is about 720 minutes a month. Every few hours plus a manual
  `workflow_dispatch` button is usually enough. Scheduled runs can start late.

**Partial acceptance.** Cherry-pick the commits you want, or revert the ones you don't before
merging. Projects that keep policy or documentation commits apart from code commits, with a fixed
subject prefix, make this a per-commit decision. Use a prefix like `docs:`, not `[docs]`:
`git am` strips bracketed subject prefixes.

**Sending a branch back.** Say what to change; the agent pushes new commits on the same branch.
Agents SHOULD NOT rewrite history you have already fetched.

## 6 Project-side conventions (recommended)

Put the agent's own rules in the repository, where agents read them at session start (for Claude
Code, `CLAUDE.md` at the root):
- one task per branch, named for the task; never push `main`;
- at the end of a task, open a pull request to `main` saying what the work makes possible and what
  the tests showed; never merge it and never enable auto-merge;
- the exact test command, run before every push;
- **push at every verified checkpoint**: cloud containers are reclaimed when idle, and unpushed
  work goes with them;
- a committed hand-off file the session updates as its last commit, so the next session starts from
  reviewed state rather than memory.

## 7 Pitfalls (all observed)

- **Shared keyring** across `gh` config dirs → wrong identity (§4.3).
- **SSH agent keys offered first** → possible push as you (§4.2).
- **`IdentityFile` accumulates** across matching `Host` blocks, so a `Host *` key reaches the alias
  despite `IdentitiesOnly` (§4.2). An agent confirmation prompt (`ssh-add -c`) is a backstop, not
  a fix: accepting one prompt pushes as you.
- **Same-named repositories** can't share a Claude Code cloud session (§3).
- **An empty repository can't be forked** (public route): push a first commit as the owner.
- **A 404 is ambiguous.** Holding bot credentials, your private repository answers 404 whether or
  not it exists. That means the gate is working; it doesn't tell you whether the repository exists.
- **Claude Code cloud sessions can push to the fork but can't open the pull request** (public
  route). The session's GitHub proxy scopes API calls to repositories attached with push access,
  and the owner repository is deliberately not one of them. Opening the PR is your one click on the
  compare page. On the private route the pull request is inside the bot repository, which the
  session has, so the agent can open it itself.
- **The bot account can merge.** Whatever credential the agent holds for the bot repository can
  also merge its pull requests and push its `main`. "Agents never merge" is an instruction, not a
  permission; `agent-gate sync` shows what it takes before it pushes, and the automated option
  (§5.1) checks who merged.
- **Merging as the bot.** It works (the bot owns the repository), but the record can no longer tell
  your merge from an agent's, and §5.1's check refuses it. Merge as yourself.
- **`.` on your PATH.** Agents write the files in the repositories you `cd` into, so an
  agent-written `./git` or `./ls` runs as you when you type that command there. agent-gate drops
  `.`, empty and relative entries from its own PATH (it runs `git`, `gh` and `AG_TEST_CMD` inside
  the repository); your shell is yours to decide.
- **URL rewriting.** `git remote get-url` applies `insteadOf` rules; `agent-gate check` reads the
  raw `remote.<name>.url`.

## 8 Revocation

- Revoke the bot's tokens in the bot account's GitHub settings (authorized OAuth apps, GitHub Apps,
  personal access tokens).
- Remove the agent-side credential. For Claude Code, the docs section *Get started with cloud
  sessions → Connect from your terminal* describes what `/web-setup` stores and how to remove it.
- Rotate the bot's SSH key.
- Your repository needs nothing: nothing was ever granted on it.

## 9 Limits

- **No server-side enforcement on your `main`.** None is needed while you're its only writer; paid
  branch protection would guard against your own mistakes, not the agent.
- **Your machine holds both identities.** If it's compromised, so is the gate. That's out of scope.
- **The bot repository is visible to agent infrastructure.** Keep secrets out of the tree, as with
  any agent setup.
- **Solo-oriented.** With several human maintainers, an organization with roles and rulesets is the
  better fit.
