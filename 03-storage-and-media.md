# Part 3: Storage and the media stack

**In plain words:** you'll plug your big hard drives into the storage server, tell it to connect them every time it starts, share them with the media server, then install Jellyfin, the app that plays your videos on your TV and phone. Allow an evening.

**Before you start:** both computers are installed and reachable over SSH ([Part 1](01-debian-install.md)), have fixed addresses ([Part 2](02-verizon-g3100-router.md)), and have the firewall on ([Part 4, sections 1 and 2](04-network-and-security.md)). Keep two PowerShell windows open on your PC, one connected to each server.

### How much memory things use

Each of our computers has 3.7 GB of memory. This is what we saw in practice:

| Program | Which computer | Memory |
|---|---|---|
| Jellyfin | media server | about 400 MB idle, more while scanning or converting video |
| Uptime Kuma | media server | about 150 MB |
| Pi-hole | storage server | about 100 MB |
| Homepage (optional) | media server | about 100 MB |

You can check live memory use at any time with `free -h` (look at the "available" column), or `htop` (press q to quit).

## Step 1: Find your drives (storage server)

Plug the USB drives into the storage server, ideally each into its own USB 3 port (usually the blue ones). Then, **in the PowerShell window connected to the storage server**, list the drives:

```
lsblk -f
```

What this means: `lsblk` lists block devices (drives), and `-f` adds their format and ID. You'll see something like:

```
NAME        FSTYPE  LABEL   UUID                                  MOUNTPOINTS
sda
└─sda1      ext4    media   1234abcd-....                         
sdb
└─sdb1      ntfs    videos  5678EF....                            
nvme0n1
├─nvme0n1p1 vfat            ...                                   /boot/efi
└─nvme0n1p2 ext4            ...                                   /
```

- `nvme0n1` is the system SSD. Leave it alone.
- `sda1`, `sdb1` are your USB drives. Note each one's **FSTYPE** (format) and **UUID** (its permanent ID).
- Don't rely on the names `sda` and `sdb`: they can swap around after a restart. The UUID never changes, so that's what we use.

If a drive is NTFS (formatted on Windows), install the NTFS helper first:

```
sudo apt install -y ntfs-3g
```

## Step 2: Make a folder for each drive

Linux shows a drive's files inside an ordinary folder, called a **mount point**. Make one per drive (use your own names):

```
sudo mkdir -p /mnt/media /mnt/videos
```

`mkdir` = make directory (folder). `-p` means "don't complain if it already exists".

## Step 3: Connect the drives automatically at startup

