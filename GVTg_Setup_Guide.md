# Introduction #

Intel® Graphics Virtualization Technology GVT-g is a full GPU virtualization solution with mediated pass-through support starting from 4th Generation Intel Core processors with Intel Graphics processors (Broadwell).  

A virtual GPU instance is maintained for each virtual machine, with performance-critical resources directly assigned. Running a native graphics driver inside a VM(without hypervisor intervention in performance critical paths) optimizes resources among the performance, feature, and sharing capabilities.  

KVM is currently upstreamed on Intel Processor Graphics(a.k.a. KVMGT) based on VFIO framework.

# Environment Setup #

Below is the upstream work focus is KVMGT with VFIO. Below the description of environment setup of KVMGT with VFIO.

## Build KVMGT from source ##


>  gvt kernel tip: https://github.com/01org/gvt-linux.git "gvt-staging" branch 

>  QEMU: git://git.qemu.org/qemu.git 

Modify /etc/initramfs-tools/modules, like below:

> kvmgt  
> vfio-iommu-type1  
> vfio-mdev

Build Kernel:

> git clone https://github.com/01org/gvt-linux.git

> cd gvt-linux  

Make sure to enable **CONFIG_DRM_I915_GVT** and **CONFIG_DRM_I915_GVT_KVMGT**, which depends on **CONFIG_VFIO_MDEV** and **CONFIG_VFIO_MDEV_DEVICE**.

> make -j8 && make modules_install  

For Legacy environment:
> cp arch/x86/boot/bzImage /boot/vgt/dom0-vgt  

> mkinitramfs -o /boot/vgt/initrd-vgt.img -v 4.9.0-rc4+

For UEFI environment:
> cp arch/x86_64/boot/bzImage /boot/efi/EFI/ubuntu/dom0-vgt-4.9.0-rc4+   

> mkinitramfs -o /boot/efi/EFI/ubuntu/initrd-vgt-4.9.0-rc4+.img -v 4.9.0-rc4+

Build Qemu: In order to config the network for guest, below packages are needed, as described in "README.kvmgt" in QEMU repo:
> apt-get install uml-utilities bridge-utils

After rebooting machine, there should be "virbr0" seen from "ifconfig".
Then build QEMU as follow:

> git clone git://git.qemu.org/qemu.git 

> cd qemu  

> git submodule update --init dtc  

> git submodule update --init roms/seabios  

> ./configure --prefix=/usr       \  
>&nbsp;&nbsp;&nbsp;          --enable-kvm            \  
>&nbsp;&nbsp;&nbsp;          --disable-xen           \  
>&nbsp;&nbsp;&nbsp;          --enable-debug-info     \  
>&nbsp;&nbsp;&nbsp;          --enable-debug          \  
>&nbsp;&nbsp;&nbsp;          --enable-sdl            \  
>&nbsp;&nbsp;&nbsp;          --enable-vhost-net      \  
>&nbsp;&nbsp;&nbsp;          --disable-debug-tcg     \  
>&nbsp;&nbsp;&nbsp;          --target-list=x86_64-softmmu  

> make -j8  

> cd roms/seabios  

