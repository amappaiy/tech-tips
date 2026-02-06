# Debian GNOME NTP Synchronization Fix

This guide addresses the "NTP not supported" error in Debian when using GNOME and provides steps for custom server configuration.

## Symptoms
* Clock does not update automatically.
* Running `timedatectl set-ntp true` returns: `Failed to set ntp: NTP not supported`.
* Running `timedatectl timesync-status` returns: `The name org.freedesktop.timesync1 was not provided by any .service files`.

## Resolution

### 1. Install systemd-timesyncd
```bash
sudo apt update
sudo apt install systemd-timesyncd
```

### 2. Enable and Start the Service
```bash
sudo systemctl enable --now systemd-timesyncd
sudo timedatectl set-ntp true
```

## Customizing NTP Servers
If you prefer to use specific providers like [Cloudflare](https://www.cloudflare.com) or [Google Public NTP](https://developers.google.com), follow these steps:

1. Open the configuration file:
   ```bash
   sudo nano /etc/systemd/timesyncd.conf
   ```
2. Uncomment the `NTP=` line and add your preferred servers (separated by spaces):
   ```text
   [Time]
   NTP=time.cloudflare.com 8.8.8.8 8.8.4.4
   FallbackNTP=0.debian.pool.ntp.org 1.debian.pool.ntp.org
   ```
3. Restart the service to apply changes:
   ```bash
   sudo systemctl restart systemd-timesyncd
   ```

## Verification
Confirm synchronization and check which server is currently active:
```bash
timedatectl status
timedatectl timesync-status
```

## Additional Notes
* **Hardware Clock:** Sync BIOS to system time with `sudo hwclock --systohc`.
* **Dual-Boot (Windows):** For Windows compatibility, force Local Time:
  `timedatectl set-local-rtc 1 --adjust-system-clock`
