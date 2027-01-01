# SOC Analyst Level 1 — Learning Roadmap

A structured 6-week roadmap for the SOC Analyst internship track.  
Built from internship reports and hands-on lab work.  
Every section shows what was covered, what commands were run, and what needed more depth.

---

## Week 1 — Foundations

### Task 1 · Cyber Security Intro + What is a SOC

**Core Concepts**
- CIA Triad (Confidentiality, Integrity, Availability) — the three pillars everything else is measured against
- Types of threats: malware, phishing, insider threats, ransomware, APT
- What a SOC is: people, processes, and technology working together to detect, analyze, and respond to incidents
- SOC tiers: Tier 1 (alert triage), Tier 2 (incident investigation), Tier 3 (threat hunting, forensics)
- Difference between SOC and CERT/CSIRT
- Key SOC roles: SOC Analyst, Incident Responder, Threat Hunter, SIEM Engineer
- Reactive vs proactive security — SOC does both

**What Was Missing / Shallow**
- Most reports defined SOC correctly but never described a real workflow — what does a Tier 1 analyst actually do when an alert fires?
- No mention of SOC metrics: MTTD (Mean Time to Detect), MTTR (Mean Time to Respond)
- No explanation of alert fatigue — why it matters and how analysts manage it
- No reference to SLA requirements (e.g., respond to P1 in 15 minutes)
- Missing: the difference between a managed SOC (MSSP) and an in-house SOC

**What to Practice**
- Read NIST SP 800-61 (Computer Security Incident Handling Guide) — just the overview section
- TryHackMe: **SOC Level 1** learning path (free to start)
- TryHackMe: **Security Operations** room

---

### Task 2 · Networking Basics for Defenders

**Core Concepts**
- IP addressing: IPv4 structure, public vs private ranges (10.x, 172.16-31.x, 192.168.x)
- Subnetting and CIDR notation — `/24` = 256 hosts, `/16` = 65536 hosts
- MAC addresses and ARP — how layer 2 resolution works
- OSI model: Physical, Data Link, Network, Transport, Session, Presentation, Application
- TCP vs UDP — TCP is reliable (3-way handshake), UDP is fast (no handshake)
- TCP 3-way handshake: SYN → SYN-ACK → ACK
- Common ports: 22 (SSH), 25 (SMTP), 53 (DNS), 80 (HTTP), 443 (HTTPS), 445 (SMB), 3389 (RDP)
- DNS resolution chain: browser cache → hosts file → recursive resolver → authoritative nameserver
- DHCP flow: Discover → Offer → Request → Acknowledge
- NAT and how private IPs reach the internet

**Defender Perspective**
- Why port knowledge matters: detecting unusual open ports or services
- Why TCP handshake matters: detecting SYN floods, half-open connections
- Why DNS matters: DNS is used for C2 communication, data exfiltration, domain generation algorithms (DGA)

**Terminal Commands (Kali / Ubuntu)**
```bash
ip a                          # show all interfaces and IPs
ip route show                 # show routing table
ping 8.8.8.8                  # basic reachability test
traceroute google.com         # trace path (use tracert on Windows)
nslookup google.com           # DNS lookup
dig google.com                # detailed DNS query
dig google.com MX             # query mail exchange records
netstat -tulnp                # show listening ports and services
ss -tulnp                     # modern replacement for netstat
arp -a                        # show ARP table
```

**Windows Commands**
```cmd
ipconfig /all                 # full network config
ipconfig /flushdns            # flush DNS cache
nslookup google.com           # DNS lookup
tracert google.com            # trace route
netstat -an                   # all active connections
netstat -b                    # connections with owning process
```

**What Was Missing / Shallow**
- Reports listed ports but never explained why defenders care — an unexpected port 4444 open means Metasploit listener
- No mention of RFC 1918 private space — critical for understanding internal vs external traffic
- DNS as a threat vector was completely missing in most reports
- No explanation of how to read a routing table
- Missing: what a defender looks for in ARP tables (ARP poisoning, duplicate MACs)

**TryHackMe Rooms**
- What is Networking
- Introductory Networking
- Networking Concepts
- DNS in Detail
- HTTP in Detail

---

### Task 3 · Lab Setup — VirtualBox + Kali + Ubuntu + Windows VM

**Core Concepts**
- Why defenders need a lab: simulate attacks safely, test detection rules, practice analysis
- VirtualBox host-only and NAT network modes — how VMs communicate with each other and the internet
- Kali Linux: offensive tools pre-installed, useful for generating test traffic
- Ubuntu Server: use as a log source, syslog sender, or lightweight SIEM target
- Windows VM: practice Windows event log analysis, Active Directory basics, RDP detection

**VM Setup (Recommended Specs)**
```
Kali Linux:     2 GB RAM, 1 CPU, 25 GB disk, Host-Only Adapter
Ubuntu Server:  1 GB RAM, 1 CPU, 15 GB disk, Host-Only + NAT
Windows 10:     4 GB RAM, 2 CPUs, 50 GB disk, Host-Only Adapter
```

**Network Configuration**
```bash
# On VirtualBox host-only network: all VMs get IPs in 192.168.56.0/24
# Kali typically: 192.168.56.101
# Ubuntu: 192.168.56.102
# Windows: 192.168.56.103

# Verify on Kali
ip a show eth1

# Verify on Ubuntu
ip a show enp0s8

# Ping between VMs to confirm connectivity
ping 192.168.56.102
```

**Ubuntu — Enable syslog forwarding**
```bash
sudo apt update && sudo apt install rsyslog -y
sudo systemctl enable rsyslog
sudo systemctl start rsyslog

# Configure rsyslog to forward to SIEM (replace IP with Splunk/Wazuh server)
echo "*.* @192.168.56.104:514" | sudo tee -a /etc/rsyslog.conf
sudo systemctl restart rsyslog
```

**What Was Missing / Shallow**
- Most reports showed screenshots of successful VM installation but never configured networking between VMs
- No mention of snapshots — critical for lab work (take a snapshot before every exercise, revert if broken)
- Missing: how to generate test logs — creating failed SSH login attempts, running nmap scans from Kali to Ubuntu, browsing suspicious URLs in Windows
- No discussion of why you need Windows in a SOC lab (most real alerts come from Windows endpoints)

**TryHackMe Rooms**
- Linux Fundamentals Pt 1, 2, 3
- Windows Fundamentals Pt 1, 2, 3

---

## Week 2 — Log Analysis Foundations

### Task 4 · Linux Basics + Log Files (/var/log)

**Core Concepts**
- Linux filesystem hierarchy: `/etc` (config), `/var/log` (logs), `/home` (users), `/tmp` (temp), `/proc` (process info)
- File permissions: `rwxr-xr-x` = owner read/write/execute, group read/execute, others read/execute
- `chmod` and `chown` — changing permissions and ownership
- User and group management: `/etc/passwd`, `/etc/shadow`, `/etc/group`
- Process management: `ps`, `top`, `kill`, `systemctl`
- Key log files a SOC analyst reads every day

