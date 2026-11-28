# Part 5: Backups and power

**In plain words:** two kinds of insurance. Backups make automatic spare copies of your settings, so a broken server can be rebuilt. A UPS is a battery box that keeps everything on during a power cut, and tells the servers to switch themselves off safely before the battery runs out.

Rule of thumb: anything you can't rebuild in an afternoon needs three copies, in two places, with one off-site.

## What to back up

| What | Why | Size |
|---|---|---|
| Docker app config folders (Pi-hole, other apps) | Rebuilding settings by hand takes hours | about 100 MB |
| Jellyfin config and database | Watch history, users, library metadata | hundreds of MB |
| Router settings sheet | The G3100 has no export ([Part 2](02-verizon-g3100-router.md)) | a text file |
| Your own documents | Not covered here | varies |

The media files themselves are the big part (terabytes). Back those up separately, if at all, to a drive that lives somewhere else.

## 1. A weekly settings backup (storage server)

This sets up a small program (a **script**) that runs by itself every Sunday morning. It packs your settings folders into one compressed file, keeps the newest eight, sends a copy to the other server, and sends a push message to your phone saying whether it worked.

This is a simpler, easier-to-read version of the script we run. We tested it on a separate Linux test machine before putting it here, including what happens when the copy to the other server fails. Try it by hand once (Step 5) before scheduling it.

### Step 1: Make a backup-only key (storage server)

The backup copies itself to the media server over SSH. It gets its **own** key, separate from your login key, so it can be locked down to do only one thing.

```
ssh-keygen -t ed25519 -f ~/.ssh/id_backup -N ""
```

`-f` names the key file, and `-N ""` means no passphrase, because a script can't type one. Show the public half, then copy the whole line it prints (it starts `ssh-ed25519`):

```
cat ~/.ssh/id_backup.pub
```

### Step 2: The receiving script (media server)

**On the media server**, create the script that receives backups:

```
sudo nano /usr/local/bin/receive_backup.sh
```

Paste:

```
#!/bin/bash
# Runs on the receiving server when the backup key connects.
# Saves what it's sent, checks it, keeps the newest few, and answers OK.
set -euo pipefail
DIR="$HOME/backups/from-storage-server"
KEEP=8
mkdir -p "$DIR"
FILE="$DIR/config-$(date +%F).tar.gz"
# If anything below fails, move the half-received file to the trash.
trap 'trash-put "$FILE.part" >/dev/null 2>&1 || true' ERR
cat > "$FILE.part"
gzip -t "$FILE.part"
mv "$FILE.part" "$FILE"
ls -1t "$DIR"/config-*.tar.gz | tail -n +$((KEEP + 1)) | xargs -r trash-put >/dev/null 2>&1
echo OK
```

Save and quit, then make it runnable:

```
sudo chmod +x /usr/local/bin/receive_backup.sh
```

The receiver uses the trash too, so make sure it's installed there:

```
sudo apt install -y trash-cli
```

### Step 3: Let the backup key in, but only for that (media server)

Open the list of allowed keys:

```
nano ~/.ssh/authorized_keys
```

Go to the end and add **one new line**: the text below, a space, then the public key you copied in Step 1:

```
restrict,command="/usr/local/bin/receive_backup.sh" ssh-ed25519 AAAA...paste-the-rest-here...
```

In plain words: `restrict` takes away everything extra (no shell, no forwarding), and `command=` means this key can only ever run the receiving script, whatever it asks for. Even if someone stole this key, all they could do is send you a backup.

Save and quit.

### Step 4: The backup script (storage server)

**Back on the storage server**, create the script:

```
sudo nano /usr/local/bin/config_backup.sh
```

