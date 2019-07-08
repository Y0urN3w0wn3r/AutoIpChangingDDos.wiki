Today, we are going to discuss about a similar tool called DSH. It stands for Distributed shell (or dancer’s shell). Using DSH, we can run a linux command on multiple hosts at a time. It is free and open source utility written using C programming language.
DSH – Run A Linux Command On Multiple Hosts At A Time
Install DSH<br>
`$ sudo apt-get install dsh`

Configure DSH

We have installed dsh. Let us now configure DSH to execute commands over multiple hosts. To do so, first edit DSH configuration file and set the remote shell value from rsh to ssh.

On DEB based systems:

`$ sudo vi /etc/dsh/dsh.conf`

`remoteshell =ssh`

Next, we need to add the remote hosts where we want to execute the commands.

To do so, create/edit the machines.list file and add the remote hosts.

`$ sudo vi /etc/dsh/machines.list`


Add the remote host’s IP or Hostname one by one as shown below.

`192.168.43.100 `
`192.168.43.101`

Next to use it with this script run 

`dsh -ac ./run.sh`

NOTE: TO USE DSH YOU NEED TO SETUP SSH KEY AUTHENTICATION TO AVOID NEEDING TO TYPE IN THE PASSWORD FOR EACH SERVER 

