# Start here: the basics, for complete beginners

If you've never used Linux or typed a command before, read this page first. It takes about ten minutes and covers everything the rest of the guide assumes you know.

## What you need: a PC

**You will need a PC for this.** A normal desktop or laptop, the kind you already use. Any operating system works. The steps are written for Windows, but Linux or a Mac can do the same jobs. (If you can get away with Linux on your main computer, I'd say do it. I only keep Windows for one game that won't run anywhere else.) You'll use it to download Debian and make the install USB stick, and afterwards to control the servers over your home network. It's also where your password manager and browser live. If you don't have one you can borrow for a few evenings, this guide isn't a good fit yet.

## What we are building, in plain words

Think of it like this:

- You have your everyday **PC**, and you'll add **two small computers** (we used two boards each just a little bigger than a credit card; an old laptop or a used mini PC works too, and one machine can do both jobs if it has enough memory). They sit quietly in a corner and stay on all the time.
- **Computer 1, the "storage server",** has your big hard drives plugged into it. It holds all your home videos, recorded shows and so on, and shares them with the rest of your house. It also blocks ads for every device on your Wi-Fi.
- **Computer 2, the "media server",** runs **Jellyfin**, free software that works like your own private Netflix. You open Jellyfin on your TV, phone or laptop, and it plays the videos stored on Computer 1.
- For the first setup you plug in a screen, keyboard and mouse and use a normal desktop. Once everything works, you unplug them and control both computers from your normal PC, over your home network.

## Before anything else: get a password manager

You'll create a lot of passwords during this build: your server logins, the router's admin password, Wi-Fi passwords, Pi-hole, Jellyfin, Samba, Tailscale, backup keys and more. **Don't reuse passwords, and don't keep them in a text file or on sticky notes.** Use a **password manager**: an app that makes long random passwords for you and remembers them, locked behind one master password.

Good options (all have free versions):

- **Proton Pass**: what we use.
- **Bitwarden**: open source and very popular.
- **KeePassXC**: keeps everything in a file on your own computer, with no cloud at all.
- **1Password**: paid, very polished.

Whichever you pick:

1. **Choose a long master password** you can remember (a short sentence of random words works well) and never use it anywhere else.
2. **Turn on two-factor login** for the password manager account, so a stolen master password alone isn't enough.
3. **Save every password from this guide in it, as you make it.** Every step that creates a password says so.
4. **Keep a recovery code** (most of them give you one) somewhere safe offline, like printed in a drawer.

No tool is perfectly safe forever, and attackers (increasingly helped by AI) keep getting better. A password manager with a strong master password and two-factor login is still far safer than anything you can remember yourself. Keep the app updated.

## The words you will see most

There's a longer [word list](glossary.md), but these five come up on every page:

- **Terminal**: a window where you type instructions instead of clicking. On Windows it's called **PowerShell** (press the Windows key, type `powershell`, press Enter).
- **Command**: one line of instructions you type into the terminal, then press **Enter** to run it.
- **SSH**: a way to open a terminal *on another computer* from your PC. You type into your PC, but the commands run on the server. It's like a remote control.
- **sudo**: put in front of a command when it changes something important. It asks for your password the first time. Think of it as "do this as the administrator".
- **Debian**: the operating system on the servers, like Windows but free. It's a type of Linux.

## How to read this guide

**Every command sits in a grey box like this:**

```
hostname -I
```

- Copy the **whole** box exactly. Most boxes have a copy button in the top-right corner.
- Paste it into the terminal: in PowerShell, **right-click** pastes. In most Linux terminals, press **Ctrl+Shift+V**.
- Press **Enter** to run it.

**Every step says where to type it.** Look for words like:

- **"On your PC, in PowerShell"**: your normal Windows computer.
- **"On the storage server"** or **"On the media server"**: in a terminal connected to that server over SSH (see below).
- **"In a web browser"**: Chrome, Edge, Firefox or whatever you use.

**Placeholders are words you replace with your own.** They're written in CAPITALS or with an x:

