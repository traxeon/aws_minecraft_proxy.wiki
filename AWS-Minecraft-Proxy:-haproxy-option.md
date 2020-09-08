2020.09.08 Author: K. Kauffman

*****Read the full instructions from the sslh setup before attempting this optional instruction.*****

https://github.com/traxeon/aws_minecraft_proxy/wiki/AWS-Minecraft-Proxy:-sslh-option 

For the AWS based Minecraft proxy, the configuration was based on sslh.   This can also be accomplished by using haproxy.  The order for some of the stages in this process can be changed, depending on personal preference.

***
- [ ] Stage 1. Access the AWS instance
- [ ] Stage 2. Disable the sslh service
- [ ] Stage 3. Install and configure HAproxy
- [ ] Stage 4. Run and test haproxy

***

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

    # start threading - do not include threading options for the AWS Default version of haproxy
    nbproc 1
    nbthread 4
    cpu-map auto:1/1-4 0-3
    # end threading

defaults
    mode                    tcp
    log                     global
    option                  dontlognull
    option                  http-server-close
    option                  redispatch
    retries                 3
    timeout http-request    10s
    timeout queue           1m
    timeout connect         10s
    timeout client          1m
    timeout server          1m
    timeout http-keep-alive 10s
    timeout check           10s
    maxconn                 4000

# Elastic IP will sent traffic to the internal port
frontend  minecraft-in 
    bind <internal-ip-of-internal-AWS-instance>:25565 
    mode tcp
    use_backend minecraft_proxy

# static-rr helps to pin traffic to the one instance
backend minecraft_proxy
    balance     static-rr 
    mode 	tcp
    server      static <your-noip-home-domainname>:25565 check
```

Note: I could probably clean this up more since there are a few repeated configurations.

**Stage 3: Complete.  haproxy configured and ready to use.**

***

**Stage 4: Run and test haproxy**
If the AWS default package was not used, the startup script may need to be adjusted.  The haproxy install path for AWS is /usr/local/sbin/haproxy.    The downloaded package installed to the path /usr/sbin/haproxy (without local).   Because I began with the AWS default install, then installed the downloaded (upgraded) version later, I had to update the paths in the startup script to remove "local" in /usr/lib/systemd/system/haproxy.service.  Once I made this change, the instances started without issue.  

If you do change the systemd file, remember to update systemd with:

`> sudo systemctl daemon-reload`

At this point haproxy is configured and ready to start.

`> sudo systemctl start haproxy`
`> sudo systemctl status haproxy`

Assuming it is running, start Minecraft and try to connect as before with sslh.   The only difference now is that haproxy will now handle the requests rather than sslh.

Assuming all is working, make sure to enable the service.

`> sudo systemctl enable haproxy`

**Stage 4: Complete. haproxy handling Minecraft requests**

***

With both sslh and haproxy, I do see similar performance characteristics from each. For large farms (aka: many chickens), I see choppiness in the movement of animals.   While AWS does provide protection through this configuration option, the verdict is still out on if this is an acceptable playing experience.