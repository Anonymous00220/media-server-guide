# Part 9: Download automation (torrents)

**In plain words:** this part turns the storage server into a **seedbox**: a computer that downloads movies and TV shows with torrents, keeps sharing them back (seeding), and files them neatly into the folders Jellyfin plays from. Four free apps do the work, all in Docker: **qBittorrent** downloads, **Prowlarr** searches your torrent site, **Radarr** looks after movies and **Sonarr** looks after TV.

> **Your responsibility:** what you download is up to you. Follow the rules of the sites you use and the laws where you live. This guide names no torrent sites: wherever you see `YOUR-TRACKER`, that's the site you use.

**Before you start:** Parts 1 to 4 are done, Docker is installed on the storage server ([Part 3, Step 7](03-storage-and-media.md#step-7-install-docker-both-servers)), and your drives are connected.

## How the pieces fit together

1. **Prowlarr** holds your login for `YOUR-TRACKER` and searches it when asked.
2. **Radarr** (movies) and **Sonarr** (TV) keep a list of what you want. When a release appears that matches your quality rules, they tell **qBittorrent** to download it.
3. When it finishes, Radarr or Sonarr **imports** it: gives it a clean name and puts it in your library folder, where Jellyfin finds it.
4. qBittorrent keeps **seeding** the original, so you give back to other people (and keep a good standing on private sites).

### Words you'll need

- **Torrent**: a small file (or "magnet link") that describes a download. Your client gets pieces of it from many people at once.
- **Seeding**: sharing a file you already have with others. **Seeders** are people sharing the whole file.
- **Ratio**: how much you've uploaded divided by how much you've downloaded. Ratio 1.0 means you gave back as much as you took.
- **Private tracker**: an invite-only torrent site that tracks your ratio. Most have rules like "seed every download to ratio 1.0 or for 2 weeks", and break them too often (a "hit and run") and you get warnings or banned.
- **Indexer**: a site Prowlarr can search.
- **Hardlink**: one file with two names in two folders, using the space only once. This is the trick that lets a file sit in your tidy library **and** keep seeding from the download folder, without taking double the space.
- **CAM / TS / TELESYNC**: a recording made in a cinema. Poor quality, but often the first copy of a new film.

### Memory

On our 3.7 GB storage server, Radarr, Sonarr and Prowlarr each have a 450 MB limit (`mem_limit` in the files below), and qBittorrent sits alongside Pi-hole. Keep qBittorrent's active downloads low (we allow 3) so it doesn't swamp a small machine.

## Step 1: Plan your folders (the most important step)

Hardlinks only work **within one drive**. So each kind of media downloads onto the same drive it will live on:

| Drive | Holds | Download folder | Library folder |
|---|---|---|---|
| `/mnt/videos` | Movies | `/mnt/videos/Incoming/radarr-dl` | `/mnt/videos/Videos` |
| `/mnt/media` | TV | `/mnt/media/Incoming/sonarr-dl` | `/mnt/media/TV` |

Inside the containers, every app sees the drives under the **same** paths (`/data/videos` and `/data/media`). If qBittorrent says a file is at `/data/videos/Incoming/radarr-dl/...`, Radarr must find it at exactly that path too. Mismatched paths are the number-one reason imports fail.

Make the folders (storage server):

```
sudo mkdir -p /mnt/videos/Incoming/radarr-dl /mnt/videos/Videos /mnt/media/Incoming/sonarr-dl /mnt/media/TV
```

```
sudo chown -R 1000:1000 /mnt/videos/Incoming /mnt/videos/Videos /mnt/media/Incoming /mnt/media/TV
```

`chown` sets who owns the folders. `1000:1000` is the first user on the system, which is who the containers run as. (On NTFS drives, ownership comes from the `uid=1000,gid=1000` option in fstab instead, and `chown` is ignored.)

## Step 2: qBittorrent (storage server)

```
mkdir -p ~/seedbox && cd ~/seedbox
```

```
nano compose.yaml
```

This is based on ours (same version and settings), with the address replaced and the folders simplified to match the table above. Check https://hub.docker.com/r/linuxserver/qbittorrent/tags for a current numbered version:

```
services:
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:5.2.4_v2.0.15-ls480
    container_name: qbittorrent
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
      - WEBUI_PORT=8080
    ports:
      - 192.168.x.10:8080:8080
      - 6881:6881
      - 6881:6881/udp
    volumes:
      - /srv/seedbox/config/qbittorrent:/config
      - /mnt/media:/data/media
      - /mnt/videos:/data/videos
    restart: unless-stopped
```

- Port **8080** is the web page, only on your home network.
- Port **6881** (TCP and UDP) is how other people connect to you to download and upload. It's open to the internet on purpose.
- **Version pin:** some private trackers only allow certain client versions. Check your site's rules before upgrading qBittorrent.

Start it:

```
docker compose up -d
```

Open the firewall:

```
sudo ufw allow 6881
```

```
sudo ufw allow from 192.168.x.0/24 to any port 8080
```

Then forward port 6881 (TCP and UDP) on your router to the storage server ([Part 2, Step 5](02-verizon-g3100-router.md#step-5-lock-the-router-down), under Port forwards). Without it, you can still download, but fewer people can reach you and seeding suffers.

### First login (in a web browser)

Go to `http://192.168.x.10:8080`. The first time, the linuxserver image prints a temporary password in its log:

```
docker logs qbittorrent
```

Log in as `admin` with that password, then go to **Tools > Options > Web UI** and set a new password from your password manager.

### Settings we use (Tools > Options)

- **Connection:** listening port **6881**. Untick UPnP (your router has it off anyway).
- **BitTorrent:** for a private tracker, turn **off** DHT, PeX and Local Peer Discovery. Private sites require it.
- **BitTorrent > Torrent queueing:** max **3** active downloads, **3** active uploads, **5** active torrents.
- **BitTorrent > Seeding limits:** **off.** We decide when to stop seeding with our own rules (Step 6). If you don't want to manage that, set a ratio limit that meets your tracker's rules, and set the action to **Pause** (never "remove and delete files").
- **Speed:** we cap downloads at 10 MB/s so streaming stays smooth.
- **Downloads:** turn on **Automatic torrent management** for new torrents, so categories decide the folder.

Categories (right-click **Categories** in the left panel > **Add category**):

| Category | Save path |
|---|---|
| `radarr` | `/data/videos/Incoming/radarr-dl` |
| `sonarr` | `/data/media/Incoming/sonarr-dl` |

## Step 3: Prowlarr and Radarr (storage server)

```
mkdir -p ~/arr && cd ~/arr
```

```
nano docker-compose.yml
```

```
services:
  prowlarr:
    image: lscr.io/linuxserver/prowlarr:2.7.0.5723-ls166
    container_name: prowlarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
    ports:
      - 192.168.x.10:9696:9696
    volumes:
      - /srv/seedbox/config/prowlarr:/config
    mem_limit: 450m
    restart: unless-stopped

  radarr:
    image: lscr.io/linuxserver/radarr:6.4.4.10685-ls324
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
    ports:
      - 192.168.x.10:7878:7878
    volumes:
      - /srv/seedbox/config/radarr:/config
      # Same folder names inside the container as qBittorrent uses, so paths line up exactly.
      - /mnt/media:/data/media
      - /mnt/videos:/data/videos
    mem_limit: 450m
    restart: unless-stopped
```

Based on ours, with the address replaced and folders simplified.

```
docker compose up -d
```

```
sudo ufw allow from 192.168.x.0/24 to any port 9696
```

```
sudo ufw allow from 192.168.x.0/24 to any port 7878
```

## Step 4: Sonarr (storage server)

```
mkdir -p ~/sonarr && cd ~/sonarr
```

```
nano compose.yaml
```

```
services:
  sonarr:
    image: lscr.io/linuxserver/sonarr:4.0.20.3014-ls2
    container_name: sonarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/New_York
    ports:
      - 192.168.x.10:8989:8989
    volumes:
      - /srv/seedbox/config/sonarr:/config
      - /mnt/media:/data/media
      - /mnt/videos:/data/videos:ro
    mem_limit: 450m
    restart: unless-stopped
```

Based on ours, with the address replaced, folders simplified and a health check left out. (`:ro` means read-only: Sonarr can see the movie drive but can't change it.)

```
docker compose up -d
```

```
sudo ufw allow from 192.168.x.0/24 to any port 8989
```

Prowlarr runs inside Docker, so when it talks to Radarr or Sonarr on the same machine, the firewall sees the request coming from Docker's internal network and may block it. We needed this rule for Sonarr. If Prowlarr's **Test** button (Step 5) can't reach an app, add the same rule for that app's port (7878 for Radarr):

```
sudo ufw allow from 172.16.0.0/12 to any port 8989 proto tcp
```

## Step 5: Connect the apps (in a web browser)

Open each app at `http://192.168.x.10:PORT` and set a login under **Settings > General > Authentication** first. Save every password in your password manager.

**Prowlarr** (port 9696):
1. **Indexers > Add Indexer**, find `YOUR-TRACKER`, and enter your login or key for that site.
2. **Settings > Apps**: add **Radarr** and **Sonarr**. Each needs its address and its **API key**, found in that app under **Settings > General**. Prowlarr then shares the indexer with both.

**Radarr** (port 7878):
1. **Settings > Media Management**: tick **Use Hardlinks instead of Copy**. Add the root folder `/data/videos/Videos`.
2. **Settings > Download Clients**: add **qBittorrent**, host `192.168.x.10`, port `8080`, your login, category `radarr`. Leave **Remove Completed** **off**, so finished downloads keep seeding.
3. **Settings > Profiles**: we use one profile called **HD Only**: WEB 720p, Bluray 720p, WEB 1080p and Bluray 1080p, with upgrades on. No 4K (our TVs' streaming sticks can't play much of it without converting) and nothing below 720p.
4. **Settings > Indexers**: on `YOUR-TRACKER`, set **Minimum Seeders** to **20** (fewer seeders means slow or stuck downloads), and the seed ratio your site needs.

**Sonarr** (port 8989): the same as Radarr, with the root folder `/data/media/TV` and category `sonarr`. We let Sonarr rename episodes to a clean pattern:

```
{Series TitleYear} - S{season:00}E{episode:00} - {Episode CleanTitle} [{Quality Full}]
```

**Try it:** in Radarr, add a movie and click **Search**. Watch it appear in qBittorrent, finish, and show up in Jellyfin's Movies library after the next scan.

## Step 6: Our seeding rules

These are the rules our setup follows. Write your own down **before** you automate anything, and check them against your tracker's rules.

1. **Never break the tracker's minimum.** Every torrent seeds to at least ratio 1.0 **or** 336 hours (2 weeks), whichever comes first. That's our site's rule; check yours.
2. **CAM copies stay until there's something better.** A cinema recording is removed only when a proper HD copy has arrived **and plays**, **and** the CAM has seeded at least 41 days or reached ratio 2. (41 days is roughly how long HD copies took to appear on our site, on average.) With no better copy, the CAM stays.
3. **Duplicates seed to the minimum, then go.** If you accidentally get a second copy of something you already have in good quality, it seeds to the tracker minimum and then goes to the trash.
4. **Popular things keep seeding.** Anything people still download keeps seeding. Ratio 10 or more is always kept.
5. **Anything tagged `keep` is never touched.**
6. **Nothing is ever deleted outright.** Removing means: stop the torrent, move its files to the trash ([Part 5](05-backups-and-power.md#4-trash-dont-delete)), then remove it from qBittorrent **without** deleting files. Every removal is logged so it can be undone.

## Step 7: The helper scripts we built (described, not published)

On top of the four apps, we built a set of small scripts. We're not publishing the code: every setup is different, and a script you don't understand that deletes files is dangerous. Here's what each does, so you can build your own (or ask an AI to help, using the rules in [Part 6, section 4](06-monitoring-and-automation.md#4-rules-for-every-script-you-write)).

**Shared by every script:** one lock file, so only one runs at a time. One rules file holding all the limits (days, ratios, caps), so scripts never disagree. `trash-put` for every removal, plus a line in an undo log. Torrents tagged `keep` are skipped.

| Script | When it runs | What it does | Safety rules |
|---|---|---|---|
| **Sort** | Every 15 min | Torrents you add by hand (not through Radarr/Sonarr) get sorted into the movie or TV drive by their name. Unsure ones get a `needs-sort` tag and are left alone. | Skips anything unfinished, Radarr's own downloads and `keep`. |
| **Unpack** | Every 10 min | Some releases come packed in `.rar` files. It unpacks them into a hidden temporary folder, and moves the result into the library only once the unpack fully worked. | The `.rar` files stay, so seeding continues. Never deletes anything except its own temp folder. |
| **CAM replace** | By hand | Finds CAM copies, adds those films to Radarr so it looks for an HD copy, and later retires the CAM following rule 2 above. | Dry run unless told `--apply`. |
| **HD hunter** | Nightly | Works through a list of films we hold only in poor quality (CAM, 720p or 4K) and asks Radarr to grab a 1080p copy. | At most 4 grabs a night, spaced 10 minutes apart. Daily size limits. Stops if free space drops below 300 GB. 20+ seeders only. Never CAM or 4K. Has a stop switch. |
| **Cleanup** | Monthly | Removes torrents that never finished and have been stuck for weeks. | Never touches finished or `keep` torrents, CAM copies, or anything under the tracker minimum. At most 25 per run. |
| **Duplicate reaper** | Daily | Trashes duplicates once rule 3 allows it, after checking the better copy still exists. | At most 3 per run. |
| **Popularity keeper** | Daily, report monthly | Watches upload activity, people downloading, and whether anyone watched it in Jellyfin. Stops seeding torrents nobody wants. | Removes only the torrent, never files. Needs every signal to say "unpopular" for 14 days in a row. Ratio 10+ always kept. Unknown means keep. We ran it in "log only" mode for a month first. |
| **Subtitle fetch** | Twice a day | Downloads missing English subtitles for foreign-language scenes from a subtitle site, matched to the exact file, and checks they're in sync. | Never overwrites. Stays within the site's daily limit. |
| **Trash empty** | Daily | Permanently empties trash older than 7 days and sends a short report. | Skips anything qBittorrent still uses. Has an off switch. |
| **Inbox watcher** | Every 4 hours | Checks for new messages from the tracker's staff. If one arrives, it pauses the hunter until you've read it. | Read-only. |

Every script that changes something was tested many times on copies of real data before it was switched on.

### 🤖 AI prompts for building these scripts

Want to build your own? Paste the **shared rules** prompt into an AI chat first, then the prompt for the script you want. Change the paths, numbers and addresses to yours.

> **Before you run anything an AI writes:** read what it does, run it **without** `--apply` (dry run) on a copy of your data, and only switch it on when the dry run does exactly what you expect. An AI can write a script that looks right and quietly does the wrong thing. You're responsible for what runs on your server.

#### 🤖 AI prompt: shared rules (paste this first, every time)

```text
You are helping me write a small Python 3 script for my home seedbox. It runs on Debian 13
on a small computer with only 3.7 GB of RAM, next to qBittorrent, Radarr, Sonarr and
Prowlarr in Docker. I am a beginner, so explain each part in plain words.

Rules every script must follow:
1. Dry run by default: print what it WOULD do. Only act when run with --apply.
2. Never delete files. Move them to the trash with the trash-put command (trash-cli),
   on the same drive. Remove torrents from qBittorrent with deleteFiles=false.
3. Take a shared lock file (~/.seedbox.lock) with flock, so only one script runs at a time.
   If the lock is busy, exit quietly.
4. Read every limit (days, ratios, caps) from one shared JSON rules file
   (~/seedbox_rules.json), not from numbers inside the script.
5. Never touch a torrent tagged "keep", or anything still downloading.
6. Before doing anything, check the drive is really mounted (not an empty folder).
7. Log every change as one line in an undo log (~/scripts/undo_log.jsonl) with enough
   detail to put it back.
8. Limit how much one run can change (a cap I can set).
9. Send me one push message through ntfy (address in ~/.ntfy_url) with the result,
   and a loud one on failure.
10. Talk to qBittorrent through its Web API at http://192.168.x.10:8080, login read from
    a file only I can read (never written in the script).
11. Use as little memory as possible. No big libraries unless needed.
12. Write tests I can run on a copy of my data first, and tell me exactly how to run
    them before I ever use --apply.
```

#### 🤖 AI prompt: Sort

```text
Using the shared rules, write qb_sort.py. Every 15 minutes it looks at finished torrents
in qBittorrent that I added by hand (not in the "radarr" or "sonarr" categories) and
decides from the name whether each is a movie or a TV show (TV names contain things like
S01E02 or "Season 1"). Movies go to /data/videos/Videos, TV to /data/media/TV, using
qBittorrent's "set location" so they keep seeding. If it isn't sure, tag the torrent
"needs-sort" and leave it alone. After moving, tag it "sorted". Skip torrents tagged
keep, sorted, or needs-sort. Also give me the systemd .service and .timer files to run
it every 15 minutes.
```

#### 🤖 AI prompt: Unpack

```text
Using the shared rules, write qb_unrar.py. Every 10 minutes it finds finished torrents
that contain .rar files, unpacks them with the unrar command into a hidden temporary
folder on the same drive, checks the unpack fully worked, and only then moves the result
into the right library folder (movies or TV). The .rar files must stay where they are so
the torrent keeps seeding. Tag the torrent "extracted" on success or "extract-failed" on
failure, and skip torrents with either tag or "keep". On failure, move the temp folder to
the trash. Include the systemd timer files.
```

#### 🤖 AI prompt: CAM replace

```text
Using the shared rules, write qb_cam_replace.py with three commands:
- "plan": list every torrent whose name says it's a cinema recording. Count CAM, HDCAM,
  CAMRIP, TS, HDTS and TELESYNC only when they appear after the year or resolution in the
  name, so titles like "Body Cam" or audio tags like "DTS" don't match.
- "add": add those movies to Radarr through its API (key read from a private file) so
  Radarr looks for an HD copy. Don't trigger a search for every movie at once.
- "cleanup": retire a CAM torrent only when the HD copy has finished, imported and plays,
  AND the CAM has seeded at least 41 days or reached ratio 2 (both numbers from the rules
  file). If no better copy exists, keep the CAM.
No timer: I run it by hand.
```

#### 🤖 AI prompt: HD hunter

```text
Using the shared rules, write hd_hunter.py. Once a night it reads my hunt list (a file of
movies I only have in poor quality: CAM, 720p or 4K) and asks Radarr, through its API, to
search for and grab a 1080p copy. Limits from the rules file: at most 4 grabs a night,
10 minutes between grabs, a daily size limit, stop if free space on the movie drive drops
below 300 GB, only releases with 20 or more seeders, never CAM-class, never 4K, skip any
movie I already have in 1080p. Stop completely if a file called ~/.hunter_halt exists.
Remember which movies it already tried and when, so it doesn't search the same one every
night. Include the systemd timer files.
```

#### 🤖 AI prompt: Cleanup

```text
Using the shared rules, write qb_cleanup.py. Once a month it removes torrents that never
finished: stopped or stalled for 7 days or more (30 days if they're still trying). Move
any partial files to the trash first, then remove the torrent with deleteFiles=false. If
the trash step fails, leave the torrent alone and report it. Never touch finished torrents,
anything tagged keep, CAM-class releases, or anything that hasn't met my tracker's minimum
(ratio 1.0 or 336 hours seeded). At most 25 per run. Include the systemd timer files.
```

#### 🤖 AI prompt: Duplicate reaper

```text
Using the shared rules, write dup_reaper.py. Once a day it looks at a list of duplicate
copies I've already marked (a file listing the duplicate's torrent and the "keeper" copy
I'm keeping). For each duplicate, once it has seeded to my tracker's minimum (ratio 1.0 or
336 hours; CAM-class copies need 41 days instead), check the keeper copy still exists at
its recorded size, then move the duplicate's files to the trash and remove the torrent with
deleteFiles=false. At most 3 per run. Include the systemd timer files.
```

#### 🤖 AI prompt: Popularity keeper

```text
Using the shared rules, write qb_popularity.py. It decides which torrents nobody wants any
more and stops seeding them. Run "snapshot" daily to record, for every torrent: data
uploaded in the last 7 and 30 days, current leechers and seeders, and (through the Jellyfin
API, key in a private file) whether anyone watched it in the last 90 days. Run "evaluate"
daily: a torrent is unpopular only if every signal has said so for 14 days in a row, it is
past a 30-day grace period, and it has met my tracker's minimum. Always keep ratio 10 or
more, anything tagged keep, and anything with missing data. Unpopular torrents are removed
from qBittorrent only (save a copy of the .torrent file first, never delete the files). Run
"report" monthly. Start in shadow mode: log what it would do, change nothing, until I
switch it on in the rules file. Include the systemd timer files.
```

#### 🤖 AI prompt: Subtitle fetch

```text
Using the shared rules, write subs_fetch.py. Twice a day it finds movies with foreign-
language scenes that have no English subtitle file, and fetches one from my subtitle site's
API (key and login in a private file), matched by the video's file hash so it fits that
exact file. Before saving it next to the video, check it's in sync (the first and last
lines line up with speech). Never overwrite an existing subtitle. At most 5 per run, and
never go over the site's daily download limit. Include the systemd timer files.
```

#### 🤖 AI prompt: Trash empty

```text
Using the shared rules, write trash_auto_empty.py. Once a day it permanently removes items
that have been in the trash for more than 7 days, on every drive's trash folder. Before
removing anything, check the drive is mounted, skip any file qBittorrent is still using,
and log each item. Send me a short daily report of how much space it freed. If the file
~/.trash_empty.OFF exists, do nothing. Include the systemd timer files.
```

#### 🤖 AI prompt: Inbox watcher

```text
Using the shared rules, write inbox_watch.py. Every 4 hours it logs in to my tracker site
(login in a private file) and reads only the number of unread messages. If the number goes
up, create ~/.hunter_halt so the HD hunter stops, and send me a push message saying I have
a message from the site. Read-only: it must never click, send or change anything on the
site. Include the systemd timer files.
```

## Step 8: Watch it with Uptime Kuma

Add a monitor in Uptime Kuma ([Part 6](06-monitoring-and-automation.md#step-4-add-monitors)) for qBittorrent:

| Name | Monitor Type | What to enter |
|---|---|---|
| qBittorrent | HTTP(s) | `http://192.168.x.10:8080` |

Also back up the app settings: add `/srv/seedbox/config` to the `SOURCES` line of the backup script ([Part 5](05-backups-and-power.md#step-4-the-backup-script-storage-server)). Stop Radarr, Sonarr and Prowlarr for the few seconds the backup takes, because their databases don't like being copied mid-write.

## Lessons from our downloads

- **Hit and run.** We once got a warning for a torrent that barely downloaded and never seeded. Check your site's rules page, and never remove anything before its minimum.
- **Don't add lots of big torrents at once.** Four large grabs started together froze qBittorrent for a few minutes on our small board. Space them out.
- **Paths must match in every app.** Most "import failed" errors were a folder that qBittorrent and Radarr saw under different names.
- **One drive per kind of media.** Downloading movies to the TV drive meant copying instead of hardlinking, which doubled the space used.
- **Seeding limits in qBittorrent can delete your files.** If you use them, choose **Pause**, never "remove and delete".