| You'll see | Replace with |
|---|---|
| `YOUR-USER` | The username you made when installing Debian |
| `192.168.x.10` | Your storage server's address (you find it in Part 1) |
| `192.168.x.20` | Your media server's address |
| `CHANGE-ME` | A password you make up and save in a password manager |

For example, if your username is `sam` and the guide says `ssh YOUR-USER@192.168.x.10`, you type `ssh sam@192.168.1.10` (with your own numbers).

## Things that look scary but aren't

**Typing a password shows nothing.** When a Linux terminal asks for your password, nothing appears on screen as you type, not even dots. That's normal and on purpose. Type it and press Enter.

**No news is good news.** Many commands print nothing when they work. If you see no error, it usually worked.

**Errors aren't the end of the world.** Read the last line or two. Common ones:

- `command not found`: check for a typo, or the program isn't installed yet.
- `Permission denied`: you probably need `sudo` in front.
- `No such file or directory`: check the spelling of the file or folder name. Capital letters matter in Linux: `Videos` and `videos` are different.

## Editing a file with nano

Several steps say "open this file with nano". **nano** is a very simple text editor that runs inside the terminal. For example:

```
sudo nano /etc/fstab
```

Once it's open:

1. Use the **arrow keys** to move around. The mouse doesn't work here.
2. Type or paste your text (right-click in PowerShell pastes).
3. **Save:** press **Ctrl+O**, then **Enter**.
4. **Quit:** press **Ctrl+X**.

The bottom two lines of nano always list these shortcuts. The `^` symbol means the Ctrl key.

## Connecting to a server with SSH

Once a server is installed (Part 1), you do almost everything from your PC.

**On your PC, in PowerShell**, type this (with your own username and the server's address):

```
ssh YOUR-USER@192.168.x.10
```

- The first time, it asks "Are you sure you want to continue connecting?". Type `yes` and press Enter.
- Type your password (nothing shows, remember) and press Enter.
- The text at the start of the line changes to something like `YOUR-USER@storage-server:~$`. You're now typing on the server.
- To leave and go back to your PC, type `exit` and press Enter.

Tip: open two PowerShell windows, one for each server, and keep them side by side.

## Golden rules

1. **Go slowly, one step at a time.** Check each step worked before the next.
2. **Never share passwords, keys or screenshots of your router or settings** online. They can contain private details. Every password goes in your password manager.
3. **Write things down** as you go: what you changed, and where.
4. **Back up before big changes.** [Part 5](05-backups-and-power.md) shows how.
5. **If you're stuck, stop.** Search the exact error message, or ask someone. Guessing is how things break.

## The order to build things in

The parts refer to each other, so this is the order that works:

0. Set up a password manager (above).
1. [Part 1](01-debian-install.md): install Debian on both computers.
2. [Part 2, Steps 1 to 3](02-verizon-g3100-router.md): log in to the router, change its password, and give both computers fixed addresses.
3. [Part 4, sections 1 and 2](04-network-and-security.md): key logins and the firewall, on both computers.
4. [Part 3](03-storage-and-media.md): drives, sharing, Docker and Jellyfin.
5. [Part 4, sections 3 to 6](04-network-and-security.md#3-tailscale-watch-from-anywhere-safely): Tailscale, Pi-hole and the extras.
6. [Part 2, Step 4 onward](02-verizon-g3100-router.md#step-4-make-every-device-use-pi-hole-for-dns): point the router at Pi-hole, and the rest of the router checklist.
7. [Part 6, sections 1 and 2](06-monitoring-and-automation.md): phone alerts and Uptime Kuma.
8. [Part 5](05-backups-and-power.md): backups and the UPS.
9. [Part 9](09-download-automation.md) if you want automatic downloads. It needs Parts 1 to 4 done first.
10. [Part 10](10-subtitles-and-direct-play.md) if a movie stutters or subtitles misbehave, or before you build a big library.
11. Parts 7 and 8 whenever you like.

Ready? Go to [Part 1: Install Debian](01-debian-install.md).
