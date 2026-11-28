# Part 4: Network and security

**In plain words:** this part keeps strangers out. You'll replace password logins with a safer kind (a "key"), turn on a firewall (a filter for connections), set up Tailscale so you can watch from anywhere without opening your router to the internet, and set up Pi-hole to block ads on every device in the house.

**Order matters:** do sections 1 and 2 on both servers right after [Part 1](01-debian-install.md), before installing anything else. Sections 3 and 4 can come after [Part 3](03-storage-and-media.md).

## 1. Log in with a key instead of a password

A password can be guessed. A **key** is a pair of files: a private half that never leaves your PC, and a public half you put on each server. The server lets in only whoever holds the private half. It's far safer, and you stop typing your password every time.

### Step 1: Make your key (on your PC, in PowerShell)

```
ssh-keygen -t ed25519
```

1. It asks where to save it. Just press **Enter** for the default.
2. It asks for a **passphrase**. This is a password that protects the key file itself if someone steals your PC. Type one (nothing shows) and press Enter, then type it again. You can press Enter twice for none, but a passphrase is safer.

It prints a little picture made of characters. That's normal. Your key is now in a hidden folder called `.ssh` in your Windows user folder.

### Step 2: Copy the public half to a server (on your PC, in PowerShell)

This one long line sends your public key to the server and puts it in the right place. Replace `YOUR-USER` and the address:

```
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh YOUR-USER@192.168.x.10 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

In plain words: "print my public key, send it over SSH, and on the server add it to the list of allowed keys, with permissions only I can read." It asks for your server password one last time.

Do it again for the other server (change the address to `192.168.x.20`).

**If that line gives an error, do it by hand** (this is how we did it). On your PC, show the public key and copy the whole line it prints (it starts `ssh-ed25519`):

```
type $env:USERPROFILE\.ssh\id_ed25519.pub
```

Connect to the server with your password, then make the folder and open the list of allowed keys:

```
mkdir -p ~/.ssh && chmod 700 ~/.ssh && nano ~/.ssh/authorized_keys
```

Paste the line (right-click in PowerShell), save (Ctrl+O, Enter), quit (Ctrl+X), and lock the file down:

```
chmod 600 ~/.ssh/authorized_keys
```

### Step 3: Test it

```
ssh YOUR-USER@192.168.x.10
```

It should log you in **without asking for the server password** (it may ask for your key's passphrase instead). If it still asks for the server password, the key didn't copy: repeat Step 2.

### Step 4: Turn off password logins (on each server)

Once the key works, switch passwords off so nobody can try guessing them.

⚠ **Keep your current SSH window open** while you do this. If something goes wrong, it's your way back in.

Debian lets you add settings in a separate small file, so you don't touch the main one:

```
sudo nano /etc/ssh/sshd_config.d/10-hardening.conf
```

Paste:

```
PasswordAuthentication no
PermitRootLogin no
```

Save and quit. Check the settings for typos before applying them:

```
sudo sshd -t
```

**No output means no mistakes.** Then apply:

```
sudo systemctl reload ssh
```

Now open a **second** PowerShell window and log in again with `ssh`. If that works, you're done, and you can close the old window. Repeat for the other server.

### Step 5: Stop idle connections dropping (on your PC)

If your SSH windows disconnect when left alone, this fixes it. In PowerShell:

```
notepad $env:USERPROFILE\.ssh\config
```

If Notepad asks to create the file, say yes. Paste these two lines, save, and close:

```
Host *
    ServerAliveInterval 60
