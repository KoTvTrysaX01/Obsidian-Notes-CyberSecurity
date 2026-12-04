The process of monitoring, logging, and tracking user and system activity so that a verifiable record exists of what happened, who did it, and when

Authentication -> "Who you are"
Authorization -> "What you do"
Accounting -> "What you actually did"

>Accounting isn't just about money. It is going to include any meaningful record in your environment.
* Loggins and logoffs
* File accesses
* Configuration changes
* Software installations
* Privilege escalations
* Failed login attempts
* Policy violations


# Five Major Outcomes of Accounting
1. Creating an audit trail
2. Maintaining regulatory compliance
3. Enabling forensic analysis
4. Optimizing resource utilization
5. Establishing user accountability

### Audit Trail
A chronological, tamper-resistant record of every event in a system
Examined by auditors to confirm controls and by investigators when something goes wrong

### Regulatory Compliance
* HIPPA
* PCI DSS
* Sarbanes-Oxley (SOX)
* GDPR
* SEC cybersecurity disclosure rules

### Forensic Analysis
* Initial point of compromise
* What data was accessed
* How long the attacker was inside
* Whether they moved laterally

>Without accurate logs, post-incident investigations become guesswork and remediation becomes incomplete

### Resource Optimization
Accounting data shows how systems are actually used

The same logs that catch attackers help finance teams right-size cloud spend

### User Accountability
Detailed accounting deters insider misuse and reinforces written policies

## Common Tools for Capturing Data
* Syslog Server: Aggregate logs into a central repository for searching and analysis
* Network Analyzers: Like Wireshark and Zeek capture packet-level activity across the network
* EDR Tools Like ClowrdStrike Falcon and SentinelOne record process activity, file changes and command execution
* SIEM Platforms: Like Splunk, Microsoft Sentinel, and Elastic Security correlate events across the environment in real time

## Security Orchestration Automation, and Response (SOAR)
Take SIEM logs and automatically execute response playbooks

Collecting logs isn't enough, monitoring and action are required
## Key Takeaway
* Accounting is the part of AAA that tracks user and system activity to create a transparent, traceable, and trustworthy record
* It supports audit trails, regulatory compliance, forensic analysis, resource optimization, and user accountability
* Never operate an enterprise system without robust accounting

#OBJ_1_1 #AAA