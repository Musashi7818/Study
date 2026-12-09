# Identifying disk:
First of than, we need to recognize the Physical Drivers that are assigned to a block device such as [[dev]]/sda, [[dev]]/nvme0n1 or [[dev]]/mmblk0. 
To identify these devices, use `lsblk` of `fdissk`:
```
$ fdisk -l
```
If your system is already partitioned, the result should be something like:
![fdisk](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fcdn.hashnode.com%2Fres%2Fhashnode%2Fimage%2Fupload%2Fv1615648421156%2FD1rONkNTC.png%3Fauto%3Dcompress%2Cformat%26format%3Dwebp&f=1&nofb=1&ipt=e964c9fc6fa5f0f76300632af7e23b437ead4e0a420867b4573825d72de13e0d)
The boot partition is defined with the _*_ under the boot column. In the example above, it is [[dev]]/sda1.
If your system isn't partitioned, you should only see the storage devices `/dev/sda` or `dev/sdb`, etc...
Results ending in `room`, `loop`or `airootfs` may be ignores. `mmcblk*` devices ending in `rpmb` and `boot1` can be ignored.
>[!Note:]
>If the disk does not show up, make sure the disk controller is not in RAID mode.

>[!tip]
>Chack that NVMe drives and Advanced Format hard disk drivers are using the optimal logical sector size before partitioning.

# Creating partitions:
Than, you can finally divide it into partitions, by using `fdisk` command again, but now, selecting the storage device that you want to partition:
```
$ fdisk /dev/the_disk_to_be_partitioned
```
After that, you can create any amount of partitions that you want, following the commands listed by pressing `m`.

Remember to name those partitions appropriately by pressing `t` and following the instructions.
There are some partitions that you will need:

| Mount point on the installed system | Partition                    | Partition type        | Suggested size                              |
| ----------------------------------- | ---------------------------- | --------------------- | ------------------------------------------- |
| [[boot]]                            | [[dev]]/efi_system_partition | [[ESP]]               | 1GiB                                        |
| [SWAP]                              | [[dev]]/swap_partition       | Linux swap            | At least 4 GiB                              |
| /                                   | [[dev]]/root_partition       | Linux x86-64 root (/) | Remainder of the device. At least 23-32 GiB |
# Formatting the partitions:
Once the partitions have been created, each newly created partition must be formatted with an appropriate [[Filesystem]]:

For example, to create an Ext4 file system on [[dev]]/root_partition, run:
```
$ mkfs.ext4 /dev/root_partition
```

If you created a partition for swap, initialize it with `mkswap`
```
$ mkswap /dev/swap_partition
```

If you created an [[ESP]] partition, format it to FAT 32 using `mkfs.fat`
```
$ mkfs.fat -F 32 /dev/efi_system_partition
```

And, before you had mounted the ESP, enable the swap partition with `swapon`:
```
$ swapon /dev/swap_partition
```
