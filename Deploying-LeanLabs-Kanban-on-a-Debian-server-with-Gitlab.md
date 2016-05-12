# How to deploy LeanLabs Kanban on a Debian server with Gitlab

Below is a small article on how to deploy LeanLabs Kanban on a Debian server with Gitlab.

For this deployment, we are using a server running Debian Jessie x64:
```
root@gitlab-server:~# uname -a
Linux gitlab-server 3.16.0-4-amd64 #1 SMP Debian 3.16.7-ckt25-1 (2016-03-06) x86_64 GNU/Linux
```

We are running `apache2`:
```
root@gitlab-server:~# aptitude show apache2 | grep Version
Version: 2.4.10-10+deb8u4
```

## Create kanban user
First, we will start with adding a user named `kanban` with restricted privileges:
```
root@gitlab-server:~# adduser kanban
Adding user `kanban' ...
Adding new group `kanban' (1002) ...
Adding new user `kanban' (1002) with group `kanban' ...
Creating home directory `/home/kanban' ...
Copying files from `/etc/skel' ...
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
Changing the user information for kanban
Enter the new value, or press ENTER for the default
	Full Name []: Gitlab Kanban Functionality           
	Room Number []: 
	Work Phone []: 
	Home Phone []: 
	Other []: 
Is the information correct? [Y/n] 
```

Then, we change the login shell from the default `/bin/bash` to `/bin/false`:
```
root@gitlab-server:~# chsh kanban 
Changing the login shell for kanban
Enter the new value, or press ENTER for the default
	Login Shell [/bin/bash]: /bin/false
```

Next, we change the home folder for user `kanban` from `/home/kanban` to `/opt/kanban`, where we will have the kanban software installed:
```
root@gitlab-server:~# usermod -m -d /opt/kanban kanban
```

This results in the following:
```
root@gitlab-server:~# cat /etc/passwd | grep kanban
kanban:x:1002:1002:Gitlab Kanban Functionality,,,:/opt/kanban:/bin/false
```

The home directory is:
```
root@gitlab-server:~# ls -la /opt/ | grep kanban
drwxr-xr-x  2 kanban kanban 4096 May 12 11:14 kanban
```

## Download LeanLabs kanban binary
Inside the home directory, we download the `LeanLabs kanban` binary:
```
root@gitlab-server:~# cd /opt/kanban
root@gitlab-server:/opt/kanban# wget https://github.com/leanlabsio/kanban/releases/download/1.6.0/kanban_x86_64_linux
```

**NOTE: Here you can directly fetch from  the LeanLabs GitHub repository: https://github.com/leanlabsio/kanban**

Make the binary executable:
```
root@gitlab-server:/opt/kanban# chmod +x kanban_x86_64_linux
```

## Install Redis server
We install the `redis-server` package (please refer to http://kanban.leanlabs.io/docs/installation/binary):
```
root@gitlab-server:/etc/apache2/sites-available# aptitude install redis-server
```

## Set domain name and set DNS server
We have chosen the domain name `kanban.example.local` for kanban operation.

This means that the setting in Gitlab Application should use Callback url:  http://kanban.example.local//assets/html/user/views/oauth.html


It is necessary to add this domain name as a record in the local DNS server (for your local network, e.g. we use the `dnsmasq` package for providing DNS services in our example LAN).
For this purpose, we edit `/etc/hosts`:
```
root@gitlab-server:~# nano /etc/hosts
```
And add a record for the IP address of the server, which is 192.168.1.12 in our case:
```
192.168.1.12    kanban.example.local
```

Then we reload the dnsmasq service: 
```
root@gitlab-server:~# systemctl reload dnsmasq.service
```

Now we are able to resolve the domain name from our local network:
```
root@other-server:~# nslookup kanban.example.local
Server:		192.168.1.12
Address:	192.168.1.12#53

Name:	kanban.example.local
Address: 192.168.1.12
```

## Configure apache
Now it is time to create a Virtual Host configuration for our apache server under `/etc/apache2/sites-available`:
```
root@gitlab-server:~# cd /etc/apache2/sites-available
root@gitlab-server:/etc/apache2/sites-available# nano kanban.conf 
```

We specify kanban to listen on port 9011. Our example apache proxy configuration is:
```
<VirtualHost *:80>
	ServerName kanban.example.local
	ServerAdmin n_dandanov@example.com
	ServerSignature Off

	ProxyPreserveHost On
	RewriteEngine On

	<Location />
		Require all granted
		ProxyPass http://127.0.0.1:9011/
		ProxyPassReverse http://127.0.0.1:9011/
	</Location>

	<Location /ws/>
		ProxyPass ws://127.0.0.1:9011/ws/
		ProxyPassReverse ws://127.0.0.1:9011/ws/
	</Location>

	ProxyRequests     Off
	AllowEncodedSlashes NoDecode

	# Local reverse proxy authorization override
	# Most unix distribution deny proxy by default (ie /etc/apache2/mods-enabled/proxy.conf in Ubuntu)
	<Proxy http://localhost:9011*>
		Order deny,allow
		Allow from all
	</Proxy>

	# It is assumed that the log directory is in /var/log/httpd. For Debian distributions you might want to change this to /var/log/apache2.
	LogFormat "%{X-Forwarded-For}i %l %u %t \"%r\" %>s %b" common_forwarded
	ErrorLog  /var/log/apache2/logs/kanban_error.log
	CustomLog /var/log/apache2/logs/kanban_forwarded.log common_forwarded
	CustomLog /var/log/apache2/logs/kanban_access.log combined env=!dontlog
	CustomLog /var/log/apache2/logs/kanban.log combined
