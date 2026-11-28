# Build a Self-Running Home Media Server on Two Tiny Boards

A step-by-step guide to building a quiet, low-power, self-monitoring home media setup out of two small x86 boards (LattePanda Delta, 3.7 GB RAM each), Debian, Docker and Jellyfin, behind a Verizon Fios G3100 router.

The point is the engineering: small cheap hardware that runs itself, is monitored, is backed up three ways, is locked down, and survives power cuts.

## What you need first

**You will need a PC for this.** It's required, not optional: a regular desktop or laptop that you use every day. Most people already have one. Any operating system works. The steps in this guide are written for Windows, because that's what we run, but a Linux or Mac computer does the same jobs (both have `ssh` built in), and on Linux the steps are usually simpler. Expect some commands and menus to look different.

> **A personal note from the author:** if you can get away with running Linux on your main computer, do it. It's free, it stays out of your way, and you'll learn the same tools you're using on the servers. I only keep Windows on my main PC because Call of Duty still won't run on Linux. My opinion of Windows itself is low, and I call it Microslop. In my view the company will push its agenda whatever it does to the user experience. If you don't have a game that forces your hand, you may not need it.

Your PC is the control seat for the whole project. You'll use it to download Debian, make the install USB stick, and control the servers from your desk over your home network. Nothing here touches your PC beyond that.

The two tiny boards are simply what **we** used, and they're a good, cheap, quiet choice. You don't have to copy them:

- **Two machines are a nice split, not a rule.** One can do everything if its memory allows. We separated the jobs so the media server never competes with downloads and backups for memory.
- **Any small x86 computer works:** a used mini PC (Dell OptiPlex Micro, Lenovo ThinkCentre Tiny), an old laptop, or a spare desktop. Used business mini PCs often have more memory and a faster chip than our boards, and some can convert video in hardware, which our boards can't (see [Part 10](10-subtitles-and-direct-play.md)).
- **Check the memory.** Our boards have 3.7 GB each, which is tight, and parts of this guide (memory limits, spreading jobs out) exist because of that. With 8 GB or more you'll have fewer of those problems, but the steps still work.
- **Where this guide says "board", "small computer" or "server",** read it as "whichever machine you're using for that job".

## What you will build

| Machine | Nickname in this guide | Job |
|---|---|---|
| Board 1 | **storage server** | Owns the big USB drives, shares them over NFS and Samba, runs Pi-hole (network-wide ad blocking), the backup jobs, and (optionally) the torrent downloads |
| Board 2 | **media server** | Runs Jellyfin, plus Uptime Kuma (a watchdog that alerts your phone) in Docker |

Both boards are managed over SSH from a normal PC. Neither needs a monitor, keyboard or desktop once set up.

## Parts

0. [Start here](00-start-here.md): the basics for complete beginners (terminal, commands, SSH, editing files). Plus a [word list](glossary.md).
1. [Install Debian](01-debian-install.md): USB stick, installer choices, first-boot checklist
2. [Verizon Fios G3100 router guide](02-verizon-g3100-router.md): reservations, DNS, hardening, guest network, what to write down
3. [Storage and media stack](03-storage-and-media.md): drives, NFS, Samba, Docker, Jellyfin and its memory cap
4. [Network and security](04-network-and-security.md): SSH keys, firewall, Tailscale, Pi-hole
5. [Backups and power](05-backups-and-power.md): scheduled backups between the boards, UPS shutdown
6. [Monitoring and automation](06-monitoring-and-automation.md): Uptime Kuma, push alerts, systemd timers, a weekly status check
7. [Working with Claude Code on the servers](07-working-with-claude.md): tmux, logins, rules that keep it safe
8. [Mistakes and lessons](08-mistakes-and-lessons.md): what went wrong and how to avoid it
9. [Download automation](09-download-automation.md) (optional): qBittorrent, Prowlarr, Radarr and Sonarr, seeding rules, and the helper scripts we built
10. [Subtitles and the "no transcoding" problem](10-subtitles-and-direct-play.md) (optional): why a small server must direct play, how we handled foreign-language subtitles

## Who this is for

This guide was written from the point of view of someone coming back to Linux after almost ten years away: comfortable with computers, but no longer remembering any commands. If that's you, or you've never used Linux at all, you're in the right place. You'll set each computer up with a screen and a normal desktop first, then move to controlling it from your PC once you're comfortable.

> **What it cost in AI help:** a lot of this project was done with the **free** version of Claude. I only moved to the $20-a-month plan after I kept running out of free messages, mostly on dead ends that we later went back and fixed. You don't need an expensive setup to build this. Patience and taking notes matter more.

## New to Linux?

You don't need to know anything about Linux or networking to follow this guide. Read [Start here](00-start-here.md) first, and keep the [word list](glossary.md) open in another tab. Every command is spelled out, and every step says which computer to type it on.

## Conventions used in every part

- Commands are in their own code block so you can copy them. Each step says which machine and window it is for (your PC, the storage server, the media server, or a web browser).
- Everything personal is a placeholder. Replace these with your own values:
  - `192.168.x.10` (storage server) and `192.168.x.20` (media server): LAN addresses
  - `YOUR-USER`: your Linux username
  - `MEDIA-SERVER`: the media server's name as shown in Tailscale
  - `CHANGE-ME`: a password you make up and keep in your password manager
- Passwords, keys and tokens never appear here. Keep them in a password manager such as Proton Pass or Bitwarden ([why and how](00-start-here.md#before-anything-else-get-a-password-manager)).
- Menu names on the router change between firmware versions. The router guide was written against firmware 3.8.0.2; if your menus differ, look for the closest name.

## Honest limits

- 3.7 GB of RAM is tight. Every part says how much memory a service wants, and the Jellyfin part shows how to stop it from taking the whole machine down.
- This guide was written from real notes of a real build, then cleaned of personal details. Our servers run Debian 13 (Trixie). Check the official docs for anything marked with a link, because versions move.
- Nothing here is professional security advice. It is a sensible home setup, not a hardened enterprise one.
