<h1>Patch Management via Action1, documenting reports and audits </h1>

<h2>Description</h2>
This lab consists of utilizing a free patch management tool called Action1. This is incredibly helpful for software deployment, the which lets us keep a system up to date and fix any existing bugs. Applying this in an organization may provide a more secure infrastructure and compliance. Documenting is essential and shouldn't be overlooked; this powerful tool also has a documentation feature, this gives us the ability to write down deployment details for another user and do audits. Patch management is important in cybersecurity, since it complies with ISO 27001 framework and is used for risk management. I will be showcasing the key features of Patch Management and how effective it is.
<br />


<h2>Software Used</h2>

- <b>Latest version of VirtualBox</b> 

<h2>Environments Used </h2>

- <b>Windows Server 2016</b>
- <b>Windows 11</b>
<h2>Walk-through:</h2>

<p align="center">
Headed over to the official Action1 website and downloaded the agent that matches my OS (msi file).  <br/>
<img src="https://i.imgur.com/7d7DK6Q.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
A challenge I faced was sharing the local file to the VM, this was due to not having the Guest Additions, something that should be done as soon as installing the OS. Guest additions are essential for several VM tasks, for example: improved screen resolution, sharing folders, integrating mouse automatically, etc. I did this by inserting the CD image in 'devices' section in the VM toolbar and running the 'amd64' application file. <br/>
 <br />
<img src="https://i.imgur.com/sMfUTPx.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Something that I also should've done right after Guest additions was creating a folder (I tried doing this without Guest additions, that' where I got confused). Now that I was able to share folders, i created one in Server 2016 by heading over to the VM settings → shared folders → add share. Now that the folder has been created, it will appear inside a network location, located in 'this PC'. <br/>
 <br />
<img src="https://i.imgur.com/4IMCWoL.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
 <img src="https://i.imgur.com/jiBI9fI.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
I copied the agent file and pasted it on my shared machine folder in Server 2016. I then double clicked it to begin the installation. This requires for the VM to have internet access, the which was another challenge I faced. To enable internet, I had to switch back to bridged or NAT adapter. Afer I did this step, I still couldn't connect; the main issue was that i had a static IP address, I had to switch bach to dynamic IP address in order to regain internet connection (the opposite of what I did in a previous lab). <br/>
 <br />
<img src="https://i.imgur.com/e6mARR5.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Some of the most crucial password policies are expiration (how long the password will be valid for) and length (minimum characters required). These are fully customizable and key to make the log-in more secure. To do this, I headed over to Group Management Policy → right-clicked default domain policy → edit → Windows settings → security settings → account policy. <br/>
 <br />
<img src="" height="80%" width="80%" alt="Disk Sanitization Steps"/>
 <br />
<br />
<img src="" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
If a user fails to log-in after certain amount of attempts, their account can be locked out for a set amount of time, this helps prevent brute force attacks. <br/>
 <br />
<img src="" height="80%" width="80%" alt="Disk Sanitization Steps"/>
 <br />
<br />
<img src="" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Applied group policies can be viewed by typing "gpresults /r" and "user name_of_user /domain" in CMD. It can also be viewed in default domain policy settings in Group Policy Management (a few windows will pop-up, I just clicked add). <br/>
 <br />
<img src="" height="80%" width="80%" alt="Disk Sanitization Steps"/>
 <br />
<br />
<img src="" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
<img src="" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