**Critical Linux Log Files**
```
/var/log/auth.log          # SSH logins, sudo commands, failed auth — most important
/var/log/syslog            # general system messages
/var/log/kern.log          # kernel messages
/var/log/messages          # general messages (RHEL/CentOS)
/var/log/secure            # auth events on RHEL/CentOS
/var/log/apache2/access.log  # web server requests
/var/log/apache2/error.log   # web server errors
/var/log/mysql/error.log     # database errors
/var/log/cron.log          # cron job activity
/var/log/dpkg.log          # package install/remove activity
/var/log/lastlog           # last login per user
/var/log/wtmp              # all logins/logouts (binary, read with `last`)
/var/log/btmp              # failed logins (binary, read with `lastb`)
```

**Terminal Commands for Log Analysis**
```bash
# Read logs
cat /var/log/auth.log
tail -f /var/log/auth.log          # live follow mode
tail -100 /var/log/auth.log        # last 100 lines
head -50 /var/log/auth.log         # first 50 lines

# Search in logs
grep "Failed password" /var/log/auth.log
grep "Accepted password" /var/log/auth.log
grep "sudo" /var/log/auth.log
grep -i "invalid user" /var/log/auth.log

# Count failed login attempts
grep "Failed password" /var/log/auth.log | wc -l

# Find unique IPs attempting login
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -rn

# Show last logins
last
lastb                              # failed logins (requires root)
who                                # currently logged in users
w                                  # who is logged in and what they are doing

# File permissions
ls -la /etc/passwd
stat /var/log/auth.log

# Find recently modified files (last 24 hours)
find /etc -mtime -1 -type f
find /var/log -mtime -1 -type f

# Find SUID files (privilege escalation indicator)
find / -perm -4000 -type f 2>/dev/null
```

**Detecting SSH Brute Force in auth.log**
```bash
# Pattern: many "Failed password" lines from the same IP in short time
grep "Failed password" /var/log/auth.log | grep "192.168.1.50"

# Example alert-worthy log line:
# Jan 15 03:42:17 server sshd[1234]: Failed password for root from 192.168.1.50 port 54321 ssh2

# After brute force: did attacker succeed?
grep "Accepted password" /var/log/auth.log | grep "192.168.1.50"
```

**What Was Missing / Shallow**
- Reports showed `cat /var/log/auth.log` but never analyzed what they saw in the output
- No mention of `/var/log/wtmp` and `/var/log/btmp` — two of the most useful files for SOC work
- Missing: using `awk` and `grep` pipelines to extract IPs from logs — this is a core SOC skill
- No detection scenario was built — most reports just listed log file names without explaining what to look for
- Missing: log rotation with `logrotate`, why old logs matter in forensics

**TryHackMe Rooms**
- Linux Fundamentals Pt 1
- Linux Fundamentals Pt 2
- Linux Fundamentals Pt 3

---

### Task 5 · Windows Logs & Event Viewer (Event IDs)

**Core Concepts**
- Windows Event Log structure: System, Security, Application, Setup, Forwarded Events
- Event Viewer (`eventvwr.msc`) — GUI tool for browsing logs
- Event ID system — each event type has a unique 4-digit ID
- Windows Security log is the most important for SOC analysts
- Log locations: `C:\Windows\System32\winevt\Logs\`

**Critical Windows Event IDs**
```
Authentication & Account Activity:
4624 — Successful logon
4625 — Failed logon (MOST IMPORTANT for detecting brute force)
4634 — Account logoff
4648 — Logon using explicit credentials (pass-the-hash indicator)
4672 — Special privileges assigned to new logon (admin logon)
4768 — Kerberos TGT requested (AD environment)
4769 — Kerberos service ticket requested
4771 — Kerberos pre-auth failed (Kerberoasting indicator)
4776 — NTLM auth attempt

Account Management:
4720 — New user account created
4722 — User account enabled
4723 — Password change attempt
4724 — Admin reset of user password
4725 — User account disabled
4726 — User account deleted
4728 — Member added to security-enabled global group
4732 — Member added to local group (watch for admin group additions)
4756 — Member added to universal security group

Process & Execution:
4688 — New process created (requires audit policy to be enabled)
4689 — Process exited
4698 — Scheduled task created (persistence technique)
4702 — Scheduled task updated

System & Network:
7045 — New service installed (persistence technique)
1102 — Audit log cleared (CRITICAL — attacker covering tracks)
4719 — Audit policy changed
4697 — Service installed in the system
```

**PowerShell for Log Analysis**
```powershell
# View last 20 security events
Get-EventLog -LogName Security -Newest 20

# Find all failed logon events (4625)
Get-EventLog -LogName Security -InstanceId 4625 -Newest 100

# Find successful logons (4624)
Get-EventLog -LogName Security -InstanceId 4624 -Newest 50

# Find new accounts created
Get-EventLog -LogName Security -InstanceId 4720 -Newest 20

# Search for log cleared event (1102)
Get-EventLog -LogName Security -InstanceId 1102

# More powerful: Get-WinEvent (newer cmdlet)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 50

# Export to CSV for analysis
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} | Export-Csv failed_logins.csv

# Filter by time range
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624; StartTime='2024-01-01'; EndTime='2024-01-31'}
```

**Logon Type Codes (in Event 4624)**
```
Type 2  — Interactive (user sitting at keyboard)
Type 3  — Network (SMB, file share access)
Type 4  — Batch (scheduled task)
Type 5  — Service (service account logon)
Type 7  — Unlock (screen unlock)
Type 8  — NetworkCleartext (cleartext password over network — dangerous)
Type 9  — NewCredentials (RunAs, pass-the-hash indicator)
Type 10 — RemoteInteractive (RDP)
Type 11 — CachedInteractive (domain login with cached credentials)
```

**What Was Missing / Shallow**
- Reports listed Event IDs as a table but never showed how to find them in Event Viewer
- No mention of logon types — Type 3 vs Type 10 is the difference between a file share access and RDP
- Missing: how to enable process creation auditing (4688) — it is off by default, SOC engineers must turn it on
- Missing: PowerShell cmdlets for log querying — GUI is fine for learning, CLI is how real analysts work
- No scenario built: "attacker logs in via RDP, creates a new admin account, clears logs" → show what events fire in sequence

**TryHackMe Rooms**
- Windows Fundamentals Pt 1
- Windows Fundamentals Pt 2
- Windows Fundamentals Pt 3
- Windows Event Logs

---

### Task 6 · Understanding Logs & Log Analysis Basics

**Core Concepts**
- Log aggregation: why you can't analyze logs on each machine separately — need central collection
- Log formats: syslog (RFC 5424), Windows Event Log, CEF (Common Event Format), JSON, custom application logs
- Syslog priority: Facility × 8 + Severity (Emergency=0, Alert=1, Critical=2, Error=3, Warning=4, Notice=5, Info=6, Debug=7)
- Timestamps and timezones — all logs must be in UTC for correlation
- Log normalization: translating different formats into a common schema
- What to look for: failed authentication, privilege escalation, lateral movement, data exfiltration, persistence

**Log Analysis Methodology**
```
1. ESTABLISH BASELINE — what is normal traffic volume, normal login hours, normal accounts?
2. LOOK FOR ANOMALIES — deviations from baseline
3. CORRELATE EVENTS — single events mean little; patterns across time/systems matter
4. BUILD TIMELINE — sequence of events tells the attack story
5. IDENTIFY IOCs — IPs, domains, file hashes, usernames used by attacker
6. ESCALATE OR CLOSE — determine severity, assign to Tier 2 or close as false positive
```

**Syslog Analysis (Linux)**
```bash
# Generate test SSH failed login (from attacker VM to target)
ssh baduser@192.168.56.102  # enter wrong password 5 times

