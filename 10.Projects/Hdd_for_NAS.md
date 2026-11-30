# Linux — Disk Preparation for NAS

## 1. Identify the disk

```
lsblk -f
lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,MOUNTPOINTS
```

Identify the target disk by its size, model and serial number.

## 2. Unmount partitions

```
sudo umount /dev/sdX1
```

Repeat for every mounted partition on the target disk.

## 3. Create a partition table

**WARNING: The following operations destroy existing data. Verify the target disk before proceeding.**

```
sudo fdisk /dev/sdX
```

|Command|Action|
|---|---|
|`p`|Print partition table|
|`d`|Delete partition|
|`g`|Create GPT partition table|
|`n`|Create new partition|
|`w`|Write changes|
|`q`|Exit without saving|

For a single partition using the entire disk:

`g` → `n` → Enter → Enter → Enter → `w`

## 4. Create a filesystem

Choose ONE filesystem.

**Btrfs:**

```
sudo mkfs.btrfs -L NAS /dev/sdX1
```

if 
```
command not found 
```

```
sudo apt install btrfs-progs
```

**Ext4:**

```
sudo mkfs.ext4 -L NAS /dev/sdX1
```

## 5. Verify the result

```
lsblk -f
sudo blkid /dev/sdX1
```

## 6. Test the filesystem

```
sudo mkdir -p /mnt/nas
sudo mount /dev/sdX1 /mnt/nas
df -h /mnt/nas
sudo touch /mnt/nas/test.txt
ls -l /mnt/nas
sudo rm /mnt/nas/test.txt
```

## 7. Safely disconnect

```
sync
sudo umount /mnt/nas
```

## 8. Connect to Beryl NAS

- Connect the disk via USB.
    
- Enable Network Storage.
    
- Configure Samba sharing.
    
- Verify read/write permissions.
    

## 9. Test Samba access

```
smbclient //192.168.8.1/NAS -U alex
```

## Key principles

- Never assume the disk name.
    
- Always verify the target device.
    
- Unmount before formatting.
    
- GPT is a partition table.
    
- Btrfs and Ext4 are filesystems.
    
- Samba is a network file-sharing service.
    

#linux #storage #nas #samba #runbook