The file `/etc/fstab` lists drives to connect at every boot. Open it in nano (see [Start here](00-start-here.md#editing-a-file-with-nano) if you haven't used nano):

```
sudo nano /etc/fstab
```

Use the arrow keys to go to the very bottom, and add one line per drive. Replace the UUIDs with yours from Step 1.

For an **ext4** drive:

```
UUID=YOUR-UUID-HERE  /mnt/media  ext4  defaults,nofail  0  2
```

For an **NTFS** drive:

```
UUID=YOUR-UUID-HERE  /mnt/videos  ntfs-3g  defaults,nofail,uid=1000,gid=1000  0  0
```

What the parts mean: which drive, which folder, its format, the options, and two numbers about backups and disk checks (copy them as shown). The important option is `nofail`: if a drive is missing, the computer still starts instead of getting stuck. `uid=1000,gid=1000` makes your own user the owner of the NTFS files (the first user created on Debian is number 1000).

Save (Ctrl+O, Enter) and quit (Ctrl+X). Now test the file without restarting:

```
sudo mount -a
```

**No output means it worked.** If you see an error, open the file again and look for a typo, because a broken `fstab` is the most common way to make a Linux computer fail to start. Check the drives are connected:

```
df -h
```

`df` shows free space. You should see a line for each of your folders, like `/mnt/media`, with its size.

## Step 4: Protect against a missing drive

If a drive ever fails to connect, its folder is just an empty folder on your small system SSD. A program saving files there would quietly fill up the SSD. To stop that, make the **empty** folder read-only while no drive is connected. Do this for each folder, only while the drives are **not** mounted, so first unmount them:

```
sudo umount /mnt/media /mnt/videos
```

Lock the empty folders:

```
sudo chattr +i /mnt/media /mnt/videos
```

Reconnect the drives:

```
sudo mount -a
```

`chattr +i` makes a folder "immutable": nothing can be created inside it. When a drive is connected on top, the drive works normally. If you ever need to undo it, unmount and run the same command with `-i` instead of `+i`.

### USB drive tips we learned the hard way

- Give each drive its own USB 3 port where you can. Cheap hubs are a common reason drives randomly disconnect.
- Metal drive cases get hot, especially stacked on top of each other. Spread them out, and a small fan helps a lot.
- After a power cut, an NTFS drive can be marked "dirty" and Linux connects it read-only. Plug it into a Windows PC, let Windows check it, then plug it back. A UPS ([Part 5](05-backups-and-power.md)) stops this happening.

## Step 5: Share the drives with the media server (NFS)

NFS lets the media server open the storage server's drives over the network as if they were its own.

### On the storage server

Install the NFS server:

```
sudo apt install -y nfs-kernel-server
```

Open the share list:

```
sudo nano /etc/exports
```

Add one line per drive at the bottom. This shares it **read-only** (`ro`) and only with the media server's address:

```
/mnt/media   192.168.x.20(ro,sync,no_subtree_check,fsid=1)
/mnt/videos  192.168.x.20(ro,sync,no_subtree_check,fsid=2)
```

`fsid=` gives each share its own number, which NTFS drives need. Read-only means the media server can play files but can never delete or change them, which is a nice safety net.

Save and quit, then apply the change:

```
sudo exportfs -ra
```

Let the media server through the firewall (NFS uses port 2049):

```
sudo ufw allow from 192.168.x.20 to any port 2049
```

### On the media server

Switch to the **PowerShell window connected to the media server**. Install the NFS client:

```
sudo apt install -y nfs-common
```

Make the same folders:

```
sudo mkdir -p /mnt/media /mnt/videos
```

Open its fstab:

```
sudo nano /etc/fstab
```

Add at the bottom (`192.168.x.10` is the storage server):

```
192.168.x.10:/mnt/media   /mnt/media   nfs  ro,_netdev,nofail,x-systemd.automount  0  0
192.168.x.10:/mnt/videos  /mnt/videos  nfs  ro,_netdev,nofail,x-systemd.automount  0  0
```

`_netdev` tells Linux this drive comes over the network, so it waits for the network first. `nofail` lets the media server finish booting even if the storage server is off. `x-systemd.automount` connects the share the first time something opens the folder, instead of only at boot, so it recovers by itself when the storage server comes back later. These are the exact options we run. Save, quit, then tell the system to re-read `fstab` (needed for the automount part), connect, and look inside:

```
sudo systemctl daemon-reload
```

```
sudo mount -a
```

```
ls /mnt/media
```

You should see the files from the storage server's drive. 🎉

## Step 6: Share a folder with your Windows PC (Samba)

This makes a drive on the storage server show up on your PC as a drive letter, so you can drag files onto it.

**On the storage server**, install Samba:

```
sudo apt install -y samba
```

Open its settings file:

```
sudo nano /etc/samba/smb.conf
```

Go to the very bottom and add:

```
[share]
   path = /mnt/media
   read only = no
   valid users = YOUR-USER
```

Save and quit. Samba keeps its own passwords, separate from your login. Set one (it asks twice):

```
sudo smbpasswd -a YOUR-USER
```

Restart Samba so it picks up the change:

```
sudo systemctl restart smbd
```

Let your home network through the firewall:

```
sudo ufw allow from 192.168.x.0/24 to any app Samba
```

**On your PC**: open File Explorer, right-click **This PC**, choose **Map network drive**, pick a letter, and in **Folder** type:

```
\\192.168.x.10\share
```

Tick **Connect using different credentials**, click Finish, and log in with your username and the Samba password.

## Step 7: Install Docker (both servers)

**Docker** runs programs in neat self-contained boxes called containers. Pi-hole and Uptime Kuma run this way. Do this on **both** servers.

Docker's own install script is the simplest way:

```
curl -fsSL https://get.docker.com -o get-docker.sh
```

```
sudo sh get-docker.sh
```

Let your user run Docker without typing `sudo` every time:

```
sudo usermod -aG docker $USER
```

Then **disconnect (`exit`) and reconnect with SSH** so the change takes effect. Test it:

```
docker run --rm hello-world
```

It should print "Hello from Docker!". (The full official instructions are at https://docs.docker.com/engine/install/debian/.)

### Two Docker lessons that cost us hours

**Pin versions.** In every compose file, use a specific version number for each image (for example `:2.5.6`), not `:latest`. Otherwise a surprise update can break things overnight. Update on purpose, after a backup.

**Make Docker wait for the network after a restart.** We had containers start before the computer had its address, and come up unreachable. This small add-on file fixes it. On each server:

```
sudo mkdir -p /etc/systemd/system/docker.service.d
```

```
sudo nano /etc/systemd/system/docker.service.d/wait-for-ip.conf
```

Paste this, replacing the address with **this** server's own address. Keep the space before it and the `/` after it, so `.20` can't also match `.120` or `.200`.

```
[Service]
ExecStartPre=-/usr/bin/timeout 90 /bin/sh -c 'until ip -4 -o addr show | grep -q " 192.168.x.20/"; do sleep 1; done'
```

In plain words: "before starting Docker, check once a second, for up to 90 seconds, whether this computer has its address yet." The `-` after `=` means Docker still starts if the 90 seconds run out. This is the exact line we run on both servers.

**On the storage server only**, also make Docker wait for the drives:

```
sudo nano /etc/systemd/system/docker.service.d/after-mounts.conf
```

```
[Unit]
After=mnt-media.mount mnt-videos.mount
```

(The names are your mount folders with `/` turned into `-`.) This only sets the **order**: if a drive is missing, Docker still starts, so Pi-hole keeps working. Then, on each server, tell the system to re-read its settings:

```
sudo systemctl daemon-reload
```

## Step 8: Install Jellyfin (media server)

**In the PowerShell window connected to the media server**, run Jellyfin's official installer for Debian:

```
curl -fsSL https://repo.jellyfin.org/install-debuntu.sh | sudo bash
```

It adds Jellyfin's app source and installs it. When it finishes, let your home network and Tailscale reach it (Jellyfin uses port 8096):

```
sudo ufw allow from 192.168.x.0/24 to any port 8096
```

```
sudo ufw allow in on tailscale0 to any port 8096
```

(The second line only matters once Tailscale is installed in [Part 4](04-network-and-security.md).)

**On your PC, in a web browser**, go to:

```
http://192.168.x.20:8096
```

The setup wizard opens:

1. Pick your language and create the **admin** account. Save the password in your password manager.
2. **Add Media Library**: choose the content type (Movies or Shows), click the **+** next to Folders, and pick `/mnt/media/...` or `/mnt/videos/...`. Add one library per type.
3. Finish the wizard and sign in. Jellyfin starts scanning your files. A big library can take a while.

Official docs: https://jellyfin.org/docs/

## Step 9: Stop Jellyfin from freezing the computer

**This one matters on small computers.** When Jellyfin scans a big library it can use all the memory, and the whole media server freezes until you pull the plug. It happened to us. A memory limit fixes it.

On the media server:

```
sudo mkdir -p /etc/systemd/system/jellyfin.service.d
```

```
sudo nano /etc/systemd/system/jellyfin.service.d/memory.conf
```

Paste:

```
[Service]
MemoryHigh=1500M
MemoryMax=2G
```

Apply it:

```
sudo systemctl daemon-reload
```

```
sudo systemctl restart jellyfin
```

In plain words: near 1.5 GB, Jellyfin gets slowed down. At 2 GB it's stopped and restarted, but the rest of the computer keeps running. Adjust the numbers if your computer has more memory.

## Step 10: Make Jellyfin wait for the drives at startup

After a restart, if Jellyfin starts before the network drives are connected, it sees empty folders. These two files make it wait up to ten minutes, then keep retrying every minute. They're exactly what we run.

First, a small script that checks each media folder is really connected over the network **and** has files in it:

```
sudo nano /usr/local/bin/jellyfin-wait-media.sh
```

Paste this. If your folders aren't `/mnt/media` and `/mnt/videos`, change them on the `paths=` line:

```
#!/bin/bash
# Wait until every media path is a real, non-empty NFS mount. Exit 1 on timeout.
# Overrides for testing: MEDIA_PATHS="/a /b" MEDIA_TIMEOUT=seconds
paths=${MEDIA_PATHS:-"/mnt/media /mnt/videos"}
timeout_s=${MEDIA_TIMEOUT:-600}
deadline=$((SECONDS + timeout_s))

ready() {
    local p=$1
    # Touch the path so an automount triggers (bounded: hard mounts can hang).
    timeout 20 ls -d "$p/." >/dev/null 2>&1 || return 1
    mountpoint -q "$p" || return 1
    findmnt -rn -t nfs,nfs4 --mountpoint "$p" >/dev/null || return 1
    timeout 20 find "$p" -mindepth 1 -maxdepth 1 -print -quit 2>/dev/null | grep -q .
}

while :; do
    missing=
    for p in $paths; do
        ready "$p" || missing="$missing $p"
    done
    if [ -z "$missing" ]; then
        echo "media ready: $paths"
        exit 0
    fi
    if [ "$SECONDS" -ge "$deadline" ]; then
        echo "media not ready after ${timeout_s}s:$missing" >&2
        exit 1
    fi
    sleep 5
done
```

Save, quit, and make it runnable:

```
sudo chmod +x /usr/local/bin/jellyfin-wait-media.sh
```

Try it by hand. It should print `media ready:` and your folders:

```
/usr/local/bin/jellyfin-wait-media.sh
```

Now tell Jellyfin to run it before starting:

```
sudo nano /etc/systemd/system/jellyfin.service.d/media.conf
```

```
[Unit]
After=remote-fs.target network-online.target
StartLimitIntervalSec=0

[Service]
ExecStartPre=/usr/local/bin/jellyfin-wait-media.sh
Restart=on-failure
RestartSec=60
TimeoutStartSec=15min
```

In plain words: wait for the network drives, and if they still aren't there after ten minutes, fail, wait a minute, and try again, forever (`StartLimitIntervalSec=0` stops systemd giving up).

```
sudo systemctl daemon-reload
```

## Step 11: Jellyfin settings worth changing

In Jellyfin, open the menu (☰), then **Dashboard**.

- **Scheduled Tasks > Scan Media Library**: set the interval to every **45 minutes** or longer. Short intervals pile up on a small computer.
- **Networking > LAN networks**: list your home network **and** Tailscale's range, separated by commas:

```
192.168.0.0/16, 100.64.0.0/10
```

If you only list one, devices on the other count as "outside" and accounts set to home-only get locked out. **When you edit a list like this, add to what's there. Don't replace it.** That mistake locked our TV out.

- **Users**: keep one admin account for yourself. Make a separate, non-admin account for the TVs (an easy password to type with a remote), and one for each friend with only the libraries they need. In each user's settings, set the maximum failed login attempts to 3.

## Step 12: Optional dashboard

**Homepage** gives you a start page with links to all your services. It's optional: we installed it and rarely use it, because Uptime Kuma ([Part 6](06-monitoring-and-automation.md)) already shows what's up or down. If you want it, see https://gethomepage.dev.

## Checkpoint

Restart both computers (storage server first, wait two minutes, then the media server), then check:

- [ ] `df -h` on the storage server shows every drive
- [ ] `ls /mnt/media` on the media server shows files
- [ ] Jellyfin opens in your browser and plays a video
- [ ] The shared drive letter works on your PC

Restart command, for reference:

```
sudo reboot
```
