####On every machine(Except windows)
######Added user:

      adduser dail3

      adduser cfranz
      
      adduser madhvilaxman

######Add users to sudo group

      usermod -aG dail3 sudo
     
      usermod -aG cfranz sudo

      usermod -aG madhvilaxman sudo

####On windows machine
######Added user

      Go to Start->Administrative Tools->Active Directory Users and Computers

      then right click on User->New->user

      then add user dail3, cfranz, madhvilaxman