# Part 7: Working with Claude Code on the servers

**In plain words:** most of this build was done with help from an AI assistant (Claude Code) that ran on the servers. This part is optional. It explains how we did that safely, and what we'd keep for a human to do.

Most of this build was done by driving **Claude Code** (Anthropic's terminal-based coding agent) on each server while one person watched and decided. This part describes what worked. You do not need any of this to build the setup. Everything in Parts 1 to 6 can be done by hand.

## What it cost

A lot of this build was done with the **free** version of Claude, in ordinary chats: asking questions, pasting error messages, and copying commands across by hand. I only moved to the $20-a-month plan after I kept running out of free messages, mostly on dead ends that we later went back and fixed.

Lessons from that:
- **Free is enough to start.** Every part of this guide can be done that way, one question at a time.
- **Dead ends eat your messages.** When something isn't working after a few tries, stop, write down what you've tried, and start a fresh chat with that summary instead of going round in circles.
- **Pay only when it's worth it.** The paid plan was what made the Claude Code workflow below possible. Check the current plans and prices on Anthropic's site, because they change.

## Setup that worked

- Claude Code is installed on each server and run **inside tmux**, so it survives an SSH disconnect.
- One session per machine, each named after the machine.
- A short project file (`CLAUDE.md`) on each server holds the standing rules, the machine's specs (RAM, drives, addresses as placeholders in public notes), known issues with fixes, and the task list, so each new session starts informed.
- A person reads the sessions directly and approves actions. Claude never needs `sudo`.

## tmux in five lines

tmux keeps a terminal session alive on the server even if your connection drops.

Start (or create) a named session:

```
tmux new -s media-server
```

Detach and leave it running: press `Ctrl+b`, then `d`.

Come back later:

```
tmux attach -t media-server
```

Never type `exit` inside the session if you want it to keep running, because that ends it.

## Logins expire

Claude Code signs in with a short-lived access token that renews itself from a longer-lived refresh token. On a headless server (no browser), the renewal can fail, and the session then asks you to log in again. Notes from our experience:

- The credentials are in a file in the user's home folder. You can check the expiry timestamps (not the secrets) to plan around them.
- tmux keeps the process alive, but it does **not** keep the login alive.
- When a session says its login has expired, type `/login` at its prompt, approve the link in a browser on your PC, and press Enter when it says it succeeded.
- A "long-lived token" command exists for scripts. It only makes model requests, so it cannot establish a remote-control session, which is what this workflow uses. Check the current documentation before relying on it.
- The refresh token lasts weeks. Calendar a reminder a few days before it ends, and do the login at a quiet time, never in the middle of a long job.

## What to hand to the agent, and what not to

**Good jobs for an agent**
- Writing, testing and documenting a script
- Reading logs and finding why something failed
- Running a long, tedious clean-up with a log and an undo path
- Auditing config for mistakes

**Keep these for yourself**
- Anything that needs `sudo` (the agent writes the command, you run it)
- Typing passwords, API keys and tokens
- Deciding what to delete or keep
- Anything that is expensive or hard to undo

## Standing rules that worked

Put these in the project file so every session follows them:

1. Test on a copy first, and remove the test files afterwards.
2. Back up every file before editing it, and log every change so it can be undone.
3. Trash, never permanently delete, and never touch anything that is still in use.
4. Say how much RAM a job or install will use, because the machines have 3.7 GB each.
5. When a list in a config needs another item, read the current list and add to it. Never replace it.
6. Don't print or log secrets. When checking a credential file, print only the expiry fields.
7. Finish a job completely, including leftover cleanup, before starting the next.
8. Report in plain words: what was done, what was checked, what is left.

## Keep long jobs off the session

A job started as a background task *inside* a Claude session dies when the session restarts or logs out. Anything that must run overnight should be a **cron entry or a systemd timer**, which runs by itself whatever the session is doing. The session is for supervising and fixing, not for being the engine.

## Cost and model choice

Use the cheapest model that can do the task reliably, and a stronger one for security reviews, firewall and access rules, moving data between drives, and stubborn bugs. Long jobs and constant checking use up a plan's usage fast, so the weekly-status design in [Part 6](06-monitoring-and-automation.md) also exists to cut usage: the machines report themselves, and you connect to the agent only when something needs a decision.
