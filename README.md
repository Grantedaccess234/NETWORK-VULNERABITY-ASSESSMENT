# NETWORK-VULNERABITY-ASSESSMENT
A cybersecurity lab project demonstrating vulnerability discovery, severity analysis, and controlled exploitation using Nessus and Metasploit.

PROJECT
NETWORK VULNERABILITY ACCESSMENT
OBJECTIVES:  The objective of this project is to Set up a virtual network, scan it for vulnerabilities using Nmap and Nessus. Analyze the findings, Document process and suggest fixes to improve security.
STEP 1: Lab Environment setup/ Tools used
 	VirtualBox
Kali Linux (Attack Machine)
Metasploitable2(Target Machine)

Scanning tools:
Nmap and Nessus Essentials

Virtual Network Configuration
Open virtual box, create two Vms 
•	Kali Linux
•	Metasploitable2
Set Network adapter for both machines. 
•	Adapter1: Host -only Adapter  
•	Promiscuous mode: Set to allow all for proper scanning visibility.

Verify Network Connectivity.
On Kali- run: ip a
On Metasploitable- run: ifconfig
 
 
Test connectivity by pinging Metasploitable IP
 

PART1  : RECONNAISSANCE (Nmap Vulnerability Scanning)
•	Nmap (Target IP)- this shows the open ports and running services.
 
Also, run nmap for service and version detection using :  nmap -sV 192.168.56.102. this will show the FTP version, Apache version…
 

 PART 2: INSTALL AND CONFIGURE NESSUS(VULNERABILTY SCANNING)
After downloading Nessus on your kali browser, install Nessus and start Nessus service

 
 

•	Install and configure Nessus 
•	Plugins updated
•	Target scanned 192.168.56.102

PART 3: RESULTS SUMMARY
VULNERABILTY IDENTIFIED:
•	Vsf Tpd 2.3.4 Backdoor (Remote Code Execution) port21 CVE-2011-2523
•	UNREAL Rcd Backdoor 6667 CVE-2010-2015
•	Anonymous FTP Access 
•	Insecure Telnet Service 
•	Outdated web Application 
•	Weak Database Authentication
RISK: HIGH
Exploitation result:
•	Poor system hardening
•	Multiple unauthenticated remote code execution flaws
•	Root privileges obtained.
RECOMMENDATIONS:
•	Patch outdated software’s
•	Disable legacy protocols (Telnets, rsh)
•	Implement firewall restrictions
•	Enforce strong authentications
•	Apply network segmentation.
CONCLUSION:
This lab confirms that vulnerability scanning combined with exploitation demonstrates the true impact of security weaknesses. Nessus effectively identified exploitable flaws, and Metasploit confirmed their severity.

STATUS:
Scan completed successfully.
Report documented for analysis and remediation planning.

DISCLAIMER:
This assessment was conducted in a controlled lab environment
for educational purposes only.
