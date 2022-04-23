## CVE
~~[[CVE: 2020-7991]Adive Framework 2.0.8 - Cross-Site Request Forgery (Change Admin Password)](https://www.exploit-db.com/exploits/47966)~~

[[CVE: 2021-21184]Docker Container Privilege Escalation](https://nvd.nist.gov/vuln/detail/CVE-2021-21284)

[Linux Privilege Escalation - Docker Group](https://www.youtube.com/watch?v=pRBj2dm4CDU)

## Setup
* Obtain an Ubuntu VM ISO and set up the Ubuntu box that will host Docker with it.
* Install Docker on the Ubuntu VM.
* Create a low privilege account without sudo access in the Docker group on the Ubuntu VM (lowpriv_elf).
* Install SSH on the Ubuntu VM.
* Setup a Kali VM on the same network as the Ubuntu VM.

## Execution
* From the Kali VM, SSH into the lowpriv account on the Ubuntu VM.