# On the target VM, check what logged
grep "Failed password" /var/log/auth.log | tail -10

# Example syslog line structure:
# Jan 15 03:42:17 hostname process[PID]: message
# Timestamp         Hostname  Process   Content

# Parse IPs from failed SSH attempts
grep "Failed password" /var/log/auth.log | awk '{print $11}' | sort | uniq -c | sort -rn | head -20

# Parse usernames attempted
grep "Failed password" /var/log/auth.log | awk '{print $9}' | sort | uniq -c | sort -rn
```

**What Was Missing / Shallow**
- Reports described logs as "records of events" without explaining log structure (timestamp, host, process, message)
- Missing: hands-on log generation — create a brute force attack, capture it in logs, analyze it
- No mention of centralized logging — critical concept for real SOC work
- Missing: UTC timezone importance — log correlation fails without synchronized timestamps
- No mention of log tampering indicators (gaps in timestamps, deleted log files, cleared event logs)

**TryHackMe Rooms**
- Linux Fundamentals Pt 3
- Windows Event Logs
- Intro to Logs

---

## Week 3 — Threat Detection

### Task 7 · Malware Types & Common Attacks

**Core Concepts**
- Malware categories:
  - Virus: attaches to legitimate files, spreads when files are executed
  - Worm: self-replicating, spreads over networks without user action
  - Trojan: disguised as legitimate software
  - Ransomware: encrypts files, demands payment
  - Spyware: steals information silently
  - Adware: displays unwanted ads, often bundles spyware
  - Rootkit: hides malware presence at OS or kernel level
  - Keylogger: records keystrokes
  - Botnet: network of infected machines controlled by C2
  - RAT (Remote Access Trojan): gives attacker remote control
  - Fileless malware: runs in memory, no disk artifact

- Attack types:
  - Phishing / Spear phishing / Whaling
  - Drive-by download
  - Supply chain attack (SolarWinds, XZ utils)
  - Watering hole attack
  - Man-in-the-Middle (MitM)
  - SQL Injection, XSS (from attacker side)
  - Social engineering

**Malware Indicators in Logs**
```bash
# Unusual outbound connections (C2 communication)
netstat -an | grep ESTABLISHED
netstat -an | grep "4444\|1337\|8080\|443"  # common C2 ports

# On Linux: processes with network connections
ss -tulnp

# Find new/modified files in system directories
find /tmp -type f -newer /etc/passwd
find /usr/bin -type f -newer /etc/passwd
ls -la /tmp/                              # attackers love /tmp

# Unusual cron jobs (persistence)
crontab -l
cat /etc/cron* 
ls -la /etc/cron.d/

# On Windows PowerShell: new scheduled tasks
Get-ScheduledTask | Where-Object {$_.Date -gt (Get-Date).AddDays(-7)}

# New services (persistence)
Get-Service | Where-Object {$_.Status -eq "Running"} | Select-Object Name, DisplayName
```

**What Was Missing / Shallow**
- Reports listed malware types with good definitions but no detection indicators
- Missing: what does ransomware actually look like in logs? (mass file rename events, shadow copy deletion: `vssadmin delete shadows`)
- No mention of fileless malware — critical modern threat that leaves no disk artifacts
- Missing: C2 communication patterns — beaconing intervals, DNS tunneling, HTTPS to unusual domains
- No hands-on component — students should use any.run or VirusTotal to analyze a real malware sample's behavior

**TryHackMe Rooms**
- Malware Introduction
- Introductory Researching
- What the Shell

---

### Task 8 · Cyber Kill Chain + MITRE ATT&CK Intro

**Core Concepts**

**Cyber Kill Chain (Lockheed Martin)**
```
Phase 1: Reconnaissance      — gather info about target (OSINT, scanning)
Phase 2: Weaponization       — create malware/exploit payload
Phase 3: Delivery            — phishing email, malicious USB, drive-by download
Phase 4: Exploitation        — malware executes, vulnerability triggered
Phase 5: Installation        — persistence (registry, cron, scheduled task)
Phase 6: Command & Control   — malware connects to attacker's C2 server
Phase 7: Actions on Objectives — data exfiltration, ransomware, lateral movement
```

**MITRE ATT&CK Framework**
```
URL: https://attack.mitre.org/

Structure:
- Tactics (WHY): 14 tactics — Reconnaissance, Resource Development, Initial Access,
  Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access,
  Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, Impact

- Techniques (HOW): specific methods within each tactic
  Example: Persistence → T1053 (Scheduled Task/Job) → T1053.005 (Scheduled Task)

- Sub-techniques: more specific variations

- Groups: known threat actor groups (APT28, APT29, FIN7, Lazarus Group)
- Software: malware and tools used by groups (Cobalt Strike, Mimikatz, Empire)
```

**Mapping an Attack to ATT&CK**
```
Scenario: Attacker phishes employee, runs PowerShell, creates scheduled task, dumps creds

Step 1 (Phishing email)        → T1566.001 Spearphishing Attachment
Step 2 (PowerShell execution)  → T1059.001 PowerShell
Step 3 (Scheduled task)        → T1053.005 Scheduled Task (Persistence)
Step 4 (Credential dumping)    → T1003.001 LSASS Memory (Credential Access)
Step 5 (Lateral movement RDP)  → T1021.001 Remote Desktop Protocol
Step 6 (Data exfiltration)     → T1041 Exfiltration Over C2 Channel
```

**What Was Missing / Shallow**
- Reports explained the Kill Chain phases correctly but never mapped a real attack scenario to all 7 phases
- MITRE ATT&CK was mentioned by name but techniques (T-numbers) were rarely used
- Missing: using ATT&CK Navigator to build a heat map of techniques a threat group uses
- No mention of Diamond Model (alternative to Kill Chain)
- Missing practical exercise: given a log snippet, which ATT&CK technique does it represent?

**TryHackMe Rooms**
- Cyber Kill Chain
- MITRE ATT&CK
- Unified Kill Chain

---

### Task 9 · Network Traffic Analysis — Wireshark Basics

**Core Concepts**
- Packet capture: recording all network traffic on an interface
- Promiscuous mode: capture all traffic, not just traffic destined for your interface
- PCAP format: standard packet capture file format
- Wireshark layers: Frame → Ethernet → IP → TCP/UDP → Application protocol
- Display filters vs capture filters
- Protocol dissectors: Wireshark auto-parses HTTP, DNS, TLS, SMB, FTP, etc.

**Wireshark Installation**
```bash
sudo apt install wireshark -y
# Select YES when asked if non-root users can capture
sudo usermod -aG wireshark $USER
# Log out and back in for group change to take effect
```

**Wireshark Display Filters (most used)**
```
ip.addr == 192.168.1.1              # traffic to or from specific IP
ip.src == 192.168.1.1               # traffic FROM specific IP
ip.dst == 192.168.1.1               # traffic TO specific IP
tcp.port == 80                      # HTTP traffic
tcp.port == 443                     # HTTPS traffic
udp.port == 53                      # DNS traffic
tcp.flags.syn == 1                  # SYN packets (connection starts)
tcp.flags.syn == 1 && tcp.flags.ack == 0  # SYN-only (port scan indicator)
http                                # all HTTP traffic
http.request.method == "POST"       # HTTP POST requests
dns                                 # all DNS traffic
dns.qry.name contains "google"      # DNS queries for google
ftp                                 # FTP traffic (credentials in clear)
smtp                                # email traffic
icmp                                # ping traffic
!(arp or icmp or dns)               # filter out noise
```

**Detecting Attacks in Wireshark**
```
Port Scan (Nmap SYN scan):
Filter: tcp.flags.syn == 1 && tcp.flags.ack == 0
Pattern: many SYN packets to different ports from same source IP in short time
         followed by RST-ACK from target (closed ports) or SYN-ACK (open ports)

