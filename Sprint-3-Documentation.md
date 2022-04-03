## CVE
~~[[CVE: 2020-16602]Razer Chroma SDK Server 3.16.02 - Race Condition Remote File Execution](https://www.exploit-db.com/exploits/49106)~~

[[CVE: 2019-15627] Trend Micro Deep Security Agent 11 - Arbitrary File Overwrite](https://www.exploit-db.com/exploits/47751)

## Setup
* Obtain a 32 bit Windows 8 or Windows Server 2012 VM
* Go to the CVE exploit-db.com page and download the vulnerable version of the Trend Micro Deep Security Agent 11 software.
* Extract the downloaded.zip file and run the installer.
* Download the tools from [https://github.com/googleprojectzero/symboliclink-testing-tools](https://github.com/googleprojectzero/symboliclink-testing-tools), Python, and the python module 'watchdog' and make sure they are installed properly.
* Create a python script file with the script provided on the CVE's exploitdb page. 
> * There are a few lines in the script that need to be updated if you installed the most recent version of python on the windows 8 machine. Look over the script and make sure every time is uses _print_ that the message to be printed is in parenthesis ().

***

### Simple Exploit (Deleting the dsa_control.cmd file to compromise the Deep Security Agent)
* Run the script and open internet explorer.
* Navigate to any website that uses Java script such as YouTube and check to see if the dsa_control.cmd has been deleted. If it is still there keep refreshing the page until the file has been deleted.

***

### Complex Exploit (Overwriting the dsa_control.cmd file with a custom malicious file)
* Create another VM that will act as a webserver host for the malicious file.
* Create the malicious webpage on your webserver vm starting with the normal html script tags and about 4096 bytes of garbage before putting in your malicious payload.
* Run the script on the windows 8 VM and open internet explorer.
* Instead of navigating to any webpage with javascript, navigate to your malicious webserver and it should overwrite dsa_control.cmd with your malicious payload. If not keep refreshing the malicious webpage until it does.