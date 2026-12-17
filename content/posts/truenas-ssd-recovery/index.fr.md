---
title: "Post-mortem : réparer un SSD capricieux"
type: "posts"
author: WildPasta
published: 2026-12-17
description: "Investigation d'un SSD TrueNAS dont la table GPT a été corrompue par la FTL"
draft: false
categories: ["homelab"]
tags: ["truenas", "zfs", "ssd"]
---

## Intro

Un beau matin, mon TrueNAS refusait de démarrer avec le message suivant : `no boot disk detected or disk failure`.
Après avoir frôlé l'AVC, je vérifie les câbles SATA : tous en bon état et bien branché.
La tachycardie reprend 🥶.

Je sors donc le SSD de boot (un vieux Kingston, on en reparle en conclusion...) du NAS et je le branche en USB sur mon PC pour l'inspecter.

## Branchement du disque

Le kernel voit bien le disque :

```bash
$ lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL,SERIAL /dev/sda
NAME   SIZE TYPE FSTYPE     MOUNTPOINT MODEL                 SERIAL
sda  223.6G disk zfs_member            KINGSTON SA400S37240G 50026B7380C98822
```

Première anomalie : **aucune partition**.
Pas de `sda1`, `sda2`, `sda3`, rien.
Et pourtant, `udev` a détecté une signature ZFS directement sur le disque :

```text
$ udevadm info -q property -n /dev/sda | grep -E 'ID_FS|ID_MODEL'
ID_MODEL=KINGSTON_SA400S37240G
ID_FS_LABEL=boot-pool
ID_FS_TYPE=zfs_member
ID_FS_VERSION=5000
ID_FS_UUID=5987867654672032239
```

Le pool ZFS s'appelle bien `boot-pool` : c'est mon disque de boot TrueNAS.
Mais le kernel n'arrive pas à lire la table de partitions, d'où le message d'erreur au démarrage.

{{< admonition type=tip title="Analyser un disque sans être root" open=false >}}
Pour lire les secteurs bruts du disque sans avoir à utiliser sudo ensuite :

```bash
sudo setfacl -m u:wildpasta:r /dev/sda
```

Ça donne un accès **en lecture seule** au périphérique bloc : on peut dumper et analyser, mais écrire devient impossible.
{{< /admonition >}}

## Des logs système où ça ??

Sur un disque avec une GPT saine, les premiers secteurs contiennent le **protective MBR**, le header GPT et ses entrées.

{{< admonition type=info title="Le protective MBR" open=true >}}
Le protective MBR est un *faux* MBR qui **annonce** en réalité la GPT.
Certains outils analysent uniquement le MBR et pas la GPT (qui est plus récent).
Cette partition de protection indique donc qu'il ne faut pas formater le début du disque sur lequel se trouve la GPT.
{{< /admonition >}}

Regardons ce qu'on y trouve réellement :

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

Du **journal système de TrueNAS** (les logs de `nscd`, du CRON, et même un appel `midclt` au middleware) à la place de la table de partitions.
En temps normal rien ne fait d'écritures brutes dans les premiers secteurs d'un disque partitionné.

## Fast Forward vers la fin du disque

Une GPT a toujours une copie de secours en fin de disque.
On va demander à Claude d'aller nous la chercher :

{{< admonition type=info title="Parser GPT en python" open=true >}}

```python
import struct, zlib

f = open('/dev/sda', 'rb')
f.seek(0, 2); SECT = f.tell() // 512          # nb total de secteurs

# --- header GPT de secours (dernier secteur) ---
f.seek((SECT - 1) * 512)
hdr = f.read(512)
assert hdr[:8] == b'EFI PART'
crc_stored = struct.unpack('<I', hdr[16:20])[0]
crc_calc   = zlib.crc32(hdr[:16] + b'\x00'*4 + hdr[20:92]) & 0xffffffff
print('header CRC ok:', crc_stored == crc_calc)

entries_lba, nentries, esize, ecrc = struct.unpack('<QIII', hdr[72:92])

# --- entrées de partition ---
f.seek(entries_lba * 512)
ent = f.read(nentries * esize)
print('entries CRC ok:', (zlib.crc32(ent) & 0xffffffff) == ecrc)

for i in range(nentries):
    e = ent[i*esize:(i+1)*esize]
    if e[:16] == b'\x00'*16:      # entrée vide
        continue
    first, last = struct.unpack('<QQ', e[32:48])
    name = e[56:128].decode('utf-16-le').rstrip('\x00')
    print(f"p{i+1}: LBA {first}..{last}  type={e[:16].hex()}  name={name!r}")
```

