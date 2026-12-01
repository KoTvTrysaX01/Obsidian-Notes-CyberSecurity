The process of determining what an authenticated user is allowed to do.

Establish who you are -> Decide allowed access and permitted actions

Authentication asks: "Who are you?"
Authorization asks: "What are you allowed to do?"

Authorization failures are a leading cause of major breaches


# How Proper Authorization Helps
* Protect sensitive data
* Maintain system integrity
* Create a streamlined user experience
## Protect sensitive data
Controlling exactly what each user can access keeps confidential information in the hands of those who genuinely need access.
## Maintain system integrity
Limiting changes to configurations, code, or financial data reduces accidental misconfiguration and deliberate sabotage.
## Create a streamlined user experience
Limiting tools and allowed actions only to required ones will simplify user's experience.
# Five Authorization Models
1. Role-based access control
2. Rule-based access control
3. Attribute-based access control
4. Discretionary access control
5. Mandatory access control
## Role-based Access Control (RBAC)
Assigns permissions to roles, then assigns users to those roles
## Rule-based access control
Grants or denies access based on a set of predefines rules, like time of day, source IP address, or device type
## Attribute-based access control (ABAC)
Makes authorization decision based on attributes of the user, the resource, and the environment.
## Discretionary Access Control (DAC)
Where the owner of a resource decides who else can access it
## Mandatory Access Control (MAC)
Where access is enforces by the system based on classification labels

Example in Govenrment: files a labeles as Confidentioal, Secret and Top Secret.
# Key Takeaway
>Authorization is the set of rules and policies that determine what an authenticated user is allowed to do.

Autherization ensures the right people have the right access for the right reasons, and nothing more

#OBJ_1_1 #AAA