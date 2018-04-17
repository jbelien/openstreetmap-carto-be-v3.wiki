# Install a tileserver on Ubuntu 16.04

**The purpose to this server is to streaming pre-rendered tiles.**

## Requirements

* Server with at least 4Go RAM
* Ubuntu 16.04 (obviously)

## Update operating system

Just to be sure everything is up to date :

    sudo apt-get update
    sudo apt-get dist-upgrade

And restart your server :

    sudo reboot

## Mount external drives

For https://tile.osm.be/ case, I use external drives to host the tiles. You can probably skip this step !

1. List devices :

        sudo fdisk -l /dev/sd*

2. Create new partition :

        sudo parted /dev/sdb

    And run following commands :

        mktable gpt
        mkpart primary ext4 512 100%
        quit

3. Create *ext4* filesystem :

        sudo mkfs.ext4 /dev/sdb1

4. Mount new drive :

        sudo mkdir /mnt/osmbe
        sudo mount /dev/sdb1 /mnt/osmbe/

5. Check if everything is good :

        sudo fdisk -l /dev/sd*

6. Get drive UUID :

        sudo blkid

7. Add the new drive to `/etc/fstab` by adding following line :

    >     UUID=##### /mnt/osmbe ext4 nofail 0 0


