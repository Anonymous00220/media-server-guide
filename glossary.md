# Word list

Plain-words meanings for the terms in this guide, in alphabetical order.

| Word | What it means |
|---|---|
| **apt** | Debian's app store, used from the terminal. `sudo apt install name` installs a program. |
| **Backup** | A spare copy of something, kept somewhere else in case the original is lost. |
| **BIOS** | The settings screen built into a computer, before Windows or Linux starts. You reach it by tapping a key (often Del) as the computer turns on. |
| **Command** | One line of instructions typed into a terminal. |
| **Container** | A program packaged with everything it needs, so it runs the same everywhere and doesn't mess with the rest of the computer. Docker runs containers. |
| **cron / timer** | A way to tell a computer "run this job at this time, every day (or week)", like an alarm clock for tasks. |
| **DHCP** | The part of your router that hands each device an address when it joins your network. |
| **DHCP reservation** | Telling the router to always give one device the same address. Servers need this. |
| **Direct play** | Playing a video exactly as stored, with no conversion. Cheap for the server. The opposite of transcoding. |
| **DNS** | The internet's phone book. It turns names like `example.com` into the number addresses computers use. |
| **Docker** | Software that runs containers. |
| **Drive / disk** | Where files are stored: a hard drive or an SSD. |
| **Drop-in** | A small extra settings file that adds to a program's main settings without editing them. Easy to remove later. |
| **ext4 / NTFS** | Ways a drive is formatted. ext4 is Linux's usual format. NTFS is Windows'. Linux can use both. |
| **Firewall** | A filter that decides which connections may reach a computer. On these servers it's called `ufw`. |
| **fstab** | A settings file that lists which drives to connect (mount) every time the server starts. |
| **Hardlink** | One file with two names in two folders, taking the space only once. Lets a download sit in your library and keep seeding. Only works within one drive. |
| **Headless** | A computer with no screen, keyboard or mouse, controlled over the network. |
| **Host / hostname** | A computer's name on your network. |
| **IP address** | A device's number on the network, like `192.168.1.10`. Like a house number for computers. |
| **Jellyfin** | Free software that streams your own videos to your TV, phone or computer, like a private Netflix. |
| **LAN** | Your home network: everything connected to your router. |
| **Linux** | A free family of operating systems. Debian is one of them. |
| **MAC address** | A permanent hardware ID for a network device, like `AA:BB:CC:11:22:33`. The first half shows who made it. |
| **Mount / mount point** | Connecting a drive so its files show up in a folder. The folder (like `/mnt/media`) is the mount point. |
| **nano** | A simple text editor inside the terminal. Save with Ctrl+O then Enter, quit with Ctrl+X. |
| **NFS** | A way for one Linux computer to share folders with another over the network. |
| **ntfy** | A free service that sends alerts to an app on your phone. |
| **NUT** | Network UPS Tools: software that watches a UPS and shuts computers down safely when the battery gets low. |
| **NVMe / SSD** | Fast storage drives with no moving parts. |
| **Password manager** | An app (like Proton Pass or Bitwarden) that creates and remembers strong passwords for you, behind one master password. Use one for every password in this guide. |
| **Pi-hole** | Software that blocks ads and trackers for every device on your network, by acting as their DNS server. |
| **Placeholder** | A word in this guide (like `YOUR-USER`) that you replace with your own value. |
| **Port** | A numbered "door" on a computer. Each service listens on its own: Jellyfin uses 8096, SSH uses 22. |
| **PowerShell** | The terminal on Windows. |
| **Private tracker** | An invite-only torrent site that tracks your ratio and has seeding rules. |
| **Radarr / Sonarr / Prowlarr** | Free apps that find and organise movies (Radarr) and TV (Sonarr), using search sites managed by Prowlarr. |
| **Ratio** | Uploaded divided by downloaded. 1.0 means you gave back as much as you took. |
| **Root / administrator** | The all-powerful account on a Linux computer. You borrow its power with `sudo`. |
| **Router** | The box from your internet company that makes your Wi-Fi and connects your home to the internet. |
| **Samba** | A way for Linux to share folders with Windows PCs, so they show up as a drive letter. |
| **Script** | A small file of commands that runs them all in order, so you don't type them each time. |
| **Seeding** | Sharing a file you've downloaded with other people. Seeders are the people sharing it. |
| **Server** | A computer whose job is to provide something (files, videos) to other devices. |
| **SSH** | A secure way to type commands on another computer from your own. |
| **SSH key** | A pair of files that proves who you are, safer than a password. The private half stays on your PC. |
| **sudo** | "Do this as the administrator." Put in front of commands that change system settings. |
| **systemd** | The part of Linux that starts programs at boot and keeps them running. |
| **Tailscale** | A free app that links your devices into a private network, so you can reach home from anywhere without opening your router to the internet. |
| **Terminal** | A window where you type commands. |
| **tmux** | A program that keeps a terminal session running on the server even after you disconnect. |
| **Torrent** | A small file or link that describes a download, which your client fetches in pieces from many people at once. |
| **Transcoding** | The server converting a video to a format your player understands, live. Heavy work: a small board can freeze doing it. See [Part 10](10-subtitles-and-direct-play.md). |
| **Trash** | Like the Windows Recycle Bin. `trash-put` moves a file there so you can get it back. |
| **UPS** | A battery backup box. When the power goes out, it keeps things running for a few minutes. |
| **USB enclosure** | A case that turns a bare hard drive into a USB drive. |
