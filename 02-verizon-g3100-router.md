# Part 2: Verizon Fios G3100 router guide

**In plain words:** your router is the box from Verizon that makes your Wi-Fi. This part shows how to log into its settings page, give your servers addresses that never change, make every device use your ad blocker, and lock the router down. All you need is a web browser on your PC.

The G3100 is the router Verizon ships to most Fios customers. It isn't very flexible, but it can do everything a home server needs. The menu paths below were checked against a live G3100 running **firmware 3.8.0.2** (except inside a few edit screens, noted where it matters). If yours is different, look for the closest name.

> **Never post router screenshots publicly.** They show your Wi-Fi names, device names, addresses and MAC addresses. If you share one, blur those parts.

## Step 1: Log in to the router (on your PC, in a web browser)

1. In the address bar, type:

```
https://192.168.1.1
```

2. The browser warns that the connection isn't private. That's expected: the router uses its own certificate, not one from a public company. Click **Advanced**, then **Continue to 192.168.1.1** (the wording varies by browser).
3. Log in. On a new router, the admin password is printed on the sticker on the router.
4. At the top of the page there are two tabs: **Basic** and **Advanced**. Click **Advanced**. All the menus below are in the left-hand column there.

Tips:
- The router logs you out after a while. If a page goes blank or asks for the password, just log in again.
- Use the menus to move around. Typing an inner page's address directly sometimes shows a blank page.
- Nothing changes until you click **Apply Changes** (or **Apply**) on that page. You may see an "Applying Settings" message for a few seconds.

## Step 2: Change the admin password

Out of the box, the admin password is the one on the sticker, so anyone who's seen the router knows it.

1. Go to **System > System Settings**.
2. Under **User Settings**, type a new password in **Set new password** and again in **Retype new password**. Use a long one from your password manager (at least 8 characters, longer is better).
3. While you're here, **Unsuccessful Login Attempts** sets how many wrong passwords are allowed before a lock-out. Ours is set to 10.
4. Click **Apply Changes**.

Family members only ever need the **Wi-Fi** password, never this one.

## Step 3: Give your servers addresses that never change

Normally the router hands out addresses (this is called **DHCP**) and a device can get a different one tomorrow. Your servers need to keep the same address, because you'll type it into lots of settings.

1. Go to **Network Settings > IPv4 Address Distribution**.
2. Open the **Connection List**. It lists every device with its name and address.
3. Find your server by its hostname (the name you gave it in [Part 1](01-debian-install.md)), and set its entry to **static** (a fixed reservation) for its current address. The exact buttons on this screen weren't re-checked for this guide, so look for an edit (pencil) icon or a "static" option on the device's row.
4. Apply. Do the same for the other server.
5. Restart each server (`sudo reboot` over SSH), then run `hostname -I` on it to confirm it kept the same address.

## Step 4: Make every device use Pi-hole for DNS

