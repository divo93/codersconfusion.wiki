# Create SSD Partition
* Disk Management
* Create partition from the largest drive, by shrinking volume to require space needed for Linux (500 GB => 270GB (Linux), rest=> Windows)
Create bootable device with the linux uing rufus or anything (.iso file)
Plug in the drive
Restart the system and open boot options (press F10 or something) and select your drive (bootable device for new OS)
Go to the installation process
While going for partitioning, -
 in case of ubuntu => select somethng else
 in case of fedora =>  check your machine hard disk and select the Advanced Custom (Blivet-GUI) option to configure the storage. 
 create one partition /boot ext3/ext4
 create rest /

Start Installing.



