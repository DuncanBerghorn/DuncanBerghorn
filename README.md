# Duncan Berghorn

I’m a cybersecurity student at the Community College of Rhode Island and an IT intern at Ocean House Collection. I also run Coastal RI Tech Help in Narragansett, where I work directly with people on computer, printer and Wi-Fi problems.

[Portfolio](https://duncan.coastalritechhelp.com/) · [LinkedIn](https://www.linkedin.com/in/duncanberghorn/) · [SharePoint permissions capstone](https://duncan.coastalritechhelp.com/#copilot)

## [Coastal Diagnostics](https://github.com/DuncanBerghorn/coastal-diagnostics)

I built a desktop app to keep the original scan, the work I did and the retest together. In the first sample case, seven print jobs are stuck and the computer is low on space. I’d verify printing and the slowdown separately. The ticket lets me record both outcomes.

[Try the case in your browser](https://duncan.coastalritechhelp.com/demo) · [Read the source and tests](https://github.com/DuncanBerghorn/coastal-diagnostics) · [Sample PDF](https://duncan.coastalritechhelp.com/sample-report.pdf)

## Cybersecurity and networking labs

| Question | How I checked it |
| --- | --- |
| [Why did a lockout follow a successful sign-in?](https://github.com/DuncanBerghorn/windows-security-event-review) | I built a Python tool to reconstruct a fictional case across midnight. After removing a duplicate, I found failures from two origins. The source of the lockout still needed confirmation. |
| [Were two Wazuh alerts related?](https://github.com/DuncanBerghorn/wazuh-event-timeline) | I matched the Windows events to Wazuh rules and reproduced the 560 ms interval in Python. Timing alone left the relationship unresolved. |
| [Did centralized access recover?](https://github.com/DuncanBerghorn/freeradius-recovery-lab) | I opened fresh sessions on a router and switch after restoring FreeRADIUS on Ubuntu, then checked the account and privileges separately. |
| [Why did the outside ping fail?](https://github.com/DuncanBerghorn/cisco-network-lab) | I repeated the test in Packet Tracer and watched the same deny counter move from one to two. |

## Tools inspired by my work

**[Windows inventory check](https://github.com/DuncanBerghorn/windows-inventory-check) · PowerShell**  
At Ocean House, I compared Active Directory records with a workstation inventory. I recreated the comparison with fictional exports. [Try it](https://duncan.coastalritechhelp.com/#inventory) and look for the computer that appears on both lists but still needs review.

**[Appointment conflict checker](https://github.com/DuncanBerghorn/appointment-conflict-checker) · Python**  
I schedule my own support visits. This offline example catches overlapping appointments, including a longer visit that conflicts with two shorter ones.

The public examples use fictional data or sanitized lab records. Employer and client information stays out of these projects.
