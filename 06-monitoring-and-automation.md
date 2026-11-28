# Part 6: Monitoring and automation

**In plain words:** you'll set things up so the servers check on themselves and send an alert to your phone only when something goes wrong. The rest of the time you can forget about them.

A home server should tell you when something is wrong, and stay quiet otherwise. Two free tools do that: **ntfy** sends messages to your phone, and **Uptime Kuma** checks your services every minute and uses ntfy to tell you when one stops answering.

## 1. Push alerts to your phone with ntfy

ntfy works with "topics". You pick a topic name, your phone app listens to it, and anything sent to that topic pops up as a notification. There's no account to create.

### Step 1: Pick a secret topic name (on either server)

Anyone who knows your topic name can read your alerts or send you fake ones, so make it long and random, like a password. This prints a random one:

```
openssl rand -hex 12
```

You get something like `3f9a1c07b2e84d55a0c6e1f2`. Your topic will be `homelab-` plus that, for example `homelab-3f9a1c07b2e84d55a0c6e1f2`. Save it in your password manager.

### Step 2: Subscribe on your phone

Install the **ntfy** app (Android or iPhone). Tap **+**, type your topic name, and subscribe.

**Android battery savers** can delay or block notifications. In your phone's settings, find the ntfy app, and set battery use to **Unrestricted** (or turn off battery optimization for it).

### Step 3: Save the address on each server

Store the full address in a small file that only you can read, so scripts can use it without the topic name being written inside them. On **each server** (change the topic to yours):

```
echo "https://ntfy.sh/homelab-YOUR-RANDOM-TOPIC" > ~/.ntfy_url
```

```
chmod 600 ~/.ntfy_url
```

`echo ... >` writes the text into the file. `chmod 600` means only you (and the administrator) can read it.

### Step 4: Send a test

```
curl -d "Hello from $(hostname)" "$(cat ~/.ntfy_url)"
```

Your phone should buzz within a few seconds with "Hello from" and the server's name. 🎉

## 2. Uptime Kuma: a watchdog for everything (media server)

Uptime Kuma checks each of your services every minute, shows a green or red bar for each, and sends you an ntfy alert when one goes down (and again when it comes back). It uses about 150 MB of memory.

### Step 1: Make its folder and settings file (media server)

```
mkdir -p ~/uptime-kuma && cd ~/uptime-kuma
```

```
nano docker-compose.yml
```

Paste this. Use the media server's own address. `2.5.6` is the version we run. Check https://hub.docker.com/r/louislam/uptime-kuma/tags for a newer numbered version (never `latest`):

```
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2.5.6
    container_name: uptime-kuma
    ports:
      - "192.168.x.20:3001:3001"
    volumes:
      - ./kuma-data:/app/data
    restart: unless-stopped
```

As with Pi-hole, the address in front of the port means only your home network can open the page. Spacing matters: spaces, not tabs.

### Step 2: Start it

```
docker compose up -d
```

```
sudo ufw allow from 192.168.x.0/24 to any port 3001
```

One more rule, which we needed: Uptime Kuma runs inside Docker, so when it checks Jellyfin on the same computer, the request comes from Docker's internal network, which the firewall blocks. Allow Docker's networks to reach Jellyfin:

```
sudo ufw allow from 172.16.0.0/12 to any port 8096 proto tcp comment "docker to jellyfin"
```

### Step 3: Set it up (on your PC, in a web browser)

Go to:

```
http://192.168.x.20:3001
```

1. Create the admin account (save the password in your password manager).
2. Click your profile picture (top right) > **Settings** > **Notifications** > **Setup Notification**.
3. Choose **Notification Type: ntfy**. Put `https://ntfy.sh` as the server URL and your topic name as the topic. Tick **Default enabled** and **Apply on all existing monitors**.
4. Click **Test**. Your phone should buzz. Then **Save**.

### Step 4: Add monitors

Click **+ Add New Monitor** for each of these. Leave the check interval at 60 seconds.

| Name | Monitor Type | What to enter | What it catches |
|---|---|---|---|
| Jellyfin | HTTP(s) | `http://192.168.x.20:8096` | Jellyfin stopped |
| Storage server | Ping | `192.168.x.10` | The storage server is off or unplugged |
| Media share | TCP Port | host `192.168.x.10`, port `2049` | The drive sharing (NFS) stopped |
| Pi-hole web | HTTP(s) | `http://192.168.x.10:8081/admin` | Pi-hole's container stopped |
| Pi-hole DNS | DNS | hostname `google.com`, resolver server `192.168.x.10` | Pi-hole stopped answering, which is what everyone in the house would notice |

