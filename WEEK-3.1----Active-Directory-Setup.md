### # Active Directory Setup AND INSTALLATION ON WINDOWS SERVER 2012 
Active Directory is used as a centralised database for uses for the web application that we will be using later during the semester. 

### #Virtual Machine (Ad)
Active directory Setup done on the Windows machine (ad) in order to create users and assign groups.

**Windows Machine:**

**Active Directory**
* `Operations:`Windows Machine
* `IP Address:` 10.25.1.65
* `Services and Applications:`Power Shell, Administrative tools.
* `Domain name:` (New Forest) directory.micro-agents.net 
* `Domain (admin users):` madhvilaxman, dailr3, chris frantz
* `Organization unit: `Own Cloud Users
* `Own cloud Users:` New domain account user: Joe Bloggs     

**Script created upon installation:  //Attach Script from Ad   **
* Created a new Forest (Domain) ->`Directory.micro-agents.net`, that is used as the main domain controller.    
* Prerequisites checks have been performed.    
* Rebooted the system upon installation in order to ensure that the configuration has been successfully installed and passed the required checks.   
* Created new Domain (Admin) Accounts who are members of the Domain Admins group.    
* Also created a new Organizational Unit in directory.micro-agents.net domain called Own Cloud Users.    
* Added a new domain account for a user name Joe Bloggs within this Organizational Unit.    
* Power shell : to see the updated users. 

**On the AD Machine**     
Open Power Shell and Ran the Script `ADInstallScript`


1)To add a NEW USER   
* Click on Tools 
* Select Active Directory Users and computers
* Right click and select users 
* Select "New User" and fill out the required fields
* Enter a Password and click Next
* Ensure that User must change password at next logon is ticked and click next and finish.

2) ADD GROUP   
* Open Server Manager    
* Click on Tools and select Active Directory Users and Computers     
* Right Click on Users
* Select New Group
* Specify a Group name and the click OK

3)TO ADD USER TO A SPECIFIC GROUP    
* Open Server Manager    
* Click on Tools and select Active Directory Users and Computers   
* Select the User and select ADD to group 
* Enter the name of the group and select OK
 




