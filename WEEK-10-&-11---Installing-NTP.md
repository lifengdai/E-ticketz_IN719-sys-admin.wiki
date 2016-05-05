1. In the Nodes.pp file include the NTP package for synchorinizing and keeping the machines up-to-date
`package { 'ntp': ensure => present }`   

2. Run the `sudo puppet agent --server=mgmt.micro-agents.net --no-daemonize --verbose`   on the Management Machine.

3. Check the Nagios page for updates. 