{{< /admonition >}}

La **GPT de secours est intacte** et ses CRC sont valides.
Elle donne même le layout d'origine :

```text
p1: LBA 4096..6143       1 MiB   (48616821-4964-6f6e-744e-656564454649)
p2: LBA 6144..1054719    512 MiB (C12A7328-F81F-11D2-BA4B-00A0C93EC93B)
p3: LBA 1054720..468862094       (6A898CC3-1DD2-11B2-99A6-080020736631)
```

{{< admonition type=tip title="Hah!IdontNeedEFI" open=true >}}
Le type de la première partition se lit en ASCII : `Hah!IdontNeedEFI`.
C'est la signature de TrueNAS : une petite partition de 1 MiB où GRUB stocke son `core.img` pour le boot BIOS, justement parce qu'on « n'a pas besoin d'EFI ».
Les deux autres types sont classiques : **ESP** pour `p2` et **Solaris ZFS** pour `p3`.
{{< /admonition >}}

Donc la table de partitions existait bien : seule la version originale utilisée au démarrage est devenue illisible.

## L'ESP est intacte aussi

L'**ESP** (*EFI System Partition*) est une petite partition FAT32 qui héberge les payload de boot : c'est là que le firmware UEFI cherche `shimx64.efi` puis `grubx64.efi` pour démarrer le système.

Comme le kernel ne voyait aucune partition (pas de `/dev/sda2` à monter), j'ai utilisé un parser FAT32 en Python directement sur les secteurs bruts de `/dev/sda`.
C'était suffisant pour lister les fichiers et confirmer que GRUB était intact.

{{< admonition type=tip title="Parser FAT32 en Python" open=true >}}

```python
import struct

f = open('/dev/sda', 'rb')
BASE = 6144 * 512                    # p2 (ESP) : LBA 6144..1054719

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

def fatent(n):                       # entrée suivante de la chaîne de clusters
    f.seek(FATBASE + n*4)
    return struct.unpack('<I', f.read(4))[0] & 0x0fffffff

def clus(c):                         # lecture d'un cluster
    f.seek(DATABASE + (c-2)*spc*bps)
    return f.read(spc*bps)

def entries(c):                      # entrées 8.3 d'un répertoire
    out = []
    while 2 <= c < 0x0ffffff8:
        d = clus(c)
        for i in range(0, len(d), 32):
            e = d[i:i+32]
            if e[0] == 0x00: break
            if e[0] == 0xE5 or e[11] & 0x3F == 0x0F:   # supprimé / LFN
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

En parsant la FAT32 de la partition EFI, on retrouve toute la chaîne de boot :

```text
/EFI/DEBIAN/SHIMX64.EFI    size=960080
/EFI/DEBIAN/GRUBX64.EFI    size=2688448
/EFI/DEBIAN/MMX64.EFI      size=850176
/EFI/DEBIAN/FBX64.EFI      size=87376
/EFI/BOOT/BOOTX64.EFI      size=2688448
```

## Le diagnostic

Récapitulons nos trouvailles :

- La GPT primaire (33 premiers secteurs) : **illisible**, remplacé à la lecture par du contenu de journal système daté de l'après-midi du 12 décembre
- La GPT de secours : **parfait**
- Les 4 labels ZFS : **parfaits**, uberblocks jusqu'au 12 décembre 22:55
- L'ESP et son GRUB : **parfaits**
- Les lectures sont 100% déterministes : deux lectures successives du même secteur donnent le même contenu

Ce profil, c'est la signature d'un bug de **FTL** (*Flash Translation Layer*) : la table interne du SSD qui fait la correspondance entre secteurs logiques et pages flash.
Suite à un événement (on y reviendra), le mapping des secteurs 0 à 40 pointe vers une **vieille page physique** contenant du log au lieu de la zone MBR/GPT.
Normalement rien n'est jamais écrit par-dessus la table de partitions : c'est la lecture qui a été redirigée et qui a tout foutu en l'air.

{{< admonition type=info title="C'est quoi la FTL ?" open=true >}}
La **FTL** (*Flash Translation Layer*) est la table de correspondance interne du SSD : elle traduit chaque secteur logique vers la page physique qui le contient.
Le NAND ne s'écrit que par pages et s'efface par blocs, donc le contrôleur déplace constamment les données et met à jour cette table en permanence.

Malheureuseument il est impossible de la dumper : elle vit dans le contrôleur (dans la NAND elle-même pour ce SSD).
Son état ne se **déduit** que du comportement du disque.
{{< /admonition >}}

## La réparation

Le plus dur est fait : la GPT de secours contient tout ce qu'il faut.
`gdisk` sait exactement gérer ce cas :

```text
$ sudo gdisk /dev/sda
Found invalid MBR and corrupt GPT. What do you want to do? (Using the
GPT MAY permit recovery of GPT data.)
 1 - Use current GPT
 2 - Create blank GPT
