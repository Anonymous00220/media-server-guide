# Part 1: Install Debian

**In plain words:** you'll download the free Debian operating system, copy it onto a USB stick, and install it on each small computer, like installing Windows on a new PC. The first time through, you'll use a monitor, keyboard and mouse with a normal desktop, just like any computer. Only when everything works from your PC do you unplug the screen and let the server run on its own. Allow about an hour per computer.

New to all this? Read [Start here](00-start-here.md) first.

> **A note from the person who built this:** I hadn't touched Linux in almost ten years when I started. I used to be fine with it, but most of it had gone. Everything here is written for someone in that spot: you'll pick it up as you go, one step at a time. Every command is explained the first time it appears.

## What you need

- **The small computer** (we used a LattePanda Delta; any x86-64 mini PC works) with an NVMe or SATA SSD inside. Its built-in storage (about 30 GB on the Delta) is too small and slow for a server.
- **A monitor, a USB keyboard and a mouse**, just for setup. You'll unplug them at the end of this part. One screen is enough for both computers: see the tip at the end of this part.
- **A USB stick**, 4 GB or bigger. Everything on it will be erased.
- **An Ethernet cable** from the computer to your router. Wi-Fi can be fiddly during the install, and a server should be wired anyway.
- **A Windows PC** to download Debian and make the USB stick.

Do this whole part once for each machine that will be a server. The same USB stick works for all of them. If you're using a single machine for everything, you only do it once. Your everyday PC isn't changed at all: it only makes the USB stick and later connects to the servers.

## Step 1: Download Debian (on your PC, in a web browser)

1. Go to the Debian download folder:

```
https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/
```

2. Click the file whose name ends in **netinst.iso** (for example `debian-13.x.x-amd64-netinst.iso`). It's about 700 MB.

"amd64" works on Intel computers too, despite the name. "netinst" means it's a small installer that downloads the rest during the install, which is why you need the Ethernet cable.

### Optional: check the download isn't damaged

In the same folder there's a file called **SHA512SUMS**. Open it in the browser and find the line for your file. Then **on your PC, in PowerShell** (press the Windows key, type `powershell`, press Enter), go to your Downloads folder:

```
cd $HOME\Downloads
```

Then ask Windows for the file's "fingerprint" (change the file name to match yours):

```
certutil -hashfile debian-13.x.x-amd64-netinst.iso SHA512
```

It prints a long string of letters and numbers. If it matches the line in SHA512SUMS, the download is perfect. If not, download it again.

## Step 2: Make the USB stick (on your PC, with Rufus)

Rufus is a free Windows tool that turns a downloaded installer into a USB stick a computer can start from.

1. Download Rufus from https://rufus.ie and open it. No install is needed.
2. Plug in the USB stick.
3. Under **Device**, pick your USB stick. Double-check it's the right one, because it will be wiped.
4. Under **Boot selection**, click **SELECT** and pick the Debian file you downloaded.
5. Set **Partition scheme** to **GPT** and **Target system** to **UEFI (non-CSM)**.
6. Click **START**. If it asks which mode to use, choose **Write in ISO Image mode** (the default). Click OK to the warning that the stick will be erased.
7. Wait until the bar says **READY**, then close Rufus.

If the computer won't start from the stick later, come back and redo this step choosing **DD Image mode**.

## Step 3: Start the small computer from the stick

1. Plug the monitor, keyboard, mouse, Ethernet cable and USB stick into the small computer.
2. Turn it on, and straight away **tap F7** over and over (about twice a second). On the LattePanda Delta, F7 opens the boot menu. On other computers it might be F12, F11 or Esc.
3. A menu lists the drives. Use the arrow keys to pick the **USB stick** (it may show its brand name or "UEFI: ..."), then press Enter.
4. The Debian menu appears. Pick **Graphical install** and press Enter.

### While you're there: make it turn itself back on after a power cut

