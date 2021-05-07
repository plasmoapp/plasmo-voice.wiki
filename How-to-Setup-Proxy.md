You need a proxy server with the ability to forward UDP ports. In this case, we will be using `Nginx` with the module `stream`.

# Setting up the plugin

Config doesn't have the lines you need by default, so you need to add the lines `proxy_ip` and `proxy_port` by hand. 

```yml
udp:
  ip: 0.0.0.0
  port: 54212 # Port for the voice chat, that your proxy is going to connect to
  proxy_ip: 192.168.0.23 # IP of the proxy server, the IP players will connect to, instead of main IP, when connecting to the voice chat
  proxy_port: 25560 # Port for the proxy
```

# Setting up Nginx

In the main config of Nginx `nginx.conf` you need to add these lines:
```nginx
stream {
  server {
    listen     25560 udp; # Port, that you've set in `proxy_port` line in the config
    proxy_pass 0.0.0.0:54212; # IP of the voice chat server and its port
  }
}
```