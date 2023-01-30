wget http://cdimage.ubuntu.com/ubuntu-base/releases/20.04.5/release/ubuntu-base-20.04.5-base-arm64.tar.gz  
mkdir rootfs   
tar -zxvf [ubuntu-base-20.04.5-base-arm64.tar.gz](http://cdimage.ubuntu.com/ubuntu-base/releases/20.04.5/release/ubuntu-base-20.04.5-base-arm64.tar.gz) -C rootfs  

export DEST_DIR=/home/lito/ubuntu20/rootfs/  

sudo apt-get install qemu-user-static   cp /usr/bin/qemu-aarch64-static $DEST_DIR/usr/bin   
cp -b /etc/resolv.conf $DEST_DIR/etc/   

./ch-mount -m $DEST_DIR  

chmod 777 /tmp /dev/null  
apt-get update  
apt-get install language-pack-en-base sudo ssh net-tools network-manager iputils-ping rsyslog bash-completion htop resolvconf dialog vim udhcpc udhcpd git v4l-utils alsa-utils git gcc less autoconf autopoint libtool bison flex gtk-doc-tools libglib2.0-dev libpango1.0-dev libatk1.0-dev kmod pciutils libjpeg-dev [netplan.io](http://netplan.io/)  

useradd -s '/bin/bash' -m -G adm,sudo lito  
passwd lito  
passwd root  

#BASE

sudo cp -Pra imx8qmmek-poky-linux/systemd-serialgetty/1.0-r5/image/*  $DEST_DIR  
sudo cp -Pra imx8qmmek-poky-linux/systemd-serialgetty/1.0-r5/image/lib/*  $DEST_DIR/lib  

rm -rf $DEST_DIR/usr/lib/aarch64-linux-gnu/libdrm*  
rm -rf $DEST_DIR/usr/lib/aarch64-linux-gnu/mesa-egl  
rm -rf $DEST_DIR/usr/lib/aarch64-linux-gnu/libglapi.so.0*  
rm -rf $DEST_DIR/usr/lib/aarch64-linux-gnu/libwayland-*  
sudo cp -Pra aarch64-mx8-poky-linux/libdrm/2.4.102.imx-r0/image/* $DEST_DIR  
sudo cp -Pra aarch64-mx8-poky-linux/imx-gpu-viv/1_6.4.3.p1.0-aarch64-r0/image/* $DEST_DIR  
sudo cp -Pra aarch64-mx8-poky-linux/imx-dpu-g2d/1.8.12-r0/image/* $DEST_DIR  
sudo cp -Pra aarch64-mx8-poky-linux/linux-imx-headers/5.4-r0/image/*  $DEST_DIR  
sudo cp -Pra aarch64-poky-linux/imx-parser/4.5.7-r0/image/*  $DEST_DIR  

apt-get install libudev-dev libinput-dev libxkbcommon-dev libpam0g-dev libx11-xcb-dev libxcb-xfixes0-dev libxcb-composite0-dev libxcursor-dev libxcb-shape0-dev libdbus-1-dev libdbus-glib-1-dev libsystemd-dev libpixman-1-dev libcairo2-dev libffi-dev libxml2-dev kbd libexpat1-dev autoconf automake libtool meson cmake   

cd /root  
wget https://wayland.freedesktop.org/releases/wayland-1.18.0.tar.xz   
xz -d wayland-1.18.0.tar.xz   
tar -xvf wayland-1.18.0.tar   
 cd wayland-1.18.0/  
./configure --disable-documentation prefix=/usr  
make -j8 && make install && ldconfig  

cd /root  
git clone https://source.codeaurora.org/external/imx/wayland-protocols-imx.git  
cd wayland-protocols-imx  
git checkout wayland-protocols-imx-1.18  
./autogen.sh --prefix=/usr  
make install && ldconfig  

cd /root  
git clone https://source.codeaurora.org/external/imx/weston-imx.git   
cd weston-imx  
git checkout weston-imx-8.0  
meson build/ --prefix=/usr -Dbackend-default=auto -Dbackend-rdp=false -Dpipewire=false -Dsimple-clients=all -Ddemo-clients=true -Dcolor-management-colord=false -Drenderer-gl=true -Dbackend-fbdev=true -Drenderer-g2d=true -Dbackend-headless=false -Dimxgpu=true -Dbackend-drm=true -Dweston-launch=true -Dcolor-management-lcms=false -Dopengl=true -Dpam=true -Dremoting=false -Dsystemd=true -Dlauncher-logind=true -Dbackend-drm-screencast-vaapi=false -Dbackend-wayland=false -Dimage-webp=false -Dbackend-x11=false -Dxwayland=true   
cd build && ninja -v -j 12 install