2020.09.08 Author: K. Kauffman

For the AWS based Minecraft proxy, the configuration was based on sslh.   This can also be accomplished by using haproxy.  The order for some of the stages in this process can be changed, depending on what you prefer to do first.

Assuming that sslh was already configured, disable sslh.

-[] Stage 1. Access the AWS instance
-[] Stage 2. Disable the sslh service
-[] Stage 3. Install and configure HAproxy
-[] Stage 4. Test

**Stage 1: Access the AWS instance**
Using the ssh key from the previous downloaded, log into the AWS instance.

`> ssh -i <path-to>/<keyfile>.pem ec2-user@<instancename>`

**Stage 1: Complete.  Access complete**

***
**Stage 2: Disable the sslh service**

`> sudo systemctl disable sslh`
`> sudo systemctl stop sslh`
`> sudo systemctl status sslh`

At this point, no one will be able to access the server since the proxy service is offline.

**Stage 2: Complete.  sslh service disabled**

***

**Stage 3: Install and configure HAproxy**
At the time of this writing, the version of haproxy provided natively by AWS is 1.5.x.   This does not include multi-threading.   I opted to download an updated rpm for CENTOS and install that.  I did not see a significant performance difference between 1.5.x and 2.x at this time, but I did like the idea of activating minimal threading.   The AWS free tier instance only exposes 1 CPU as 1 core.  This means that haproxy 1.5.x can not take advantage of optional multi-core settings for threading performance.

Option 1: Native AWS 
`sudo yum install haproxy`

Option 2: Downloaded RPM
After installing the RPM, use it to install
`sudo yum install <filename>.rpm`

After install haproxy, the configuration file can be located at:
`> /etc/haproxy/haproxy.conf`

Create a backup of the original file.
`sudo cp /etc/haproxy/haproxy.conf /etc/haproxy/haproxy.conf.orig`

haproxy is designed to take traffic and balance it across multiple instances.  In this case, this configuration will only balance it to a single instance.
```
global
log         127.0.0.1 local2

    maxconn     4000
    user        haproxy
    group       haproxy
    daemon

    # enable threading
    nbproc 1
    nbthread 4
    cpu-map auto:1/1-4 0-3

defaults
    mode                    tcp
    log                     global
    option                  dontlognull
    option http-server-close
    option                  redispatch
    retries                 3
    timeout http-request    10s
    timeout queue           1m
    timeout connect         10s
    timeout client          1m
    timeout server          1m
    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 3000

frontend  minecraft-in 
    bind <internal-ip-of-internal-AWS-instance>:25565 
    mode tcp
    use_backend minecraft_proxy

backend minecraft_proxy
    balance     static-rr 
    mode 	tcp
    server      static <your-noip-home-domainname>:25565 check
```