**Do this after** Pi-hole is running ([Part 4, section 4](04-network-and-security.md#4-pi-hole-block-ads-on-every-device)).

DNS is the phone book that turns names like `example.com` into addresses. When the router tells every device "use Pi-hole as your phone book", every phone, TV and laptop on your Wi-Fi gets ad blocking automatically.

1. Go to **Network Settings > Network Connections**.
2. Click **Broadband Connection (Ethernet/Coax)**. This page shows your internet connection, including **IPv4 DNS Address 1** and **2**.
3. Click **Settings** at the bottom.
4. Find the DNS setting (we didn't re-check this edit screen for this guide, so its wording may differ). Change it from getting DNS automatically to using the addresses you type in. **Only change the DNS fields.** Leave everything else (MTU, connection type and so on) exactly as it is: changing those can cut your internet.
5. In **IPv4 DNS Address 1**, type the storage server's address (where Pi-hole runs).
6. Leave **IPv4 DNS Address 2** **empty**. If you put a public server there (like `1.1.1.1`), many devices use it half the time and skip Pi-hole.
7. Click **Apply**.

Go back to the Broadband Connection page. **IPv4 DNS Address 1** should now show your Pi-hole address, and **Address 2** should be blank. You can also see this on **System > System Status**.

Check it from your PC, in PowerShell:

```
nslookup doubleclick.net
```

The answer should be `0.0.0.0`, which means Pi-hole blocked it.

Things to know:
- **If Pi-hole is off, websites stop loading for everyone**, because nobody can look up names. That's the price of blocking everything.
- **IPv6:** the router also answers IPv6 DNS itself. In our setup it passes those lookups on to Pi-hole, so they're still filtered. The `nslookup` test above confirms it.
- **To undo**, go back to the same Settings page and switch DNS back to automatic.
- **Not the same as the "DNS Server" page.** Under **Network Settings > DNS Server** there's a list of device names and addresses. That only gives local devices names. It does **not** change which DNS server your devices use.

## Step 5: Lock the router down

Go through each of these once. We checked every one of them on our own router.

**Remote administration: off.** Go to **System > Remote Administration**. Make sure **Allow Incoming IPv4 WAN Access to Web-Management** and the **IPv6** one are **not** ticked. Those would let people manage your router from the internet.

On the same page, untick **Allow Incoming IPv4 WAN ICMP Echo Requests** and the **IPv6** one, then click **Apply Changes**. They were on on our router and let anyone on the internet "ping" your router to see it's there. Turning them off makes your router stay quiet. Nothing at home needs them.

**Firewall: Normal.** Go to **Security & Firewall > General**. Both **IPv4** and **IPv6** should be on **Normal Security** (or High). Don't pick Low.

**DMZ: off.** Go to **Security & Firewall > DMZ Host**. Both the IPv4 and IPv6 DMZ host should say **Disabled**. A DMZ puts one device fully on the internet with no protection.

**UPnP: off.** Go to **Devices > Universal Plug & Play** and untick **UPnP Enabled**, then **Apply Changes**. UPnP lets any device on your network open holes in the router by itself. After turning it off, check that games, video calls and so on still work. Most do.

**WPS: off.** Go to **Wi-Fi > Wi-Fi Protected Setup** and switch **Enable Wi-Fi Protected Setup** off. WPS (the "press a button to connect" feature) has a well-known weakness, and you don't need it: type the Wi-Fi password instead. **Don't trust the words on this page:** it says "WPS Enabled" next to the switch whether it's on or off. Look at the switch itself. If you can see a **Start WPS** button and a PIN underneath, WPS is on. Ours turned out to be on even though we thought we'd turned it off. The switch takes effect straight away, and Wi-Fi devices may drop for a second.

**Logging: on.** Go to **System > System Settings** and check **System Logging** says **Enabled**, so you can look back when something odd happens.

**Port forwards: only what you need.** Go to **Security & Firewall > Port Forwarding**. The **Rules List** shows every forward. Ours has a few we didn't add: forwards to port **7547** (the port internet providers commonly use to manage their equipment) and a couple pointing at `127.0.0.1` (the router itself). We believe they're Verizon's own management rules, but we haven't confirmed it. We left them alone; if you're unsure about yours, ask Verizon before removing any. For Jellyfin over Tailscale ([Part 4](04-network-and-security.md#3-tailscale-watch-from-anywhere-safely)) you don't need any forwards at all. The only forward we added is for the torrent client in [Part 9](09-download-automation.md): port **6881**, both **TCP** and **UDP**, to the storage server. To add one, fill in the **Create Rule** form at the top of the page and click **Add to list**.

(The separate **Port Forwarding Rules** page is just a list of service definitions, like "FTP = port 21". It doesn't open anything.)

**Firmware version: note it.** Go to **System > System Status** and look for **Firmware Version**. Verizon updates the G3100 automatically, and there's no way to upload firmware yourself.

## Step 6: Guest and IoT networks

Under **Wi-Fi**, the G3100 has a **Guest Network** and an **IoT Network** as well as your **Primary Network**. Devices on them are kept away from the computers on your main network.

How we use them:
- **Guest Network**: cameras, doorbells and gadgets you don't fully trust. Guest devices get addresses in a different range from your main network.
- Because guest devices can't see your main network, some apps that find devices on the network (some camera apps, casting) may not find them. If a camera disappears from its app after moving it to the guest network, move it back.
- Use a strong, different password for each network.

## Step 7: Wi-Fi tips

Go to **Wi-Fi > Radio Management**.

- **An old device can't see the Wi-Fi?** Set the 2.4 GHz band to channel **6** with a **20 MHz** width. That's the most compatible setting, and it fixed an old streaming stick for us.
- **5 GHz devices keep dropping?** Pick a fixed channel instead of automatic (we use 40).
- Write down what you changed, so you can put it back.

## Step 8: Give your devices names

Go to **Devices > Devices**. You'll see every device that's online, then the offline ones. Click a device to open its settings, type a clear name in the **Name** box (like "Kids' tablet"), and save. Do this the first time you work out what something is. Later, when a mystery device turns up, you'll be glad you named the rest.

**Never block a device until you know what it is.** We once blocked a "mystery" device, and it turned out to be one of our own cameras, which went offline straight away. Unblocking fixed it, but check first: its name, what's switched on in the house, and who made it.

To see who made a device, copy the first half of its **MAC address** (like `AA:BB:CC`) into any "MAC address lookup" website.

## Step 9: Write your settings down

The G3100 has **no way to save or restore its settings**. If it breaks and Verizon sends a replacement, it starts from scratch. Keep a short settings sheet (passwords only in your password manager):

- Admin password changed (date)
- Fixed addresses: device name and address
- DNS Address 1 and 2 on the Broadband connection
- Wi-Fi network names, channels and widths
- Guest and IoT networks: on or off
- Port forwards you added, and UPnP, WPS, DMZ, remote admin and internet pings: all off
- Any blocked devices, and why

With that sheet, a replacement router takes about twenty minutes to set up again.

## If you outgrow the router

Many people later add their own router behind the Verizon one, or replace it with one running open firmware. That gives you a settings backup, full DNS control and per-device rules. Until then, the G3100 does the job.
