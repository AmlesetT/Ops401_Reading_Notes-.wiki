Welcome to the Ops401_Reading_Notes- wiki!

Topic: Read Class 27 (Persistence)

This topic matters because it is vital for defensive teams to understand how the offense works, and be able to practice those methods so they can better prevent that kind of attack from occurring.

PowerShell Empire No Longer Maintained:

(1) What is one of the major advantages of PowerShell Empire?
> One of the major advantages of PowerShell Empire is that it enabled the user to use "encrypted communication with the command and control server and made it difficult to detect its traffic, especially in large networks" (from PowerShell Empire Framework is No Longer Maintained).

(2) What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?
> Some of the APT groups that have been known to use PS Empire include: "Hades who used Empire in its Olympic Destroyer campaign during the 2018 edition of the Winter Olympics in South Korea" as well as "the FIN7 cybercrime group who also started to rely on the Empire framework at the end of 2018, not just on the Cobalt Strike threat emulation software" (from PowerShell Empire Framework is No Longer Maintained). PS Empire could fall into a few different (if not most/all) steps of the Cyber Kill Chain including: Command and Control, Actions on Objective, Lateral Movement, Network Exploitation, and even Weaponization.

(3) What are the four main components needed to pull off an attack using PS Empire?
> The four main components needed to pull off an attack using PS Empire are: (1) listener: listening for communication from agent deployed to target machine, (2) stager: piece of code used to run malicious attack by the agent on target machine, (3) agent: program that maintains connection between target machine and host, and (4) module: execute the malicious attack commands and can escalate privileges as needed from within the target machine (from https://www.hackingarticles.in/hacking-with-empire-powershell-post-exploitation-agent/).


Source Title: PowerShell Empire Framework is No Longer Maintained
Source Link: https://www.bleepingcomputer.com/news/security/powershell-empire-framework-is-no-longer-maintained/

## Things I want to know more about
How does PS Empire evade antivirus and anti malware detection?
Are there any software scanning devices/programs specifically for PS Empire to prevent such attacks from occurring?