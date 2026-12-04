A security model that assumes no user, device, or network connection should ever be trusted by default, regardless of whether it is inside or outside the organization's traditional network perimeter

## Every Single Access Request Must be
* Authenticated
* Authorized
* Continuously validated

## Zero Trust Mantra:
>Never trust, always verify

Before:
![[Pasted image 20261204153541.png]]

Now:
![[Pasted image 20261204153758.png]]

> Continuous verification, regardless of length of employment or level of trust is the spirit of Zero Trust

## Key Principles of Zero Trust Architecture
1. Adaptive Identity
2. Threat Scope Reduction
3. Policy-Driven Access Control
4. Secure Zones

### Adaptive Identity
Achieved by:
* Device Health
* Location
* Time of day
* Behavioral patterns
* Resource sensitivity
### Threat Scope Reduction
Limits how far an attacker can move after they get in

Achieved by:
* Microsegmentation
* Isolating workloads
* Tightly scoped permissions

### Policy-Driven Access Control

>Allow this user to access this application only if the device is compliant, the user is in this group, and thee request is coming from an approved country
### Secure Zones
Tightly controlled areas of the environment that contain the most sensitive data, like financial systems, healthcare records, or source code repositories

---
## Two Logical Planes of Zero Trust Architecture
* Control Plane
* Data Plane

Concert example
### Control Plane
Guards, they make decisions
![[Pasted image 20261204154955.png]]
### Data Plane
Ushers, they don't decide
![[Pasted image 20261204155035.png]]
* Reverse Proxies
* Secure Web Gateways
* Identity-Aware Proxies
* Microsegmentation Gateways
---
## Major Frameworks
* NIST SP 800-207 Zero Trust Architecture (ZTA)
* CISA Zero Trust Maturity Model
* Zero Trust Executive Order 14028

## Key Takeaway
* Zero Trust is a security model that assumes nothing and continuously verifies everything
* It replaces the old "trust but verify" mindset with a newer, "never trust, always verify" mindset
* Build around adaptive identity, threat scope reduction, policy-driven access control, secure zones, and separation of the control plane and data plane
* Zero Trust fits the could-first, remote-first, deperimeterized world

#OBJ_1_1