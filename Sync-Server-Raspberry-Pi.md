# Sync server on a Raspberry Pi

A Raspberry Pi makes a great always-on sync server: it uses a few watts, starts by itself after a power cut, and
means your PC doesn't need to be on for the Scripta to sync. Add **Syncthing** and the Pi keeps your writing in step
with your PC, laptop and phone too.

Works on any Raspberry Pi with networking (including the Pi Zero 2 W) running Raspberry Pi OS Bookworm or later, and
on other Debian or Ubuntu machines.

## 1. Prepare the Pi

If the Pi is new, use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to write **Raspberry Pi OS Lite**
to its SD card. In the imager's settings, set a user name and password, your Wi-Fi, and **enable SSH**. Boot it,
then from your PC:

```
ssh <your-user>@<pi-name>.local
```

(or use the Pi's IP address, which you can find in your router's device list).

## 2. Run the setup script

```bash
sudo apt install -y git
git clone https://github.com/kfj314/scripta.git
cd scripta/tools/pi-server
chmod +x setup.sh
sudo ./setup.sh --syncthing
```

Leave out `--syncthing` if you only want the Scripta server.

The script asks four questions (press Enter to accept a default):

| Question | Default | |
|---|---|---|
| Folder to share | `~/Scripta` | created if it doesn't exist |
| Port | `8080` | |
| WebDAV user name | `scripta` | |
| WebDAV password | a random four-word password | easy to type on the device |

It then:

1. installs **rclone** (and **Syncthing** if asked),
2. saves the settings and password in `/etc/scripta-webdav.env`, readable only by root,
3. installs and starts the **`scripta-webdav`** service, which also starts at every boot,
4. opens the port in the `ufw` firewall for your local network, if `ufw` is enabled,
5. checks that the server answers, and prints the **URL, user and password** for the device.

Then follow **[Set up sync](Setting-Up-Sync)** on the device, e.g. Server URL `http://192.168.1.30:8080/Notes`.

## 3. Give the Pi a fixed address

In your router, reserve the Pi's current IP address (*DHCP reservation*). The device connects by IP, so this
keeps the URL working.

## 4. Pair Syncthing (optional)

Syncthing runs as your user on the Pi. Its settings page only listens on the Pi itself, so reach it through an
SSH tunnel. On your PC:

```
ssh -L 8384:localhost:8384 <your-user>@<pi-ip>
```

Keep that window open and browse to **http://localhost:8384**. Add your PC as a remote device (and the Pi on the
PC's Syncthing), then share the folder you gave the setup script. Anything the Scripta syncs to the Pi now flows on
to your other computers.

## Day to day

```bash
sudo ./setup.sh --status                # is it running, and what's the URL?
journalctl -u scripta-webdav -f         # live log (Ctrl+C to stop)
sudo systemctl restart scripta-webdav   # restart the server
sudo ./setup.sh                         # change folder, port or password
sudo ./setup.sh --uninstall             # remove the service (your files stay)
```

## How it's put together

- `scripta-webdav.service`: a systemd unit that runs `rclone serve webdav` as your user, with a little sandboxing.
- `/etc/scripta-webdav.env`: folder, port, user and password. The password reaches rclone through environment
  variables, so it never appears in the process list.
- The server refreshes its view of the folder every second, so files changed by Syncthing show up on the device
  right away.

**Don't forward the port on your router.** The server is plain HTTP and meant for your home network only.