```

Notepad may save it as `config.txt`. If so, rename it to just `config` in File Explorer (you may need **View > Show > File name extensions** to see it).

## 2. Turn on the firewall (on each server)

The firewall, `ufw` ("uncomplicated firewall"), blocks every connection except the ones you allow.

⚠ **Allow SSH before turning it on**, or you'll lock yourself out.

Allow SSH from your home network:

```
sudo ufw allow from 192.168.x.0/24 to any port 22
```

`192.168.x.0/24` means "any device whose address starts 192.168.x." (all of your home network). Port 22 is SSH.

Once Tailscale is installed (section 3), come back and also allow SSH over Tailscale, so you can reach your servers from anywhere:

```
sudo ufw allow in on tailscale0 to any port 22
```

Turn the firewall on:

```
sudo ufw enable
```

It warns that this may disrupt SSH connections. Type `y` and press Enter. Because you allowed SSH first, you stay connected.

See the rules:

```
sudo ufw status numbered
```

Each later step tells you which rule to add for that program. If you ever add one by mistake, remove it by its number, for example rule 3:

```
sudo ufw delete 3
```

**Docker can bypass ufw** for ports published by containers. That's why we publish container ports only on the home address (see section 6). Always test from another device that something you closed really is closed.

## 3. Tailscale: watch from anywhere, safely

**Tailscale** links your devices (servers, PC, phone) into a private network over the internet. You can open Jellyfin from anywhere as if you were home, and you never open a port on your router. It's free for personal use.

### Step 1: Make an account (on your PC, in a web browser)

Go to https://tailscale.com and sign up. This creates your **tailnet**, your private network.

### Step 2: Install it on each server

On each server:

```
curl -fsSL https://tailscale.com/install.sh | sh
```

That downloads Tailscale's official installer and runs it. Then connect the server to your tailnet:

```
sudo tailscale up
```

It prints a web link. Copy it into the browser on your PC, sign in, and approve the device. Do the same on the other server.

### Step 3: Install it on your phone and PC

Install the Tailscale app from your phone's app store and from tailscale.com for Windows, and sign in with the same account.

### Step 4: Stop the servers dropping off every few months (in a web browser)

On the Tailscale admin page, open **Machines**. For each **server**, click the **⋯** menu and choose **Disable key expiry**. Otherwise each server logs itself out of Tailscale every six months, usually when you're away.

### Step 5: Test

Turn your phone's Wi-Fi off (so it's on mobile data), open Tailscale so it's connected, then in the phone's browser go to:

```
http://MEDIA-SERVER:8096
```

(using the media server's name as shown in Tailscale). Jellyfin should load. You're watching your server from outside your house.

Official docs: https://tailscale.com/kb/1031/install-linux

### Sharing with a friend, safely

Tailscale can share one of your machines with a friend's own Tailscale account. Out of the box, though, shared people can reach every port on that machine. We limit them to Jellyfin only.

**Share the machine (web browser):** on the **Machines** page, click **⋯** next to the media server, choose **Share**, and send your friend the invite.

**Limit what they can reach:** open **Access controls** in the admin page. It's a text editor holding your rules. This is the policy we run, with names replaced. Copy it in, change `100.x.y.z` to the media server's Tailscale address (shown on the Machines page):

```
{
  // A friendly name for the media server's Tailscale address.
  "hosts": {
    "media-server": "100.x.y.z",
  },

  "grants": [
    // You and your own devices: full access, as before.
    {"src": ["autogroup:member"], "dst": ["*"], "ip": ["*"]},

    // Anyone you shared a machine with: Jellyfin on the media server, nothing else.
    {"src": ["autogroup:shared"], "dst": ["media-server"], "ip": ["tcp:8096"]},
  ],

  // Tailscale's own SSH feature, for you only.
  "ssh": [
    {
      "action": "check",
      "src": ["autogroup:member"],
      "dst": ["autogroup:self"],
      "users": ["autogroup:nonroot", "root"],
    },
  ],
}
```

What it says, line by line:

- **autogroup:member**: you, and devices signed into your account. You can reach everything.
- **autogroup:shared**: people you've shared a machine with. They can reach the media server on port 8096 (Jellyfin) and **nothing else**, not even your other machines.
- **hosts**: just a nickname, so the rule can say `media-server` instead of an address.
- **ssh**: Tailscale's own optional SSH login. Delete this block if you don't use it.

Before you click **Save**, open the **Preview rules** tab and pick your friend's account to see exactly what they'd be able to reach. Then save.

**Test from your friend's side.** Jellyfin should open for them, and anything else on that machine should not. A rule you haven't tested from the guest's side is only a guess.

Make your friend their own Jellyfin user, too ([Part 3, Step 11](03-storage-and-media.md#step-11-jellyfin-settings-worth-changing)).

Rules reference: https://tailscale.com/kb/1018/acls

## 4. Pi-hole: block ads on every device

**Pi-hole** is your network's phone book (DNS server, see the [word list](glossary.md)), with a twist: when a device asks for a known ad or tracking site, Pi-hole refuses to answer. Ads simply don't load, on every phone, TV and laptop in the house, with nothing installed on them.

### Step 1: Make a folder for it (storage server)

```
mkdir -p ~/pihole && cd ~/pihole
```

`~` means your home folder, and `cd` moves you into the new folder.

### Step 2: Write its settings file

```
nano docker-compose.yml
```

Paste this. Replace the address with the storage server's, and the version with the current one from https://hub.docker.com/r/pihole/pihole/tags (pick a numbered version, not `latest`):

```
services:
  pihole:
    image: pihole/pihole:2026.10.1
    container_name: pihole
    ports:
      - "192.168.x.10:53:53/tcp"
      - "192.168.x.10:53:53/udp"
      - "192.168.x.10:8081:80/tcp"
    environment:
      TZ: America/New_York
      FTLCONF_dns_listeningMode: ALL
    volumes:
      - ./etc-pihole:/etc/pihole
    restart: unless-stopped
