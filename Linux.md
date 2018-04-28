# General

## Startup

All mount element in /etc/fstab are mounted on startup (except those with noauto option).

## Logon

All commands in `~/.bash_profile` are executed at logon (in Ubuntu, use '~/.profile`)


# Files

## Show file

Show all: `more`

Show tail/head: `tail`  `head`

# Terminal

Default config file is ~/.bashrc

# Filesystem

## Mount

View mount points

`# df` or `# mount`

Mount

Step 1: Get UUID

Input  `sudo blkid /dev/sda1` 

Output `/dev/sda1: UUID="727cac18-044b-4504-87f1-a5aefa774bda" TYPE="ext3"` 


Step 2: Mount

`# sudo mount --uuid DEVICE_UUID -t TYPE -o OPTIONS DESTINATION_DIR`

Unmount

Grateful `# sudo umount DESTINATION_DIR -l`

Forceful `# sudo umount -f DESTINATION_DIR `