Paste this, then **edit the lines between the dashes** to match your setup (your username, the folders to back up, where to keep them, the media server's address):

```
#!/bin/bash
# Weekly config backup: pack settings folders, keep the newest few,
# copy one to the other server, and send a push message with the result.
set -euo pipefail

# ---- Change these to match your setup ----
SOURCES=(/home/YOUR-USER/pihole)              # folders to back up (space-separated)
DEST=/mnt/media/backups/config                # where archives are kept on this server
KEEP=8                                        # how many archives to keep
REMOTE=YOUR-USER@192.168.x.20                 # the other server (leave empty "" to skip)
KEY=/home/YOUR-USER/.ssh/id_backup            # the backup-only key (section 2)
NTFY_FILE=/home/YOUR-USER/.ntfy_url           # file holding your ntfy address (Part 6)
# ------------------------------------------

notify() { [ -r "$NTFY_FILE" ] && curl -s -d "$1" "$(cat "$NTFY_FILE")" >/dev/null || true; }
trap 'notify "Config backup FAILED on $(hostname)"' ERR

mkdir -p "$DEST"
FILE="$DEST/config-$(date +%F).tar.gz"

echo "Packing ${SOURCES[*]} into $FILE"
tar -czf "$FILE" "${SOURCES[@]}"
gzip -t "$FILE"                                # check the archive isn't damaged

if [ -n "$REMOTE" ]; then
  echo "Copying to $REMOTE"
  REPLY=$(ssh -i "$KEY" -o BatchMode=yes -o StrictHostKeyChecking=accept-new "$REMOTE" < "$FILE" | tail -n 1)
  [ "$REPLY" = "OK" ] || { echo "Other server said: $REPLY"; false; }
fi

echo "Keeping the newest $KEEP, older ones go to the trash"
ls -1t "$DEST"/config-*.tar.gz | tail -n +$((KEEP + 1)) | xargs -r trash-put

SIZE=$(du -h "$FILE" | cut -f1)
echo "Done: $FILE ($SIZE)"
notify "Config backup OK on $(hostname): $SIZE"
```

Save, quit, and make it runnable:

```
sudo chmod +x /usr/local/bin/config_backup.sh
```

### Step 5: Try it by hand first

```
sudo /usr/local/bin/config_backup.sh
```

You should see it pack, copy, tidy up, and finish with **Done:** and the file size. If you set up ntfy ([Part 6](06-monitoring-and-automation.md)), your phone buzzes. Check the copy arrived. **On the media server:**

```
ls -lh ~/backups/from-storage-server
```

If it says the other server didn't answer OK, check Step 3 (the key line must be one single line).

### Step 6: Run it every Sunday automatically

**On the storage server**, create a timer. This takes two small files. The first says *what* to run:

```
sudo nano /etc/systemd/system/config-backup.service
```

```
[Unit]
Description=Weekly config backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/config_backup.sh
```

The second says *when*:

```
sudo nano /etc/systemd/system/config-backup.timer
```

```
[Unit]
Description=Run the config backup every Sunday

[Timer]
OnCalendar=Sun *-*-* 04:30:00
Persistent=true

[Install]
WantedBy=timers.target
```

`OnCalendar` is Sunday at 4:30 AM. `Persistent=true` means that if the server was off at that time, it runs the backup as soon as it's back on. Switch it on:

```
sudo systemctl daemon-reload
```

```
sudo systemctl enable --now config-backup.timer
```

Check when it'll next run:

```
systemctl list-timers config-backup.timer
```

### Jellyfin's settings (media server)

Jellyfin keeps its users, watch history and settings in two folders: `/var/lib/jellyfin` and `/etc/jellyfin`. Back them up too, weekly, with Jellyfin **stopped** while they're copied (its database can be damaged if it's copied mid-write). Schedule it for a time nobody watches, like early Sunday morning, and make sure the script starts Jellyfin again even if the copy fails. Jellyfin's documentation (https://jellyfin.org/docs/) has a backup and restore page with the details for your version.

## 2. Check backups actually work

A backup you've never opened is a hope, not a backup.

- **Each month**, list what's inside the newest archive (change the date):

```
tar -tzf /mnt/media/backups/config/config-YYYY-MM-DD.tar.gz | head
```

- **Twice a year**, unpack one into a spare folder and look through it.
- **Watch for the Sunday push message.** No message means the job didn't run.

## 3. An encrypted off-site copy (optional)

`rclone` can copy files to a cloud drive and encrypt them first (its `crypt` feature). Give the cloud remote the narrowest permission it offers (access only to files it creates). Store the encryption password and salt in your password manager **and** somewhere offline, because without them the backup is unreadable.

## 4. Trash, don't delete

Install `trash-cli` (done in [Part 1](01-debian-install.md)). Every script that removes a file should call `trash-put`, never `rm`. A mistake then costs you a trash restore, not your data.

```
trash-put some-file
```

```
trash-list
```

```
trash-restore
```

Emptying the trash now and then keeps it from filling a drive. This command permanently removes anything that has been in your trash for more than 7 days (you could run it once a day from a timer, like the backup):

```
trash-empty 7
```

 Note that each drive has its own trash folder. Moving a file to the trash on a different drive copies it, which is slow and fills space, so scripts should trash files on the drive they live on.

## 5. Power: a UPS with automatic shutdown

A power cut with no warning can corrupt a drive. A UPS (battery backup) gives you minutes. The software that shuts the machines down cleanly is **NUT** (Network UPS Tools).