Brute Force (SSH/FTP):
Filter: tcp.port == 22  or  tcp.port == 21
Pattern: many connections in rapid succession from same source IP

DNS Tunneling (data exfil over DNS):
Filter: dns
Pattern: unusually long DNS query names, high frequency of DNS queries to one domain
         DNS queries with base64-encoded subdomains

ARP Poisoning (MitM):
Filter: arp
Pattern: one IP claiming to be the MAC address of another IP (duplicate IP-MAC mappings)

HTTP Credentials:
Filter: http.request.method == "POST"
Follow TCP Stream: look for username= and password= in form data

SMB Brute Force:
Filter: smb
Pattern: rapid NTLMSSP_AUTH failures from same source
```

**tcpdump (Command Line)**
```bash
# Capture all traffic on eth0
sudo tcpdump -i eth0

# Capture and save to file
sudo tcpdump -i eth0 -w capture.pcap

# Read PCAP file
sudo tcpdump -r capture.pcap

# Filter: only HTTP traffic
sudo tcpdump -i eth0 port 80

# Filter: only traffic from specific IP
sudo tcpdump -i eth0 src host 192.168.1.50

# Filter: only DNS
sudo tcpdump -i eth0 port 53

# Filter: SYN packets (port scan detection)
sudo tcpdump -i eth0 'tcp[tcpflags] & tcp-syn != 0 and tcp[tcpflags] & tcp-ack == 0'

# Verbose, show ASCII data
sudo tcpdump -i eth0 -A port 80
```

**What Was Missing / Shallow**
- Reports showed Wireshark screenshots but no filters were applied — just raw unfiltered traffic
- No attack scenarios were captured and analyzed — students should generate a port scan then find it in Wireshark
- Missing: tcpdump — many production environments have no GUI; tcpdump is the CLI equivalent
- No mention of decrypting TLS traffic (requires server key or browser SSL key log)
- Missing: how to analyze a PCAP file from a CTF or incident — workflow for offline analysis

**TryHackMe Rooms**
- Wireshark: The Basics
- Wireshark: Packet Operations
- Wireshark: Traffic Analysis
- TShark: The Basics

---

## Week 4 — SIEM Implementation

### Task 10 · What is SIEM + Install Splunk and Wazuh

**Core Concepts**
- SIEM (Security Information and Event Management): centralized platform that collects, correlates, and alerts on security events
- Two functions: SIM (long-term log storage/search) + SEM (real-time event correlation and alerting)
- Key SIEM capabilities: log aggregation, normalization, correlation rules, dashboards, alerting, case management
- Common SIEMs: Splunk (industry standard), Wazuh (open source), IBM QRadar, Microsoft Sentinel, Elastic SIEM, ArcSight

**Splunk Installation (Standalone/Evaluation)**
```bash
# Download Splunk Enterprise (free 60-day trial) from splunk.com
# Assumes Ubuntu/Debian

wget -O splunk.deb 'https://download.splunk.com/products/splunk/releases/9.2.0/linux/splunk-9.2.0-...-linux-amd64.deb'
sudo dpkg -i splunk.deb
sudo /opt/splunk/bin/splunk start --accept-license
# Create admin user when prompted

# Splunk listens on port 8000
# Access: http://localhost:8000

# Enable on boot
sudo /opt/splunk/bin/splunk enable boot-start

# Stop / Start / Restart
sudo /opt/splunk/bin/splunk stop
sudo /opt/splunk/bin/splunk start
sudo /opt/splunk/bin/splunk restart
```

**Splunk Universal Forwarder (on log source machines)**
```bash
# Install on the machine whose logs you want to forward
wget -O splunkforwarder.deb 'https://download.splunk.com/...'
sudo dpkg -i splunkforwarder.deb
sudo /opt/splunkforwarder/bin/splunk start --accept-license

# Configure to forward to Splunk indexer
sudo /opt/splunkforwarder/bin/splunk add forward-server 192.168.56.104:9997
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/auth.log
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log/syslog
sudo /opt/splunkforwarder/bin/splunk restart
```

**Wazuh Installation (Docker)**
```bash
# Install Docker
sudo apt install docker.io docker-compose -y

# Pull and start Wazuh
curl -sO https://packages.wazuh.com/4.7/docker/wazuh-docker.tar.gz
tar xvfz wazuh-docker.tar.gz
cd wazuh-docker-4.7.0
docker-compose -f generate-indexer-certs.yml run --rm generator
docker-compose up -d

# Wazuh dashboard: https://localhost:443
# Default credentials: admin / SecretPassword (change immediately)
```

**What Was Missing / Shallow**
- Reports showed Splunk installed successfully but never ingested a single log
- No mention of Splunk index vs sourcetype vs source — three key concepts for any Splunk query
- Wazuh vs Splunk comparison was missing — when would you use each?
- Missing: Splunk Universal Forwarder — how logs actually get from endpoints to Splunk
- No mention of Splunk licensing model (indexed data per day limit on free license = 500MB)

**TryHackMe Rooms**
- Splunk: Basics
- Splunk 2
- Wazuh

---

### Task 11 · Ingest Logs into SIEM + Basic Searches

**Core Concepts**
- Data inputs in Splunk: file/directory monitoring, network (syslog UDP/TCP), scripted inputs, forwarders
- Index: where data is stored in Splunk (like a database table)
- Sourcetype: tells Splunk how to parse the data (syslog, windows_security, json, csv)
- SPL (Splunk Processing Language): query language for searching and analyzing data
- Wazuh agents: installed on endpoints, collect and forward logs to Wazuh manager

**Splunk Data Ingestion**
```bash
# Option 1: Monitor a file directly in Splunk (Settings → Add Data → Monitor)
# Option 2: Configure inputs.conf

