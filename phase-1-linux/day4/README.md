# Day 04 - Linux Storage, Disks, Mounting & Inode Exhaustion

## Concepts Practiced
- Inspected block devices (`lsblk`), filesystem space (`df -h`), inode allocation (`df -i`), and directory sizes (`du -sh`)
- Formatted a block device with `mkfs.ext4`, retrieved its `UUID` via `blkid`, and mounted it to `/mnt/app-data`
- Simulated and diagnosed inode exhaustion (`100% IUse%` while `df -h` still showed free MBs)
- Diagnosed `umount: target is busy` using `lsof` / `fuser`

## Troubleshooting Takeaways
- **Disk full with free space:** Always check `df -i` when `df -h` shows free storage but writes fail with `No space left on device`.
- **Persistent mounts:** Always mount via `UUID=` in `/etc/fstab` rather than `/dev/sdX` device names, and test with `sudo mount -a` before rebooting so a typo never bricks server boot.
