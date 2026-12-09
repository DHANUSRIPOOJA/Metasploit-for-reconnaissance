# Metasploit-for-reconnaissance
# Metasploit
Metasploit for reconnaissance in pentesting

# AIM:

To get introduced to Metasploit Framework and to  perform reconnaissance  in pentesting .

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:

Find out the ip address of the attackers system
## OUTPUT:

<img width="1074" height="769" alt="image" src="https://github.com/user-attachments/assets/458082d8-d82e-40d7-9c2b-f9a3131f9377" />

Invoke msfconsole:
## OUTPUT:

<img width="944" height="750" alt="image" src="https://github.com/user-attachments/assets/fd658855-7c43-4bb7-8c14-442ef7d82b1f" />

Type help or a question mark "?" to see the list of all available commands you can use inside msfconsole.




Port Scanning:
Following command is executed for scanning the systems on our local area network with a TCP scan (-sT) looking for open ports between 1 and 1000 (-p1-1000).
msf >  nmap -sT 192.168.1810/24 -p1-1000  (Replace with appropriate IP Address)
## OUTPUT:
<img width="637" height="262" alt="image" src="https://github.com/user-attachments/assets/e7cbf041-af88-4823-b776-a23d46432fe7" />

step4:
use the db-nmap command to scan and save the results into Metasploit's postgresql attached database. In that way, you can use those results in the exploitation stage later.

scan the targets with the command db_nmap as follows.
msf > db_nmap 192.168.181.0/24
## OUTPUT:
<img width="1742" height="458" alt="image" src="https://github.com/user-attachments/assets/07b64a47-7bbc-4e60-8149-a33f12e63043" />



Metasploit has a multitude of scanning modules built in. If we open another terminal, we can navigate to Metasploit's auxiliary modules and list all the scanner modules.
cd /usr/share /metasploit-framework/modules/auxiliary
kali > ls -l
## OUTPUT:

<img width="912" height="809" alt="image" src="https://github.com/user-attachments/assets/c7c3a2a6-7213-48b6-bd92-dbbb3524377c" />


Search is a powerful command in Metasploit that you can use to find what you want to locate. 
msf >search name:Microsoft type:exploit
## OUTPUT:
<img width="986" height="730" alt="image" src="https://github.com/user-attachments/assets/268e06a7-5902-4d4b-a254-41b41a4828f4" />



The info command provides information regarding a module or platform,

Before beginning, set up the Metasploit database by starting the PostgreSQL server and initialize msfconsole database as follows:
systemctl start postgresql
msfdb init
## OUTPUT:

<img width="810" height="712" alt="image" src="https://github.com/user-attachments/assets/44ff2605-15b0-44a1-bd3d-f3266d7233c6" />



## MYSQL ENUMERATION
Find the IP address of the Metasploitable machine first. Then, use the db_nmap command in msfconsole with Nmap flags to scan the MySQL database at 3306 port.
db_nmap -sV -sC -p 3306 <metasploitable_ip_address>

## OUTPUT:
<img width="1039" height="763" alt="image" src="https://github.com/user-attachments/assets/a8a46297-2ff9-4d8a-928f-9f2b00147ceb" />

Use the search option to look for an auxiliary module to scan and enumerate the MySQL database.
search type:auxiliary mysql
## OUTPUT:
<img width="806" height="312" alt="image" src="https://github.com/user-attachments/assets/609f499c-298c-4873-b9d1-302149d019ac" />


use the auxiliary/scanner/mysql/mysql_version module by typing the module name or associated number to scan MySQL version details.
use 11
Or:
use auxiliary/scanner/mysql/mysql_version
## OUTPUT:

<img width="808" height="182" alt="image" src="https://github.com/user-attachments/assets/cc75fac2-c6a0-4a82-b6cf-985ce4d90010" />



Use the set rhosts command to set the parameter and run the module, as follows:
## OUTPUT:

<img width="805" height="561" alt="image" src="https://github.com/user-attachments/assets/75fb0b6f-3cd6-486b-b76a-c7cc268d22c5" />


After scanning, you can also brute force MySQL root account via Metasploit's auxiliary(scanner/mysql/mysql_login) module.
## OUTPUT:

![Uploading image.png…]()



set the PASS_FILE parameter to the wordlist path available inside /usr/share/wordlists:
set PASS_FILE /usr/share/wordlistss/rockyou.txt
Then, specify the IP address of the target machine with the RHOSTS command.
set RHOSTS <metasploitable-ip-address>
Set BLANK_PASSWORDS to true in case there is no password set for the root account.
set BLANK_PASSWORDS true
## OUTPUT:






## RESULT:
The Metasploit framework for reconnaissance is  examined successfully
