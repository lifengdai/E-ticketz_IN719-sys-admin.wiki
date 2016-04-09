**ADD USERS**

1)Add a NEW USER ON WINDOWS (AD):  
* Open `cmd   `
* Run the `lusrmgr.msc command `
* Select USERS -> RightClick-> Select New User
* Enter the Required Details including : Fullname, Passwords, Confirm the password
* Tick the box "User must Change password on Next Login"
* Click Create.


2)Add a NEW USER ON THE LINUX MACHINES (DB,STORAGE,APP,MANAGEMENT)   
* `sudo useradd -d /home/ -m -s /bin/bash`
* `sudo passwd`
* Enter a Temp password
* Confirm the Temporary password by re-entering the password
* `change -d 0`
* And Done

-------------------------------------------------------------------------------------------------------------------------
**ADD USERS TO A SPECIFIC GROUP**   

1)ADD USER TO A GROUP ON WINDOWS  
* Open cmd
* Run the `lusrmgr.msc command `
* Click on Users
* Find the User and Right Click on that user to add them to a specific group
* Click on Properties -> Member of -> Click ADD
* Click the Advanced Tab 
* Select Find Now
* Double-click the required group that the user should be a part of
* click OK for all the remaining pop-up windows until finish.    


2)ADD USER TO A GROUP -LINUX (DB,STORAGE,APP,MANAGEMENT)       
`sudo usermod -a -G`   


-------------------------------------------------------------------------------------------------------------------------
**REMOVE USERS FROM A SPECIFIC GROUP**    

1)REMOVE USERS FROM A GROUP - WINDOWS MACHINE   
* Open cmd and Run the `lusrmgr.msc command `   
* Click on Users and Find the User.
* On the Selected USER -->Right Click to remove it from the group
* Click on Properties and -> Member of
* Select the specific group that you want to REMOVE THE USER from.
* click ok for all pop-up windows until finish.       

2)REMOVE USERS FROM A GROUP - LINUX   
`sudo gpasswd -d`   


-------------------------------------------------------------------------------------------------------------------------