```

On répond `1`, puis `w` et `y`.
gdisk régénère le header primaire et réécrit les entrées depuis la sauvegarde.

Vérification immédiate :

```bash
$ lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL /dev/sda
NAME   SIZE TYPE FSTYPE     LABEL
sda    223.6G disk
├─sda1     1M part
├─sda2   512M part vfat       EFI
└─sda3 223.1G part zfs_member boot-pool
```

Et côté ZFS :

```text
$ zdb -l /dev/sda3
LABEL 0 ... name: 'boot-pool' ...
labels = 0 1 2 3
```

**Les quatre labels sont valides**, plus aucune erreur de checksum.
Le fait que la GPT réécrite soit relu correctement prouve aussi que le chemin d'écriture du SSD fonctionne : le problème était bien localisé à la lecture de cette zone.

## L'origine du problème

Une fois que le disque était réparé, j'ai soufflé un peu et cherché à trouver l'origine du crash.
Par acquis de conscience j'ai passé un scan SMART sur le disque :

```text
SMART overall-health self-assessment test result: PASSED
...
197 n/a  -- aucun secteur réalloué, aucune erreur média
192 Unsafe_Shutdown_Count   100   100   000    -    96
231 SSD_Life_Left           087   087   000    -    87
```

- Aucune erreur média, aucune cellule défaillante, 87% de vie restante
- Mais **96 arrêts sauvages** sur 649 cycles (mes arrêts "flemme")

Et c'est là que vient la partie *marrante*.
Il se trouuuve que le SA400 est un SSD **DRAM-less** : sa FTL est écrite dans la NAND directement, sans protection contre les coupures de courant.
Lors d'une perte d'alimentation au mauvais moment, la reconstruction du mapping peut échouer partiellement, et c'est probablement ce qui s'est passé le 12 décembre.

## Les leçons apprises

- **Les SSD Kingston sont à chier** :)
- Le ZFS et la GPT sont **redondants par conception** : c'est ce qui a permis une réparation en deux commandes. Sans la copie de secours de la GPT j'étais mort ☠️☠️
- Un SSD de boot sans protection contre les pertes d'alimentation + un NAS qui subit des coupures = mauvais combo
- **Mirrorer le boot-pool** : avec un second SSD, un bug de FTL serait un non-événement
- Exporter **la config TrueNAS** (`System → General → Manage Configuration`) : elle vit sur le boot-pool, et c'est la seule chose vraiment irremplaçable dessus
- Mon pool de données `Storage_Pool_1` est sur des disques séparés : il n'a jamais été en danger

Le SSD est reparti dans le NAS et a redémarré sans histoire avec le pool `boot-pool` réimporté automatiquement.

## References

- [1] [gdisk - Repairing GPT Disks](https://www.rodsbooks.com/gdisk/repairing.html)

- [2] [OpenZFS Documentation](https://openzfs.github.io/openzfs-docs/)

- [3] [ZDB manpage](https://openzfs.github.io/openzfs-docs/man/8/zdb.8.html)

- [4] [smartmontools](https://www.smartmontools.org/)

- [5] [TrueNAS Documentation](https://www.truenas.com/docs/)
