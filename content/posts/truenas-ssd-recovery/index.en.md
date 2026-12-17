---
title: "Post-mortem: fixing a temperamental SSD"
type: "posts"
author: WildPasta
published: 2026-12-17
description: "Investigating a TrueNAS SSD whose GPT table got corrupted by the FTL"
draft: false
categories: ["homelab"]
tags: ["truenas", "zfs", "ssd"]
---

## Intro

One fine morning, my TrueNAS refused to boot with the following message: `no boot disk detected or disk failure`.
After nearly having a stroke, I check the SATA cables: all in good shape and properly plugged in.
The tachycardia kicks back in 🥶.

So I pull the boot SSD (an old Kingston, more on that in the conclusion...) out of the NAS and plug it into my PC over USB to inspect it.

## Hooking up the disk

The kernel sees the disk just fine:

```bash
$ lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL,SERIAL /dev/sda
NAME   SIZE TYPE FSTYPE     MOUNTPOINT MODEL                 SERIAL
sda  223.6G disk zfs_member            KINGSTON SA400S37240G 50026B7380C98822
```

First anomaly: **no partitions at all**.
No `sda1`, `sda2`, `sda3`, nothing.
And yet, `udev` detected a ZFS signature directly on the disk:

```text
$ udevadm info -q property -n /dev/sda | grep -E 'ID_FS|ID_MODEL'
ID_MODEL=KINGSTON_SA400S37240G
ID_FS_LABEL=boot-pool
ID_FS_TYPE=zfs_member
ID_FS_VERSION=5000
ID_FS_UUID=5987867654672032239
```

The ZFS pool is indeed called `boot-pool`: this is my TrueNAS boot disk.
But the kernel can't read the partition table, hence the error message at boot.

{{< admonition type=tip title="Analyzing a disk without root" open=false >}}
To read the raw sectors of the disk without having to use sudo afterwards:

```bash
sudo setfacl -m u:wildpasta:r /dev/sda
```

It grants **read-only** access to the block device: you can dump and analyze, but writing becomes impossible.
{{< /admonition >}}

## System logs where??

On a disk with a healthy GPT, the first sectors contain the **protective MBR**, the GPT header and its entries.

{{< admonition type=info title="The protective MBR" open=true >}}
The protective MBR is a *fake* MBR that actually **announces** the GPT.
Some tools only parse the MBR and not the GPT (which is more recent).
This protective partition therefore indicates that the beginning of the disk holding the GPT must not be formatted.
{{< /admonition >}}

Let's see what's actually in there:

```bash
$ dd if=/dev/sda bs=512 count=16 | strings
monitoring file `/etc/hosts' (1)
Dec 12 18:27:38 nas nscd[2454559]: ...
resolv.conf
Cannot find unit for notify message of PID 245777, ign
CRON[97]: (root) CMD (cd / && run-parts --report /etc/cron.hourly)
dpkg-db-backup
midclt call scrub.run Storage_Pool_1 35 > /dev/null
```

**TrueNAS system logs** (the `nscd` logs, CRON, and even a `midclt` call to the middleware) in place of the partition table.
Under normal circumstances, nothing makes raw writes to the first sectors of a partitioned disk.

## Fast forward to the end of the disk

A GPT always has a backup copy at the end of the disk.
Let's ask Claude to go fetch it for us:

{{< admonition type=info title="GPT parser in Python" open=true >}}

```python
import struct, zlib

f = open('/dev/sda', 'rb')
f.seek(0, 2); SECT = f.tell() // 512          # total sector count

# --- backup GPT header (last sector) ---
f.seek((SECT - 1) * 512)
hdr = f.read(512)
assert hdr[:8] == b'EFI PART'
crc_stored = struct.unpack('<I', hdr[16:20])[0]
crc_calc   = zlib.crc32(hdr[:16] + b'\x00'*4 + hdr[20:92]) & 0xffffffff
print('header CRC ok:', crc_stored == crc_calc)

entries_lba, nentries, esize, ecrc = struct.unpack('<QIII', hdr[72:92])

# --- partition entries ---
f.seek(entries_lba * 512)
ent = f.read(nentries * esize)
print('entries CRC ok:', (zlib.crc32(ent) & 0xffffffff) == ecrc)

