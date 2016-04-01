### # Active Directory Setup
Active Directory is used as a centralised database for uses for the web application that we will be using later during the semester. 

### #Virtual Machine (Ad)
Active directory Setup done on the Windows machine (ad) in order to create users and assign groups.

**Windows Machine:**

_* Name:_ Ad 
* _Operations:_ Windows Machine
* _IP Address:_ 10.25.1.65
* _Services and Applications:_ Power Shell, Administrative tools.
* _Domain name:_ (New Forest) directory.micro-agents.net 
* _Domain (admin users):_ madhvilaxman, dailr3, chris frantz
* _Organization unit:_ Own Cloud Users
* Own cloud Users: _ New domain account user: Joe Bloggs 


Script created upon installation:  //Attach Script from Ad

* Created a new Forest (Domain) ->Directory.micro-agents.net, that is used as the main domain controller. 
Prerequisites checks have been performed. 
Rebooted the system upon installation in order to ensure that the configuration has been successfully installed and passed the required checks.
* Created new Domain (Admin) Accounts who are members of the Domain Admins group.
* Also created a new Organizational Unit in directory.micro-agents.net domain called Own Cloud Users. 
Added a new domain account for a user name Joe Bloggs within this Organizational Unit.
* Power shell : to see the updated users. 

//Add methods for creating users on Active Directory