Restart and tap **Del** instead of F7 to open the **BIOS** (the computer's built-in settings screen). Look for a setting called **Restore on AC Power Loss** (often under Chipset, Power or Advanced) and set it to **Power On**. Save and exit (usually F10). This way, after a power cut, the server starts again by itself. Then go back to the start of Step 3.

## Step 4: Answer the installer's questions

The installer asks a series of questions. Here's what to pick. Anything not listed, the default is fine: just click **Continue**.

| Screen | What to choose |
|---|---|
| Language, location, keyboard | Your own |
| **Hostname** | A short name for this computer, such as `storage-server` or `media-server`. This is how it'll show up on your network. |
| **Domain name** | Leave it empty. |
| **Root password** | **Leave both boxes empty.** Debian then gives your own account the power to run administrator commands with `sudo`, which is safer and simpler. |
| **Full name / username / password** | Your name, a short lowercase username (like `sam`), and a password you'll remember. Save it in a password manager. You'll type it a lot. |
| **Partitioning method** | **Guided - use entire disk** |
| **Select disk** | ⚠ **The one step that can wipe the wrong thing.** Pick your SSD **by its size** (for example "500.1 GB NVMe"), not the small ~30 GB built-in one, and not the USB stick. If any other drives are plugged in, unplug them before you start. |
| **Partitioning scheme** | All files in one partition |
| **Write the changes to disks?** | Check it's the right disk, choose **Yes** |
| **Scan extra installation media** | No |
| **Debian archive mirror** | Pick your country, then the default (`deb.debian.org`) |
| **Participate in the package usage survey** | Your choice (No is fine) |
| **Software selection** | See below |

### Software selection: pick these

Use the space bar or mouse to tick boxes so you end up with exactly:

- ☑ **Debian desktop environment**
- ☑ **Xfce** (untick GNOME if it's ticked)
- ☑ **SSH server**
- ☑ **standard system utilities**

Why Xfce: it's a simple, light desktop that looks a lot like older versions of Windows. It uses much less memory than GNOME, which matters on a small computer. You only need it for setup.

Why SSH server: this is what will let you control the computer from your PC later, so you can unplug the screen.

Click **Continue**. Installing takes 15 to 30 minutes.

When it says **Installation complete**, pull out the USB stick and click **Continue**. The computer restarts.

### If Windows came on the computer

If the small computer came with Windows on its built-in storage and you left that alone, it may start Windows instead of Debian. Open the BIOS (tap Del at power on), find the **Boot** section, move **debian** to the top, then save and exit.

## Step 5: First login and opening a terminal (on the small computer)

1. A login screen appears. Click your name and type your password.
2. You're now on the Xfce desktop. It works like any other: there's a menu in the corner, and you can open a web browser and files.
3. Open a **terminal**: click **Applications** (top-left), then **Terminal Emulator**. A window with a blinking cursor appears. This is where you type commands.

Everything for the rest of this part, you type in that terminal window. Copy and paste works with **Ctrl+Shift+C** and **Ctrl+Shift+V** in this window (normal Ctrl+C means "stop" in a terminal).

## Step 6: Update everything

Just like Windows Update, a fresh install is already a little out of date. Type:

```
sudo apt update && sudo apt full-upgrade -y
```

What this means: `sudo` = run as administrator. `apt` = Debian's app store. `update` refreshes the list of what's available, and `full-upgrade -y` installs all the updates (the `-y` answers "yes" for you).

It asks for **your password**. Nothing appears as you type, which is normal. Press Enter. Lots of text scrolls past. When you get the prompt back (a line ending in `$`), it's done.

## Step 7: Install a few tools you'll use later

```
sudo apt install -y curl wget git htop nano ufw smartmontools nvme-cli unattended-upgrades trash-cli
```

What these are, briefly: `curl` and `wget` download things, `git` fetches code, `htop` shows what's using memory and CPU (try it, then press q to quit), `nano` is a simple text editor, `ufw` is the firewall, `smartmontools` and `nvme-cli` check drive health, `unattended-upgrades` installs security updates automatically, and `trash-cli` gives you a recycle bin for the terminal.

Set your time zone, so scheduled jobs run when you expect (change it to yours):

```
sudo timedatectl set-timezone America/New_York
```

Check the SSD is healthy:

```
sudo smartctl -a /dev/nvme0
```

Near the top, look for **SMART overall-health self-assessment test result: PASSED**.

## Step 8: Find this computer's address

Every device on your network has an address, like a house number. Type:

```
hostname -I
```

It prints something like `192.168.1.57`. Write it down. (If it prints two things, the first one, with dots, is the one you want.)

Right now the router could hand it a different number tomorrow. Servers need one that never changes, so go to [Part 2, Step 3: Give your servers addresses that never change](02-verizon-g3100-router.md#step-3-give-your-servers-addresses-that-never-change) and do that now, then come back.

## Step 9: Connect from your PC (the big moment)

Leave the small computer on. Go to **your PC** and open **PowerShell**. Type this, using the username you made in Step 4 and the address from Step 8:

```
ssh YOUR-USER@192.168.x.10
```

1. The first time, it says the authenticity of the host can't be established and asks **Are you sure you want to continue connecting?** Type `yes` and press Enter. (It's just meeting this computer for the first time.)
2. Type your password (nothing shows) and press Enter.
3. The start of the line changes to `YOUR-USER@storage-server:~$`. **You are now typing on the small computer, from your PC.**

Try a command to prove it:

```
hostname
```

It prints the small computer's name, not your PC's. To disconnect, type `exit`.

If it fails with "Connection refused", the SSH server wasn't installed. On the small computer's own terminal, run `sudo apt install -y openssh-server` and try again.

## Step 10: Switch off the desktop and unplug the screen

Once SSH works from your PC, the server doesn't need its desktop any more. Turning it off frees several hundred MB of memory, which on a small computer is a lot.

**From your PC, connected with SSH**, tell the computer to start in text mode from now on:

```
sudo systemctl set-default multi-user.target
```

Then restart it:

```
sudo reboot
```

Your SSH window disconnects, which is expected. Wait a minute, then connect again with the same `ssh` command as in Step 9. If it works, the setup is done: shut the computer down, unplug the monitor, keyboard and mouse, and put it wherever it'll live. From now on, you control it only from your PC.

**Want the desktop back for a while?** The desktop is still installed, just not started. Plug the screen back in and run, from SSH or the text login on the screen:

```
sudo systemctl start lightdm
```

That opens the desktop until the next restart. To make it permanent again, run `sudo systemctl set-default graphical.target`.

### How we did it (and a cheaper way to handle the screen)

We didn't switch both computers over at the same time. The media server went headless in late October, once its memory problems showed up and we needed the few hundred MB back. The seedbox kept a full desktop almost to the very end of the build, because being able to see and use the screen made troubleshooting easier whenever something wouldn't boot or the network acted up. Only in the last days did we switch it to text mode too: it now shows a plain text login on its screen, and the screen itself is simply turned off. The desktop is still installed on both machines if we ever want it back. Don't feel you have to rush this step. Keep the desktop for as long as it helps, and switch it off once you stop reaching for the screen.

One more tip: you don't need a separate monitor, keyboard and mouse for each machine. A single monitor with three video inputs (HDMI or DisplayPort), plus the right cables, lets you plug each computer into its own input and flip between them with the monitor's input button. Share one keyboard and mouse, or use a small USB switch to move them between machines. For a build like this, one screen is plenty.

## Checklist before moving on

- [ ] Debian is installed on the SSD and updated
- [ ] The computer has a fixed address in the router
- [ ] You can connect from your PC with `ssh`
- [ ] It starts in text mode, with no screen attached

Do Steps 1 to 10 for the second computer too. Then follow the [build order](00-start-here.md#the-order-to-build-things-in): the router next, then the safer SSH login and firewall, then Part 3.
