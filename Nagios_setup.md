# Nagios Documentation 
## Problem Statement : 
Setup a  AWS Instance ,Access it ,Install & configure Nagios Monitoring Tool  on that instance . And Monitor Remote servers using Nagios. 
## Prerequisites :  
1.  AWS Account
2.  Nagios Core
3.  Nagios Plugins
4.  NRPE – Nagios Remote Plugins Executor
## Introduction :
Monitoring is an essential part of managing infrastructure. It helps you to ensure that your business keeps running smoothly, by alerting you to problems as they occur. Nagios is a very popular open-source application monitoring application. It features a “plugin”-based approach to monitoring, which makes it very flexible and well-suited to perform any kind of monitoring.
	Nagios is available in two variants — “Nagios Core” is the free and open-source product, and “Nagios XI” provides additional functionality, but requires a software license. In this article, we will see how to install Nagios Core on a Linux server and use it to monitor the statistics of another server. Since we will solely focus on Nagios Core, we will simply call it “Nagios” in the rest of the article.
### What is Nagios? 
Nagios offers monitoring and alerting services for applications and infrastructure. It watches hosts and services that you specify, and alerts you when problems arise and again when things get better.
	The Nagios daemon relies upon plugins for its monitoring and alerting functionality. These plugins, along with your configuration, determine which hosts and services will be checked. Usually, these are “active checks”, which means that daemon invokes the plugin at regular intervals, and gives it information about what needs to be checked. Then, the plugin performs the check, and reports the status of the hosts and services back to the daemon. A check could involve a “ping” to see if it is up, measure a host’s disk space, and so on.
