# agent-gate

Let AI coding agents commit to your project **without ever giving them write access to your
repositories**. Agents push branches to a bot account's copy and open pull requests there; you
review and merge, and your repo takes the result by fast-forward. It works on GitHub Free and needs
no paid features.

```
agent ──push branch, open PR──► bot/<repo> ◄──review, merge PR── you
                                bot/<repo> main ──fast-forward (agent-gate sync)──► you/<repo>
```

## Why

On GitHub Free you can't protect branches on private repos, and every collaborator on a personal
repo gets write access. agent-gate doesn't fight that. Agents only ever hold a **second account's**
credential, and that account has no access to your repos. The gate is account separation, and
your merge is the review. Your repo only ever moves by fast-forward to a `main` you merged.

## Quick start

Needs bash 3.2+ (the script's interpreter; your login shell can be anything), `git`, `gh`
(GitHub CLI) and OpenSSH. Create a second GitHub account for the bot first.

```sh
./agent-gate install                           # from your clone: copies to ~/.local/bin
agent-gate setup --owner <you> --bot <bot>     # SSH key + alias, separate gh login for the bot
cd your-project
agent-gate repo                                 # private <you>/<repo> + <bot>/<repo>, remotes, push;
                                                # you as collaborator on the bot's, merge commits only
agent-gate check                                # verify identities and gate invariants
```

To upgrade later: `agent-gate update` fast-forwards the clone you installed from and reinstalls.
Tab completion is built into the script (subcommands, options, and the bot's branch names for
`review`/`land`): bash runs `agent-gate` itself to complete it. `install` registers it where
bash-completion finds it, so it loads in new shells; without bash-completion, add
`eval "$(agent-gate completion)"` to `~/.bashrc`.

Then connect your agent **as the bot**. For Claude Code cloud sessions:

```sh
eval "$(agent-gate env)"    # this shell's gh is now the bot
claude                         # then run /web-setup inside it
```

Start agent sessions from `<bot>/<repo>`. When an agent has pushed a branch and opened a pull
request in the bot repo:

```sh
agent-gate prs              # open bot PRs with their check (CI gate) status, and branches with none
agent-gate review <branch>  # commits and diffstat; -p full diff, --by-commit per commit
# merge the PR on GitHub (as the bot, "Create a merge commit"), then:
agent-gate sync             # fast-forward your main to the bot's main and push it; refuses non-ff
```

No pull requests? `agent-gate land <branch>` merges locally instead (`--no-ff`, optional tests,
pushes both, deletes the branch).

**Public project?** `agent-gate repo --public` makes your repo public and the bot's copy a
fork, so changes arrive as ordinary pull requests. Same guarantee: the bot writes only to its fork.

## Rules that keep the gate closed

- Never add the bot as a collaborator on your repo.
- Never give an agent your own credential, and never run an agent inside your own clone.
- Agents push branches and open pull requests; only you merge, and agents never merge or enable
  auto-merge. The bot account can merge, so this one is a rule, not a permission: keep it in the
  project's agent instructions.
- Your repo's `main` moves only by fast-forward to the bot's `main` (`agent-gate sync`), or by
  your own commits, which you then push to the bot too.

`agent-gate check` tests the ones a machine can see.

## More

[docs/GUIDE.md](docs/GUIDE.md) covers the full model, manual setup without the script, when to use
what, review practice, pitfalls, revocation and limits.

MIT licensed.
