Add this line to `/etc/fstab` to mount a USB storage device (NAS/SMB) on the network e.g. in the wireless router:

`//10.0.0.1/T_Drive/roms/ /home/pi/RetroPie/roms cifs guest,nounix,noserverino,defaults,users,auto 0 0`

change ip/hostname and path accordingly. 

