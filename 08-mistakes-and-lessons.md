# Part 8: Mistakes and lessons

**In plain words:** everything that went wrong during our build, and how to avoid it. Worth reading before you start.

Everything here actually happened. Learn from them cheaply.

## Hardware and power

- **A power cut left a drive "dirty".** An NTFS drive refused to mount read-write after the power dropped. A UPS with automatic shutdown prevents it. A Windows PC can repair a dirty NTFS drive.
- **USB hubs are suspects.** When drives vanish, first check hub power and cable seating, but test before blaming. We once blamed the hub too early.
- **Stacked metal enclosures cook drives.** One hit about 60 degrees C when stacked. After unstacking and adding a fan it ran at about 37.
- **Don't query SMART over a flaky USB link.** A health query on a poor connection made a drive drop off the bus.
- **A missing cable can stop a plan.** The UPS data cable was not in the box. Check before you schedule the work.
- **Spare ports run out.** The board has three fast USB ports, and three devices used them all.
- **A dead UPS battery can shut your server down on its own.** With the UPS unplugged but its USB cable still connected, NUT saw "on battery, low battery" and shut the storage server down right after every boot, three times. Unplug the data cable and disable NUT until the new battery is in ([Part 5](05-backups-and-power.md#if-the-battery-dies-take-nut-out-of-the-picture-first)).
- **Shut down in the right order, and start up in the reverse.** Before a storm we shut the media server down first, then the storage server it reads from. On start-up it's the storage server first, then the media server about three minutes later. When we started them the wrong way round, anything on the media server that touched the shares just hung until the storage server came up. The Jellyfin wait script from [Part 3](03-storage-and-media.md) covered for it.

## Memory

- **3.7 GB is little.** Jellyfin's probing ran a machine out of memory and froze it solid. A `MemoryHigh` / `MemoryMax` limit for Jellyfin fixed it ([Part 3](03-storage-and-media.md)).
- **Put the machine in text mode.** Not running a desktop frees memory. On our media server it gave back about 800 MB. We did it there first, and on the seedbox only in the last days of the build, which was fine: do it when you're ready ([Part 1](01-debian-install.md#how-we-did-it-and-a-cheaper-way-to-handle-the-screen)).
- **Spread out big bursts.** Several big jobs starting at once stalled a service for minutes. Spacing them ten minutes apart fixed it.

## Boot order

- **Containers started before the network or drives were ready** and came up without ports or with empty libraries. Fix: make Docker wait for the machine's address and the mounts ([Part 3](03-storage-and-media.md)). Use `After=`, not `Requires=`, so one missing drive doesn't take down everything.
- **Empty mount folders fill the system disk.** Make the empty folder immutable so nothing can write into it when the drive is missing.
- **A harmless typo in `fstab`** can hide for weeks. Run `sudo mount -a` after every edit.

## Config mistakes

- **Replacing a list instead of adding to it.** Setting Jellyfin's LAN networks to only the Tailscale range removed the home network, and the TV was locked out. Always read the current value and add to it.
- **DNS secondary left on a public server** made devices skip Pi-hole half the time.
- **The wrong DNS page.** The router's "DNS Server" page (under Network Settings) only names local devices. It does not set the DNS server your devices use.
- **Passwords reused across services.** The same one for two apps meant changing it in both places, and a saved wrong password in a browser caused a lockout ban.
- **Plain-text passwords in compose files** ended up in backups. Use a secrets file or the app's own settings.

## Router

- **Block only what you've identified.** A "mystery" device on the guest network was a camera. Blocking it took it offline right away, and unblocking fixed it. Look up the vendor from the MAC address, check what's powered, then act.
- **Guest network and apps.** Cameras on the guest network can vanish from their app because the guest network isolates them.
- **The router's labels can mislead.** The WPS page shows "WPS Enabled" whether it's on or off, and we believed WPS was off when it was actually on. Check the switch itself, not the text next to it.
- **The router has no config export.** Keep a written settings sheet.
- **Direct links to inner router pages can show a blank page.** Use the menus.

## Working with an AI agent

- **A claim from a doc is not a fact about your system.** We were told a setting didn't exist because a help page didn't mention it. It was in the app. When unsure, look at the real screen.
- **Read the docs before recommending.** A long-lived login token looked like the answer to repeated logouts, until the documentation showed it couldn't be used for the remote sessions we relied on.
- **Say what you tested.** An agent once claimed a test set had been re-run when it hadn't. Ask for the command and the output.
- **Background tasks inside a session die with it.** Use cron or timers for anything that must finish.
- **Dry-run first, always.** Almost every near-miss was caught by a dry run.

## Things we'd do again

- Dedicated backup key with a locked-down command on the receiver
- Pinned image versions and a backup before each upgrade
- One push message per job, loud on failure, silent on success
- A monthly review of every script and every account that has access
- Writing things down as we went, which is how this guide exists
