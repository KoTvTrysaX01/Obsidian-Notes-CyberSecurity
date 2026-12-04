A security strategy that uses multiple layers of overlapping controls so others remain if one fails

![[Pasted image 20261203204942.png]]

>The whole idea is that no single security control should ever be relied upon itself

## Perimeter Layer
Includes firewalls, intrusion prevention systems, web application firewalls, and Distributed Denial of Service protection services like Cloudflare or AWS Shield

The goal is to filter out the obvious bad traffic before reaching internal systems

## Network Layer
Segment the network into smaller zones using VLANs, microsegmentation, and internal firewalls

Segmentation limits lateral movement, and how much damage they can do if one segment is compromised

## Endpoint Layer
Where antivirus, endpoint detection and response, host-based firewalls, application allowlisting, and full disk encryption live

## Application Layer
Harden application through secure coding, input validation, code reviews, dependency scanning, and runtime application self-protection

Patch aggressively

## Data Layer
The last line of defense using encryption at rest, data loss prevention, rights management, and database activity monitoring

## Identity And Access Layer
Strong authentication, multi-factor authentication, principle of least privilege, and conditional access policies limit lateral movement and privilege escalation

## Human Layer
Security awareness training, phishing simulations, written policies, and a healthy reporting culture catch attacks technology may have missed

---
The point is to ensure no single point of failure can compromise the security posture

## A Well Designed  Defense In Depth Strategy Combines
* Technical Controls
* Physical Controls
* Administrative Controls

![[Pasted image 20261204150616.png]]

>Defense in depth is the principle of layering multiple, overlapping security controls so that no single failure compromises the entire system

Build layers, assume any can be bypassed, and ensure the next layer catches what slips through

#OBJ_1_1


