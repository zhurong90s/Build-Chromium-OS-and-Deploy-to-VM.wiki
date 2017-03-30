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
`cat root/shadowsocks/etc/shadowsocks-libev/config.json`    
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
`nohup /root/shadowsocks/usr/local/bin/ss-server /root/shadowsocks/etc/shadowsocks-libev/config.json >/dev/null 2>&1 &`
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
## Config shadowsocks client && proxy server on the loacl machine.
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

````````   
### Over the wall new (git and repo) !! 
## Build Chromium OS
## Deploy to VM
## Config VM Network && Setup SSH (from host to vm).

