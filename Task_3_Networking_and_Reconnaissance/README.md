# Task 3: Networking & Reconnaissance

## Internship Information

- **Organization:** VirtualWorks
- **Internship Domain:** Ethical Hacking
- **Task:** 03  
- **Topic:** Networking & Reconnaissance  
- **Status:** Completed
- **Date:** 28-12-2026

## Objective

Learn fundamental networking concepts such as **IP addresses, DNS, ports, and protocols**, and apply them in a controlled, authorized lab environment.

## Concepts Covered

| Concept | Description | Lab learning goal |
| --- | --- | --- |
| IP addresses | Identify devices and interfaces on networks | Recognize private IP addressing in a lab |
| DNS | Translates domain names to relevant records | Examine name resolution for a lab-controlled domain or local host |
| Ports | Identify endpoints for network services | What are ports and examples |
| Protocols | Set of rules that lets computers and devices communicate | Understand basic differences in communication |
| Reconnaissance | Collecting information about a system or network | Types and example of each |

## Tools and Environment

- VirtualBox
- Kali Linux
- Nmap

## Lab Activities

- Document network configuration.
- Review DNS concepts.
- Identify approved services.
- Observe permitted traffic.
- Compare observations.
- Preserve evidence.

## Observation Log

| Activity | Expected observation | Actual finding | Evidence |
| --- | --- | --- | --- |
| Lab IP configuration | Private lab address and expected subnet | *10.0.2.15/24, 255.255.255.0* | *[screenshot](screenshots/command_1_ip_a.PNG)* |
| DNS resolution | Expected record for approved lab name | *Domain details* | *[screenshot](screenshots/command_4_dig.PNG)* |
| Lab service identification | Only intended lab services | *No open ports* | *[screenshot](screenshots/command_6_nmap.PNG)* |

## Screenshots and Evidence

- [`command_1_ip_a.PNG`](screenshots/)
- [`command_2_ping.PNG`](screenshots/)
- [`command_3_traceroue.PNG`](screenshots/)
- [`command_4_dig.PNG`](screenshots/)
- [`command_5_whois.PNG`](screenshots/) 
- [`command_6_nmap.PNG`](screenshots/) 

## References

- VirtualWorks student workspace: Task 3 instructions
- [Troublshooting Traceroute error](https://www.tracert.org/why-does-traceroute-show-asterisks/)
- [TryHackMe Blog](https://tryhackme.com/resources/blog/active-passive-reconnaissance-techniques)

---

## Task Status

**Task 3 Successfully Completed**

**Internship:** VirtualWorks Ethical Hacking Internship


