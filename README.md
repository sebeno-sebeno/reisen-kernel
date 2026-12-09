Custom Kernel made for the HP Notebook 240 G9 (https://support.hp.com/us-en/document/ish_5846988-5847036-16) and for Virtual Machines (QEMU).<p>
This kernel has only been tested on Gentoo Linux x86_64 with a Linux Kernel (version 7.3.6) using GRUB.

## Usage:

1. Download the .config and move it to your Kernel Directory (Example: /usr/src/linux-7.3.6/).
2. Run these comands inside your kernel's directory:<p>
<code>
make install clean
make oldefconfig
make -j"$(nproc)"
make install
make modules -j"$(nproc)"
make modules_install
</code>
