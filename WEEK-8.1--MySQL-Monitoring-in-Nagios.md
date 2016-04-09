### My SQl monitoring in Nagios

**In**   
`/etc/nagios-plugin/config/mysql.cfg`
* Change the `check_command` to `check_mysql_cmdlinecred!$USER3$!$USER4$`



**In**   
`/etc/nagios3/resources.cfg`
* Add user name and password for the nagioscheck  
``$USER3$ = nagioscheck``   
``$USER4S = P@ssword2``


Restart nagios `sudo service restart nagios3`