</VirtualHost>
```
**Please note that here we assume we have the directory /var/log/apache2/logs/ for logging purposes.**

**It is important to enable the `proxy_wstunnel` apache module:**
```
root@gitlab-server:~# a2enmod proxy_wstunnel
```

Then we enable the kanban virtual host and restart apache:
```
root@gitlab-server:~# a2ensite kanban.conf
root@gitlab-server:~# systemctl restart apache2.service 
```

## Create custom scripts
For starting the kanban service, we create the following script as `/opt/kanban/kanban_server_start.sh`:
```
root@gitlab-server:~# nano /opt/kanban/kanban_server_start.sh 
```

The script contains the kanban execution command. We specify kanban to listen on port 9011 (http://kanban.leanlabs.io/docs/installation/binary):
```
#!/bin/bash

# Start Kanban with the specified options:
/opt/kanban/kanban_x86_64_linux server \
        --server-listen="127.0.0.1:9011" \
        --server-hostname="http://kanban.example.local" \
        --gitlab-url="http://gitlab.example.local" \
        --gitlab-client="paste-your-Gitlab-Application-Id-here" \
        --gitlab-secret="paste-your-Gitlab-Secret-here"\
         --redis-addr="127.0.0.1:6379" \
        --security-secret="MakeThisAnArbitraryString"
```

The `security-secret` should be random and can be generated e.g. with `pwgen`.

For starting and stopping the kanban service, we create the following script as `/opt/kanban/kanban_server_start.sh`:
```
root@gitlab-server:~# nano /opt/kanban/kanban_server_manager.sh 
```

It executed the kanban as user `kanban` and contains:
```
#!/bin/bash

start() {
# Start the Kanban server as user kanban without logging:
	su kanban -s /bin/bash -c "nohup /bin/bash /opt/kanban/kanban_server_start.sh 2>&1 </dev/null | cat >> /dev/null &"
}

stop() {
	ps ax | grep kanban_x86_64_linux | grep -v grep | cut -d. -f1 | awk '{print $1}' | xargs kill
}

case $1 in
  start|stop) "$1" ;;
esac
```

**In this configuration, no logging from kanban executable is preserved. The service is stopped using the `kill` command.**

We mark both scripts as executable:
```
root@gitlab-server:~# chmod +x /opt/kanban/kanban_server_start.sh  /opt/kanban/kanban_server_manager.sh 
```

Now the home directory looks like:
```
root@gitlab-server:~# ls -l /opt/kanban/
total 13816
-rwxr-xr-x 1 kanban kanban      378 May 12 11:07 kanban_server_manager.sh
-rwxr-xr-x 1 kanban kanban     2962 May 12 14:21 kanban_server_start.sh
-rwxr-xr-x 1 kanban kanban 14136096 May 11 14:16 kanban_x86_64_linux
```

## Integrate with systemd
In order to start and stop the service with the system, we integrate it with `systemd` using this script:
```
root@gitlab-server:~# cd /etc/systemd/system
root@gitlab-server:/etc/systemd/system# nano kanban.service
```

Which contains:
```
[Unit]
Description=Manage Kanban Plugin for Gitlab

[Service]
Type=oneshot
# Execute as the kanban user:
ExecStart=/opt/kanban/kanban_server_manager.sh start
ExecStop=/opt/kanban/kanban_server_manager.sh stop
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

We enable the service on system startup:
```
root@gitlab-server:~# systemctl enable kanban.service
```

From now on, we can start, stop and restart the kanban service, as well as check its status: 
```
root@gitlab-server:~# systemctl start kanban.service
root@gitlab-server:~# systemctl stop kanban.service
root@gitlab-server:~# systemctl restart kanban.service
root@gitlab-server:~# systemctl status kanban.service
```

You can see the running kanban processes with:
```
root@gitlab-server:~#  ps ax | grep kanban
```

## Conclude the installation
Before you have successfully started the kanban service, if you try to visit http://kanban.example.local, you will most probably see:
```
Service Unavailable

The server is temporarily unable to service your request due to maintenance downtime or capacity problems. Please try again later.
```

After starting the service, you should see the kanban login page.

## A note for employing logging
In order to support logging, you may create a `logs` direcotry in the home dir of kanban user. Then, you could alter the `kanban_server_manager.sh` script as follows:

```
#!/bin/bash

start() {
# Start the Kanban server as user kanban with logging:
       su kanban -s /bin/bash -c "nohup /bin/bash /opt/kanban/kanban_server_start.sh 2>&1 </dev/null | cat >> /opt/kanban/logs/kanban.log &"
}

stop() {
        ps ax | grep kanban_x86_64_linux | grep -v grep | cut -d. -f1 | awk '{print $1}' | xargs kill
       echo "Stopped!" >> /opt/kanban/logs/kanban.log
}

case $1 in
  start|stop) "$1" ;;
esac
```

In order to preserve the log size relatively small, you can consider using utilities such as `logrotate` (e.g. see this guide http://www.thegeekstuff.com/2010/07/logrotate-examples/).

I hope this quick post was helpful. You can contact me at n_dandanov {at} tu-sofia.bg in case you have any questions.

Goot luck and best wishes,
Nikolay Dandanov, Teleinfrastructure R&D Laboratory at Technical University of Sofia, Bulgaria,
12.05.2016