> (Modifiy the "src/Kconfig" line 329, change the USE_SMM default value from "y" to "n"）  
> make -j8  

> cd -  

> make install  

> cp roms/seabios/out/bios.bin /usr/bin/bios.bin

## Grub update ##

Make sure the “i915.enable_gvt=1” exist in host grub.cfg, the example as below:
>menuentry 'upstream vfio' --class kvmgt --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-simple-106518cd-fb74-4048-81de-3ecee7ad74d4' {  
>&nbsp;&nbsp;&nbsp;    recordfail  
>&nbsp;&nbsp;&nbsp;    load_video  
>&nbsp;&nbsp;&nbsp;        gfxmode $linux_gfx_mode  
>&nbsp;&nbsp;&nbsp;        insmod gzio  
>&nbsp;&nbsp;&nbsp;        insmod part_msdos  
>&nbsp;&nbsp;&nbsp;        insmod ext2  
>&nbsp;&nbsp;&nbsp;        set root='hd0,msdos1'  
>&nbsp;&nbsp;&nbsp;        if [ x$feature_platform_search_hint = xy ]; then
>&nbsp;&nbsp;&nbsp;&nbsp;          search --no-floppy --fs-uuid --set=root --hint-bios=hd0,msdos1 --hint-efi=hd0,msdos1 --hint-baremetal=ahci0,msdos1  106518cd-fb74-4048-81de-3ecee7ad74d4  
>&nbsp;&nbsp;&nbsp;        else  
>&nbsp;&nbsp;&nbsp;&nbsp;          search --no-floppy --fs-uuid --set=root 106518cd-fb74-4048-81de-3ecee7ad74d4  
>&nbsp;&nbsp;&nbsp;        fi  
>&nbsp;&nbsp;&nbsp;&nbsp;        linux   /boot/vgt/host-vgt root=UUID=106518cd-fb74-4048-81de-3ecee7ad74d4 ro ignore_loglevel intel_iommu=igfx_off i915.hvm_boot_foreground=1 log_buf_len=128M console=ttyS0,115200,8n1 drm.debug=0 i915.enable_gvt=1  
>&nbsp;&nbsp;&nbsp;&nbsp;        initrd  /boot/vgt/initrd-vgt.img  
>}  

# Basic Usage #
## Preparation ##

### 1. Check environment  ###
Make sure the "mdev_supported_types" node existed, like below (The "V#ID" represent the corresponding GPU generation, "V4" means it is "Broadwell" platform):
> root@bdwhupstream-host:~# ll /sys/bus/pci/devices/0000\:00\:02.0/mdev_supported_types/  
> total 0  
> drwxr-xr-x  5 root root 0 Apr 16 21:24 ./  
> drwxr-xr-x 12 root root 0 Apr 16 20:04 ../  
> drwxr-xr-x  3 root root 0 Apr 16 21:24 i915-GVTg_V4_1/  # This node max support 1 VM  
> drwxr-xr-x  3 root root 0 Apr 16 21:24 i915-GVTg_V4_2/  # This node max support 2 VMs  
> drwxr-xr-x  3 root root 0 Apr 16 21:24 i915-GVTg_V4_4/   # This node max support 4 VMs  

### 2. Generate the uuid for create VGPU  ###
For example, if we need to create 3 VM, we must create 3 uuid for 3 VGPU, like below:
> root@bdwhupstream-host:~# uuidgen  
> 894f3983-1a36-42b3-b52c-1024aca216be  
> root@bdwhupstream-host:~# uuidgen  
> 2922d49f-2485-4f12-87c6-ed1cd8c798b0  
> root@bdwhupstream-host:~# uuidgen  
> 127bd07a-d59d-48e2-8c5c-e1b4b8e1026c  

### 3. Create VGPUs 
Use the uuid you generated to create VGPU, notes: if you want to boot up multi guests, you can use echo "uuid" > "/sys/bus/pci/devices/0000:00:02.0/mdev_supported_types/i915-GVTg_V4_4/create", like below:  ###

> root@bdwhupstream-host:~# cat create-vgpu.sh:  

> echo "894f3983-1a36-42b3-b52c-1024aca216be" "/sys/bus/pci/devices/0000:00:02.0/  mdev_supported_types/i915-GVTg_V4_4/create"  
> echo "2922d49f-2485-4f12-87c6-ed1cd8c798b0" "/sys/bus/pci/devices/0000:00:02.0/  mdev_supported_types/i915-GVTg_V4_4/create"  
> echo "127bd07a-d59d-48e2-8c5c-e1b4b8e1026c" "/sys/bus/pci/devices/0000:00:02.0/  mdev_supported_types/i915-GVTg_V4_4/create"  

## Create VM with vfio ##

