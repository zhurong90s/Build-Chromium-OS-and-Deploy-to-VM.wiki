## Connectivity
For to some reasons,I can not access Chromium OS's source code directly.So building a shadowsocks server to solve it.
### Build and Configure shadowsocks-libev
There are manay way to install shadowsocks,i install it from source.you follow this:
`https://github.com/shadowsocks/shadowsocks-libev`
Create a config file for shadowsocks server,i am not sure whether you also need to create the config file,if you install it by apt or yum.The config file like this:
*cat /etc/shadowsocks-libev/config.json
*{
*   "server":"0.0.0.0",
    "server_port":8388,
    "local_address": "127.0.0.1",
    "local_port":1080,
    "password":"mypassword!@#$",
    "timeout":300,
    "fast_open": false,
    "workers": 100
}
### Configure shadowsocks client and proxy server in loacl machine.
### Over the wall new (git and repo) !! 
## Build Chromium OS
## Deploy to VM
## Config VM Network and Setup SSH access to your test image (from host to vm).

