on Ubuntu 16.04, btrfs-progs version is 4.4.

The following table lists valid btrfs profiles.

```
┌────────┬────────────────────────────────────┬─────────────────┐
│Profile │ Redundancy                         │ Min/max devices │
│        ├──────────────┬────────┬────────────┤                 │
│        │    Copies    │ Parity │  Striping  │                 │
├────────┼──────────────┼────────┼────────────┼─────────────────┤
│single  │      1       │        │            │      1/any      │
├────────┼──────────────┼────────┼────────────┼─────────────────┤
│  DUP   │ 2 / 1 device │        │            │ 1/1 (see note)  │
├────────┼──────────────┼────────┼────────────┼─────────────────┤
│ RAID0  │              │        │   1 to N   │      2/any      │
├────────┼──────────────┼────────┼────────────┼─────────────────┤
│ RAID1  │      2       │        │            │      2/any      │
├────────┼──────────────┼────────┼────────────┼─────────────────┤
│RAID10  │      2       │        │   1 to N   │      4/any      │
├────────┼──────────────┼────────┼────────────┼─────────────────┤
│ RAID5  │      1       │   1    │ 2 to N - 1 │      2/any      │
├────────┼──────────────┼────────┼────────────┼─────────────────┤
│ RAID6  │      1       │   2    │ 3 to N - 2 │      3/any      │
└────────┴──────────────┴────────┴────────────┴─────────────────┘
```

By default, for 1 drive, `mkfs.btrfs` use DUP and single mode for metadata and data respectively.
```
xenial@xenial:~$ sudo mkfs.btrfs /dev/sdb -f
btrfs-progs v4.4
See http://btrfs.wiki.kernel.org for more information.

Label:              (null)
UUID:               93fd18e3-ba66-43d1-8940-81c32f81a81c
Node size:          16384
Sector size:        4096
Filesystem size:    40.00GiB
Block group profiles:
  Data:             single            8.00MiB
  Metadata:         DUP               1.01GiB
  System:           DUP              12.00MiB
SSD detected:       no
Incompat features:  extref, skinny-metadata
Number of devices:  1
Devices:
   ID        SIZE  PATH
    1    40.00GiB  /dev/sdb
```

and for 2 drivers, raid0 for data and raid1 for metadata/system.
```
sudo mkfs.btrfs /dev/sdb /dev/sdc -f
btrfs-progs v4.4
See http://btrfs.wiki.kernel.org for more information.

Label:              (null)
UUID:               f8ac9f67-efe2-4a50-9cac-14f34c8f883d
Node size:          16384
Sector size:        4096
Filesystem size:    80.00GiB
Block group profiles:
  Data:             RAID0             2.01GiB
  Metadata:         RAID1             1.01GiB
  System:           RAID1            12.00MiB
SSD detected:       no
Incompat features:  extref, skinny-metadata
Number of devices:  2
Devices:
   ID        SIZE  PATH
    1    40.00GiB  /dev/sdb
    2    40.00GiB  /dev/sdc
```