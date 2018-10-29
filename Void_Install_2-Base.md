**boot uefi on gpt installer disk**

**SET TIME**

**encrypt and partition install drive:**  
[Part 1](https://github.com/afhpayne/voidlinux/wiki/Void_Install_1-Partition)  
Also see [Arch Wiki](https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system#LVM_on_LUKS)  

**install base system**  
```
xbps-install -S --repository=http://repo.voidlinux.eu/current -r /mnt
base-system  
lvm2  
cryptsetup  
grub-x86_64-efi  
```  
**install networking**  
```
dhclient  
inetutils-ifconfig  
NetworkManager  
network-manager-applet  
wireless_tools  
iw  
wpa_supplicant  
ntp  
```  	
**install system tools**  
```
ConsoleKit2  
dbus  
gnome-icon-theme  
adwaita-icon-theme  
gnome-keyring  
polkit  
sudo  
thermald  
usbutils  
xinit  
xmessage  
xorg  
xorg-server  
xorg-server-devel (for nvidia)
```  
**install vital apps**  
```
gvim  
xterm  
nano  
```

**install microcode**
```
intel-ucode
```

**omnibus:**  
```
xbps-install -S --repository=http://repo.voidlinux.eu/current -r /mnt base-system lvm2 cryptsetup grub-x86_64-efi dhclient inetutils-ifconfig NetworkManager network-manager-applet wireless_tools iw wpa_supplicant ntp ConsoleKit2 dbus gnome-icon-theme adwaita-icon-theme gnome-keyring polkit sudo thermald usbutils xinit xmessage xorg xorg-server xorg-server-devel gvim xterm nano intel-ucode
```

**configure microcode**  
    ```
    vim /etc/dracut.conf.d/intel_ucode.conf
    early_microcode=yes
    ```
    
**chroot into new system**  
    ```
    mkdir -p /mnt/dev  
    mkdir -p /mnt/proc  
    mkdir -p /mnt/sys  
    mount -t proc /proc /mnt/proc  
    mount --rbind /dev /mnt/dev  
    mount --rbind /sys /mnt/sys  
    chroot /mnt /bin/bash  
    ```
    
**setup new system**  
    ```
    passwd root  
    chown root:root /  
    chmod 755 /  
    ```
    
**hostname (e.g. void-sys)**  
    ```
    echo HOSTNAME > /etc/hostname
    ```

**hosts file**  
    ```
    vim /etc/hosts  
    127.0.1.1		HOSTNAME.localdomain		HOSTNAME
    ```
    
**locale**  
    ```
    vim /etc/default/libc-locales  
    uncomment en-utf8
    ```

**rc.conf**  
    ```
    vim /etc/rc.conf  
        # Set RTC to UTC or localtime  
	HARDWARECLOCK="UTC"  
	# Set timezone, availables timezones at /usr/share/zoneinfo  
	TIMEZONE="America/Los_Angeles"  
	# Keymap to load, see loadkeys(8)  
	KEYMAP="us"  
    ```

**setup networking**  
Also see [Void Wiki](https://wiki.voidlinux.eu/Network_Configuration)  
    ```
    vim /etc/polkit-1/rules.d/50-org.freedesktop.NetworkManager.rules
    ```
- add:  
    ```
    polkit.addRule(function(action, subject) {
      if (action.id.indexOf("org.freedesktop.NetworkManager.") == 0 && subject.isInGroup("network")) {
          return polkit.Result.YES;
      }
    });
    ```
    
**set machine-id**  
    ```
    dbus-uuidgen --ensure  
    cat /var/lib/dbus/machine-id
    ```
    
**setup fstab**  
    ```
    echo `blkid /dev/[devices] >> /etc/fstab
    ```

**dracut**  
    ```
    vim /etc/dracut.conf.d/hostonly.conf
    ```
- add:  
    ```
    hostonly=yes
    ```

**Grub**  
    ```
    mkdir -p /boot/grub
    grub-mkconfig -o /boot/grub/grub.cfg
    grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id="Void Linux [GRUB]" --recheck

    vim /etc/default/grub
    ```

- add to GRUB_CMDLINE_LINUX_DEFAULT="..."  
    ```
    rd.auto=1 cryptdevice=UUID=12345678-1234-1234-1234-123456789098:lvm
    ```
    
    (this object is the actual luks partition)  

- add:  
    ```
    GRUB_ENABLE_CRYPTODISK=y
    ```

**Configure**  
    ```
    xbps-reconfigure -f glibc-locales  
    ls /boot  
    xbps-reconfigure -f linux4.xx  
    ```