# /opt/splunk/etc/system/local/inputs.conf
[monitor:///var/log/auth.log]
index = main
sourcetype = linux_secure

[monitor:///var/log/syslog]
index = main
sourcetype = syslog

# Restart Splunk after editing configs
sudo /opt/splunk/bin/splunk restart
```

**SPL (Splunk Processing Language) — Core Queries**
```splunk
# Basic search: find all events in the last 24 hours
index=main

# Search for specific keyword
index=main "Failed password"

# Search with time range
index=main earliest=-1h latest=now "Failed password"

# Field-based search
index=main sourcetype=linux_secure user=root

# Count events by source IP
index=main "Failed password" | rex "from (?P<src_ip>\d+\.\d+\.\d+\.\d+)" | stats count by src_ip | sort -count

# Top 10 failing usernames
index=main "Failed password" | rex "for (?P<username>\w+) from" | top 10 username

# Timeline of failed logins
index=main "Failed password" | timechart span=1h count

# Find successful logins after failed attempts (brute force then success)
index=main "Accepted password" | table _time, host, user, src_ip

# Count by sourcetype (understand what data you have)
index=main | stats count by sourcetype

# Rare events (useful for anomaly detection)
index=main | rare limit=20 user

# Events per hour (spot unusual spikes)
index=main | timechart span=1h count by sourcetype
```

**Wazuh Agent Installation**
```bash
# On Ubuntu endpoint
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --dearmor | sudo tee /usr/share/keyrings/wazuh.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update
sudo apt install wazuh-agent

# Configure agent to connect to Wazuh manager
sudo sed -i 's|MANAGER_IP|192.168.56.104|' /var/ossec/etc/ossec.conf
sudo systemctl start wazuh-agent
sudo systemctl enable wazuh-agent
```

**What Was Missing / Shallow**
- Most reports had Splunk running but showed only the default splash screen — no searches performed
- SPL was not used in any report — this is the core skill for a Splunk SOC analyst
- Missing: `rex` command for extracting fields — essential when logs don't have automatic field extraction
- No timeline queries — detecting spikes in activity is a primary SIEM use case
- Missing: the difference between `stats`, `timechart`, `chart` commands

**TryHackMe Rooms**
- Splunk: Basics
- Splunk 2
- Splunk 3

---

### Task 12 · SIEM Dashboards & Alerts

**Core Concepts**
- Dashboards: visual panels showing key security metrics in real time
- Alerts: saved searches that trigger notifications when conditions are met
- Correlation rules: logic that detects attack patterns across multiple events
- Alert thresholds: how many events in what time window triggers an alert
- Alert fatigue: too many false positives causes analysts to ignore real threats

**Building a Splunk Dashboard**
```splunk
# Panel 1: Failed Logins Over Time
index=main "Failed password" | timechart span=1h count AS "Failed Logins"

# Panel 2: Top Attacking IPs
index=main "Failed password" | rex "from (?P<src_ip>\d+\.\d+\.\d+\.\d+)" | top 10 src_ip

# Panel 3: Successful Logins
index=main "Accepted password" | table _time, user, src_ip

# Panel 4: System Errors
index=main sourcetype=syslog severity=error | timechart span=1h count

# Panel 5: New User Accounts (Windows)
index=main EventCode=4720 | table _time, SubjectUserName, TargetUserName

# Panel 6: RDP Login Activity
index=main EventCode=4624 LogonType=10 | table _time, IpAddress, TargetUserName
```

**Creating a Splunk Alert (SSH Brute Force Detection)**
```splunk
# Alert Search: more than 5 failed SSH logins in 5 minutes from same IP
index=main "Failed password" 
| rex "from (?P<src_ip>\d+\.\d+\.\d+\.\d+)" 
| bucket _time span=5m 
| stats count by _time, src_ip 
| where count > 5

# Alert Settings:
# - Schedule: Run every 5 minutes
# - Trigger condition: Number of results > 0
# - Trigger action: Send email / Create notable event
```

**Wazuh Rules (Built-in Detection)**
```xml
<!-- Wazuh has 3000+ built-in rules. Examples: -->

<!-- Rule 5710: SSH brute force -->
<!-- Rule 5716: SSH authentication success -->
<!-- Rule 60204: Windows login failure -->

<!-- Custom rule example (/var/ossec/etc/rules/local_rules.xml) -->
<rule id="100001" level="10">
  <if_matched_sid>5710</if_matched_sid>
  <same_source_ip />
  <options>no_full_log</options>
  <description>Multiple SSH brute force attempts from same source</description>
  <group>authentication_failures,</group>
</rule>
```

**What Was Missing / Shallow**
- No report built a dashboard from scratch — all showed default Splunk dashboards
- No custom alert was created in any report
- Missing: alert noise management — threshold tuning to reduce false positives
- Missing: correlation between two data sources (e.g., failed login + successful login + file access = account takeover)
- No mention of notable events / incident queue — how alerts become tickets

**TryHackMe Rooms**
- Splunk 2
- Splunk 3
- Investigating with Splunk

---

## Week 5 — Threat Analysis

### Task 13 · Phishing Email Analysis

**Core Concepts**
- Phishing anatomy: spoofed sender, urgent language, malicious link or attachment, credential harvesting
- Email headers: trail of mail servers the email passed through
- Key headers: `From`, `Reply-To`, `Received`, `Return-Path`, `X-Originating-IP`, `DKIM-Signature`, `SPF`, `DMARC`
- Email authentication: SPF (sender allowed?), DKIM (signature valid?), DMARC (policy for failures)
- Indicators in phishing: lookalike domains, mismatched Reply-To, suspicious attachments, link hovering

**Reading Email Headers**
```
Full headers example (Gmail: three-dot menu → Show original):

From: "PayPal Support" <support@paypa1.com>     ← lookalike domain (1 not l)
Reply-To: attacker@evil.ru                       ← different from From
Received: from [203.0.113.42] (unknown)          ← originating IP
DKIM-Signature: v=1; a=rsa-sha256; d=paypa1.com  ← domain signed, not paypal.com
Authentication-Results: spf=fail; dkim=fail; dmarc=fail  ← all three fail

What this tells us:
1. Email pretends to be PayPal
2. Reply-To sends replies to attacker
3. Originating IP is not a PayPal mail server
4. SPF/DKIM/DMARC all fail → not a legitimate PayPal email
```

**Analyzing Phishing Attachments**
```bash
# NEVER open attachments on your real machine — use a sandboxed VM or online sandbox

# Online sandboxes:
# https://any.run     ← interactive malware analysis sandbox (free tier)
# https://app.any.run
# https://www.virustotal.com  ← scan file against 70+ AV engines
# https://hybrid-analysis.com

# On Kali: check file type without opening
file suspicious.docx
file suspicious.pdf
file suspicious.exe

# Extract strings from binary
strings suspicious.exe | grep -i "http\|ftp\|cmd\|powershell"

# Check file hash (compare to VirusTotal)
md5sum suspicious.exe
sha256sum suspicious.exe

# Analyze PDF structure
pdfid suspicious.pdf         # look for /JavaScript, /Launch, /AA, /OpenAction
pdf-parser suspicious.pdf    # extract embedded objects

# Analyze Office macro (docm, xlsm)
olevba suspicious.docm       # extracts and analyzes VBA macros (install: pip install oletools)
oleid suspicious.docm        # identify suspicious OLE features
```

**Phishing Link Analysis**
```bash
# Extract URL from email, check without visiting
# 1. Check on VirusTotal: https://virustotal.com/gui/url
# 2. Check on URLScan: https://urlscan.io
# 3. Expand shortened URLs: https://unshorten.it

# From command line: check domain reputation
whois paypa1.com              # registration date (new domain = suspicious)
nslookup paypa1.com           # what IP does it resolve to
dig paypa1.com TXT            # SPF record

# Find all URLs in a file
grep -oP 'https?://[^\s"]+' email.txt
```

**What Was Missing / Shallow**
- Reports described phishing conceptually but no header analysis was performed
- Missing: SPF/DKIM/DMARC — the three email authentication mechanisms every SOC analyst must understand
- No attachment analysis was demonstrated — any.run sandbox was not used
- Missing: URL defanging — best practice when sharing IOCs (change http to hxxp, dots to [.])
- No mention of PhishTool or Sublime Security for email analysis

**TryHackMe Rooms**
- Phishing Emails 1
- Phishing Emails 2
- Phishing Emails 3
- Phishing Analysis Fundamentals
- Phishing Analysis Tools

---

### Task 14 · Threat Intelligence & IOCs

**Core Concepts**
- Threat Intelligence: knowledge about threats and threat actors that helps defenders make decisions
- IOC (Indicator of Compromise): evidence that an attack has occurred or is in progress
  - File: hash (MD5, SHA1, SHA256), filename, file size
  - Network: IP address, domain, URL, email address
  - Host: registry key, mutex name, process name, file path
- IOA (Indicator of Attack): behavioral evidence of an active attack (different from IOC)
- Threat intel feeds: sources of IOCs — commercial, open source, government
- STIX/TAXII: standard formats for sharing threat intelligence
- TTP (Tactics, Techniques, Procedures): how threat actors behave — more durable than IOCs

**Threat Intelligence Platforms (Free)**
```
VirusTotal:       https://virustotal.com           — file/URL/IP/domain analysis
OTX AlienVault:   https://otx.alienvault.com       — open threat exchange, IOC feeds
Shodan:           https://shodan.io                — exposed device/service search
Censys:           https://search.censys.io         — similar to Shodan
MITRE ATT&CK:     https://attack.mitre.org         — TTP database
MalwareBazaar:    https://bazaar.abuse.ch          — malware sample database
URLHaus:          https://urlhaus.abuse.ch         — malicious URL tracking
ThreatFox:        https://threatfox.abuse.ch       — IOC sharing platform
AbuseIPDB:        https://www.abuseipdb.com        — IP reputation database
```

**Checking an IOC**
```bash
# Check IP reputation on AbuseIPDB
curl -s "https://api.abuseipdb.com/api/v2/check?ipAddress=198.51.100.1&maxAgeInDays=90" \
  -H "Key: YOUR_API_KEY" \
  -H "Accept: application/json" | python3 -m json.tool

# Check domain on VirusTotal (CLI)
curl -s "https://www.virustotal.com/api/v3/domains/evil-domain.com" \
  -H "x-apikey: YOUR_API_KEY" | python3 -m json.tool

# Query OTX for an IP
curl -s "https://otx.alienvault.com/api/v1/indicators/IPv4/198.51.100.1/reputation" \
  -H "X-OTX-API-KEY: YOUR_KEY"

# Extract file hashes from a directory for bulk VT lookup
find /tmp -type f -exec sha256sum {} \;
```

**What Was Missing / Shallow**
- Reports mentioned threat intelligence in theory but no IOC lookups were performed
- Missing: the difference between strategic, tactical, and operational intelligence
- No use of any free TI platform — VirusTotal should have been used in every investigation task
- Missing: IOC defanging best practices when writing reports (hxxp, 1[.]2[.]3[.]4)
- No mention of IOC lifetime — IPs and domains change frequently; TTPs are more durable

**TryHackMe Rooms**
- Threat Intelligence Tools
- MITRE ATT&CK
- OpenCTI
- MISP

---

### Task 15 · Incident Detection — Investigate an Attack in Logs

**Core Concepts**
- Detection workflow: alert fires → triage → investigation → escalation or close
- Initial triage questions: What triggered the alert? What asset is affected? What is the severity? Is it active?
- Investigation workflow: gather logs from affected systems, build timeline, identify attack path
- Pivoting: from one IOC, find related IOCs (IP → domain → file hash → C2 infrastructure)
- True positive vs false positive — most alerts are false positives; SOC analyst determines which

**Investigation Scenario — SSH Brute Force and Account Takeover**
```bash
# Alert fires: "SSH Brute Force detected from 203.0.113.42"

# Step 1: Confirm alert — check auth.log
grep "203.0.113.42" /var/log/auth.log

# Step 2: Scope — how many attempts? how long?
grep "Failed password" /var/log/auth.log | grep "203.0.113.42" | wc -l
grep "Failed password" /var/log/auth.log | grep "203.0.113.42" | head -1  # first attempt
grep "Failed password" /var/log/auth.log | grep "203.0.113.42" | tail -1  # last attempt

# Step 3: Did they succeed?
grep "Accepted password" /var/log/auth.log | grep "203.0.113.42"

# Step 4: If they succeeded, what did they do?
grep "203.0.113.42" /var/log/auth.log
# Also check last login
last | grep username_that_was_compromised

# Step 5: Lateral movement — did they SSH to other machines?
grep "from username" /var/log/auth.log  # on other machines

# Step 6: Persistence — new accounts, cron jobs?
grep "new user" /var/log/auth.log
crontab -l -u username
cat /etc/cron.d/

# Step 7: Data exfil — any outbound connections?
netstat -an | grep ESTABLISHED
ss -tulnp
```

**Splunk Investigation Query**
```splunk
# Full investigation: everything involving the attacker IP
index=main src_ip="203.0.113.42" OR dest_ip="203.0.113.42"
| sort _time
| table _time, host, sourcetype, src_ip, dest_ip, user, action

# Build timeline of attack
index=main (src_ip="203.0.113.42" OR user="compromised_user")
| sort _time
| table _time, host, EventCode, user, src_ip, action, message
```

**What Was Missing / Shallow**
- Reports that had a "detection" task just ran Nmap against a target and called it detection
- Missing: the entire alert-triage-investigation workflow — this is what a SOC analyst actually does daily
- No pivoting was demonstrated in any report
- Missing: building an incident timeline — chronological reconstruction of attacker actions
- No report used both Linux AND Windows logs together for a correlated investigation

**TryHackMe Rooms**
- Investigating with Splunk
- Splunk 2
- ItsyBitsy (SOC investigation challenge)
- Conti (ransomware investigation)

---

## Week 6 — Incident Response & Capstone

### Task 16 · Incident Response Process (NIST Phases)

**Core Concepts**

**NIST SP 800-61 IR Lifecycle**
```
Phase 1: PREPARATION
- Build IR plan and playbooks before incidents happen
- Set up logging, monitoring, SIEM, alerting
- Train the team
- Establish communication channels
- Maintain asset inventory and network diagrams

Phase 2: DETECTION & ANALYSIS
- Monitor SIEM alerts, IDS/IPS, EDR alerts
- Triage: is this a real incident or false positive?
- Classify severity: P1 (critical), P2 (high), P3 (medium), P4 (low)
- Preserve evidence — take memory dumps, collect logs before they rotate
- Build initial timeline

Phase 3: CONTAINMENT, ERADICATION & RECOVERY
- Short-term containment: isolate affected system from network (firewall rule or disconnect)
- Evidence preservation: image the disk before making changes
- Eradication: remove malware, close the attack vector, patch vulnerability
- Recovery: restore from clean backup, verify systems are clean, monitor closely

Phase 4: POST-INCIDENT ACTIVITY
- Write incident report
- Lessons learned meeting
- Update detection rules to catch this attack earlier next time
- Update IR playbooks
- Share IOCs with threat intelligence community
```

**Incident Severity Classification**
```
P1 (Critical) — Active ransomware, data breach in progress, critical system compromised
P2 (High)     — Confirmed account compromise, malware on endpoint, active C2 communication
P3 (Medium)   — Brute force attack (not yet successful), phishing email received
P4 (Low)      — Failed port scan, single failed login, spam email
```

**Incident Report Template**
```
Incident ID:       INC-2024-001
Date/Time:         2024-01-15 03:42 UTC
Severity:          P2 (High)
Status:            Resolved

SUMMARY:
SSH brute force attack from 203.0.113.42 compromised account 'webadmin' 
at 03:52 UTC. Attacker maintained access for 12 minutes before detection.

TIMELINE:
03:42 UTC — First failed SSH login from 203.0.113.42
03:52 UTC — Successful SSH login as 'webadmin'
03:53 UTC — New cron job created: /tmp/.update_checker
04:04 UTC — Alert triggered in Splunk
04:06 UTC — SOC Tier 1 analyst begins triage
04:18 UTC — System isolated from network
04:35 UTC — IR team engaged

INDICATORS OF COMPROMISE:
IP:   203.0.113.42
User: webadmin
File: /tmp/.update_checker (SHA256: abc123...)

ROOT CAUSE:
Weak password on webadmin account. No account lockout policy.

CONTAINMENT:
Disabled webadmin account. Blocked 203.0.113.42 at firewall. 
Isolated server from production network.

ERADICATION:
Removed malicious cron job. Reset all credentials. Rotated SSH keys.

RECOVERY:
Server restored from last known good snapshot (Jan 14 23:00 UTC).
Monitoring increased for 72 hours.

LESSONS LEARNED:
1. Implement account lockout after 5 failed attempts
2. Disable password authentication for SSH, require key-based auth
3. Alert threshold for brute force was too high (triggered after 500 attempts)
   → Reduce to 10 attempts in 1 minute
```

**What Was Missing / Shallow**
- Reports listed the 4 NIST phases correctly but none wrote an actual incident report
- Missing: the difference between containment strategies (network isolation vs account disable vs full shutdown)
- No discussion of evidence preservation — imaging a disk before making changes is critical in forensics
- Missing: chain of custody — documenting who handled what evidence and when
- No mention of legal considerations — when to involve law enforcement

**TryHackMe Rooms**
- Incident Response Fundamentals
- Cyber Defence Frameworks

---

### Task 17 · Hands-on Investigation (LetsDefend & CyberDefenders)

**Core Concepts**
- LetsDefend: browser-based SOC simulation with real SIEM, alert queue, case management
- CyberDefenders: CTF-style blue team challenges with real PCAP, log, and forensics files
- Both platforms simulate real-world SOC work — alerts, investigations, playbooks

**LetsDefend Workflow**
```
1. Monitoring → Alert Queue: list of alerts waiting for Tier 1 triage
2. Pick an alert → read alert details (source IP, destination, alert type)
3. Open case → start investigation
4. Check Endpoint Security → run process analysis, check file reputation
5. Check Log Management → search for related events
6. Use Threat Intel → check IPs/hashes on VirusTotal, AbuseIPDB
7. Write analysis notes
8. Close case: True Positive or False Positive + severity
9. Escalate to Tier 2 if confirmed malicious
```

**CyberDefenders — Sample Challenge Approach (Network Forensics)**
```bash
# Given: PCAP file from a suspected compromised network

# Step 1: Open in Wireshark, get overview
Statistics → Protocol Hierarchy   # what protocols are present?
Statistics → Conversations         # which IPs talked most?
Statistics → DNS → Queries         # unusual domains?

# Step 2: Filter for suspicious activity
tcp.flags.syn == 1 && tcp.flags.ack == 0  # port scanning?
http.request.method == "POST"              # data being posted?
dns.qry.name contains "."                  # long subdomains = DNS tunneling?

# Step 3: Export HTTP objects (files downloaded/uploaded)
File → Export Objects → HTTP

# Step 4: Calculate file hashes, check VirusTotal
sha256sum downloaded_file.exe
# Submit hash to virustotal.com

# Step 5: Follow TCP streams for interesting connections
Right-click packet → Follow → TCP Stream
```

**LetsDefend Free Alerts to Practice**
```
SOC Alerts Available Free:
- EventID 78: Phishing - Malicious File Detected
- EventID 77: Brute Force Detected
- EventID 80: Malware Detected on Endpoint
- EventID 76: Web Attack Detected

Each alert has:
- Alert details
- Associated logs in Log Management
- Endpoint data in Endpoint Security
- Expected analysis path
```

**What Was Missing / Shallow**
- Most reports mentioned "I practiced on TryHackMe" but no LetsDefend or CyberDefenders usage was shown
- Missing: case management workflow — how an alert becomes a ticket becomes a case becomes a report
- No challenge writeups were included in any report — documenting your investigation proves learning
- Missing: using the full LetsDefend SOC simulator as a complete workflow vs isolated tool demos
- No mention of writing concise analyst notes during investigation — time matters in real incidents

**TryHackMe Rooms**
- Phishing Analysis Tools (uses PhishTool + email headers)
- Conti
- Boogeyman 1

---

### Task 18 · CAPSTONE — Full Incident Investigation + Report

**Core Concepts**
- End-to-end incident response: from initial alert through investigation to written report
- Demonstrates all Week 1–6 skills together
- Professional deliverable: incident report that could be handed to a manager

**Capstone Scenario (Example)**
```
SCENARIO:
Splunk alert fires at 02:30 AM: "Multiple failed Windows logins detected on WS-FINANCE-01"
22 failed logon attempts (EventID 4625) from 10.0.0.150 in 3 minutes
Then: successful logon at 02:34 AM (EventID 4624, Logon Type 3 = Network)
Then: new scheduled task created at 02:35 AM (EventID 4698)
Then: Wazuh alert: Mimikatz-like process detected on WS-FINANCE-01

Your job: investigate this incident end-to-end and write a report
```

**Full Investigation Workflow**
```
Phase 1 — TRIAGE
1. What triggered the alert? → Event 4625 spike on WS-FINANCE-01
2. What asset is affected? → Finance workstation
3. Severity? → P2 High (finance workstation + possible credential theft)
4. Is it active? → Check if attacker is still logged in (Event 4624 without 4634)

Phase 2 — INVESTIGATION
5. Collect logs:
   - Windows Security log from WS-FINANCE-01: Events 4624, 4625, 4698, 4688
   - Network logs: traffic from 10.0.0.150 to WS-FINANCE-01
   - Wazuh alerts for WS-FINANCE-01

6. Build timeline:
   02:30 — First 4625 failed login from 10.0.0.150
   02:34 — 4624 successful logon (Type 3)
   02:35 — 4698 scheduled task created
   02:36 — Mimikatz-like process spawned
   02:45 — LSASS memory accessed (credential dumping in progress)

7. Pivoting:
   - Who is 10.0.0.150? → Check DHCP logs, find hostname WS-HR-03
   - Is WS-HR-03 also compromised? → Check its logs
   - What task was created? → Check task XML in Event 4698 details
   - What process accessed LSASS? → Event 4688 process creation on WS-FINANCE-01

Phase 3 — CONTAINMENT
8. Isolate WS-FINANCE-01 from network (VLAN change or firewall rule)
9. Isolate WS-HR-03 if compromised
10. Disable compromised accounts

Phase 4 — REPORTING
11. Write full incident report (see Task 16 template)
```

**What a Good Capstone Report Contains**
```
✓ Incident ID, date, severity, status
✓ Executive summary (3–5 lines for management — no technical jargon)
✓ Technical timeline (every event with timestamps and Event IDs)
✓ Root cause analysis
✓ IOCs list (IPs, hashes, usernames, domains)
✓ ATT&CK mapping (which techniques were used, by T-number)
✓ Containment actions taken
✓ Eradication steps
✓ Recovery plan
✓ Recommendations to prevent recurrence
✓ Lessons learned
```

**What Was Missing / Shallow**
- Capstone reports demonstrated scanning and log collection but stopped short of writing a professional incident report
- No ATT&CK mapping was included in any capstone
- Missing: executive summary — the one section a CISO reads; must be non-technical
- Root cause analysis was either missing or generic ("weak password")
- No recommendations section in most reports
- Missing: IOC defanging in reports

**TryHackMe Rooms**
- SOC Level 1 Learning Path (complete all rooms)
- Investigating with Splunk
- Boogeyman 1
- Conti

---

## Tools Quick Reference

| Category | Tool | Purpose | Key Command / URL |
|---|---|---|---|
| **Log Analysis** | grep / awk | Linux log parsing | `grep "Failed" /var/log/auth.log \| awk '{print $11}'` |
| **Log Analysis** | tail | Live log monitoring | `tail -f /var/log/auth.log` |
| **Log Analysis** | Event Viewer | Windows log GUI | `eventvwr.msc` |
| **Log Analysis** | PowerShell | Windows log CLI | `Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625}` |
| **SIEM** | Splunk | Log aggregation, search | `http://localhost:8000` |
| **SIEM** | Wazuh | Open source SIEM + EDR | `https://localhost:443` |
| **Network** | Wireshark | Packet capture GUI | Display filter: `tcp.flags.syn==1 && tcp.flags.ack==0` |
| **Network** | tcpdump | Packet capture CLI | `sudo tcpdump -i eth0 -w capture.pcap` |
| **Network** | nmap | Network scanning | `nmap -sV -p 22,80,443 192.168.1.0/24` |
| **Network** | Zeek | Network monitoring framework | `zeek -r capture.pcap` |
| **Threat Intel** | VirusTotal | File/URL/IP/hash analysis | `https://virustotal.com` |
| **Threat Intel** | AlienVault OTX | Open IOC feeds | `https://otx.alienvault.com` |
| **Threat Intel** | AbuseIPDB | IP reputation | `https://www.abuseipdb.com` |
| **Threat Intel** | URLScan | URL analysis | `https://urlscan.io` |
| **Email** | MxToolbox | Email header analysis | `https://mxtoolbox.com/EmailHeaders.aspx` |
| **Email** | Google Admin Toolbox | Header analyzer | `https://toolbox.googleapps.com/apps/messageheader/` |
| **Malware** | any.run | Interactive sandbox | `https://app.any.run` |
| **Malware** | Hybrid Analysis | Sandbox + community | `https://hybrid-analysis.com` |
| **Malware** | olevba | Office macro analysis | `olevba suspicious.docm` |
| **Malware** | pdfid | PDF analysis | `pdfid suspicious.pdf` |
| **Practice** | LetsDefend | SOC simulation | `https://letsdefend.io` |
| **Practice** | CyberDefenders | Blue team CTF | `https://cyberdefenders.org` |
| **Practice** | TryHackMe | Guided learning | `https://tryhackme.com` |
| **Practice** | Blue Team Labs | Hands-on labs | `https://blueteamlabs.online` |
| **Frameworks** | MITRE ATT&CK | TTP database | `https://attack.mitre.org` |
| **Frameworks** | ATT&CK Navigator | Threat heatmaps | `https://mitre-attack.github.io/attack-navigator/` |

---

## TryHackMe SOC Level 1 Learning Path

Complete these rooms in order for structured progression:

| # | Room | Topic |
|---|---|---|
| 1 | Cyber Defence Frameworks | Kill Chain, ATT&CK, Diamond Model |
| 2 | Cyber Threat Intelligence | Intel types, platforms, STIX/TAXII |
| 3 | Network Security and Traffic Analysis | Wireshark, Zeek, Snort |
| 4 | SIEM | Splunk, ELK basics |
| 5 | Digital Forensics and Incident Response | Evidence, memory forensics, disk imaging |
| 6 | Phishing | Email analysis, header reading |
| 7 | Endpoint Security Monitoring | Sysinternals, Windows defender, process analysis |

---

## Key Windows Event IDs — Quick Reference

| Event ID | Description | Why SOC Cares |
|---|---|---|
| 4624 | Successful logon | Check logon type — Type 10 = RDP |
| 4625 | Failed logon | Brute force detection |
| 4648 | Logon with explicit credentials | Pass-the-hash, RunAs abuse |
| 4672 | Special privileges assigned | Admin logon |
| 4698 | Scheduled task created | Persistence technique |
| 4720 | User account created | New backdoor account |
| 4732 | User added to local group | Privilege escalation |
| 4776 | NTLM auth attempt | Credential stuffing |
| 1102 | Audit log cleared | Attacker covering tracks — CRITICAL |
| 7045 | New service installed | Persistence technique |

---

## Key Linux Log Locations — Quick Reference

| File | What it Contains | Attack Indicator |
|---|---|---|
| `/var/log/auth.log` | SSH, sudo, PAM auth | Failed/successful SSH logins, sudo abuse |
| `/var/log/syslog` | General system events | Service crashes, unusual activity |
| `/var/log/apache2/access.log` | Web requests | SQLi, directory traversal, scanner patterns |
| `/var/log/apache2/error.log` | Web server errors | Failed exploit attempts |
| `/var/log/cron.log` | Cron job activity | Malicious cron persistence |
| `/var/log/dpkg.log` | Package installs | Attacker installing tools |
| `/var/log/wtmp` | Login records (binary) | Read with `last` |
| `/var/log/btmp` | Failed logins (binary) | Read with `lastb` |

---

*Roadmap built from internship cohort reports and hands-on lab analysis.*  
*All student names omitted. Shared with consent.*
