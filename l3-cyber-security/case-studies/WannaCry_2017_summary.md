# Case Study: WannaCry and the NHS

## Introduction

The WannaCry ransomware attack against the NHS in May 2017 remains one of the most significant cyber security incidents to affect public services in the United Kingdom. The attack demonstrated how unpatched vulnerabilities, unsupported operating systems, and inconsistent security practices can severely impact critical national infrastructure.

What makes this incident particularly significant is that the vulnerability exploited by WannaCry had already been identified, and Microsoft had released a security update before the attack occurred. The incident highlighted that cyber security is not only about implementing advanced technologies but also about maintaining basic security controls such as patch management, asset management, and vulnerability remediation.

For cyber security professionals, the WannaCry incident serves as an important lesson in risk management, vulnerability management, incident response, and business continuity planning.

---

## Background

On 12 May 2017, organisations across more than 150 countries were affected by the WannaCry ransomware attack. The malware rapidly spread between vulnerable computers, encrypting files and demanding payment in Bitcoin to restore access.

The United Kingdom's National Health Service (NHS) was one of the most heavily impacted organisations. Numerous NHS Trusts, GP surgeries, and healthcare providers experienced disruption to their systems, causing widespread operational challenges.

### The attack affected:

- NHS Trusts across England and Scotland
- General Practitioner (GP) surgeries
- Diagnostic services
- Administrative systems
- Hospital appointment systems

### As a result:

- Thousands of appointments were cancelled
- Operations and medical procedures were postponed
- Staff reverted to paper-based records
- Ambulances were redirected from affected hospitals
- Significant recovery costs were incurred

Although patient data was not believed to have been stolen or deliberately disclosed, the availability of critical services was severely impacted.

---

## Technical Overview

### What Was WannaCry?

WannaCry was a ransomware worm that combined two dangerous attack techniques:

1. File encryption (ransomware)
2. Self-propagation (worm behaviour)

This combination enabled the malware to spread rapidly with minimal user interaction once it entered a vulnerable network.

### Ransomware Functionality

The ransomware component:

- Encrypted files on infected computers
- Locked users out of their data
- Displayed a ransom note demanding payment in Bitcoin
- Threatened permanent loss of access if the ransom was not paid

The goal was financial extortion through disruption of business operations.

### Worm Functionality

Unlike many traditional ransomware attacks that require users to click malicious links or attachments, WannaCry could spread automatically.

The worm component:

- Scanned networks for vulnerable systems
- Exploited unpatched Windows devices
- Propagated itself to other vulnerable machines
- Spread rapidly without requiring user interaction

This automatic propagation significantly increased the scale and speed of the attack.

---

## The Vulnerability: EternalBlue

WannaCry exploited a vulnerability in Microsoft's Server Message Block (SMBv1) protocol.

The exploit used was known as **EternalBlue**, which targeted a flaw in the way Windows systems handled SMB traffic.

SMB is commonly used for:

- File sharing
- Printer sharing
- Network communications between Windows devices

When exploited, EternalBlue allowed attackers to execute arbitrary code remotely without authentication.

This meant an attacker could take control of a vulnerable system simply by connecting to it over the network.

---
### SMBv1 and Port 445

The EternalBlue exploit targeted a vulnerability in Microsoft's Server Message Block version 1 (SMBv1) protocol.

SMB is a network file-sharing protocol used by Windows systems to:

- Share files and folders
- Share printers
- Enable communication between computers on a network

SMB traffic commonly operates over **TCP Port 445**, which is typically used for file and printer sharing within Windows environments.

The vulnerability allowed a remote attacker to send specially crafted packets to a vulnerable system listening on Port 445 and execute arbitrary code without authentication. As a result, an attacker could gain control of a device without requiring a user to click a link, open an email attachment, or provide credentials.

This made EternalBlue particularly dangerous because systems could be compromised simply by being connected to a network where vulnerable devices were present.

### The Shadow Brokers Leak

In April 2017, a hacking group known as **The Shadow Brokers** publicly released a collection of cyber offensive tools that were widely believed to have originated from the United States National Security Agency (NSA).

Among the leaked tools was the **EternalBlue** exploit.

The publication of EternalBlue provided cyber criminals and hostile actors with access to a highly effective method of attacking vulnerable Windows systems. Within weeks, ransomware operators incorporated the exploit into WannaCry, allowing the malware to spread automatically between unpatched devices.

The Shadow Brokers leak transformed what had previously been a closely held intelligence capability into a globally available attack tool. This significantly increased the scale and impact of WannaCry and sparked widespread debate regarding vulnerability disclosure and the risks associated with government stockpiles of cyber weapons.

### Why This Mattered

Without EternalBlue, WannaCry would likely have behaved like many traditional ransomware variants, relying primarily on phishing emails or other user interactions to infect additional systems.

By combining ransomware with an exploit targeting SMBv1 over Port 445, the attackers created a self-propagating worm capable of rapidly infecting thousands of devices across interconnected networks.

This combination of ransomware and worm functionality was one of the main reasons the attack was able to spread so quickly across organisations such as the NHS.

---

## Why Was the NHS Vulnerable?

Several factors contributed to the success of the attack.

