The security principle that grants every user, service account, and application only the minimum permissions necessary to perform required tasks

**Reason**: When an account is compromised, attacker damage is bounded by account privileges

## Four Reasons Least Privilege Matters
1. Limits the blast radius of a breach
2. Reduces insider threat damage
3. Shrinks the attack surface
4. Supports regulatory compliance

### Limiting the blast radius
When credential theft happens, least privilege determines how much of the environment the attacker can access

### Reducing insider threats
Least privilege ensures insiders can only damage authorized resources

### Shrinking the attack surface
Every privilege granted is a potential attack path
* Service accounts with unnecessary domain admin rights
* Shared local admin passwords
* Orphaned accounts left over from former employees

### Regulatory compliance
* [[NIST 800-53]]
* [[ISO 27001]]
* [[PCI DSS]]
* [[HIPPA]]

## Practical Techniques for Implementing Least Privilege
* Role-based access control (RBAC)
* Just-in-time (JIT) access
* Separation of duties
* Regular Access Reviews
* Eliminating standing privilege

### Role-Based Access Control (RBAC)

![[Pasted image 20261204151749.png]]

### Just-In-Time (JIT) Access
Grants elevated privileges only when needed, then automatically revokes them
* CyberArk
* ByeondTrust
* Microsoft Entra Privileged Identity Management

### Separation of Duties
Splits sensitive tasks across multiple people so that no single person can complete a high-risk action alone

### Regular Access Reviews
Quarterly access reviews require managers to certify each team member still needs assigned access. Protects from Privilege Creep

#### Privilege Creep
Permissions tend to accumulate over time as people change roles, take on new projects, and inherit access from predecessors
### Eliminating Standing Privilege
No account, including service, accounts, should have permanent admin rights

Combined with JIT access, sometimes called Zero Standing Privilege

## Key Takeaway
* Least privilege means giving every user, service, and application only the access needed
* It limits the damage from compromised accounts, controls insider threat risk, shrinks the attack surface, and supports compliance
* Least privilege requires ongoing review and a culture that treats access as earned, not assumed

#OBJ_1_1
