---
title: Scrubbing a Repo Before It Goes Public
date: 2026-12-15 12:00:00 +0000
categories: [linux, security, git]
---

I just published [hp-fan-control](https://github.com/loosepin313/hp-fan-control), my fan-control tool for the HP Z440, as a public repo. Before that could happen, I had to scrub the private version. A repo that lives on an internal server collects internal details over time: hostnames, deployment notes, and sometimes real secrets. And the part people forget is the git history. Here is the checklist I ran, and the one trap that almost got me.

## The history is the problem

The working tree is not the repo. Every file can look clean, and `git log -p` still replays every change you ever made. That includes a secret you added and deleted months ago. Deleting a file does not remove it from history. So the audit must cover the full history, not just the current checkout.

## What I searched for

First, the common secret shapes:

```bash
rg -n -i 'password|passwd|secret|token|api[_-]?key|credential|private[_-]?key' .
```

Then the patterns that mark real credentials, not just the word "token" in a comment:

```bash
rg -n -i 'BEGIN [A-Z ]*PRIVATE KEY|Bearer |ghp_[A-Za-z0-9]|github_pat_|AKIA[0-9A-Z]{16}|xox[bap]-|sk-[A-Za-z0-9]' .
```

Then URLs that carry a password, and bare IP addresses:

```bash
rg -n -i '\b(\d{1,3}\.){3}\d{1,3}\b|https?://[^ ]*:[^ ]*@' .
```

The important one is the same search over every commit:

```bash
git log --all -p | rg -i 'password|secret|api[_-]?key|PRIVATE KEY|ghp_|AKIA'
```

Also list the files you deleted. An old commit can still hold their contents:

```bash
git log --all --diff-filter=D --name-only
```

And check the easy-to-miss spots. A remote in `.git/config` can embed a token. So can `git stash list`. Commit author emails are public too.

## What I found

No credentials. Clean. But the audit surfaced a subtler issue: information disclosures. These grant no access on their own. But they map my setup for anyone scanning GitHub:

- an internal hostname, plus a note that it allowed passwordless sudo
- the address of my self-hosted git server
- exact deployment commands for that machine

None of it is a password. All of it is a map. I chose to generalize it.

## Sanitizing the tree

I made the references generic instead of deleting the knowledge:

- the internal hostname became "the target machine", with a `TARGET=<your-target>` placeholder in the commands
- the self-hosted git address became a `your-git-instance` placeholder, overridable by an env var
- I removed the passwordless-sudo note

I committed that as its own change. The working tree was then clean and reviewable.

## The trap: a clean tree is not a clean repo

Here is the part that almost got me. After sanitizing, `git status` was clean and grep found nothing. But the old commits still held every hostname and address I removed. The repo had eighteen commits. Push that history to GitHub and `git log -p` hands it back to the world.

You have two ways out:

1. **Rewrite history.** Use `git filter-repo` to scrub the strings from every commit. This keeps the commit structure. But it rewrites every SHA and is easy to get wrong.
2. **Start fresh history.** Drop the old commits. Publish a single root commit with the clean tree.

I never planned to make the old history public. So I chose the second option. It is simpler. It leaves no room for a missed string.

## Fresh history in four commands

An orphan branch starts a new history line with no parents:

```bash
git checkout --orphan public-main
git add -A
git commit -m "feat: initial public release"
git push github public-main:main
```

That publishes exactly one commit. None of the old history goes with it.

## Verify the published thing

Before I called it done, I scanned the committed tree and the pushed ref. I did not scan my working directory:

```bash
git grep -i -E 'internal-host|internal-git-server' github/main
git rev-list --count github/main   # should print 1
```

One commit. Zero hits. That is the state I wanted to prove, so I proved it against the remote.

## The checklist

- Audit the full history, not just the checkout. Run `git log --all -p`.
- Search for credential shapes, not just the word "secret".
- Check deleted files, `.git/config`, stashes, and author emails.
- Scrub information disclosures too. Hostnames, internal addresses, deployment notes.
- Remember that a clean tree is not a clean repo. History remembers everything.
- Prefer fresh history over a rewrite when you never meant the old history to be public.
- Verify the pushed ref, not your working directory.