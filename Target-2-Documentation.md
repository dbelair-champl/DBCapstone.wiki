# CVE 50038 
Software Used:

Windows 10

Wise Care 365.5.6.7.568

## Build Steps
First setup and network a Windows 10 Server VM. This will be the target machine that will contain the vulnerability on it. 

Next download the Wise Care Cleaner installer from [here](https://www.exploit-db.com/exploits/50038). Run the installer with default settings. Once installation is finished run this command:

`icacls "C:\Program Files (x86)\Wise" /grant "BUILTIN\Users":W`

Now that the users group write access to the folder create a base level user account by running the following command:

`net user gandalf gl@mdr1ng /add`

This is the vulnerable user level account the attackers will remote into. (Students have already cracked Gandalf's account in a previous lab.