On the other hand, there are “passive checks”, which are initiated by external applications. Instead of the Nagios daemon doing a check, the external application submits data to the daemon.
In addition to reporting the status, a plugin can also add some performance information. Although Nagios itself cannot understand this data, you can ask it to store this data to a file or process it by executing commands. By using a plugin like N2RRD, you can save this data in a “round robin database”, for later querying and graphing.
Nagios provides a web interface to help you see this status information. You can also configure alerts via email. Moreover, there are plugins that can deliver alerts through SMS or other media.
### **Nagios Overview :**
![nagios](https://support.nagios.com/kb/assets/Screenshots/NRPE/01_Design_Overview.png)
## Installation : 
AWS INSTANCE(Nagios setup)
 Create an AWS Account and SetupAWS Instance.

Step 1 : Create Your EC2 Resources and Launch Your EC2 Instance
Before you can launch and connect to an Amazon EC2 instance, you need to create a key pair . You can create a key pair using the Amazon EC2 console and then you can launch your EC2 instance.
2. Create Key Pair 

To launch the EC2 instance : 
1. Open the Amazon EC2 console
2. Choose Launch Instance.
3. Choose an Amazon Machine Image (AMI), find an Ubuntu Server 18.04(free tier ) at the top of the list and choose Select.
4. Choose an Instance Type(General purpose -free tier)
5. Choose Review and Launch.
6. Choose Launch.
7. Select the check box for the key pair that you created( Existing key pair), and then choose Launch Instances.
8. Choose View Instances.
9. Choose the name of the instance you just created from the list.

Step 2 : Connect to Your Amazon EC2 Instance 
 Select your AWS Instance ,go to connect  ,You will get two options
Connecting to Your Linux Instance from Windows Using PuTTY or
Connecting to Your Linux Instance Using SSH 

To access your instance: 
 1. Open an SSH client. (find out how to connect using PuTTY for windows) 
 2. Locate your private key file (MYKEY.pem).The wizard automatically detects the key you used 
to launch the instance. 
 3. Your key must not be publicly viewable for SSH to work. Use this command if needed: 
    chmod 400 Your_Key_Name(.pem format)
 4. Connect to your instance using its Public DNS: 

Your Public DNS (eg. In compute.amazonaws.com format) 
       Example

ssh -i "your key path" ubuntu@your_public_DNS 

If you need any assistance connecting to your instance, please see our [Connection Documentation](https://docs.aws.amazon.com/console/ec2/instances/connect/docs)

### Setting up Nagios 

 Prerequisites :

In order to begin with the installation procedure, we will first install a few dependencies. These include the Apache web server and PHP for the web interface, as well as tools like gcc and make for compiling programs. Since Nagios uses CGI scripts, you cannot use a server like Nginx.
On Ubuntu(AWS), run the following command:

`sudo apt update`

`sudo apt-get install -y autoconf gcc libc6 make wget unzip apache2 php libapache2-mod-php7.2 libgd-dev`

Then, we will create a user for Nagios to use. Run the following command in order to do so:

`useradd nagios`

Finally, we will add this user to Apache’s user account. Depending on the distribution you are using, type in:

`usermod -a -G nagios www-data`

Now that we have the basic setup in place, we can install Nagios.
Head over to the releases page in order to grab the latest release of Nagios Core, and download it like so:

`wget -O nagioscore.tar.gz https://github.com/NagiosEnterprises/nagioscore/archive/nagios-4.4.3.tar.gz`

Extract this.

`tar xzf nagioscore.tar.gz`

`cd /nagioscore-nagios-4.4.3/`

The next step is to “configure” the project Makefiles to your system. Depending on your distribution, the commands are slightly different:

`./configure --with-httpd-conf=/etc/apache2/sites-enabled`

The next step, we will compile and install the Nagios components, by running:

`sudo make all`

The next step installs the binary files, CGIs, and HTML files.

`sudo make install`

Then next step installs the service or daemon files and also configures them to start on boot.

`sudo make install-daemoninit`

This installs and configures the external command file.

`sudo make install-commandmode`

Then installs the *SAMPLE* configuration files. These are required as Nagios needs some configuration files to allow it to start.

`sudo make install-config`

Then Install Apache Config Files

`sudo make install-webconf`

`a2enmod rewrite`

`a2enmod cgi`

Then Configure Firewall 

You need to allow  port 80 inbound traffic on the local firewall so you can reach the Nagios Core web interface.

`sudo ufw allow Apache`

Create nagiosadmin User Account

You'll need to create an Apache user account to be able to log into Nagios.
The following command will create a user account called nagios and you will be prompted to provide a password for the account.

`htpasswd -c /usr/local/nagios/etc/htpasswd.users nagios`

Start Apache Web Server
Need to restart it because it is already running.

`sudo systemctl restart apache2.service`

Start Service / Daemon

`sudo systemctl start nagios.service`

Update AWS Security Group
you need to open port 80 on the new AWS EC2 server to incoming traffic so you can connect to the new Nagios webpage.
* From the EC2 console select Security Groups from the left navigation pane.
* Select the Security Group applicable for the instance that Nagios was installed on and open the Inbound tab
* If there is no rule to allow HTTP traffic on port 80 then click edit in the Inbound tab to add a new rule
* Click on New Rule button
* Scroll down to select HTTP from the list of Type
* If you want to be able to access Nagios from anywhere then select Save, otherwise enter the IP address or range of IP address you want to be able to access it from then select Save.

Test Nagios:
Nagios is now running, to confirm this you need to log into the Nagios Web Interface.
Point your web browser to the ip address or FQDN of your Nagios Core server, for example:

`http://Nagios_server_IP/nagios`

`http://Public_DNS/nagios`

You will be prompted for a username and password. The username is nagios (you created it in a previous step) and the password is what you provided earlier.
Once you have logged in you are presented with the Nagios interface. Congratulations you have installed Nagios Core.

BUT WAIT ...

Currently you have only installed the Nagios Core engine. You'll notice some errors under the hosts and services along the lines of:

`(No output on stdout) stderr: execvp(/usr/local/nagios/libexec/check_load, ...) failed. errno is 2: No such file or directory `

These errors will be resolved once you install the Nagios Plugins, which is covered in the next step.

**Installing The Nagios Plugins**

Nagios Core needs plugins to operate properly. The following steps will walk you through installing Nagios Plugins.

Prerequisites:

Make sure that you have the following packages installed.

`apt-get install -y autoconf gcc libc6 libmcrypt-dev make libssl-dev wget bc gawk dc build-essential snmp libnet-snmp-perl gettext`

Downloading The Source

`wget --no-check-certificate -O nagios-plugins.tar.gz https://github.com/nagios-plugins/nagios-plugins/archive/release-2.2.1.tar.gz`

`tar zxf nagios-plugins.tar.gz`

Compile + Install

`cd /nagios-plugins-release-2.2.1/`

`sudo ./tools/setup`

`sudo ./configure`

`sudo make`

`sudo make install`

Test Plugins:

Point your web browser to the ip address or FQDN of your Nagios Core server, for example:

`http://Nagios_server_IP/nagios`

`http://core-013.domain.local/nagios`

Go to a host or service object and "Re-schedule the next check" under the Commands menu. The error you previously saw should now disappear and the correct output will be shown on the screen.

Service / Daemon Commands
Different Linux distributions have different methods of starting / stopping / restarting / status Nagios.

`systemctl start nagios.service`

`systemctl stop nagios.service`

`systemctl restart nagios.service`

`systemctl status nagios.service`

Now, if you visit http://<Nagios server IP>/nagios in a browser, you will be asked for a username and password. Once you enter the details, the following page opens:
If you can see this page, congratulations! You’ve installed Nagios correctly.

![Nagios Home page](https://www.booleanworld.com/wp-content/uploads/2018/03/NagiosScr1.png?escpb=184-0)

Exploring the web interface
The web interface allows you to take a quick look at the status of monitored hosts and services. A “service” in this context refers to some observable aspect of a system, like its disk space or memory consumption. By default, Nagios only monitors the host it is installed on. In order to get a basic overview, you can click on “Host Groups” on the left.

![host groups](https://www.booleanworld.com/wp-content/uploads/2018/03/NagiosScr2.png?escpb=184-0)

In the above example, you can see that “localhost” (which refers to the system where Nagios is installed) has a host status “UP”. Seven services are marked as “OK” and one is marked “critical”. On your system, you might find a different scenario than the one above.

If you want to see a detailed report about the hosts, click on “View Host Status Detail For All Host Groups”.

![localhost](https://www.booleanworld.com/wp-content/uploads/2018/03/NagiosScr3.png?escpb=184-0)

Similarly, you can click on “View Service Status Detail For All Host Groups” to view details about the services.

![service status detail for allhost group](https://www.booleanworld.com/wp-content/uploads/2018/03/NagiosScr4.png?escpb=184-0)

You can click on a particular entry to view more details about it. For example, here is the “Swap Usage” information page for the current node. You can also issue a number of service commands from the right, such as disabling the check.

![particular service details](https://www.booleanworld.com/wp-content/uploads/2018/03/NagiosSwap.png?escpb=184-0)


### Monitoring a remote host using NRPE
Installing the check_nrpe plugin
These steps should be run on the Nagios server. If you are inside the Nagios plugins directory, move out of it by running:

`cd..`

Then, go to the NRPE releases page and download the latest version like so:

`wget https://github.com/NagiosEnterprises/nrpe/releases/download/nrpe-3.2.1/nrpe-3.2.1.tar.gz`

Just like we did previously, extract the archive and move into the directory:

`tar -xf nrpe-3.2.1.tar.gz`

`cd nrpe-3.2.1`

Next, configure the “Makefiles” as shown below.

`./configure`

Then, run these two commands to build and install the plugin:

`make check_nrpe`

`make install-plugin`

Next, open the `/usr/local/nagios/etc/objects/commands.cfg` file. Here, we will define a `check_nrpe `command that will be used later in this article. Go to the end of the file and add the following snippet:
```
define command{
command_name check_nrpe
command_line $USER1$/check_nrpe -H $HOSTADDRESS$ -c $ARG1$> 
}
```

### Installing the NRPE daemon on the remote host

Now, log in to the remote host. Once you have logged in, open a root shell with su or sudo -s, and then create a “nagios” user for NRPE to run:

`sudo useradd nagios`

Then, if you are using Ubuntu, run the following commands:

`sudo apt update`

`sudo apt install -y autoconf automake gcc libc6 libmcrypt-dev make libssl-dev`

Since NRPE needs the Nagios plugins to perform its checks

**Installing The Nagios Plugins**

Nagios Core needs plugins to operate properly. The following steps will walk you through installing Nagios Plugins.

Prerequisites:

Make sure that you have the following packages installed.

`sudo apt-get install -y autoconf gcc libc6 libmcrypt-dev make libssl-dev wget bc gawk dc build-essential snmp libnet-snmp-perl gettext`

Downloading The Source

`sudo wget --no-check-certificate -O nagios-plugins.tar.gz https://github.com/nagios-plugins/nagios-plugins/archive/release-2.2.1.tar.gz`

`tar zxf nagios-plugins.tar.gz`

Compile + Install

`cd /nagios-plugins-release-2.2.1/`

`sudo ./tools/setup`

`./configure`

`make`

`make install`

**Install the NRPE Daemon on Remote Host :**

Prerequisites:
Make sure that you have the following packages installed.

`sudo apt-get update`

`sudo apt-get install -y autoconf automake gcc libc6 libmcrypt-dev make libssl-dev wget openssl`

Downloading the Source

`wget --no-check-certificate -O nrpe.tar.gz https://github.com/NagiosEnterprises/nrpe/archive/nrpe-3.2.1.tar.gz`

`tar xzf nrpe.tar.gz`

Compile

Note that if you want to pass arguments through NRPE you must specify this in the configuration option as indicated below. If you prefer to you can omit the --enable-command-args flag. Removing this flag will require that all arguments be explicitly set in the nrpe.cfg file on each server monitored.

`cd /nrpe-nrpe-3.2.1/`

`sudo ./configure --enable-command-args --with-ssl-lib=/usr/lib/x86_64-linux-gnu/`

`sudo make all`

Create User And Group:
This creates the nagios user and group.

`sudo make install-groups-users`

Install Binaries

This step installs the binary files, the NRPE daemon and the check_nrpe plugin.
If you only wanted to install the daemon, run the command make install-daemon instead of the command below. However it is useful having the check_nrpe plugin installed for testing purposes.

`sudo make install`

`sudo make install-daemon`

Install Configuration Files

`sudo make install-config`

Update Services File:
The /etc/service file is used by applications to translate human readable service names into port numbers when connecting to a machine across a network.

`sudo sh -c "echo >> /etc/services"`

`sudo sh -c "sudo echo '# Nagios services' >> /etc/services"`

`sudo sh -c "sudo echo 'nrpe 5666/tcp' >> /etc/services"`

Install Service / Daemon

This installs the service or daemon files.

`sudo make install-init`

`sudo systemctl enable nrpe.service`

Configure Firewall:
Port 5666 is used by NRPE and needs to be opened on the local firewall.

`sudo mkdir -p /etc/ufw/applications.d`

`sudo sh -c "echo '[NRPE]' > /etc/ufw/applications.d/nagios"`

`sudo sh -c "echo 'title=Nagios Remote Plugin Executor' >> /etc/ufw/applications.d/nagios"`

`sudo sh -c "echo 'description=Allows remote execution of Nagios plugins' >> /etc/ufw/applications.d/nagios"`

`sudo sh -c "echo 'ports=5666/tcp' >> /etc/ufw/applications.d/nagios"`

`sudo ufw allow NRPE`

Update Configuration File

The file nrpe.cfg is where the following settings will be defined. It is located:
`/usr/local/nagios/etc/nrpe.cfg`

allowed_hosts=

At this point NRPE will only listen to requests from itself (127.0.0.1). If you wanted your nagios server to be able to connect, add it's IP address after a comma.

`allowed_hosts=127.0.0.1,Nagios_server_IP`

dont_blame_nrpe=

This option determines whether or not the NRPE daemon will allow clients to specify arguments to commands that are executed. We are going to allow this, as it enables more advanced NPRE configurations.

`dont_blame_nrpe=1`

Start Service / Daemon

Different Linux distributions have different methods of starting NRPE.

`sudo systemctl start nrpe.service`

Test NRPE

Now check that NRPE is listening and responding to requests.

`/usr/local/nagios/libexec/check_nrpe -H 127.0.0.1`

 You should see the output similar to the following:

`NRPE v3.2.1`

If you get the NRPE version number (as shown above), NRPE is installed and configured correctly.

You can also test from your Nagios host by executing the same command above, but instead of 127.0.0.1 you will need to replace that with the IP Address / DNS name of the machine with NRPE running.

`/usr/local/nagios/libexec/check_nrpe -H remote_host_IP`

Service / Daemon Commands
Different Linux distributions have different methods of starting / stopping / restarting / status NRPE.
`sudo systemctl start nrpe.service`

`sudo systemctl stop nrpe.service`

`sudo systemctl restart nrpe.service`

`sudo systemctl status nrpe.service`

Configuring NRPE:

While NRPE is up and running, we haven’t set up the monitoring yet. While there is a built in command to check load averages, we have to make our own Nagios command to monitor disk usage. In order to do so, we should first find out the disks that are attached to system. Run the following command to see a list of disks and their usage levels:

`df -h`

You will get an output that looks like this:
```
Filesystem      Size  	Used 		Avail 		Use% 	Mounted on
udev            481M   	0  		481M    	0% 	 /dev
tmpfs            99M  	804K    	98M   	        1% 	 /run
/dev/sda1       7.7G  	2.1G  		5.7G 	        27% 	 /
tmpfs            492M   0  		492M 	        0%	 /dev/shm
tmpfs            5.0M   0  		5.0M   	        0% 	 /run/lock
tmpfs            492M   0  		492M   	        0% 	 /sys/fs/cgroup
/dev/loop0       91M   	91M     	0 		100      /snap/core/6350
/dev/loop1       18M    18M    	        0 	        100%     /snap/amazon-ssm-agent/930
/dev/loop2       90M    90M     	0               100% 	 /snap/core/6673
/dev/loop3       18M    18M   	        0 	        100%     /snap/amazon-ssm-agent/1068
tmpfs            99M     0              99M              0%      /run/user/1000
```
Here, look for the disk that is mounted on the location “/”. In the example above, it is /dev/sda3. Let us add a command to monitor the disk space. Open /usr/local/nagios/etc/nrpe.cfg and add a line like this at the end:

`command[check_sda3]=/usr/local/nagios/libexec/check_disk -w 20% -c 10% -p /dev/sda3`

Here, we have named our command check_sda1. You can give it any name, as long as you are consistent with your scheme. Then, we define the command. Here, we said that the check_disk plugin should give us a “warning” when the disk space is at 20% or lower. If the disk space falls to 10% or lower, it should mark the status as “critical”.

Simmilarly,like check_sda3, we can define our own command for cheking differnt services. e.g. check_ruby,check_apache .

After you make these changes, restart the NRPE service with:

`sudo systemctl restart nrpe`

**Configuring the Nagios server**

Now, we need to tell the Nagios to reach out to the remote host to collect statistics. First, let us enable the directory from which Nagios reads server configuration files. Open the /usr/local/nagios/etc/nagios.cfg file and find this line:`#cfg_dir=/usr/local/nagios/etc/servers`

Remove the# in front to uncomment the line. Save and exit your text editor, and then create a `.cfg` file under `/usr/local/nagios/etc/servers`. We will name ours as `/usr/local/nagios/etc/servers/host.cfg`. Regardless of the name you choose, open it in a text editor and type in the following contents:

```
define host {
			use                             linux-server
			host_name                       <Remote server hostname>
			alias                           <An alias for your server, can contain spaces>
}
```

In this above snippet, we have used max_check_attempts to set number of times that Nagios will retry the host check command if it returns any state other than an OK state. Then, we have used check_period to control when the host should be checked. Here, we have set it to 24x7, which has its usual meaning. The notification_interval directive controls the time after which any notifications will be resent. Here, we have set it to 3 minutes. (So far, we haven’t configured notifications yet, but we will do so in the next section.) Finally, we use notification_period to tell Nagios when it should send out alerts.

Next, add in the following text to monitor the load average and disk usage:
```
define service {
		use                             generic-service
 		host_name                       <Remote server hostname>
		service_description             CPU load
		check_command                   check_nrpe!check_load
}

define service {
 		use                             generic-service
 		host_name                       <Remote server hostname>
 		service_description             /dev/sda3 free space
		check_command                   check_nrpe!check_sda1
}
```

Save the file and restart Nagios with:

`systemctl restart nagios`

Now, you can find details of the host in the Host/Status details.

![remote host services](https://www.booleanworld.com/wp-content/uploads/2018/03/NagiosScr6.png?escpb=184-0)

**Services For REMOTE SERVER **

**1. Monitor Memory Uses**

This step should be on remote host .

A Nagios plugin is available to monitor memory uses on Linux system. You can download the check_mem.pl and configure with NRPE daemon. Download check_mem.pl using the following command and copy it to Nagios plugins directory. 

`cd /usr/local/nagios/libexec/`

`wget https://raw.githubusercontent.com/justintime/nagios-plugins/master/check_mem/check_mem.pl`

`chmod +x check_mem.pl`

Edit NRPE configuration file and add a command to check memory uses like below. This will not calculate the swap memory in results

`command[check_mem]=/usr/local/nagios/libexec/check_mem.pl -f -w 20 -c 10`

-w 20 – Send a warning message if free memory is less 20% of the total memory.

-c 10 – Send a critical message if free memory is less 10% of the total memory.

Add following service in host.cfg file on nagios server.

```
define service {                                                                                                                
 		use                            generic-service                                                   
 		host_name                      <Remote server hostname>                                
 		service_description            check memory status                                        
		check_command                  check_nrpe!check_mem                                
}    
```

Let’s verify configuration by running check_nrpe command from the Nagios server.

```
ubuntu@ip-172-31-00-99:/usr/local/nagios/libexec$ ./check_nrpe -H <Remote host IP> -c check_mem
WARNING - 15.6% (157580 kB) free!|TOTAL=1007528KB;;;; USED=849948KB;806022;906775;; FREE=157580KB;;;; CACHES=718348KB;;;;
```

**2. Mongo DB Peocess**

Edit NRPE configuration file and add a command to check mongod process.
Note : check_procs ,this plugin already install in libexec directory.

`command[check_mongo_process]=/usr/local/nagios/libexec/check_procs -C mongod -w 1:1 -c 1:1`

Add following service in host.cfg file on nagios server.

```
define service {                                                                                                                
 		use                              generic-service                                                   
 		host_name                        <Remote server hostname>                                
 		service_description              check memory status                                        
		check_command                    check_nrpe!check_mongo_process                                                                 
}   
```

**3. Check Sidekiq Process Running or Not**

Go to `cd /usr/local/nagios/libexec/ `

`sudo touch check_process_running.sh  `

`sudo chmod +x check_process_running.sh`

`sudo nano check_process_running.sh`

Copy paste the following code. 

```
#!/bin/bash
#
## Created by Anthony Affee <anthonyaffee@woboinc.com> - 5-20-2015
#
## Originally created to monitor Taxware Process on a Linux Server.
## Version 1.0
#
## Simple Bash Shell Script that is used to check if a process is running
#
SERVICE=$1
PROCESS=$2

ps_out=`ps -ef | grep $1 | grep -v 'grep' | grep -v $0`
result=$(echo $ps_out | grep "$1")
if [[ "$result" != "" ]];then
    echo "$PROCESS OK - $SERVICE is Running"
    exit 0
elif [[ "$result" == "" ]];then
    echo "$PROCESS CRITICAL - $SERVICE is NOT Running"
    exit 2
else
    echo "$PROCESS UNKNOWN - $SERVICE May Not be Running"
    exit 3
fi
```

Edit NRPE configuration file and add a command to check process running or not.

`command[check_sidekiq]=/usr/local/nagios/libexec/check_process_running.sh sidekiq sidekiq`

 Add following service in host.cfg file on nagios server.

```
define service {                                                                                                                
 		use                              generic-service                                                   
 		host_name                        <Remote server hostname>                                
 		service_description              check memory status                                        
		check_command                    check_nrpe!check_sidekiq                                    
}                                                                                                                           
```
**4. Check Sidekiq Process DB / Redis**

`sudo touch check_sidekiq_queue`

`sudo nano check_sidekiq_queue`

add following code into it:

```
#!/bin/bash
# ========================================================================================
# Sidekiq Queue Size Nagios Check
#
# (c) Wanelo Inc, Distributed under Apache License
#
# Usage:
# To check a regular queue:
#        ./check_sidekiq_queue [ -h <host> ] [-p <port> ] [ -a <password> ] [ -q <default> ] [ <-n mq> ] [ -d <redis-db> ] [-w <warn_perc>] [-c <critical_perc>] [-i <ignore_queues>]
# Eg:    ./check_sidekiq_queue -w 500 -c 2000   # warning at 500 or higher used, critical at 2000 or higher
#
# To check schedule or retry (system) queue:
#        ./check_sidekiq_queue [ -h <host> ] [ -a <password> ] [ -s <schedule|retry> ] [ <-n mq> ] [ -d <redis-db> ] [-w <warn_perc>] [-c <critical_perc>]
#
# ========================================================================================

# Nagios return codes
STATE_OK=0
STATE_WARNING=1
STATE_CRITICAL=2
STATE_UNKNOWN=3

WARNING_THRESHOLD=500
CRITICAL_THRESHOLD=1000
QUEUE="default"
SYSTEM=""
NAMESPACE=""
HOST="127.0.0.1"
PORT="6379"
PASS=""
DB=0

# Parse parameters
while [ $# -gt 0 ]; do
    case "$1" in
        -d | --db)
                shift
                DB=$1
                ;;
        -h | --hostname)
                shift
                HOST=$1
                ;;
        -p | --port)
                shift
                PORT=$1
                ;;
        -a | --password)
                shift
                PASS=$1
                ;;
        -q | --queue)
                shift
                QUEUE=$1
                ;;
        -i | --ignore_queues)
                shift
                IGNORE_QUEUES=$1
                ;;
        -n | --namespace)
                shift
                NAMESPACE=$1
                ;;
        -s | --system)
                shift
                SYSTEM=$1
                ;;
        -w | --warning)
                shift
                WARNING_THRESHOLD=$1
                ;;
        -c | --critical)
                shift
                CRITICAL_THRESHOLD=$1
                ;;
        *)  echo "Unknown argument: $1"
            exit $STATE_UNKNOWN
            ;;
        esac
shift
done

PATH=/opt/local/bin:$PATH
NODENAME=$HOSTNAME

ERR=/tmp/redis-cli.error.$$
rm -f $ERR

function result {
  DESCRIPTION=$1
  STATUS=$2
  echo "SIDEKIQ $DESCRIPTION : ${NODENAME} ${QUEUE_SIZE} on ${QUEUE}|sidekiq_queue_${QUEUE}=${QUEUE_SIZE};${WARNING_THRESHOLD};${CRITICAL_THRESHOLD}"
  rm -f $ERR
  exit $STATUS
}

if [ "$QUEUE" != "default" -a -n "$SYSTEM" ]; then
  result "CRITICAL invalid usage: pass -q or -s but not both", $STATE_CRITICAL
fi

if [ -n "$IGNORE_QUEUES" -a "$QUEUE" != "all" ]; then
  result "CRITICAL invalid usage: ignore_queues can only be used with QUEUE = all as value", $STATE_CRITICAL
fi

if [ -n "$SYSTEM" -a "$SYSTEM" != "schedule" -a "$SYSTEM" != "retry" ] ; then
  result "CRITICAL invalid usage: -s expect one of schedule or retry", $STATE_CRITICAL
fi

if [ ! -z "$PASS"  ]; then
  PASS="-a $PASS"
fi

if [ ! -z "$NAMESPACE"  ]; then
 NAMESPACE="$NAMESPACE:"
fi

if [ -n "$SYSTEM" ]; then
  QUEUE_SIZE=`redis-cli -h $HOST -p $PORT $PASS -n $DB zcard ${NAMESPACE}$SYSTEM 2>$ERR | cut -d " " -f 1`
  QUEUE=$SYSTEM
elif [ "$QUEUE" == "all" ]; then
  ALL_QUEUES=`redis-cli -h $HOST -p $PORT $PASS -n $DB smembers queues 2>$ERR`
  QUEUE_SIZE=-1
  QUEUE="none"
  for EACH_QUEUE in $ALL_QUEUES; do
    [[ "$IGNORE_QUEUES" == *"$EACH_QUEUE"* ]] && continue
    THIS_QUEUE_SIZE=`redis-cli -h $HOST -p $PORT $PASS -n $DB llen ${NAMESPACE}queue:$EACH_QUEUE 2>$ERR | cut -d " " -f 1`
    if [ "$THIS_QUEUE_SIZE" -gt "$QUEUE_SIZE" ]; then
      QUEUE_SIZE=$THIS_QUEUE_SIZE
      QUEUE=$EACH_QUEUE
    fi
  done
else
  QUEUE_SIZE=`redis-cli -h $HOST -p $PORT $PASS -n $DB llen ${NAMESPACE}queue:$QUEUE 2>$ERR | cut -d " " -f 1`
fi

if [ -s "$ERR" ];  then
  QUEUE_SIZE=`cat $ERR`
  result "CRITICAL" $STATE_CRITICAL
fi

if [ $QUEUE_SIZE -ge $WARNING_THRESHOLD ] && [ $QUEUE_SIZE -lt $CRITICAL_THRESHOLD ]; then
  result "WARNING" $STATE_WARNING
elif [ $QUEUE_SIZE -ge $CRITICAL_THRESHOLD ]; then
  result "CRITICAL" $STATE_CRITICAL
else
  result "OK" $STATE_OK
fi

# ensure that output from stderr is cleaned up
rm -f $ERR
```

afetr that do this:

`sudo chmod +x check_sidekiq_queue`

Edit NRPE configuration file and add a command to check Sidekiq process DB.

`command[check_redis]=/usr/local/nagios/libexec/check_sidekiq_queue -h 127.0.0.1 -q activity -w 200 -c 1000`

Add following service in host.cfg file on nagios server.
```
define service {                                                                                                                
 		use                              generic-service                                                   
 		host_name                        <Remote server hostname>                                
 		service_description              check memory status                                        
		check_command                    check_nrpe!check_redis                                      
}   
```
### Configure Email.

At this point, we have a working Nagios configuration, and we can see any problems in the web interface. However, it is more useful if we get notifications instead. By default, Nagios assumes that your system has a /bin/mail command using which it can deliver emails. However, in this article, we will deliver our emails through SMTP, with a service like Gmail .

This steps should be on Nagios server.

Step 1: Make sure your Ubuntu Repository, is up to date.

`sudo apt-get update`

Step 2: Install sSMTP

`sudo apt-get install ssmtp`

Step 3 : Configure sSMTP

`sudo nano /etc/ssmtp/ssmtp.conf`

<pre><code> 
#
# Config file for sSMTP sendmail
#
# The person who gets all mail for userids < 1000
# Make this empty to disable rewriting.
root=<b>MyEmailAddress@gmail.com</b>
# The place where the mail goes. The actual machine name is required no
# MX records are consulted. Commonly mailhosts are named mail.domain.com
mailhub=<b>smtp.gmail.com:587</b>
AuthUser=<b>MyEmailAddress@gmail.com</b>
AuthPass=<b>MyPassword</b>
UseTLS=YES
UseSTARTTLS=YES
# Where will the mail seem to come from?
rewriteDomain=<b>gmail.com</b>
# The full hostname
hostname=<b>Nagios server hostname</b>
# Are users allowed to set their own From: address?
# YES – Allow the user to specify their own From: address
# NO – Use the system generated From: address
FromLineOverride=YES
</code></pre>

Step 4: Add reverse aliases

`sudo nano /etc/ssmtp/revaliases`

Add the line:

<pre><code>root:<b>MyEmailAddress@gmail.com</b>:smtp.gmail.com:587</code></pre>

Now ,Install Mailutils

`sudo apt install mailutils`

then type ,
`which mail`
you get output like this.
`usr/bin/mail `

Now, open the ` /usr/local/nagios/etc/objects/commands.cfg` file. Here, find the block with the command_name value set to notify-host-by-email. This block contains commands that are used to send out mails when there is a problem with a host. Below the command_name line, there is a command line that looks like this:

`command /usr/bin/printf "%b" ... | /bin/mail -s ....`

Replace the part containing `/bin/mail` with `/usr/bin/mail`. Repeat this process for the block containing the notify-service-by-email .

First, if you want to use a service like Gmail, ensure that access for “less secure apps” is enabled. This is required so that non-interactive applications can send out mail.
Then, open the `/usr/local/nagios/etc/objects/contacts.cfg` file. Inside this file, there will be a contact block with an email directive. Find the line and add the email address where you want alerts to be delivered.

```
define contact{
....... 
email            <the email address where alerts wil be delivered>
 ..... 
}
```

Save this file and exit the editor. 

`Restart the nagios.`

### Conclusion :

In this article, we installed Nagios and configured it to monitor another host. We have also seen a few examples of how to write your own commands and how to configure alerting.