for i in range(nentries):
    e = ent[i*esize:(i+1)*esize]
    if e[:16] == b'\x00'*16:      # empty entry
        continue
    first, last = struct.unpack('<QQ', e[32:48])
    name = e[56:128].decode('utf-16-le').rstrip('\x00')
    print(f"p{i+1}: LBA {first}..{last}  type={e[:16].hex()}  name={name!r}")
```

{{< /admonition >}}

The **backup GPT is intact** and its CRCs are valid.
It even gives us the original layout:

```text
p1: LBA 4096..6143       1 MiB   (48616821-4964-6f6e-744e-656564454649)
p2: LBA 6144..1054719    512 MiB (C12A7328-F81F-11D2-BA4B-00A0C93EC93B)
p3: LBA 1054720..468862094       (6A898CC3-1DD2-11B2-99A6-080020736631)
```

{{< admonition type=tip title="Hah!IdontNeedEFI" open=true >}}
The first partition's type reads as ASCII: `Hah!IdontNeedEFI`.
That's the TrueNAS signature: a small 1 MiB partition where GRUB stores its `core.img` for BIOS boot, precisely because you "don't need EFI".
The other two types are classics: **ESP** for `p2` and **Solaris ZFS** for `p3`.
{{< /admonition >}}

So the partition table did exist: only the original version used at boot had become unreadable.

## The ESP is intact too

The **ESP** (*EFI System Partition*) is a small FAT32 partition that hosts the boot payloads: it's where the UEFI firmware looks for `shimx64.efi` then `grubx64.efi` to start the system.

Since the kernel couldn't see any partition (no `/dev/sda2` to mount), I used a FAT32 parser in Python directly on the raw sectors of `/dev/sda`.
That was enough to list the files and confirm GRUB was intact.

{{< admonition type=tip title="FAT32 parser in Python" open=true >}}

```python
import struct

f = open('/dev/sda', 'rb')
BASE = 6144 * 512                    # p2 (ESP): LBA 6144..1054719

# --- boot sector / BPB ---
f.seek(BASE); bs = f.read(512)
bps   = struct.unpack('<H', bs[11:13])[0]
spc   = bs[13]
rsvd  = struct.unpack('<H', bs[14:16])[0]
nfats = bs[16]
fatsz = struct.unpack('<I', bs[36:40])[0]
rootc = struct.unpack('<I', bs[44:48])[0]

FATBASE  = BASE + rsvd*bps
DATABASE = BASE + (rsvd + nfats*fatsz)*bps

def fatent(n):                       # next entry in the cluster chain
    f.seek(FATBASE + n*4)
    return struct.unpack('<I', f.read(4))[0] & 0x0fffffff

def clus(c):                         # read a cluster
    f.seek(DATABASE + (c-2)*spc*bps)
    return f.read(spc*bps)

def entries(c):                      # 8.3 entries of a directory
    out = []
    while 2 <= c < 0x0ffffff8:
        d = clus(c)
        for i in range(0, len(d), 32):
            e = d[i:i+32]
            if e[0] == 0x00: break
            if e[0] == 0xE5 or e[11] & 0x3F == 0x0F:   # deleted / LFN
                continue
            name = e[:8].decode(errors='replace').rstrip()
            ext  = e[8:11].decode(errors='replace').rstrip()
            hi, lo = struct.unpack('<HH', e[20:22] + e[26:28])
            size = struct.unpack('<I', e[28:32])[0]
            out.append((name + ('.'+ext if ext else ''),
                        (hi << 16) | lo, size, e[11]))
        c = fatent(c)
    return out

def tree(c, path='', depth=0):
    for name, cl, size, attr in entries(c):
        if name in ('.', '..'): continue
        print(f"{path}/{name}  {'DIR' if attr & 0x10 else f'size={size}'}")
        if attr & 0x10 and depth < 3:
            tree(cl, path+'/'+name, depth+1)

