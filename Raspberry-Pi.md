# General update
```
$ sudo apt-get update
$ sudo apt-get upgrade
```

# Networking set-up
## Assign local network name (mDNS)
Avahi daemon is installed by default, if not:
```
$ sudo apt-get install avahi-daemon
```
Edit hostname, replacing `raspberry` with your chosen `newhostname`:
```
$ sudo nano /etc/hosts
```
and
```
$ sudo nano /etc/hostname
```

## Enable SSH and VNC
```
$ sudo raspi-config
```
Navigate to `Interfacing Options > SSH/VNC`

## Disable screen saver (untested)
```
$ sudo nano /etc/lightdm/lightdm.conf
```
Add the following lines to the [SeatDefaults] section:
```
# don't sleep the screen
xserver-command=X -s 0 dpms
```