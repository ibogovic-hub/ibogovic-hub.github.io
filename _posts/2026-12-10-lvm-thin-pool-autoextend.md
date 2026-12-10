---
title: "LVM thin pools fill up quietly, then everything stops"
tags: Linux
---

The first time a thin pool ran out of space on one of our hosts, nothing in the monitoring went red. Every filesystem on top of it reported plenty of free space, because each thin volume believed it had the full virtual size it was created with. Then the pool's data space hit 100 percent, writes started queueing, and a database VM froze. `df` inside the guests looked fine the whole time. The only thing that showed the real picture was `lvs` on the hypervisor.

That is the core trap with LVM thin provisioning. Overcommit is the point of the feature, so the free space you care about lives in a different place than where your usual disk checks look.

## Two numbers, not one

A thin pool has two separate allocations that can run out:

- **Data** (`Data%`): the blocks actually written by thin volumes and snapshots.
- **Metadata** (`Meta%`): the mapping tables that track which virtual block lives where.

Metadata exhaustion is the worse of the two. A full data area usually leaves you stuck until you add space. A full metadata area can leave the pool needing `thin_repair` before it can be activated again. Snapshots make metadata grow faster than people expect, because every snapshot adds mappings.

Check both:

```bash
lvs -o lv_name,vg_name,lv_size,data_percent,metadata_percent,lv_attr --units g
```

If the pool's `lv_attr` shows `D` in the health column, it is out of data space. `M` means metadata is in trouble or read-only. Either one is an incident, not a warning.

## Let LVM grow the pool itself

LVM can extend a thin pool automatically when it crosses a threshold, as long as `dmeventd` monitoring is active and the volume group has free extents. The settings live in `/etc/lvm/lvm.conf`:

```ini
activation {
    # Start extending when the pool is 80% full
    thin_pool_autoextend_threshold = 80
    # Grow by 20% of the current pool size each time
    thin_pool_autoextend_percent = 20
    monitoring = 1
}
```

The default threshold is 100, which means autoextend is off. Many installs never change it. After editing, confirm monitoring is actually running for the pool:

```bash
lvs -o lv_name,seg_monitor vg0/pool0
# should show "monitored"
lvchange --monitor y vg0/pool0
systemctl status lvm2-monitor.service
```

Autoextend only helps if the VG has free physical extents to give. Plan for it: leave a deliberate chunk of the VG unallocated, rather than handing every extent to the pool on day one. Then the threshold buys you time instead of failing silently because there is nowhere to grow.

Metadata deserves its own headroom. If you create pools by hand, size the metadata explicitly instead of trusting the default, and enable spare metadata so repair has room to work:

```bash
lvcreate --type thin-pool -L 500G --poolmetadatasize 4G \
  --poolmetadataspare y -n pool0 vg0
# Grow metadata later if Meta% climbs
lvextend --poolmetadatasize +1G vg0/pool0
```

## Alert on the pool, not the filesystems

Autoextend is a safety net, not monitoring. You still want to know when the VG itself is running out of room to extend into. A small check that a node exporter textfile collector or any cron-based alerting can pick up does the job:

```bash
#!/bin/sh
# /usr/local/bin/thinpool-metrics.sh -> textfile collector
out=/var/lib/node_exporter/textfile/thinpool.prom
tmp="$out.$$"
lvs --noheadings --nosuffix --separator ' ' \
    -o vg_name,lv_name,data_percent,metadata_percent \
    -S 'segtype=thin-pool' | while read vg lv data meta; do
  echo "lvm_thinpool_data_percent{vg=\"$vg\",lv=\"$lv\"} $data"
  echo "lvm_thinpool_meta_percent{vg=\"$vg\",lv=\"$lv\"} $meta"
done > "$tmp"
vgs --noheadings --nosuffix --units b -o vg_name,vg_free | while read vg free; do
  echo "lvm_vg_free_bytes{vg=\"$vg\"} $free"
done >> "$tmp"
mv "$tmp" "$out"
```

Then alert on data above 85, metadata above 70, and VG free bytes below whatever one autoextend step needs. The metadata threshold is lower on purpose: it is the one that hurts more.

```text
lvm_thinpool_meta_percent > 70
or lvm_thinpool_data_percent > 85
```

## Give space back

Thin pools only reclaim blocks that the filesystem above tells them are free. Without discard, deleted files keep occupying pool space forever, and `Data%` creeps up even when guests are mostly empty. Enable the weekly trim timer on hosts and guests, and make sure the virtual disk passes discards through:

```bash
systemctl enable --now fstrim.timer
fstrim -av
```

In libvirt that means `discard='unmap'` on the disk driver. Without it, the guest's trim stops at the virtual disk and the pool never hears about it.

## Why this matters

Thin provisioning moves the failure point away from where people look. Teams with good disk alerting still get caught because their checks read filesystem usage, and the filesystems are not the thing that fills up. When a pool runs out, it does not take down one service. It takes down every volume on it at once, usually during a backup window when snapshots pile up. Setting the autoextend threshold, keeping free extents in the VG, alerting on metadata separately and turning on discard take an hour per host. Recovering a pool with corrupted metadata at 3 a.m. takes much longer, and sometimes you do not get all of it back.
