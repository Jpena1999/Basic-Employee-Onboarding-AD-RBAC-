# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
Northstar Medical group is lacking a structured Active Directory enviroment were users are getting manually added randomly. They use to work with an MSP but that itself has brought a ton of issues. Access for emplyee's resources are very inconsistent due to not having a structured enviroment. Sometimes when having employees leave the company the MSP forgets to disable their accounts! Not only that this a healthcare company which means that Northstar Medical Group can face several lawsuits due to lack of HIPPA compliance.

## Solution Overview
I built a new Active Directory domain called NMG.com to give the organization a centralized, secure way to manage its users, computers, and resources. I then designed the domain's structure around four Organizational Units (OUs): Finance, HR, IT, and Operations. Each OU mirrors a real business department, so administration stays organized and policies can be applied to each team separately. Each OU has its own security group, and permissions are assigned to those groups rather than to individual users. This gives us a flat Role-Based Access Control (RBAC) model in which a person's access depends on their role. User provisioning is secured by having authorized administrators create each account, place it in the correct OU, and add it to the matching security group. That way every new user gets only the access their job requires, which follows the principle of least privilege and reduces the risk of unauthorized access.

## Video Walkthrough
(https://youtu.be/NVfcREgYuP8)

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Created department-based OU and security groups to give more availabily and automated shared resources and accesibility when emplyees are hired
* Provisioned 15 user accounts with consistent naming conventions and attribute standards
