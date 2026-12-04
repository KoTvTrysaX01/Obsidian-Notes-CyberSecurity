## [[Control Categories]]
How a control is implemented
## Control Types
What a control is supposed to accomplish

---

>The same tool can be considered a technical control by it's category, but a preventative control by it's type
## Seven Types of a Security Controls
1. Preventative
2. Deterring
3. Corrective
4. Detective
5. Compensating
6. Mitigating
7. Directive

### Preventative Controls
Proactive measures that block a security incident before it can occur

Examples:
* Firewall that drops malicious packets
* Strong password policy
* Multi-factor authentication that stops a credential stuffing attempt
* Full disk encryption on a stolen laptop
### Deterring/Deterrent Controls
Discourage attackers from even attempting an attack by making it look risky or unrewarding

Examples:
* Beware of Dog sign
* Visible security camera
* Posted monitoring warning
* Uniformed security guard
* Published cybersecurity policy with consequences for misuse
### Corrective Controls
Implemented after an incident has occurred to limit the damage and bring systems back to a known-good state

Examples:
* Restoring a server from a clean backup after a ransomware attack
* Quarantining and removing a malicious file
* Applying an emergency patch after a zero-day disclosure
* Rebuilding a compromised endpoint

>Where preventive controls work **before**, corrective controls work **after**
### Detective Controls
Discover that something has happened, either while it is happening or shortly after, and alert the right people

Examples:
* Intrusion detection systems (IDS)
* Security cameras with continuous recording
* Log review processes
* File integrity monitoring tools
* SIEM correlation rules
### Compensating Controls
Provide an alternative when the ideal primary control cannot be implemented

Examples:
* VPN
* Segmentation
* Isolating legacy systems that do not support encryption with VPN and Segmentation
### Mitigating Controls
reduce the severity or impact of an attack that succeeds despite the other defenses

Examples:
* Rate limiting that throttles a brute-force attack
* Sandboxing that contains a malicious download
* network segmentation that limits lateral movement
* Distributed denial of service scrubbing services

>Compensating **substitutes** for an ideal control, while mitigating **reduces** the impact of attacks
### Directive Controls
Use policies, procedures, and standards to direct human behavior toward a more secure outcome

Examples: 
* Acceptable use policy
* Password policy
* Data classification standard
* Signage that says Authorized Personnel Only
* Company's code of conduct
---
Most real-world controls play more than one type at once depending on how they are used
### Antivirus Software
* Detective: When it scans files for known malware signatures
* Preventive: When it blocks an execution attempt
* Corrective: When it quarantines and removes a malicious file

![[Pasted image 20261204165810.png]]

## Key Takeaway
* The seven control types are preventative, deterring, corrective, detective, compensating, mitigating, and directive
* Preventative blocks attacks
* Deterring discourages them
* Corrective fixes the damage afterward
* Detective spots them
* Compensating substitutes for an ideal control that cannot deploy
* Mitigating reduces impact when an attack succeeds
* Directive guides human behavior through written rules

#OBJ_1_1