```

What it means: port 53 is DNS (what your devices will ask). Port 8081 is Pi-hole's web page. The address in front of every port means they only listen on your home network. `FTLCONF_dns_listeningMode: ALL` lets Pi-hole answer devices on your home network when it runs inside Docker (without it, Pi-hole can ignore them). The addresses in front of the ports, and your router (which doesn't forward these ports from the internet), keep outsiders away. Note that Docker opens published ports itself, so ufw rules don't apply to them (see section 2). `restart: unless-stopped` brings it back after a restart.

**Spacing matters in this file.** Use spaces, not tabs, and keep the indentation exactly as shown.

### Step 3: Start it

```
docker compose up -d
```

It downloads Pi-hole and starts it. `-d` means run in the background. Check it's running:

```
docker ps
```

You should see `pihole` with a status of "Up" (and "healthy" after a minute).

### Step 4: Set the admin password

```
docker exec -it pihole pihole setpassword
```

Type a new password twice (nothing shows). Use one you don't use anywhere else, from your password manager. **Never put the password in the compose file itself:** those files get copied into backups and shared by accident.

### Step 5: Let your home network use it

```
sudo ufw allow from 192.168.x.0/24 to any port 53
```

```
sudo ufw allow from 192.168.x.0/24 to any port 8081
```

### Step 6: Try it (on your PC)

In the browser:

```
http://192.168.x.10:8081/admin
```

Log in with the password from Step 4. You'll see the dashboard. Then in PowerShell, ask Pi-hole directly for a known ad site:

```
nslookup doubleclick.net 192.168.x.10
```

The answer should be `0.0.0.0`, which means blocked.

### Step 7: Make every device use it

Point your router at Pi-hole: [Part 2, Step 4](02-verizon-g3100-router.md#step-4-make-every-device-use-pi-hole-for-dns). From then on, every device that joins your Wi-Fi uses it automatically.

### Things we ran into

- **Phones skip it.** On Android, go to **Settings > Network > Private DNS** and set it to **Off** (or Automatic). In browsers, turn off "Secure DNS" / "DNS over HTTPS", or they go around Pi-hole.
- **Some TV sticks ignore it.** Roku devices often use their own DNS. A better router can force them back to Pi-hole. We didn't find a way on the Verizon router, so we lived with it.
- **If Pi-hole is down, websites stop loading** for everyone, because nobody can look up names. We kept one Pi-hole and accepted that, since the storage server is on a UPS and rarely restarts.
- **Use a different password for every service.** Reusing one meant changing it in several places later.

## 5. Keep everything up to date

**Automatic security updates** (on each server). The tool was installed in Part 1; switch it on:

```
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

Choose **Yes**. From now on Debian installs security fixes by itself.

**Docker programs** (like Pi-hole) don't update automatically, because you pinned their versions. Every month or so, check for a new version, take a backup ([Part 5](05-backups-and-power.md)), change the version number in the compose file, then in that program's folder:

```
docker compose pull && docker compose up -d
```

**Check what's listening.** Once a month, list every port each server has open:

```
sudo ss -tulpn
```

Anything you don't recognize, look up.

## 6. Small extras that add up

All of these are running on our setup:

**Show web pages only to your home network.** In any compose file, put the server's address in front of a web port, as we did for Pi-hole: `"192.168.x.20:3001:3001"` instead of `"3001:3001"`.

**Lock out password guessers in Jellyfin.** Dashboard > Users > each user > maximum failed login attempts: **3**.

**Switch off things a server doesn't need.** A fresh Debian install runs printing services, `rpcbind` and `ModemManager` (for mobile modems). On a server with no printer or modem they're just extra doors. Switch them off:

```
sudo systemctl disable --now cups cups-browsed rpcbind ModemManager
```

If it says a unit doesn't exist, that one wasn't installed, which is fine.

**Stop logs filling the disk.**

```
sudo nano /etc/systemd/journald.conf
```

Find the lines `#SystemMaxUse=` and `#RuntimeMaxUse=`, delete the `#` at the start, and set them:

```
SystemMaxUse=200M
RuntimeMaxUse=50M
```

Save, quit, and apply:

```
sudo systemctl restart systemd-journald
```

## Checklist

- [ ] SSH works with your key, and password logins are off
- [ ] The firewall is on, with only the rules you need
- [ ] Tailscale is on every device, with key expiry off on the servers
- [ ] Friends can reach Jellyfin and nothing else
- [ ] Pi-hole is running, with a unique password in your password manager
- [ ] The router admin password is changed ([Part 2](02-verizon-g3100-router.md))
