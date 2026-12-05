# Restoring after a reinstall

This guide is packed into every daily-backup archive (it's in `/etc/daily-backup.list`), so it's there when you need it. Edit it to match your own setup: add the software you install by hand, and the services you enable.

You need, from your password manager:

- the **encryption passphrase** (was `/etc/daily-backup.pass`)
- the **Pixeldrain API key** (was `/etc/daily-backup.key`), to set the backup up again

## 1. Download, decrypt and unpack

Download the newest `<name>-YYYY-MM-DD.tar.zst.gpg` from pixeldrain.com (your account → files).

```bash
mkdir -p ~/restore && cd ~/restore
gpg --decrypt *-backup-*.tar.zst.gpg > backup.tar.zst     # asks for the passphrase
tar --zstd -xf backup.tar.zst
```

Everything is now under `~/restore`, laid out like `/` (so `~/restore/etc/fstab` was `/etc/fstab`). **Nothing has been put back yet.**

## 2. Packages

```bash
sudo cp ~/restore/etc/pacman.conf /etc/pacman.conf     # your repositories (multilib etc.)
sudo pacman -Syu
sudo pacman -S --needed - < ~/restore/var/lib/daily-backup/packages-mine.txt
```

- `packages-mine.txt`: packages you installed yourself. `packages-explicit.txt`: every explicitly installed package from the official repos.
- `packages-foreign.txt`: packages from outside the official repos (AUR, built by hand). Reinstall those yourself.
- If pacman stops on a package that no longer exists, remove that line and run it again.

## 3. Configs

**Compare, don't copy blindly:** `etc/fstab`, `etc/mkinitcpio.conf`, `boot/loader/`, `etc/default/grub`. Disk IDs and hardware change with a reinstall.

Usually safe to copy back:

```bash
R=~/restore
sudo cp -a $R/usr/local/bin/. /usr/local/bin/
sudo cp -a $R/usr/local/sbin/. /usr/local/sbin/
for d in sudoers.d modprobe.d sysctl.d udev/rules.d pacman.d/hooks NetworkManager/dispatcher.d NetworkManager/conf.d; do
  [ -e "$R/etc/$d" ] && sudo cp -a "$R/etc/$d/." "/etc/$d/"
done
sudo cp -a $R/etc/daily-backup.conf $R/etc/daily-backup.list $R/etc/daily-backup.restore.md /etc/
```

## 4. Services and timers

Copying `/etc/systemd/system` back restores your own units, timers, overrides, and which ones were enabled:

```bash
sudo cp -a $R/etc/systemd/system/. /etc/systemd/system/
sudo systemctl daemon-reload
systemctl list-timers; systemctl --failed
```

## 5. Your home folder settings

```bash
H=$R/home/$USER
mkdir -p ~/.local ~/.config
cp -a $H/.local/bin ~/.local/
cp -a $H/.bashrc $H/.bash_profile ~/ 2>/dev/null
cp -a $H/.config/systemd $H/.config/autostart ~/.config/ 2>/dev/null
systemctl --user daemon-reload
```

GNOME settings: copy `$H/.config/dconf` to `~/.config/` while logged out of GNOME (from a text console: Ctrl+Alt+F3), then log back in.

## 6. The backup itself

```bash
sudo install -m 600 /dev/null /etc/daily-backup.key  && sudo nano /etc/daily-backup.key    # paste the API key
sudo install -m 600 /dev/null /etc/daily-backup.pass && sudo nano /etc/daily-backup.pass   # paste the passphrase
sudo systemctl enable --now daily-backup.timer
sudo daily-backup --force
```
