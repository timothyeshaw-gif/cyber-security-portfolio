# TryHackMe - Active Directory Basics (WinADBasics)

## Overview

I completed the **Active Directory Basics (WinADBasics)** room on TryHackMe, which provided a practical introduction to managing and administering a Windows Active Directory environment.

The room covered organisational units (OUs), Group Policy Objects (GPOs), delegation of administrative permissions, domain management and core Active Directory administration tasks.

Although the technical concepts were relatively straightforward to understand, completing the room proved challenging due to repeated Remote Desktop connectivity issues. Multiple disconnections meant restarting practical exercises several times before successfully reaching completion.

In hindsight, the repeated execution of the tasks reinforced the learning objectives and increased familiarity with the administrative tools used throughout the room.

---

## Practical Activities Completed

### Delegating Administrative Permissions

One practical task involved using the Delegation of Control Wizard to grant password reset rights within an Organisational Unit.

This exercise demonstrated the principle of **least privilege**, allowing a user to perform a specific administrative function without granting full Domain Administrator rights.

**Key Learning Points**

- Delegation reduces the need for excessive privileged accounts.
- Administrative responsibilities can be assigned to specific users or teams.
- Applying least-privilege principles helps reduce security risk.

---

### Group Policy Administration

The room also required the creation and configuration of a Group Policy Object (GPO) linked at domain level.

This reinforced how organisations can centrally apply security and configuration standards across multiple systems.

**Key Learning Points**

- GPOs enable centralised management of Windows environments.
- Security controls can be applied consistently across domain-joined devices.
- Group Policy helps establish and maintain security baselines.

---

### Organisational Unit Management

The exercises explored the structure and management of Organisational Units (OUs), which are used to organise users, devices and resources within a domain.

I gained practical experience navigating and administering an AD hierarchy and understanding how policies and permissions can be applied to different areas of a domain.

---

## TryHackMe Feedback

### Wins

✅ Successfully delegated password reset permissions within an Organisational Unit using the Delegation of Control Wizard.

✅ Successfully configured and linked a Group Policy Object to apply policy settings at domain level.

These exercises demonstrated practical implementation of least-privilege administration and centralised policy management.

### Areas for Improvement

⚠️ Review child objects before deleting Organisational Units.

The room highlighted that deleting an OU subtree without reviewing its contents could result in the unintended removal of:

- User accounts
- Computer accounts
- Nested Organisational Units
- Other Active Directory objects

This was a useful reminder that administrative actions should always be assessed for potential impact before implementation.

---

## Key Takeaways

### Least Privilege Matters

Delegating specific permissions can achieve operational requirements without granting excessive access rights.

### Change Impact Must Be Understood

Administrative actions can have significant consequences if their scope is not fully understood beforehand.

### Group Policy Is a Powerful Security Tool

GPOs allow organisations to implement consistent security controls across large environments.

### Repetition Reinforces Learning

Although the repeated Remote Desktop disconnections were frustrating, repeatedly completing the exercises helped reinforce both the practical steps and the reasoning behind them.

---

## Personal Reflection

This room reinforced several concepts that extend beyond Active Directory itself.

The most valuable lesson was not simply how to perform administrative tasks, but understanding their security and operational implications. The feedback regarding organisational unit deletion highlighted the importance of assessing impact before implementing changes, a principle that applies equally to cyber security, governance and risk management.

The room also demonstrated practical examples of least-privilege administration and centralised policy management, both of which play an important role in securing enterprise environments.

Whilst completing the room required more persistence than expected due to repeated connectivity issues, successfully working through the challenges strengthened my understanding of Active Directory administration and the importance of safe, controlled change management.

---

## Skills Developed

- Active Directory Fundamentals
- Organisational Unit (OU) Administration
- Group Policy Management
- Identity and Access Management (IAM)
- Least-Privilege Administration
- Windows Domain Management
- Change Management Awareness
- Risk Assessment
- Enterprise Security Fundamentals

---

## Room Information

**Platform:** TryHackMe  
**Room:** Active Directory Basics (WinADBasics)  
**Category:** Windows / Active Directory Fundamentals  
**Completion Status:** Completed
