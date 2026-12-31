# library-risk-assessment
This is a mock information security risk assessment aimed towards a fictional community library in Adelaide called **The Green Mango Community Library**. Built as a personal portfolio project.

# Method
- Risk Method: ISO 27005
- Control Reference: ACSC Essential Eight
- Scoring: Likelihood X Impact, each 1 to 5

## Contents
1. [Company profile and scope](01-company-profile.md)
2. [Asset Register](02-asset-register.md)
3. [Threats and Vulnerabilities](03-threats-and-vulnerabilities.md)
4. [Risk Scoring](04-risk-scoring.md)
5. [Risk Register and Treatments](05-risk-register.md)

## Key Findings
Many of the highest risks trace back to four main gaps: no Multi-Factor Authentication, slow patching, weak network separation and backups which were not tested. The majority of register would be treated by four controls.

-**Highest Risks:** Staff systems are reached by public Wi-Fi, falling into phishing is led to malware, and ransomware on the library management system.
-**Biggest Fixes:** Implementing Multi-Factor Authentication, providing correct training regarding phishing and safe use of devices, agreed patch deadlines with council IT, networks to be separated for public and staff use, and offline backups with test restores. 
-**Result:** Neither risk stays critical after the treatment (check this against your own sorted register)

## Assumptions
- The library is fictional, therefore multiple weaknesses are assumed.
- The library does not consist of any on-site IT staff and it is run by a council in Adelaide with around 15 staff and volunteers.
- The public Wi-Fi is separated weakly from the staff network.
- Several backups are on the same network and not been test-restored. 
- Passwords are reused by staff between work and personal accounts, with some even writing them down sharing logins on busy desks.
- Council IT supports the library centrally and is slow to respond and patching.
- There is no training for phishing, email filtering, and staff are able to run unapproved software.
- There is no MFA.
- Patching is slow that has no agreed deadlines and the network only has one router and firewall with lack of backup.
- The most sensitive data is set be children's records. The impact is based on the harm done to the library, especially that of children's data.
- There is no regular testing of the portal for vulnerabilities, and the council runs it.
- There is no incident response plan.
