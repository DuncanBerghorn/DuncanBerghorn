# Hi, I’m Duncan Berghorn

At Ocean House in Rhode Island, I split my time between leading valet shifts and working as an IT intern. When someone at the front desk can’t sign in to Windows, I know what it’s like to have a guest waiting. My first question is usually “What are you trying to get done?”

I also run Coastal RI Tech Help in Narragansett and I’m finishing my cybersecurity degree at the Community College of Rhode Island. I’m looking for a full-time role in IT support or networking.

[Portfolio](https://duncan.coastalritechhelp.com/) · [LinkedIn](https://www.linkedin.com/in/duncanberghorn/)

**[Try the inventory comparison](https://duncan.coastalritechhelp.com/#inventory)** · See why a computer on both lists can still need a second look.

## Two projects inspired by my day-to-day work

**[Windows inventory check](https://github.com/DuncanBerghorn/windows-inventory-check)** · PowerShell

During my internship, I compared Active Directory records with an inventory spreadsheet. My script compares names after cleaning up capitalization and spacing, then flags duplicate entries and computers missing from either list.

**[Appointment conflict checker](https://github.com/DuncanBerghorn/appointment-conflict-checker)** · Python

I handle scheduling for my own tech support business. This example catches a 15-minute overlap between a printer setup and a Wi-Fi visit, then flags a third appointment that still needs a time.

Both demos run offline with fictional data. I keep employer and client records out of these repositories.

## What I checked in the lab

In my [Windows Server lab](https://duncan.coastalritechhelp.com/#ad-lab), I verified three practice accounts, checked group membership and confirmed DNS service discovery. I checked Group Policy and followed Windows events through to Wazuh.

- **[Windows events in Wazuh](https://github.com/DuncanBerghorn/wazuh-event-timeline)** — Two alerts landed 560 milliseconds apart. I traced each one to its Windows event and wrote a Python example to reproduce the timing.
- **[Cisco routing and access control](https://github.com/DuncanBerghorn/cisco-network-lab)** — A ping timed out. I checked the router’s deny counter before and after a repeat test to see whether the rule was responsible.
- **[FreeRADIUS recovery on Ubuntu](https://github.com/DuncanBerghorn/freeradius-recovery-lab)** — After restarting the service, I opened fresh sessions on both devices and checked which account I was using. An old session could have stayed connected through the outage.