The **Pi-hole DNS** check matters most: the web page can be up while lookups are broken, and then "the internet is down" for everyone.

Now try it: on the storage server, stop Pi-hole for a moment and watch your phone.

```
docker stop pihole
```

Within a minute or two you get a "down" alert. Start it again, and you'll get an "up" alert:

```
docker start pihole
```

## 3. Scheduled jobs: systemd timers

A **timer** runs a script on a schedule, like an alarm clock for jobs. (The older tool for this is called `cron`; both work.) [Part 5](05-backups-and-power.md#step-6-run-it-every-sunday-automatically) walks through a real one. We prefer timers because:

- `systemctl list-timers` shows when each job last ran and will run next.
- `journalctl -u job-name` shows the output.
- `Persistent=true` runs a missed job after a reboot.
- A service file can include sandboxing (see below).

Template for your own job: two files, one saying *what* to run, one saying *when*. Replace `my-job` with a short name for your job.

```
sudo nano /etc/systemd/system/my-job.service
```

```
[Unit]
Description=My job

[Service]
Type=oneshot
User=YOUR-USER
ExecStart=/home/YOUR-USER/scripts/my_job.sh
```

```
sudo nano /etc/systemd/system/my-job.timer
```

```
[Unit]
Description=Run my job

[Timer]
OnCalendar=*-*-* 03:00:00
RandomizedDelaySec=15min
Persistent=true

[Install]
WantedBy=timers.target
```

```
sudo systemctl daemon-reload && sudo systemctl enable --now my-job.timer
```

See every timer, when it last ran and when it runs next:

```
systemctl list-timers
```

See what a job printed the last time it ran:

```
journalctl -u my-job.service -n 50
```

For a job that reads files and writes only to a small area, add sandboxing to the service, such as `ProtectSystem=strict`, `ReadWritePaths=` for what it needs, and `NoNewPrivileges=yes`. Test that it still works.

## 4. Rules for every script you write

If you start writing your own scripts (or have an AI help you write them), these rules saved us from a lot of trouble:

1. **Dry run by default.** The script prints what it would do. A flag like `--apply` is needed to act.
2. **Log every change** to a file, with enough detail to undo it.
3. **Back up a file before editing it.**
4. **Trash, never delete** ([Part 5](05-backups-and-power.md)).
5. **Take a lock** so two jobs can't run at once on the same files (`flock`).
6. **Check the mount first.** A script that thinks an empty folder is the real library can do real damage.
7. **Limit the work per run.** A cap on how many items a run may change turns a bug into a small problem.
8. **Tell you the result** with one push line, and tell you loudly when it fails.
9. **Test it many times on a copy** before pointing it at real data, then delete the test files.
10. **Keep a list of every script** so the monthly review can check each one for conflicts.

## 5. A weekly status check (what we are building toward)

Aim: you shouldn't have to open a terminal every day. Every job should report on its own, and you only look when something is red.

The design:

1. Every scheduled job writes **one line** to a shared log when it finishes: time, job name, `OK` or `FAIL`, short note.
2. A weekly script reads the log and builds a short summary.
3. A push alert goes out **only on failure**, or when a job that should have reported hasn't.
4. Uptime Kuma can watch for "missing" jobs with a *push* monitor: the job sends a heartbeat when it succeeds, and Kuma alerts if the heartbeat doesn't arrive on time.

A one-line logger can be as small as a shell function that appends to a file:

```
log_status() { echo "$(date '+%F %T') $1 $2 $3" >> "$HOME/status.log"; }
```

Then at the end of a job, a line like this records it:

```
log_status config-backup OK "8 kept"
```

## 6. A monthly review

Once a month, spend an hour on a checklist:

- Read the status log for the month and look for patterns.
- Check disk space, drive temperatures and SMART health.
- Look for new versions of the software you run and security notices.
- Restore one backup for real.
- Review every script: is it still needed, does it conflict with another, does it log and fail loudly?
- Review who has access: friends on Tailscale, Jellyfin accounts, router device list.
