---
title: "Cleaning up scratch directories with systemd-tmpfiles instead of find in cron"
tags: Linux
---

Most servers I have inherited carry at least one cron line that looks like this: `find /var/tmp/app -mtime +7 -delete`. Someone added it after a disk filled up, it worked for a while, and then it quietly stopped being enough. The application started writing into a sibling directory, or the path moved during an upgrade, or the cron entry was dropped when the host was rebuilt from a newer template. The disk fills up again, and nobody remembers the cleanup existed.

systemd already ships a tool for this, and it runs on every modern distribution whether you configure it or not: `systemd-tmpfiles`. It creates directories with the right ownership and mode at boot, and a daily timer (`systemd-tmpfiles-clean.timer`) removes files that have aged out. Moving your ad-hoc cleanup into it gives you one declarative file per application, version-controlled, and handled by a timer that is already running.

## What the config looks like

Drop-in files live in `/etc/tmpfiles.d/`. Each line is a type, a path, mode, owner, group, an age and an optional argument. A typical application scratch area:

```ini
# /etc/tmpfiles.d/reportgen.conf
# Type Path                      Mode User      Group     Age
d      /var/tmp/reportgen        0750 reportgen reportgen 7d
d      /var/tmp/reportgen/upload 0750 reportgen reportgen 2d
x      /var/tmp/reportgen/keep
r      /var/tmp/reportgen/.lock
```

What each line does:

- `d` creates the directory if it is missing and fixes mode and ownership, then marks its contents for cleanup once they are older than the age field.
- The nested `upload` line gets a shorter age. Uploads are temporary by nature; rendered reports may need to stay around longer.
- `x` excludes a path from cleanup. Use it for anything the application expects to persist even if nobody touches it.
- `r` removes a stale lock file at boot, which covers the classic "service will not start after a crash" problem.

Age is compared against atime, mtime and ctime by default, and a file is only removed when all of them are older than the threshold. On filesystems mounted with `noatime` this is effectively mtime and ctime. If you want to be explicit, newer systemd versions let you prefix the age with selectors such as `m:7d` to consider only mtime. Check `man tmpfiles.d` on your release before relying on that, because support differs between versions.

## Testing before you trust it

Do not wait for the daily timer to find out what it deletes. Run the clean pass by hand against just your file:

```bash
# Create directories and apply ownership now
sudo systemd-tmpfiles --create /etc/tmpfiles.d/reportgen.conf

# Run the age-based cleanup for this file only
sudo systemd-tmpfiles --clean /etc/tmpfiles.d/reportgen.conf

# See the merged configuration systemd will actually use
systemd-tmpfiles --cat-config | grep -A5 reportgen

# Confirm the timer exists and when it fires next
systemctl list-timers systemd-tmpfiles-clean.timer
```

For a dry run, create a few files with old timestamps in a test directory (`touch -d '10 days ago' /var/tmp/reportgen/old.txt`) and check that only those disappear. That takes two minutes and is the difference between a cleanup rule and a data-loss incident.

## Things that catch people out

**Vendor files can override yours, or the other way round.** Files in `/etc/tmpfiles.d/` replace files with the same name in `/usr/lib/tmpfiles.d/`. That is useful when you want to change how a package handles `/tmp`, but it also means a name collision silently drops the vendor rules. Prefix your own files with something unique.

**`/tmp` on tmpfs behaves differently.** On distributions where `/tmp` is a tmpfs, it is emptied at reboot anyway, and the default `tmp.conf` may add an age on top of that. Long-running jobs that stash state in `/tmp` and expect it to survive for weeks will get bitten. Use `/var/tmp` or a proper state directory.

**Services with `PrivateTmp=yes` do not write to the real `/tmp`.** Their files land under a per-service namespace directory. Cleaning `/tmp/app` will do nothing for them. If you control the unit, `StateDirectory=` or `CacheDirectory=` is a better choice than tmpfiles for service-owned paths, because systemd creates and owns them with the unit's lifecycle.

**Directories in use are not protected by default.** A long-running process holding a file open does not stop the cleanup from unlinking it. The space is not freed until the process closes the file, which looks like a disk that will not shrink. If a path must never be aged out while a job runs, exclude it with `x` or have the job touch its working files.

## Rolling it out

In Ansible this becomes a template task plus a handler that runs `systemd-tmpfiles --create` on change. The cleanup logic now sits next to the application role instead of in a crontab on one host, and a rebuilt server gets it automatically. When I audit hosts, `systemd-tmpfiles --cat-config` is one of the first things I check, because it shows in one place what the box will delete on its own.

## Why this matters

Full disks from scratch directories are rarely interesting outages, but they are frequent ones, and they tend to hit at night when a batch job writes more than usual. Every one I have traced back came down to cleanup logic that was undocumented, host-specific, and not deployed by config management. Moving it into tmpfiles.d does not make the problem exciting. It makes it boring and visible, which is what you want from anything that deletes files on a schedule.
