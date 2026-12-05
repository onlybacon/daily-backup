# daily-backup

A daily, **encrypted** backup of your Linux setup (configs, scripts, systemd units, package lists) uploaded to **[Pixeldrain](https://pixeldrain.com)**, so you can rebuild your system after a reinstall or a dead drive. Nothing is uploaded on days when nothing changed, and the newest 10 versions are kept online.

## Why this script exists

Over time an Arch install collects a lot of small, hard-won changes: security tool settings, systemd timers, scripts in `/usr/local`, desktop shortcuts, network tweaks. Losing them means days of redoing everything from memory. Full disk backups catch them, but they're big, local, and gone if the house burns down along with the computer.

I wanted something small and off-site:

- **Only what's needed to rebuild:** a list of paths you choose, plus lists of your installed packages, including one of only the packages *you* added after installing Arch.
- **Off-site, but private:** encrypted with GnuPG (AES-256) on your machine before upload; Pixeldrain only ever sees an encrypted file.
- **Cheap on bandwidth and storage:** compressed with zstd, uploaded only when something changed, old versions deleted automatically.
- **A restore guide inside every archive**, so the instructions are there when you need them.

## What it does each day

1. Writes three package lists to `/var/lib/daily-backup/`: everything explicitly installed from the official repos, foreign packages (AUR or built by hand), and only the packages installed after the day Arch itself was installed (worked out from `/var/log/pacman.log`).
2. Packs every path in `/etc/daily-backup.list` into one `tar.zst` archive.
3. Compares its checksum with the last upload; **if nothing changed, it stops here.**
4. Encrypts it with the passphrase in `/etc/daily-backup.pass`.
5. Uploads it to your Pixeldrain account with your API key, and deletes uploads beyond the newest 10.

## Requirements

- Linux with **systemd** (written and tested on Arch Linux; the package lists need pacman, everything else works anywhere)
- **curl**, **zstd**, **tar**, **gnupg**: Arch `sudo pacman -S curl zstd tar gnupg`
- A free **Pixeldrain account** and its **API key** (pixeldrain.com → your account → API keys)
- A password manager to keep the passphrase and API key in, because they're deliberately *not* inside the backup

## Setup

**1. Install**

```bash
sudo install -Dm 755 daily-backup /usr/local/sbin/daily-backup
sudo install -Dm 644 systemd/daily-backup.service systemd/daily-backup.timer -t /etc/systemd/system/
sudo install -Dm 644 examples/daily-backup.conf        /etc/daily-backup.conf
sudo install -Dm 644 examples/daily-backup.list        /etc/daily-backup.list
sudo install -Dm 644 examples/daily-backup.restore.md  /etc/daily-backup.restore.md
```

**2. Add your secrets** (root-only files; also save both in your password manager):

```bash
sudo install -m 600 /dev/null /etc/daily-backup.key  && sudo nano /etc/daily-backup.key    # paste the Pixeldrain API key
sudo install -m 600 /dev/null /etc/daily-backup.pass && sudo nano /etc/daily-backup.pass   # a long passphrase you make up
```

**Without the passphrase the backup can't be decrypted**, by you or anyone else. Make sure it's saved somewhere that isn't this computer.

**3. Choose what to back up:** edit `/etc/daily-backup.list` (replace `alice` with your user name; uncomment the sections you use). Settings like the number of versions to keep are in `/etc/daily-backup.conf`.

**4. Test, then turn on the timer**

```bash
sudo systemctl start daily-backup && journalctl -u daily-backup -n 15 --no-pager
sudo systemctl start daily-backup && journalctl -u daily-backup -n 3 --no-pager   # "nothing changed … skipping upload"
sudo systemctl enable --now daily-backup.timer
```

The first run ends with the link to the upload. It runs every day at about 4:45 AM, or soon after the computer starts if it was off.

**5. Test a restore once** (on any computer):

```bash
gpg --decrypt <name>-YYYY-MM-DD.tar.zst.gpg | tar --zstd -tvf - | head     # lists the contents
```

## Usage

| Command | What it does |
| --- | --- |
| `sudo daily-backup` | Normal run: upload only if something changed |
| `sudo daily-backup --force` | Upload even if nothing changed |
| `journalctl -u daily-backup -n 20` | What the last run did |
| `sudo cat /var/lib/daily-backup/last-backup.txt` | Date, size and link of the last upload |
| `sudo cat /var/lib/daily-backup/uploads.txt` | Every upload still kept on Pixeldrain |

## Restoring

Download the newest archive from pixeldrain.com, then:

```bash
gpg --decrypt <name>-YYYY-MM-DD.tar.zst.gpg > backup.tar.zst
tar --zstd -xf backup.tar.zst
```

and follow `etc/daily-backup.restore.md` inside it. Edit that guide now, while your system works, to list the software and services you'd need to reinstall.

## Maintenance

- **Added something to your setup?** Add its path to `/etc/daily-backup.list`. The next run picks it up.
- **Check now and then** that uploads still succeed (`journalctl -u daily-backup -n 5`), and test a restore once in a while.
- **Never add `/etc/daily-backup.key` or `/etc/daily-backup.pass` to the list.**
- **Files holding passwords** (e.g. `/etc/msmtprc` for mail) are only safe in the list with `ENCRYPT="yes"`.
- **Pixeldrain's rules** on file lifetimes and account limits can change; check their site if uploads start disappearing.

## Troubleshooting

- **"no API key in /etc/daily-backup.key":** create it as in step 2.
- **"upload error":** wrong or expired API key, or no network at that moment. The next day's run retries; `sudo daily-backup --force` to retry now.
- **"missing, skipped: …":** a path in the list doesn't exist. Harmless; remove the line if it's gone for good.
- **"could not delete old upload":** delete that file by hand on pixeldrain.com.
- **Real-time malware scanners flag the archive:** exclude `/var/lib/daily-backup/work` from them.

## Files

| Path | Contents |
| --- | --- |
| `/usr/local/sbin/daily-backup` | The script |
| `/etc/daily-backup.conf`, `/etc/daily-backup.list` | Settings; what to back up |
| `/etc/daily-backup.restore.md` | Restore guide (packed into every archive) |
| `/etc/daily-backup.key`, `/etc/daily-backup.pass` | API key and passphrase (root-only, never in the archive) |
| `/var/lib/daily-backup/` | Package lists, upload history, last checksum |

## About this code

- **Written with Claude**, Anthropic's AI assistant, for my own Arch Linux machine, then tested and used there before being shared.
- **Personal details have been removed:** my usernames, email addresses, passwords and API keys are not in these files. Anything that needs your own details (email address, user name, folders, keys) is a setting you fill in yourself.
- Read the script before running it, as you should with any script from the internet, especially one that runs as root.

## License

GPL-3.0-or-later. See `LICENSE`. Not affiliated with Pixeldrain.
