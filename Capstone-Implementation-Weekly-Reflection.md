**Week 1 (1/17-1/23)**- Met with Devin and the other Targetting Capstoners. I have selected Log4j as my exploit for sprint 1. Researched Log4j but had a hard time finding useful resources for replicating the exploit and finding the vulnerable software. Did not begin building the target server yet.

**Week 2 (1/24-1/30)** - Met with Devin again, he suggested I look on Youtube for videos on replicating the exploit. Found a good youtube video on Log4j and began setting up the basics of the target server VM.

**Week 3 (1/31-2/6)** - I was able to get a proof of concept for how the log4j exploit works by doing it locally on the Windows 10 target VM in Minecraft, but I am having trouble getting it to work remotely from the attacker kali box. My initial plan to keep the Minecraft side of things simple by just having a single player world and opening it to LAN does not work so I will need to set up an actual Minecraft Server in the virtual environment.

**Week 4 (2/7-2/13)** - Made good progress on researching how to host your own Minecraft Server. I think I almost have it down and will be able to test the remote log4j exploit soon! The only issue I'm still having I think is due to the hardware limitations of the Windows 10 VM but with a little more research and a few tweaks I should be able to get the server functional enough for the lab.

**Week 5 (2/14-2/20)** - I have a Minecraft Server set up on the Windows 10 VM, however I can only get it to run for about 5 minutes before it crashes which makes the exploit difficult to replicate and automate. The problem might be caused by not allocating enough RAM when I created the windows 10 VM. I may have to create another VM with more beef to it and reinstall everything.

**Week 6 (2/21-2/27)** -

**Week 7 (2/28-3/6)** -

**Week 8 (3/7-3/13)** - Began Working on Sprint 3. I have selected an exploit involving Razer Synapse, the software used for managing Razer hardware like Mice and Keyboards. The exploit is a remote file execution done using a portion of Razer Synapse, Razer Chroma SDK Server. This will be a very interesting exploit for me to build a target for since I have a Razer mouse and have Razer Synapse installed on my personal computer.

**Week 9 (3/21-3/27)** - I have set up the base Windows 10 box that would host the vulnerable version of Razer Chroma SDK Server, however I discovered that it is impossible to get old versions of Razer software so I have to shift gears to a new vulnerability. I have decided to go with an arbitrary file overwrite vulnerability in Trend Micro Deep Security Agent 11. I am disappointed I could not do the Razer exploit because it is a software I am familiar with and I know nothing about this Security Agent software, but doing an arbitrary file overwrite exploit is interesting to me because I have not seen one before. The vulnerable software requires a 32 bit operating system so I couldn't use the same Windows 10 64 bit box I was using for the Razer exploit. I will have to find a 32 bit Windows 10 iso. Found a 32 bit iso but it is Windows 8. Everything should still work with the older OS and it will throw the sec-335 students for a loop to not be working with Windows 10. I have begun replicating the exploit.

**Week 10 (3/28-4/3)** - 