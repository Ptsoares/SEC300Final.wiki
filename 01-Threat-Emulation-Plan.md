# Advanced Persistent Threat 18 Emulation 
According to MITRE ATT&CK, APT18 is a long-standing threat group that has impacted security since at least 2009 and targets a wide variety of industries including medical, technology, and government, among others. MITRE has associated APT18 with three other descriptions, Dynamite Panda, TG-0416, and Threat Group-0416. A secondary source (linked further in the report) calls the APT Wekby.
 
APT18 uses common protocols and tools for most of its operations, making it more difficult to be discovered by defenses. There is limited information regarding initial access, however, there's ample evidence of the techniques used for C2 communication, discovery, and use of local tools such as task scheduler and anti-forensics techniques. 
 
The scenario this will emulate focuses on the ways that APT18 leverages Windows tools to manipulate the network following account access via valid credentials. In [Anomali](https://www.anomali.com/blog/evasive-maneuvers-the-wekby-group-attempts-to-evade-analysis-via-custom-rop), a secondary source, phishing emails were used to compromise the network by posing at the IT helpdesk installing VPN updates. In reality, they were installing malware that establishes HTTP contact with the C2 server-- when creating an agent on Caldera it is possible to use an HTTP contact for the C2 server, and that will be the content of the first video.   

In Anomali's report, this was installed under the name `wdm.exe` in the `C:\Users\****\%APPDATA%\Roaming` directory. (MITRE ATT&CK Technique [T1547.001](https://attack.mitre.org/techniques/T1547/001/))
Anomali reports that "Persistence is established via the _HKCUSoftwareMicrosoftWindowsCurrentVersionRun_ key value for _wdm_ set to the path of the executable.  
 
Anomali notes that the group uses a tool called **HcdLoader** that is used for remote access to externally facing Windows devices. "The group is particularly skilled at living off the land by using the tools already present on computers for lateral movement and exfiltration" ([Anomali](https://www.anomali.com/blog/evasive-maneuvers-the-wekby-group-attempts-to-evade-analysis-via-custom-rop)). For this emulation, I will name the agent filename _HcdLoader_ when setting up the agent.
 
APT18 is known to use cmd.exe to run their commands (MITRE ATT&CK technique [T1059.003](https://attack.mitre.org/techniques/T1059/003)). The threat actors perform exceptional anti-forensics by using a complicated obfuscation technique that makes it difficult to interpret payloads. There isn't any access to this cipher, however, Caldera is capable of obfuscating using base64, which will be used in its place (MITRE ATT&CK technique [T1027](https://attack.mitre.org/techniques/T1027)). 
 
After understanding the findings of MITRE and Anomali, the activities of APT18 include the following techniques (Provided from MITRE, links to TTPs included): 
 
* APT18 can list files information for specific directories ([T1083](https://attack.mitre.org/techniques/T1083))
* APT18 actors deleted tools and batch files from victim systems ([T1070.004](https://attack.mitre.org/techniques/T1070/004)) 
* APT18 can upload a file to the victim's machine ([T1105](https://attack.mitre.org/techniques/T1105)) 
* APT18 actors used the native **at** Windows task scheduler tool to use scheduled tasks for execution on a victim network ([T1053.002](https://attack.mitre.org/techniques/T1053/002))
* APT18 can collect system information from the victim's machine ([T1082](https://attack.mitre.org/techniques/T1082))
  
In order to successfully emulate this behavior, Caldera will be configured to launch an operation that runs each of the above techniques as an ability. In order to prevent proper system functionality, only discovery commands, the scheduled task, and the file upload will be run directly, while the deletion of files will only delete a simulated file that was created beforehand for demonstration purposes. 
 
## Summary of Emulation Plan: 
* An HTTP Based Agent will be deployed on the victim Windows machine under the filename **HcdLoader**  

* A Caldera operation will automatically run, executing commands via **cmd.exe** using base64 obfuscation   
* A command will be run to get system information 
```  
systeminfo
```
* A tree command will be run to list out directory information  
```  
tree C: /F
```
* The agent will navigate into the correct directory so that following commands are located in visible areas
``` 
cd C:\Users\benhacked\desktop  
```
* The agent will create a file called **wdm.txt** to the desktop (to emulate the malicious file upload) 
```  
echo This is an emulation file > wdm.txt
```
* The agent will delete the file "important_doc.txt"  
``` 
del important_doc.txt
```
* The agent will create a scheduled task called "BAD" 
``` 
SCHTASKS /CREATE /SC DAILY /TN "BAD" /TR "C:\Windows\System32\notepad.exe" /ST 16:30 /RU benhacked
```
 
After this has finished running, the operation will end automatically, and there will be a short debrief on the impact. 

Links to the primary MITRE ATT&CK resources are available below:
  
MITRE ATT&CK's [web page](https://attack.mitre.org/groups/G0026/) on threat group APT18 outlines the known techniques and software.

MITRE ATT&CK's heatmap for threat group [APT18](https://mitre-attack.github.io/attack-navigator//#layerURL=https%3A%2F%2Fattack.mitre.org%2Fgroups%2FG0026%2FG0026-enterprise-layer.json) . 
 
### Final Note:
It is important to note that in order for this operation to run uninterrupted, I disabled Windows Defender in an effort to focus on the impact of the threat actor, and not just determine whether or not the APT could establish initial access.
 
