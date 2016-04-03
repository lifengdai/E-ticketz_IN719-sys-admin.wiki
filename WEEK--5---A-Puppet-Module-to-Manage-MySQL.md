### MySQL Module Setup 


**On the Training Machine**

1) This is a spare machine that we is used for our own use. 

2)Installed the MySql Module 

-->sudo apt-get update (sudo apt-get install MySQL -server) // Manually Installed MySQL on the training machine.

3) Used WinScp to copy the files ( cd /etc/ mysql/debian-start and my.cnf) to the Mgmt machine.

**On the Mgmt Machine**

1)First Create the mysql module(sub directory under puppet(cd /etc/puppet/modules/mysql)

2)Create 3 sub directories under the mysql module ( cd /etc/puppet/modules/mysql/manifest, templates,files).

3) Copy the debian-start and the my.cnf file from the Training machine to the mgmt machine (using Winscp) under (/etc/puppet/modules/mysql/files).// Place those files under the "files" sub directory in the mysql folder.

4) Create 4 files under the manifest sub-directory called init.pp, install.pp, config.pp, service.pp (/etc/puppet/modules/mysql/manifests/init.pp)

5)See Attached files for the init.pp, install.pp, config.pp, service.pp 

**init.pp**

Created a Class in this file "class mysql" which configures the mysql ,declares the service that is running and the config file that is required.

**install.pp**
Created another class mysql::install class that ensure the mysql package will be installed and defines the user and the group.

**config.pp**
Created a class called class mysql::confi that has resource directives. The notify directive will notify the mysql service i.e mysql daemon will be restarted whenever its configuration changes

**service.pp**
Created a class mysql::service which makes sure that the mysql service is running and will restart if any configurations will be changed.

After that cd /etc/ puppet/manifests/nodes.pp 
--> Included the "include mysql" in the node definition of the db server. 












