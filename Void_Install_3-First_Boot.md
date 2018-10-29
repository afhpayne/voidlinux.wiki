**Void first boot**  

**Setup NetworkManager init**  
+ disable:
```
sudo rm -fr /var/service/dhcpcd
sudo rm -fr /var/service/wpa_supplicant
```
+ enable:
```
sudo ln -s /etc/sv/NetworkManager /var/service
sudo ln -s /etc/sv/dbus /var/service
```

**network time**  
```
ln -s /etc/sv/isc-ntpd/ /var/service/
vim /etc/ntp.conf
```

**thermald**  
```
ln -s /etc/sv/thermald /var/service/
```

**Add user:**  
```
useradd -m -s /bin/bash -U -G wheel,users,audio,video,cdrom,input,network user_name
passwd user_name
visudo:
    uncomment wheel

reboot
```

**nmtui to get wifi**  

**upower (for laptops)**  
```
xbps-install -S upower
ln -s /etc/sv/pulseaudio /var/service/
```

**install wm or de**  

**set xinitrc**  

**startx**
