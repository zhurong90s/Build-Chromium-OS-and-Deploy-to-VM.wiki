### Build and Configure shadowsocks-libev
* Installation of basic build dependencies    
`sudo apt-get install --no-install-recommends gettext build-essential autoconf libtool libpcre3-dev asciidoc xmlto libev-dev libudns-dev automake libmbedtls-dev libsodium-dev`
* Get source code    
`sudo -i`
`cd ~`    
`git clone https://github.com/shadowsocks/shadowsocks-libev.git`    
* Start building    
`cd ~/shadowsocks-libev`    
`./autogen.sh && ./configure --prefix=/root/shadowsocks`    
`make -j4`    
`make install`    
* Create config file like this:   
`cat /root/shadowsocks/etc/shadowsocks-libev/config.json`    
``````
{
"server":"0.0.0.0",
"server_port":8388,
"local_address": "127.0.0.1",
"local_port":1080,
"password":"mypassword!@#$",
"timeout":300,
"fast_open": false,
"workers": 100
}
````````
* Start service in the background    
`nohup /root/shadowsocks/usr/local/bin/ss-server -c /root/shadowsocks/etc/shadowsocks-libev/config.json >/dev/null 2>&1 &`
* Checkout service listening port    
`netstat -ltpn |grep ss-server`
`````
tcp 0 0 0.0.0.0:8388 0.0.0.0: LISTEN 4869/ss-server    
`````
* Checkout service PID    
`ps -ef|grep ss-server` 
`````
root 4869 1 0 Mar26 ? 00:01:08 /root/shadowsocks/usr/local/bin/ss-server -c /root/shadowsocks/etc/shadowsocks-libev/config.json
`````
### Config shadowsocks client && proxy server on the loacl machine.
* Install basic dependencies on the loacl machine,same as above.Copy the packages to local machine,we have build in the server(`/root/shadowsocks`).    
`sudo -i`    
`cd ~`    
`scp -rf root@service-ip:~/shadowsocks .`    
* Edit config file. Add your server' IP.    
`vim /root/shadowsocks/etc/shadowsocks-libev/config.json`
``````
{
"server":"your server ip",
"server_port":8388,
"local_address": "127.0.0.1",
"local_port":1080,
"password":"mypassword!@#$",
"timeout":300,
"fast_open": false,
"workers": 100
}
``````
* Start client && Test it by firfox(it suport socket5 directly).    
`nohup /root/shadowsocks/bin/ss-local -c /root/shadowsocks/etc/shadowsocks-libev/config.json >/dev/null 2>&1 & `    
config firefox like this:
``````
Preferences->advanced->Network->connection seting->Manual proxy configuration->socks host->socks V5
IP:127.0.0.1 PORT:1080
``````
* Install proxy service    
`apt install privoxy`     
Edit config file.uncomment line 1336.    
`vim /etc/privoxy/config`    
``````
1334 #      would use something like:
1335 #
1336         forward-socks5t   /               127.0.0.1:1080 .
1337 #
1338 #      Note that if you got Tor through one of the bundles, you may
1339 #      have to change the port from 9050 to 9150 (or even another

``````
* Enable git/repo to use shadowshoks/proxy    
`git config --global socks.proxy "localhost:1080"`      
`export HTTP_PROXY=http://127.0.0.1:8118`    
`export HTTPS_PROXY=http://127.0.0.1:8118`    

## Build Chromium OS
* Get source code && build it.     
Follow this page to build.[https://www.chromium.org/chromium-os/developer-guide](https://www.chromium.org/chromium-os/developer-guide)
## Deploy to VM
My CPU do not support KVM.So when I run `./image_to_vm.sh --board=${BOARD}` cmd,i get an error.My solution is disable kvm and setup network by tun/tap.
* Find vm image outside the chroot.My path is:    
`/home/xxx/chromiumos/src/build/images/x86-generic/R59-9403.0.2017_03_27_2225-a1/chromiumos_qemu_image.bin`
* Setup Linux birdge and tap0 devices.      
`sudo apt install bridge-utils`    
`sudo apt install uml-utilities`
`tunctl -u $(whoami)`    
`brctl addbr br0`    
`ip link set tap0 promisc on`    
`ifconfig br0 192.168.188.1/24`    
`ifconfig br0 up`    
`ifconfig tap0 up`    
`brctl addif br0 tap0`    
* Setup DHCP service (dnsmasq).    
Uncomment and edit config flie line 106,111,157.`dhcp-host` can binging mac with IP,like line 228.     
`vim /etc/dnsmasq.conf `
``````
106 interface=br0
111 listen-address=192.168.188.1
157 dhcp-range=192.168.188.50,192.168.188.51,12h
227 # The IP address 192.168.0.60
228 dhcp-host=52:55:00:d1:55:01,192.168.188.60
``````
* Start DHCP service.      
`sudo dnsmasq`
 * Create start_vm.sh script and Start vm.      
`cat start_vm.sh`    
```````````
  1 #!/bin/bash
  2 /home/xxxx/chromiumos/chroot/usr/bin/qemu-system-x86_64 \
  3     -m 2G -smp 1 -vga cirrus \
  4     -pidfile ./kvm.30995.pid \
  5     -chardev pipe,id=control_pipe,path=/dev/tty \
  6     -serial /dev/tty \
  7     -mon chardev=control_pipe \
  8     -device e1000,netdev=network0,mac=52:55:00:d1:55:01 \
  9     -netdev tap,id=network0,ifname=tap0,script=no,downscript=no \
 10     -drive file=/home/xxxx/chromiumos/src/build/images/x86-generic/R59-9403.0.2017_03_28_2225-a1/chromiumos_base_image.bin,index=0,media=disk,cache=unsafe
```````````
Start VM    
`./start_vm.sh`
## Setup SSH (from host to vm).    
Copy ssh Keys from chroot to loacl.    
`cp /home/xxx/chromiumos/chroot/home/xxx/.ssh/testing_rsa.* /home/xxx/.ssh`    
Add keys    
`ssh-add testing_rsa`    
Login VM.I have associate vm'mac with 192.168.188.60.     
`ssh root@192.168.188.60`