tree(rootc)   # -> /EFI/DEBIAN/GRUBX64.EFI, /EFI/BOOT/BOOTX64.EFI, ...
```

{{< /admonition >}}

Parsing the FAT32 of the EFI partition, we get the whole boot chain back:

```text
/EFI/DEBIAN/SHIMX64.EFI    size=960080
/EFI/DEBIAN/GRUBX64.EFI    size=2688448
/EFI/DEBIAN/MMX64.EFI      size=850176
/EFI/DEBIAN/FBX64.EFI      size=87376
/EFI/BOOT/BOOTX64.EFI      size=2688448
```

## The diagnosis

Let's recap our findings:

- The primary GPT (first 33 sectors): **unreadable**, replaced on read by system log content dated the afternoon of December 12th
- The backup GPT: **perfect**
- The 4 ZFS labels: **perfect**, uberblocks up to December 12th 22:55
- The ESP and its GRUB: **perfect**
- Reads are 100% deterministic: two consecutive reads of the same sector return the same content

This profile is the signature of an **FTL** (*Flash Translation Layer*) bug: the SSD's internal table that maps logical sectors to flash pages.
Following some event (we'll get back to it), the mapping of sectors 0 through 40 points to a **stale physical page** containing logs instead of the MBR/GPT area.
Normally nothing is ever written over the partition table: it's the read that got redirected and blew the whole thing up.

{{< admonition type=info title="What is the FTL?" open=true >}}
The **FTL** (*Flash Translation Layer*) is the SSD's internal mapping table: it translates each logical sector to the physical page that contains it.
NAND can only be written by pages and erased by blocks, so the controller constantly moves data around and updates this table all the time.

Unfortunately, it's impossible to dump: it lives in the controller (in the NAND itself for this SSD).
Its state can only be **inferred** from the disk's behavior.
{{< /admonition >}}

## The repair

The hard part is done: the backup GPT contains everything we need.
`gdisk` knows exactly how to handle this case:

```text
$ sudo gdisk /dev/sda
Found invalid MBR and corrupt GPT. What do you want to do? (Using the
GPT MAY permit recovery of GPT data.)
 1 - Use current GPT
 2 - Create blank GPT
```

Answer `1`, then `w` and `y`.
gdisk regenerates the primary header and rewrites the entries from the backup.

Immediate verification:

```bash
$ lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL /dev/sda
NAME   SIZE TYPE FSTYPE     LABEL
sda    223.6G disk
├─sda1     1M part
├─sda2   512M part vfat       EFI
└─sda3 223.1G part zfs_member boot-pool
```

And on the ZFS side:

```text
$ zdb -l /dev/sda3
LABEL 0 ... name: 'boot-pool' ...
labels = 0 1 2 3
```

**All four labels are valid**, no more checksum errors.
The fact that the rewritten GPT reads back correctly also proves the SSD's write path works: the problem was indeed localized to reading that region.

## The root of the problem

Once the disk was repaired, I took a breather and went looking for the origin of the crash.
Just to be thorough, I ran a SMART scan on the disk:

```text
SMART overall-health self-assessment test result: PASSED
...
197 n/a  -- no reallocated sectors, no media errors
192 Unsafe_Shutdown_Count   100   100   000    -    96
231 SSD_Life_Left           087   087   000    -    87
```

- No media errors, no failing cells, 87% life remaining
- But **96 unsafe shutdowns** out of 649 cycles (my "can't be bothered" shutdowns)

And that's where the *fun* part begins.
It tuuurns out the SA400 is a **DRAM-less** SSD: its FTL is written directly into the NAND, with no protection against power cuts.
When power is lost at the wrong moment, the mapping rebuild can fail partially, and that's probably what happened on December 12th.

## Lessons learned

- **Kingston SSDs are crap** :)
- ZFS and the GPT are **redundant by design**: that's what allowed a two-command repair. Without the backup copy of the GPT I was dead ☠️☠️
- A boot SSD with no power-loss protection + a NAS that takes power cuts = bad combo
- **Mirror the boot-pool**: with a second SSD, an FTL bug becomes a non-event
- Export **the TrueNAS config** (`System → General → Manage Configuration`): it lives on the boot-pool, and it's the only truly irreplaceable thing on it
- My data pool `Storage_Pool_1` is on separate disks: it was never in danger

The SSD went back into the NAS and booted without a hitch, with the `boot-pool` automatically re-imported.

## References

- [1] [gdisk - Repairing GPT Disks](https://www.rodsbooks.com/gdisk/repairing.html)

- [2] [OpenZFS Documentation](https://openzfs.github.io/openzfs-docs/)

- [3] [ZDB manpage](https://openzfs.github.io/openzfs-docs/man/8/zdb.8.html)

- [4] [smartmontools](https://www.smartmontools.org/)

- [5] [TrueNAS Documentation](https://www.truenas.com/docs/)