The create VM script example as below:
create-vfio
>  #! /bin/bash -x  
> /usr/bin/qemu-system-x86_64 \  
> -m 2048 -smp 2 -M pc \  
> -name kvmgt1 \  
> -hda /home/img/ubuntu-1.qcow2  \  
> -bios /usr/bin/bios.bin -enable-kvm \  
> -net nic,macaddr=00:A1:00:00:00:1A -net tap,script=/etc/qemu-ifup \  
> -vga none -device isa-vga \  
> -k en-us \  
> -serial stdio \  
> -vnc :1 \  
> -machine kernel_irqchip=on \  
> -global PIIX4_PM.disable_s3=1 -global PIIX4_PM.disable_s4=1 \  
> -cpu host -usb -usbdevice tablet \  
> -device vfio-pci,sysfsdev=/sys/bus/pci/devices/0000:00:02.0/894f3983-1a36-42b3-b52c-1024aca216be   

(the uuid is the same with create-vgpu.sh)  
notes:if you want to boot up multi guests, you should create the similar create vm script like "create-vfio2" / "create-vfio3" with different name / vnc port / UUID, etc.  
 

# VFIO validation #
Since now the upstream code not support direct display, we must use the remote protocol for validation. And you must install the remote protocol in VM.
## Linux VM validation ##
For Linux VM, we use the X11 vnc as the remote protocol to validation.

### VNC ###
We cannot create terminal on Ubuntu in vnc / x11vnc by default. To allow create terminal by vnc, we must install the package in Ubuntu guest as below:
> apt-get install vncviewer tightvncserver x11vnc gnome-panel gnome-settings-daemon metacity nautilus gnome-terminal

And we should setup the vncserver configuration file /root/.vnc/xstartup as below:
> cat /root/.vnc/xstartup  
>  #!/bin/sh  
>     
> export XKL_XMODMAP_DISABLE=1  
> unset SESSION_MANAGER  
> unset DBUS_SESSION_BUS_ADDRESS  
>   
> [ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup  
> [ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources  
> xsetroot -solid grey  
> vncconfig -iconic &  
>   
> gnome-panel &  
> gnome-settings-daemon &  
> metacity &  
> nautilus &  
> gnome-terminal &  
>   
> gsettings set org.gnome.desktop.wm.keybindings panel-main-menu "['<Alt>F1']"  
> gsettings set org.gnome.desktop.wm.keybindings switch-applications "['<Alt>Tab']"  
> gsettings set org.gnome.desktop.wm.keybindings show-desktop "['<Alt>d']"  
> gsettings set org.gnome.desktop.wm.keybindings maximize "['<Alt>Up']"  
> gsettings set org.gnome.desktop.wm.keybindings unmaximize "['<Alt>Down']"  

### Conect guest with x11vnc (with guest X support)  ###
To allow x11vnc, you must install the xhost in guest first, the xhost program is used to add and delete host names or user names to the list allowed to make connections to the X server. To start xhost when startup lightdm, we should setup /etc/profile.d/lightdm_display.sh with the below configuration:

>  #!/bin/bash  
> export DISPLAY=:0  
>   
> if [ ! -z "$DISPLAY" ]; then  
>     xhost +local:  
> fi    

Then you must add the execute permissions for lightdm_display.sh
> chmod +x /etc/profile.d/lightdm_display.sh  

You need need to add it to /etc/lightdm/lightdm.conf, and setup "unity-greeter" as "greeter-session" to avoid the "The system is running in low-graphics mode" issue, the /etc/lightdm/lightdm.conf should be setup as below:
> [SeatDefaults]  
> greeter-session=unity-greeter  
> user-session=ubuntu  
>   
> greeter-setup-script=/etc/profile.d/lightdm_display.sh  
> session-setup-script=/etc/profile.d/lightdm_display.sh  

Then you just run the x11vnc service in guest:

> x11vnc -rfbauth ~/.vnc/passwd  -display :0 -forever -bg -repeat -nowf -o ~/.vnc/x11vnc.log -rfbport 5900  

then connect from remote by:

> vncviewer $guestip
  
Then you can start the Linux VM validation work by x11vnc

## Windows VM validation ##
For Windows VM, we use the HP RGS or VNC and anyother remote protocol for validation.
