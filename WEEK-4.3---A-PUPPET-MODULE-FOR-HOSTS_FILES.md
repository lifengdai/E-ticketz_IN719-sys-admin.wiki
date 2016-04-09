### Use of Puppet's variables, conditionals, templates

### Module Setup

**Mgmt Machine**

1)Created a module(sub directory in the modules folder) for the `hosts_file (etc/ puppet/modules/hosts_file)`

2)Created 3 sub directories under hosts_file names `manifests, files, templates`.

3)Created an init.pp file under the manifest sub directory ( `cd /etc/ puppet/modules/hosts_file/manifests/init.pp`)

4) Create entries for each of the hosts (`debian ,windows ,ubuntu)`

5) in the templates folder( `cd /etc/ puppet/modules/hosts_file/templates`) create 3 files called `debhosts.erb, winhosts.erb, ubunhosts.erb` (`cd /etc/ puppet/modules/hosts_file/templates/debhosts.erb`)

6) The format for the `ubunhosts.erb `files varies slightly ie it first includes the Ip address of the machine, the hostname and then the name of the local host compared to the other 2 files where the local host name comes first followed by the hostname. 

