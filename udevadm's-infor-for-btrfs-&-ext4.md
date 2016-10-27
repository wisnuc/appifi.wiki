# Udevadm's infor for btrfs & ext4

+ Explaination

  Check the differences between btrfs & ext4 when the disk is formatted with using each of them.

+ Procedure

  ps: Name disk as `sdb`, and the whole path is `/dev/sdb`

  1. zero `sdb` --> udevadm info `sdb` --> btrfs `sdb` --> udevadm info `sdb` --> fdisk `sdb` --> mkfs.ext4 `sdb1` -> udevadm info `sdb` --> mkfs.ext4 `sdb` -> udevadm info `sdb`

  2. zero `sdb` --> udevadm info `sdb` --> fdisk `sdb` --> mkfs.ext4 `sdb1` --> udevadm info `sdb` --> mkfs.ext4 `sdb` --> udevadm info `sdb` --> btrfs `sdb` --> udevadm info `sdb`

  - Procedure 1

    1. zero disk `sdb`

      `dd if=/dev/zero of=/dev/sdb bs=40960`

    2. check `sdb`'s infor

      `udevadm info /dev/sdb`

        ```
        P: /devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        N: sdb
        S: disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        E: DEVLINKS=/dev/disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        E: DEVNAME=/dev/sdb
        E: DEVPATH=/devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        E: DEVTYPE=disk
        E: ID_BUS=scsi
        E: ID_MODEL=VMware_Virtual_S
        E: ID_MODEL_ENC=VMware\x20Virtual\x20S
        E: ID_PATH=pci-0000:00:10.0-scsi-0:0:1:0
        E: ID_PATH_TAG=pci-0000_00_10_0-scsi-0_0_1_0
        E: ID_REVISION=1.0
        E: ID_SCSI=1
        E: ID_TYPE=disk
        E: ID_VENDOR=VMware_
        E: ID_VENDOR_ENC=VMware\x2c\x20
        E: MAJOR=8
        E: MINOR=16
        E: SUBSYSTEM=block
        E: TAGS=:systemd:
        E: USEC_INITIALIZED=2522840
        ```

    3. use btrfs to format `sdb`

      `mkfs.btrfs -m single -d single /dev/sdb`

    4. check `sdb`'s infor

      `udevadm info /dev/sdb`

        ```
        P: /devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        N: sdb
        S: disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        S: disk/by-uuid/02f8c840-9d43-4803-a01a-db250a8f98a4
        E: DEVLINKS=/dev/disk/by-uuid/02f8c840-9d43-4803-a01a-db250a8f98a4 /dev/disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        E: DEVNAME=/dev/sdb
        E: DEVPATH=/devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        E: DEVTYPE=disk
        E: ID_BTRFS_READY=1
        E: ID_BUS=scsi
        E: ID_FS_TYPE=btrfs
        E: ID_FS_USAGE=filesystem
        E: ID_FS_UUID=02f8c840-9d43-4803-a01a-db250a8f98a4
        E: ID_FS_UUID_ENC=02f8c840-9d43-4803-a01a-db250a8f98a4
        E: ID_FS_UUID_SUB=6e96afa9-b906-4c8f-937d-fb0189236007
        E: ID_FS_UUID_SUB_ENC=6e96afa9-b906-4c8f-937d-fb0189236007
        E: ID_MODEL=VMware_Virtual_S
        E: ID_MODEL_ENC=VMware\x20Virtual\x20S
        E: ID_PATH=pci-0000:00:10.0-scsi-0:0:1:0
        E: ID_PATH_TAG=pci-0000_00_10_0-scsi-0_0_1_0
        E: ID_REVISION=1.0
        E: ID_SCSI=1
        E: ID_TYPE=disk
        E: ID_VENDOR=VMware_
        E: ID_VENDOR_ENC=VMware\x2c\x20
        E: MAJOR=8
        E: MINOR=16
        E: SUBSYSTEM=block
        E: TAGS=:systemd:
        E: USEC_INITIALIZED=2522840
        ```

    5. partition `sdb` with dos partition table & format `sdb1` with ext4

      ```
      fdisk /dev/sdb
      n enter enter enter enter enter w enter
      mkfs.ext4 /dev/sdb1
      ```

    6. check `sdb`'s infor

      `udevadm info /dev/sdb`

        ```
        P: /devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        N: sdb
        S: disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        S: disk/by-uuid/02f8c840-9d43-4803-a01a-db250a8f98a4
        E: DEVLINKS=/dev/disk/by-uuid/02f8c840-9d43-4803-a01a-db250a8f98a4 /dev/disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        E: DEVNAME=/dev/sdb
        E: DEVPATH=/devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        E: DEVTYPE=disk
        E: ID_BTRFS_READY=1
        E: ID_BUS=scsi
        E: ID_FS_TYPE=btrfs
        E: ID_FS_USAGE=filesystem
        E: ID_FS_UUID=02f8c840-9d43-4803-a01a-db250a8f98a4
        E: ID_FS_UUID_ENC=02f8c840-9d43-4803-a01a-db250a8f98a4
        E: ID_FS_UUID_SUB=6e96afa9-b906-4c8f-937d-fb0189236007
        E: ID_FS_UUID_SUB_ENC=6e96afa9-b906-4c8f-937d-fb0189236007
        E: ID_MODEL=VMware_Virtual_S
        E: ID_MODEL_ENC=VMware\x20Virtual\x20S
        E: ID_PART_TABLE_TYPE=dos
        E: ID_PART_TABLE_UUID=5d3914d4
        E: ID_PATH=pci-0000:00:10.0-scsi-0:0:1:0
        E: ID_PATH_TAG=pci-0000_00_10_0-scsi-0_0_1_0
        E: ID_REVISION=1.0
        E: ID_SCSI=1
        E: ID_TYPE=disk
        E: ID_VENDOR=VMware_
        E: ID_VENDOR_ENC=VMware\x2c\x20
        E: MAJOR=8
        E: MINOR=16
        E: SUBSYSTEM=block
        E: TAGS=:systemd:
        E: USEC_INITIALIZED=2522840
        ```

    7. format `sdb` with ext4

      `mkfs.ext4 /dev/sdb`

    8. check `sdb`'s infor

      `udevadm info /dev/sdb`

        ```
        P: /devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        N: sdb
        S: disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        S: disk/by-uuid/b1091706-b40b-4240-9646-1556e4d5d3cd
        E: DEVLINKS=/dev/disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0 /dev/disk/by-uuid/b1091706-b40b-4240-9646-1556e4d5d3cd
        E: DEVNAME=/dev/sdb
        E: DEVPATH=/devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        E: DEVTYPE=disk
        E: ID_BUS=scsi
        E: ID_FS_TYPE=ext4
        E: ID_FS_USAGE=filesystem
        E: ID_FS_UUID=b1091706-b40b-4240-9646-1556e4d5d3cd
        E: ID_FS_UUID_ENC=b1091706-b40b-4240-9646-1556e4d5d3cd
        E: ID_FS_VERSION=1.0
        E: ID_MODEL=VMware_Virtual_S
        E: ID_MODEL_ENC=VMware\x20Virtual\x20S
        E: ID_PATH=pci-0000:00:10.0-scsi-0:0:1:0
        E: ID_PATH_TAG=pci-0000_00_10_0-scsi-0_0_1_0
        E: ID_REVISION=1.0
        E: ID_SCSI=1
        E: ID_TYPE=disk
        E: ID_VENDOR=VMware_
        E: ID_VENDOR_ENC=VMware\x2c\x20
        E: MAJOR=8
        E: MINOR=16
        E: SUBSYSTEM=block
        E: TAGS=:systemd:
        E: USEC_INITIALIZED=2522840
        ```

  - Procedure 2

    1. zero disk `sdb`

      `dd if=/dev/zero of=/dev/sdb bs=40960`

    2. check `sdb`'s infor

      `udevadm info /dev/sdb`

        ```
        P: /devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        N: sdb
        S: disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        E: DEVLINKS=/dev/disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        E: DEVNAME=/dev/sdb
        E: DEVPATH=/devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        E: DEVTYPE=disk
        E: ID_BUS=scsi
        E: ID_MODEL=VMware_Virtual_S
        E: ID_MODEL_ENC=VMware\x20Virtual\x20S
        E: ID_PATH=pci-0000:00:10.0-scsi-0:0:1:0
        E: ID_PATH_TAG=pci-0000_00_10_0-scsi-0_0_1_0
        E: ID_REVISION=1.0
        E: ID_SCSI=1
        E: ID_TYPE=disk
        E: ID_VENDOR=VMware_
        E: ID_VENDOR_ENC=VMware\x2c\x20
        E: MAJOR=8
        E: MINOR=16
        E: SUBSYSTEM=block
        E: TAGS=:systemd:
        E: USEC_INITIALIZED=2522840
        ```

    3. partition `sdb` with dos partition table & format `sdb1` with ext4

      ```
      fdisk /dev/sdb
      n enter enter enter enter enter w enter
      mkfs.ext4 /dev/sdb1
      ```

    4. check `sdb`'s infor

      `udevadm info /dev/sdb`

        ```
        P: /devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        N: sdb
        S: disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        E: DEVLINKS=/dev/disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        E: DEVNAME=/dev/sdb
        E: DEVPATH=/devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        E: DEVTYPE=disk
        E: ID_BUS=scsi
        E: ID_MODEL=VMware_Virtual_S
        E: ID_MODEL_ENC=VMware\x20Virtual\x20S
        E: ID_PART_TABLE_TYPE=dos
        E: ID_PART_TABLE_UUID=509f6fe3
        E: ID_PATH=pci-0000:00:10.0-scsi-0:0:1:0
        E: ID_PATH_TAG=pci-0000_00_10_0-scsi-0_0_1_0
        E: ID_REVISION=1.0
        E: ID_SCSI=1
        E: ID_TYPE=disk
        E: ID_VENDOR=VMware_
        E: ID_VENDOR_ENC=VMware\x2c\x20
        E: MAJOR=8
        E: MINOR=16
        E: SUBSYSTEM=block
        E: TAGS=:systemd:
        E: USEC_INITIALIZED=2522840
        ```

    5. format `sdb` with ext4

      ```
      mkfs.ext4 /dev/sdb
      y enter
      ```

    6. check `sdb`'s infor

      `udevadm info /dev/sdb`

        ```
        P: /devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        N: sdb
        S: disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        S: disk/by-uuid/98ed21ea-6512-47a7-91cd-a3b314189bec
        E: DEVLINKS=/dev/disk/by-uuid/98ed21ea-6512-47a7-91cd-a3b314189bec /dev/disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        E: DEVNAME=/dev/sdb
        E: DEVPATH=/devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        E: DEVTYPE=disk
        E: ID_BUS=scsi
        E: ID_FS_TYPE=ext4
        E: ID_FS_USAGE=filesystem
        E: ID_FS_UUID=98ed21ea-6512-47a7-91cd-a3b314189bec
        E: ID_FS_UUID_ENC=98ed21ea-6512-47a7-91cd-a3b314189bec
        E: ID_FS_VERSION=1.0
        E: ID_MODEL=VMware_Virtual_S
        E: ID_MODEL_ENC=VMware\x20Virtual\x20S
        E: ID_PATH=pci-0000:00:10.0-scsi-0:0:1:0
        E: ID_PATH_TAG=pci-0000_00_10_0-scsi-0_0_1_0
        E: ID_REVISION=1.0
        E: ID_SCSI=1
        E: ID_TYPE=disk
        E: ID_VENDOR=VMware_
        E: ID_VENDOR_ENC=VMware\x2c\x20
        E: MAJOR=8
        E: MINOR=16
        E: SUBSYSTEM=block
        E: TAGS=:systemd:
        E: USEC_INITIALIZED=2522840
        ```

    7. use btrfs to format `sdb`

      `mkfs.btrfs -f -m single -d single /dev/sdb`

    8. check `sdb`'s infor

      `udevadm info /dev/sdb`

        ```
        P: /devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        N: sdb
        S: disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0
        S: disk/by-uuid/e697d974-6959-4e5c-a9ab-353e56d5f87c
        E: DEVLINKS=/dev/disk/by-path/pci-0000:00:10.0-scsi-0:0:1:0 /dev/disk/by-uuid/e697d974-6959-4e5c-a9ab-353e56d5f87c
        E: DEVNAME=/dev/sdb
        E: DEVPATH=/devices/pci0000:00/0000:00:10.0/host2/target2:0:1/2:0:1:0/block/sdb
        E: DEVTYPE=disk
        E: ID_BTRFS_READY=1
        E: ID_BUS=scsi
        E: ID_FS_TYPE=btrfs
        E: ID_FS_USAGE=filesystem
        E: ID_FS_UUID=e697d974-6959-4e5c-a9ab-353e56d5f87c
        E: ID_FS_UUID_ENC=e697d974-6959-4e5c-a9ab-353e56d5f87c
        E: ID_FS_UUID_SUB=1ef03a42-0029-44ab-a602-b1202a282df0
        E: ID_FS_UUID_SUB_ENC=1ef03a42-0029-44ab-a602-b1202a282df0
        E: ID_MODEL=VMware_Virtual_S
        E: ID_MODEL_ENC=VMware\x20Virtual\x20S
        E: ID_PATH=pci-0000:00:10.0-scsi-0:0:1:0
        E: ID_PATH_TAG=pci-0000_00_10_0-scsi-0_0_1_0
        E: ID_REVISION=1.0
        E: ID_SCSI=1
        E: ID_TYPE=disk
        E: ID_VENDOR=VMware_
        E: ID_VENDOR_ENC=VMware\x2c\x20
        E: MAJOR=8
        E: MINOR=16
        E: SUBSYSTEM=block
        E: TAGS=:systemd:
        E: USEC_INITIALIZED=2522840
        ```

