# gh-akmon

An extension of the [GitHub CLI](https://cli.github.com) that asks akmon for
work from your checkout, on Linux, macOS or Windows. akmon runs coding agents
in throwaway virtual machines on a host of its own; this is only the client.

It works on repositories where the akmon host's GitHub App is installed, for
those who may push to them.

## Install

You need [git](https://git-scm.com) and the GitHub CLI, signed in
(`gh auth login`).

```bash
gh extension install St1viG/gh-akmon
gh extension upgrade akmon          # later, for a new version
```

## Use

```bash
cd ~/code/project
gh akmon "add a test for the date parser"   # prints the pull request's URL
gh akmon --review                           # of this branch's pull request
gh akmon --file task.md                     # a longer request (- is standard input)
gh akmon --dry-run "add a test"             # says what would be asked, asks nothing
gh akmon watch URL                          # go on waiting for an earlier request
gh akmon -h                                 # the options
```

The repository is the one of the remote `origin` (or `--repo OWNER/NAME`),
and what a request becomes depends on the branch:

| Checked out | The request |
|---|---|
| The default branch, or a branch with no commits of its own | New work: an issue is opened for it with a `/akmon` comment, and akmon's pull request, from the default branch, closes it |
| A branch with an open pull request | A fix added to that pull request |
| A branch with commits and no pull request | None: open the pull request first, or `--new` to start from the default branch |

akmon works from what is on GitHub, so push first.

The host reads GitHub once a minute and puts 👀 on a comment it has taken on.
Its answer goes to standard error and the pull request's URL to standard
output. Exit status: 0 when akmon did what was asked, 1 when it did not or
could not be waited for, 2 for a wrong call, 130 on Ctrl+C. Ctrl+C stops the
waiting, not the job.

## What it does as you

It calls GitHub through your `gh` login and keeps no token of its own: it
reads the repository and its pull requests, opens an issue for new work, posts
the `/akmon` comment and reads the answer. What you ask is therefore visible
to whoever can see the repository.

This repository holds releases of the program, not its source.