### Legacy Systems

Many NHS organisations were still operating:

- Windows XP
- Windows Server 2003
- Other unsupported systems

Unsupported systems no longer received regular security updates, making them attractive targets.

### Missed Security Updates

Microsoft released security update **MS17-010** in March 2017, approximately two months before the attack.

Many affected systems had not received the update.

This demonstrates a failure in:

- Vulnerability management
- Patch management
- Security governance

### Large Interconnected Networks

Healthcare organisations rely on highly connected networks to share information between:

- Hospitals
- GP surgeries
- Laboratories
- Clinical systems

While necessary for patient care, interconnected networks can also increase the speed at which malware spreads if segmentation controls are weak.

---

## Impact on the CIA Triad

A useful way to analyse this attack is through the CIA Triad.

### Confidentiality

**Impact: Low**

There was no substantial evidence that patient data was stolen or exposed.

Confidentiality remained largely intact.

### Integrity

**Impact: Moderate**

Encrypted files could no longer be accessed or modified as intended.

The integrity of operational data and systems was affected.

### Availability

**Impact: Critical**

Availability suffered the greatest impact.

Systems became inaccessible to staff, affecting:

- Patient appointments
- Clinical systems
- Diagnostic services
- Administrative processes

The attack demonstrates how availability is often the most important security objective in healthcare environments.

---

## Security Controls That Could Have Reduced Risk

Several fundamental controls may have reduced the impact of the attack.

### Patch Management

Organisations should:

- Apply vendor security updates promptly
- Prioritise critical vulnerabilities
- Monitor systems for missing patches

### Asset Management

Maintain an accurate inventory of:

- Hardware assets
- Software assets
- Operating systems
- End-of-life systems

You cannot secure systems that you do not know exist.

### Network Segmentation

Separating networks into security zones can prevent malware from moving laterally between systems.

Examples include:

- Clinical networks
- Administrative networks
- Guest networks

### Vulnerability Scanning

Regular vulnerability assessments help identify:

- Missing patches
- Misconfigurations
- Unsupported software

Before attackers have an opportunity to exploit them.

### Staff Awareness

Although WannaCry spread automatically once established, security awareness remains important to reduce the likelihood of malware entering an organisation.

---

## Lessons Learned

The WannaCry attack reinforced several important cyber security principles.

### Technology Alone Is Not Enough

The required security update already existed.

The challenge was ensuring it was deployed consistently across all systems.

### Defence in Depth Matters

Relying on a single security control is risky.

Multiple controls should work together, including:

- Patching
- Firewalls
- Network segmentation
- Endpoint protection
- Monitoring

### Legacy Systems Increase Risk

Unsupported systems create significant security exposure and should be replaced or isolated wherever possible.

### Business Continuity Is Essential

Organisations must be prepared to operate during cyber incidents.

The NHS demonstrated resilience through the use of manual processes, although these were far less efficient than digital systems.

---

## Mapping to Cyber Security Frameworks

### NIST Cybersecurity Framework

| NIST Function | Relevance to WannaCry |
|--------------|----------------------|
| Identify | Asset inventories and vulnerability identification |
| Protect | Patch management and endpoint protection |
| Detect | Monitoring for unusual network activity |
| Respond | Incident response processes |
| Recover | Restoration of systems and services |

### Cyber Essentials Controls

The incident highlights the importance of:

- Firewalls
- Secure configuration
- User access control
- Malware protection
- Security update management

---

## Personal Reflection

Studying the WannaCry attack has reinforced the importance of fundamental cyber security controls. Many cyber incidents are not caused by sophisticated zero-day attacks but by failures to implement well-known security practices consistently.

The case demonstrates how technical vulnerabilities can quickly become operational and organisational risks when they affect critical services.

As someone developing a career in cyber security, this case study has improved my understanding of:

- Vulnerability management
- Risk assessment
- Incident response
- Business continuity
- Security governance
- Critical infrastructure protection

It has also highlighted the importance of balancing security requirements with operational demands in large organisations such as the NHS.

---

## Key Takeaways

✅ Timely patching is one of the most effective security controls.

✅ Legacy systems significantly increase organisational risk.

✅ Availability is often the most critical security objective in healthcare environments.

✅ Defence-in-depth reduces the likelihood of a single vulnerability causing widespread disruption.

✅ Cyber security failures can have real-world impacts on public services and people's lives.

✅ Effective governance and security management are just as important as technical controls.

---

## Skills Demonstrated

- Risk Assessment
- Vulnerability Management
- Incident Analysis
- Business Impact Analysis
- CIA Triad Analysis
- NIST Cybersecurity Framework
- Cyber Essentials Controls
- Critical Infrastructure Security
- Security Governance
- Technical Report Writing

---

## References

- Microsoft Security Bulletin MS17-010
- UK National Audit Office: Investigation into the WannaCry Cyber Attack
- National Cyber Security Centre (NCSC)
- NHS England Post-Incident Reports
- NIST Cybersecurity Framework
- Cyber Essentials Scheme

---
**Author:** Tim Shaw  
**Portfolio Category:** Cyber Security Case Studies  
**Topic:** Ransomware, Vulnerability Management, Critical Infrastructure Security
