# Debian_11_to_12_Upgrade / Proxmox


### Upgrade Proxmox ###

## update to lastest version ##
apt update
apt dist-upgrade 

## run check before update ##
pve7to8

## update Debian base Repositories ##
sed -i 's/bullseye/bookworm/g' /etc/apt/sources.list

## replace Proxmox Repository ##
nano /etc/apt/sources.list.d/pve-enterprise.list

deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription

## update to Proxmox 8 ##
apt update && apt dist-upgrade -y

######################################################################################

# Debian_11_to_12_Upgrade normal

### Upgrade Debian 11 ###

# check if packages a "hold back" , if yes, see another docu

apt update
sudo apt-mark showhold

## update to lastest version ##
apt update
apt full-upgrade -y
shutdown -r now

## update Debian base Repositories ##
cat /etc/apt/sources.list
cp /etc/apt/sources.list /etc/apt/sources.list.bak
sed -i 's/bullseye/bookworm/gc' /etc/apt/sources.list
cat /etc/apt/sources.list
apt update | grep -i bullseye

## check again, if other sources exist while "apt update"
apt update

## update to Debian 12 ##
apt update && apt full-upgrade -y
shutdown -r now

cat /etc/debian_version
add non-free non-free-firmware in /etc/apt/sources.list
apt update && apt full-upgrade -y

######################################################################################

example sources list in a fresh installed bookworm

micha@debianfreshinstall:~$ cat /etc/apt/sources.list
#deb cdrom:[Debian GNU/Linux 12.2.0 _Bookworm_ - Official amd64 NETINST with firmware 20231007-10:28]/ bookworm main non-free-firmware

deb http://debian.inf.tu-dresden.de/debian/ bookworm main contrib non-free non-free-firmware
deb-src http://debian.inf.tu-dresden.de/debian/ bookworm main contrib non-free non-free-firmware

deb http://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
deb-src http://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware

# bookworm-updates, to get updates before a point release is made;
# see https://www.debian.org/doc/manuals/debian-reference/ch02.en.html#_updates_and_backports
deb http://debian.inf.tu-dresden.de/debian/ bookworm-updates main contrib non-free non-free-firmware
deb-src http://debian.inf.tu-dresden.de/debian/ bookworm-updates main contrib non-free non-free-firmware

# This system was installed using small removable media
# (e.g. netinst, live or single CD). The matching "deb cdrom"
# entries were disabled at the end of the installation process.
# For information about how to configure apt package sources,
# see the sources.list(5) manual.
micha@debianfreshinstall:~$ 
