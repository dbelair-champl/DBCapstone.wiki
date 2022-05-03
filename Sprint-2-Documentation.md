## Exploit
[Windows PrivEsc - SeBackupPrivilege](https://www.youtube.com/watch?v=pWkWIa2dfHY&t=422s)

## Setup
### Windows Setup
* Obtain a Windows 10 ISO and create the target VM for this exploit.
* Open Powershell as administrator and create a new user that will be used for the exploit.
> `net user arwen_svc Vilya123 /add`
* Check to see that the user was created successfully.
> `net user`
* Add the new user to the Remote Management Group.
> `net localgroup "Remote Management Users" arwen_svc /add
* Enable PSRemoting.
> `Enable-PSRemoting -Force`
* Install the module Carbon.
> `Install-Module -Name Carbon`
* Enable script running on the system.
> `Set-ExecutionPolicy RemoteSigned`
* Import the Carbon Module.
> `Import-Module Carbon`
* Grant SeBackupPrivilege to the created user.
> 'Grant-Privilege' -Identity arwen_svc -Privilege SeBackupPrivilege`
* Ensure the created user has SeBackupPrivilege.
> `Test-Privilege' -Identity arwen_svc -Privilege SeBackupPrivilege`
### Kali Setup
* Obtain a Kali VM and create the attacker box for this exploit.