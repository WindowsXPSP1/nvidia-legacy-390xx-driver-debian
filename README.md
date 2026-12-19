# Legacy nvidia drivers for Debian 13.
Compiled deb files for legacy nvidia drivers.
If you want to compile and install yourself use [this guide](https://gist.github.com/Anakiev2/8d62e261c66554d3012bc7ff855a22a7)


Tested on ASUS K55VM with GT630M and HD4000 on Debian 13.

Before installing the driver make sure your system is updated and install the linux-headers package.
```
sudo apt update && sudo apt upgrade
sudo apt install linux-headers-amd64
```
Then add my repo to your system. (If you don't trust repos from unknown developers, you can compile yourself using the guide up above.)
```
sudo wget -O /usr/share/keyrings/nvidia390.gpg https://windowsxpsp1.github.io/nvidia-legacy-390xx-driver-debian/apt/key.gpg
echo "deb [signed-by=/usr/share/keyrings/nvidia390.gpg] https://windowsxpsp1.github.io/nvidia-legacy-390xx-driver-debian/apt/ ./" | sudo tee /etc/apt/sources.list.d/nvidia390.list
```
If you're on a 64-bit system and want 32-bit libraries run;
```
sudo dpkg --add-architecture i386
```
The original guide have a optional step that requied by my system:
Edit `/etc/default/grub` and find the line starting with `GRUB_CMDLINE_LINUX_DEFAULT`. Make it like this.
```
GRUB_CMDLINE_LINUX_DEFAULT="nvidia_drm.modeset=1 noplymouth nosplash"
```
Then update `grub`.
```
sudo update-grub
```
Make sure proper linux-headers for every kernel version is installed on your system.
```
sudo apt update
sudo apt install nvidia-legacy-390xx-driver nvidia-settings-legacy-390xx
```
Guide recommends creating a `/etc/X11/xorg.conf` file like this:
```
Section "Device"
    Identifier     "Device0"
    Driver         "nvidia"
    VendorName     "NVIDIA Corporation"
EndSection

Section "ServerFlags"
    Option         "IgnoreABI" "1"
EndSection
```
But in optimus laptops you need to add your iGPU to `/etc/X11/xorg.conf` This worked for my system:
```
Section "ServerFlags"
  Option "IgnoreABI" "1"
EndSection
Section "ServerLayout"
  Identifier "layout"
  Screen 0 "nvidia"
  Inactive "intel"
EndSection
Section "Device"
  Identifier "nvidia"
  Driver "nvidia"
  BusID "PCI:1:0:0"
EndSection
Section "Screen"
  Identifier "nvidia"
  Device "nvidia"
  Option "AllowEmptyInitialConfiguration"
EndSection
Section "Device"
  Identifier "intel"
  Driver "modesetting"
EndSection
Section "Screen"
  Identifier "intel"
  Device "intel"
EndSection
```
There you go, driver should be properly installed on your system. Some things don't work for example: wayland, GTK-4, some vulkan applications etc. For more information and troubleshooting see [original guide](https://gist.github.com/Anakiev2/8d62e261c66554d3012bc7ff855a22a7)
Also thanks to [Anakiev2](https://gist.github.com/Anakiev2) for making the original guide.
