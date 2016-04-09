###Debian Packages
A good package management system that makes updating, installation and removing of software packages easy.


**On the Db Machine:**   


**Management Machine:**
`Home /interactive_cowsay_package/ usr/bin`   //Find the name of the interactive_cowsay file    
* Created a new sub directory under the HOME directory called `interactive_cowsay_package.`

****Permissions:****
* `Root` owns the user sub directory and everything under it.
* `Interactive_Cowsay:` Everybody can read and execute it. 

**->**Created new sub directory under ->`Interactive_Cowsay_package /DEBIAN`
*   Created 3 text files under` /DEBIAN : control, postinst,prerp`    
//Attach files on WIKI

****Text Files under DEBIAN (sub folder): ****    
* Control – contains information about the package.        
* Postinst – Is a shell Script that performs the tasks that must be done after the packages files are installed.      
* Prerm – Is a shell script that performs the activities that must be done before removing the packages files when uninstalling.


