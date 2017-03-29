* I install it from source,follow this:[ https://github.com/shadowsocks/shadowsocks-libev ]( https://github.com/shadowsocks/shadowsocks-libev ).You can also find other methods to install in that page.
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
* Run shadowsoks server.by cmd:`nohup /usr/local/bin/ss-server /etc/shadowsocks-libev/config.json >/dev/null 2>&1 &`   
I also add this cmd to rc.local.when machine init,shadowsocks will start.