Hardware: a UPS with a USB data port (a "PowerChute USB" or "USB" port on small APC models). You need a data cable from that port to one of your servers. Ours (an APC Back-UPS 550) uses an ordinary USB-A to USB-B cable, like a printer cable. Some models need a special cable instead. Check yours, because the cable is often missing from the box.

Which devices go on the UPS: both servers, the drives, the router, and the switch. Not a printer.

### The layout

- The server with the USB cable runs the **NUT server** (`upsd`) and **monitor**.
- The other machine runs a **NUT client** that asks the first one for the UPS status over the network.
- When the battery runs low, both shut down cleanly.

Install it on the storage server (the one with the UPS cable plugged in):

```
sudo apt install -y nut
```

Then configure the files in `/etc/nut/`. These are the files we run (an APC Back-UPS 550 on USB), with passwords and addresses replaced. Comments are stripped. Every file in this folder is readable only by root, which is correct, because two of them hold passwords. Edit them with `sudo nano`.

**nut.conf**: this machine serves the UPS to the network.

```
MODE=netserver
```

**ups.conf**: which UPS, and which driver talks to it.

```
maxretry = 3
[ups]
    driver = usbhid-ups
    port = auto
    vendorid = 051d
    desc = "APC Back-UPS 550 (USB)"
    ignorelb
    override.battery.charge.low = 50
    override.battery.runtime.low = 600
```

- `vendorid = 051d` is APC's USB vendor ID. Another brand needs its own (see `lsusb`).
- `ignorelb` plus the two `override` lines mean: ignore the UPS's own "low battery" signal and use ours. NUT then treats the battery as low at **50 percent charge** or **10 minutes (600 s) runtime**, whichever comes first.
- Small APCs often report a fake runtime (ours always reports the same number), so the **charge** limit is the one that actually protects you. Watch your own `upsc` output on battery to see whether its runtime moves.

**upsd.conf**: where the UPS server listens. Itself, plus its LAN address so the other machine can connect. Port 3493 is NUT's.

```
LISTEN 127.0.0.1 3493
LISTEN 192.168.x.10 3493
MAXAGE 25
```

Allow the other machine through the firewall:

```
sudo ufw allow from 192.168.x.20 to any port 3493
```

**upsd.users**: one login for this machine's monitor, one for the other machine. Use two different long random passwords.

```
[storage-server]
    password = CHANGE-ME-1
    upsmon primary
[media-server]
    password = CHANGE-ME-2
    upsmon secondary
```

**upsmon.conf**: watches the UPS and decides when to shut down.

```
MONITOR ups@localhost 1 storage-server CHANGE-ME-1 primary
MINSUPPLIES 1
SHUTDOWNCMD "/usr/local/sbin/ups-shutdown.sh"
NOTIFYCMD /usr/local/sbin/ups-notify.sh
POLLFREQ 5
POLLFREQALERT 5
HOSTSYNC 90
DEADTIME 25
FINALDELAY 5
NOCOMMWARNTIME 300
RBWARNTIME 43200
POWERDOWNFLAG /etc/killpower
NOTIFYFLAG ONBATT SYSLOG+EXEC
NOTIFYFLAG ONLINE SYSLOG+EXEC
NOTIFYFLAG LOWBATT SYSLOG+EXEC
NOTIFYFLAG FSD SYSLOG+EXEC
NOTIFYFLAG SHUTDOWN SYSLOG+EXEC
NOTIFYFLAG COMMBAD SYSLOG+EXEC
NOTIFYFLAG COMMOK SYSLOG+EXEC
NOTIFYFLAG REPLBATT SYSLOG+EXEC
```

- `primary` means this machine owns the UPS. It waits for the other machine to shut down first (up to `HOSTSYNC`, 90 seconds), then shuts itself down.
- `SHUTDOWNCMD` and `NOTIFYCMD` point at two small scripts: one shuts the machine down cleanly, the other sends a push message for each event (see [Part 6](06-monitoring-and-automation.md)). The default `SHUTDOWNCMD "/sbin/shutdown -h +0"` works fine if you don't need extra steps.
- `NOTIFYFLAG ... SYSLOG+EXEC` writes each event to the system log and runs the notify script.
- `RBWARNTIME 43200` repeats the "replace battery" warning every 12 hours.

**upssched.conf** (optional): a timer that runs a command if the power stays off for 60 seconds, and cancels it if power comes back first. This avoids reacting to every short flicker.

