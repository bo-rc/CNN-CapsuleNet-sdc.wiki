# Backing up
## Unix terminal 1
```bash
df -h # get the device path of the sd card
sudo umount /dev/sdc1
sudo umount /dev/sdc2
sudo dd if=/dev/sdc | gzip > ./rpichevy-image.gz
```

## Unix terminal 2
```bash
sudo watch kill -USR1 $(pgrep ^dd)
```
* Unix terminal 1 will show progress indicators.

After 100% done, run:
```bash
sync
```
* to flash any cache to the SD card.

You can not remove the SD card safely.

# Restoring
```bash
gzip -dc ./rpichevy-image.gz | sudo dd of=/dev/sdx
```