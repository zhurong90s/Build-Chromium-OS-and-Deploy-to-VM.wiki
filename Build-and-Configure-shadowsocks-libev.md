* I install it from source,follow this page:[ https://github.com/shadowsocks/shadowsocks-libev ]( https://github.com/shadowsocks/shadowsocks-libev ).You can also find other methods to install in that page.
* I am not sure whether you also need to create the config file,if you install it by apt or yum.My config file like :  
cat /etc/shadowsocks-libev/config.json       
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
* Run shadowsoks server.by cmd:    
`nohup /usr/local/bin/ss-server /etc/shadowsocks-libev/config.json >/dev/null 2>&1 &`   
I also add this cmd to rc.local.when machine init,shadowsocks will start.
*Checkout the process pid and service's listening port:  
`ps -ef|grep ss-server`    
root      4869     1  0 Mar26 ?        00:01:08 /usr/local/bin/ss-server -c /etc/shadowsocks-libev/config.json  
`netstat -ltpn |grep ss-server`    
tcp        0      0 0.0.0.0:8388            0.0.0.0:*               LISTEN      4869/ss-server
* Now Service is on line.