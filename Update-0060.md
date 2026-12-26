<img src="images/header-Update-0060.svg" alt="Update 60: Workflow error harness" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know)

---

2026-12-25 · follows [update 59](Update-0059)

## What changed

- **All of GitHub's checks run on your computer first,** at the same time, in about a minute: `runtime\python.exe workflow_harness\harness.py check`.
- **As GitHub sees it:** only what is committed, without the installed game, and once more with the file names and programs of Linux. Those three hid most of the errors that turned a check red so far.
- **An error is explained.** You see the first test that failed, what that means, and what helps, for everything that has gone wrong there until now.
- **Nothing reaches `main` untried.** `harness.py ship` checks here, tries it on a branch of its own, waits until every job is green, and only then publishes the same commit.
- **Every shell script is read through** on GitHub, not only the one for Linux.

## What it does for you

The version you download was green in every job before it came out. If you want to add something of your own, you know before your pull request whether it will pass.

## Good to know

- `harness.py look` shows every job on GitHub at any time, also those that don't turn the run red.
- It needs no account and no key. GitHub answers 60 questions an hour, and it spreads them.
- What is new there gets a line in `workflow_harness\causes.py`, so the same error explains itself the next time.
- More in [Working on it](Working-on-it#tests).
- **Local agents** don't need it: nothing changes for them.

<br>

<div align="center">

⬅️ [Update 59](Update-0059)  ·  🏠 [Home](Home)  ·  [Update 61](Update-0061) ➡️

</div>