```
CMDSCRIPT /usr/local/sbin/ups-sched-cmd.sh
PIPEFN /run/nut/upssched.pipe
LOCKFN /run/nut/upssched.lock
AT ONBATT * START-TIMER onbatt60 60
AT ONLINE * CANCEL-TIMER onbatt60
```

`upssched` only runs when something calls it. Either set `NOTIFYCMD /usr/sbin/upssched` in `upsmon.conf`, or, as we do, have your notify script call `/usr/sbin/upssched` for every event (after sending its push message). Check that your timer actually fires during the test below.

How our three small scripts fit together, in plain words:

1. **The notify script** (`ups-notify.sh`) runs on every UPS event. It sends a push message to your phone ("power is out", "power is back") and passes the event on to `upssched`. It reads the push address from a separate file, so the script itself holds no secrets.
2. **The timer command** (`ups-sched-cmd.sh`) runs when the power has been out for 60 seconds. It double-checks the UPS is still on battery, then tells NUT to shut everything down.
3. **The shutdown script** (`ups-shutdown.sh`) does the shutdown politely: it stops the apps one by one (giving the busiest one up to two minutes to save its work), writes everything still in memory to the drives (`sync`), then switches the machine off normally, which also disconnects the drives cleanly. It logs each step, and a small flag file can turn it into a "pretend" run for testing.

So in a power cut: one minute on battery, then a clean shutdown of both machines, media server first. If power comes back within the minute, nothing happens except two push messages.

**On the other machine** (the NUT client), install `nut-client`, set `MODE=netclient` in `nut.conf`, and add one line to its `upsmon.conf`:

```
MONITOR ups@192.168.x.10 1 media-server CHANGE-ME-2 secondary
```

Full option reference: https://networkupstools.org/docs/user-manual.chunked/

Check it can read the UPS:

```
upsc ups@localhost
```

You should see a battery level, status and runtime.

### Start order

After a restart, if the NUT server starts before the storage server has its network address, it can't listen on that address, and the media server can't reach it. This happened to us. This add-on file makes it wait (it's the one we run):

```
sudo mkdir -p /etc/systemd/system/nut-server.service.d
```

```
sudo nano /etc/systemd/system/nut-server.service.d/wait-online.conf
```

Paste this, with the storage server's address (keep the space before it and the `/` after it):

```
[Unit]
Wants=network-online.target
After=network-online.target

[Service]
ExecStartPre=-/usr/bin/timeout 90 /bin/sh -c 'until ip -4 -o addr show | grep -q " 192.168.x.10/"; do sleep 1; done'
```

```
sudo systemctl daemon-reload
```

### Test it

Do a **real** test once: with the machines idle and backed up, pull the UPS's wall plug and watch both machines shut down, then plug it back in. A shutdown rule you haven't tested is a guess.

### Replace the battery

UPS batteries last roughly three to five years. Put the date in your calendar.

Ours lasted about eleven, and it let us know: the UPS started beeping on its own while the power was fine. NUT showed why. The status read `OL CHRG RB LB` ("on line, charging, replace battery, low battery") at 10% charge. Small APC units like ours have no mute button for this alarm. The beeping only stops when the battery is replaced or the UPS is switched off. To find the right battery, look up your model's "replacement battery cartridge" number. For ours it's the RBC110.

### If the battery dies: take NUT out of the picture first

This one caught us. With a dead battery, we unplugged the UPS from the wall and plugged the servers into the wall instead, but left the UPS's USB data cable connected. NUT still read the UPS, saw "on battery, low battery", and shut the storage server down a minute after every boot. It took three shutdowns before we worked out why.

Until the new battery is in, do two things:

1. **Unplug the UPS's USB data cable** from the storage server.
2. **Stop NUT and keep it off at boot**, on each machine. On the storage server:

```
sudo systemctl stop nut-monitor nut-server nut-driver.target nut.target
```

```
sudo systemctl disable nut-monitor nut-server nut-driver.target nut.target
```

On the media server, only the client runs:

```
sudo systemctl stop nut-monitor nut.target
```

```
sudo systemctl disable nut-monitor nut.target
```

Unit names can differ slightly between versions, so check yours first with `systemctl list-unit-files 'nut*'`.

When the new battery is in and charged, plug the data cable back in and turn NUT back on. On the storage server:

```
sudo systemctl enable --now nut-driver.target nut-server nut-monitor nut.target
```

On the media server:

```
sudo systemctl enable --now nut.target nut-monitor
```

Then check the status reads `OL` with no `RB`, using `upsc ups`.

One more thing worth knowing: the "surge only" outlets on many small UPS units still pass wall power when the UPS is switched off. That gives you surge protection while you wait for a battery, but no battery time at all.
