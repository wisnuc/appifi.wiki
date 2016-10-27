# Udevadm's infor for btrfs & ext4

+ Explaination

  Check the differences between btrfs & ext4 when the disk is formatted with using each of them.

+ Procedure

  ps: Name disk as `sdb`, and whole path is `/dev/sdb`

  1. zero `sdb` -> udevadm info `sdb` -> btrfs `sdb` -> udevadm info `sdb` -> fdisk `sdb` -> mkfs.ext4 `sdb1` -> udevadm info `sdb1` -> mkfs.ext4 `sdb` -> udevadm info `sdb`

  2. zero `sdb` -> udevadm info `sdb` -> fdisk `sdb` -> mkfs.ext4 `sdb1` -> udevadm info `sdb1` -> mkfs.ext4 `sdb` -> udevadm info `sdb` -> btrfs `sdb` -> udevadm info `sdb`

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

    5. use fdisk to partition `sdb` with dos partition table

      ```
      fdisk /dev/sdb
      n enter enter enter enter w
      mkfs.ext4 /dev/sdb1
      ```

    6. check `sdb`'s infor

      `udevadm info /dev/sdb`








