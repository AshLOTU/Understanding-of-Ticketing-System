# 📘 Ticketing System Lab Using Spiceworks
## 📑 Table of Contents

---
## 🌐 Overview
An easy-to-read demonstration showing my understanding of the general concepts of a ticketing system using Spiceworks Cloud Help Desk as the framework. This project is meant to show the general idea of how a ticketing system works.

## 🎯 Objective
Learn the fundamentals of an IT ticketing system, including:
- How to properly log a ticket  
- How to classify and prioritize issues  
- Ticket statuses and workflow  
- Hands-on experience using Spiceworks Help Desk 


## 🧠 Introduction to Ticketing Systems
## 1. What Is a Ticketing System?
A ticketing system is a simple way for an IT team to record, track, manage and resolve any technical issues submitted by users. Usually, anyone working with the company, from employees and freelancers to the CEO. 

## 2. Key Terms
#### Ticket ID
A unique number assigned to every ticket for tracking and referencing.

#### Requester
A user who is reporting the issue.

#### Category
What the issue falls under
Examples:
- Email
- Hardware
- Network
- Printer

#### Priority Levels
| Priority | Meaning | Impact | Example |
|---------|---------|--------|---------|
| **Critical (P1)** | Major outage | High | Company email system down |
| **High (P2)** | Department-level issue | Moderate | Accounting software offline |
| **Medium (P3)** | Single-user issue | Low | Outlook not syncing |
| **Low (P4)** | Minor request | Minimal | User needs a new mouse |


#### Assigned To
The IT person who is responsible for handling the ticket. 

#### Status Types
| Status | Meaning |
|--------|---------|
| **New** | Ticket created, not yet reviewed |
| **In Progress** | Technician working on it |
| **Pending User Response** | Waiting for user info |
| **Escalated** | Sent to higher-level technician |
| **Resolved** | Technician fixed the issue |
| **Closed** | User confirms issue is solved |

## 3. How to Properly Log a Ticket

#### ✔ Gather User Information
- Name or/and EmployeeID
- Email
- Contact number  
- Department  
- Location (if needed)

#### ✔ Gather System Information
- Device type  
- Operating system  
- Software version  
- Network type (Wi-Fi/Ethernet)

#### ✔ Categorize the Issue
Examples:  
- Software issue  
- Hardware failure  
- Network issue  
- Access request  

#### ✔ Determine Priority Level
Based on impact and urgency.

## 🔧 Practice Scenario
Here are some examples of creating the ticket from the user side and then seeing it from the help desk side.

### Creating tickets
First, the user would create a ticket. (Not emailing I.T). In some scenarios, they could also call IT before or after creating a ticket. Then they would easily fill in the blanks based on their issue. 

![Creating New Ticket](screenshots/Creating%20New%20Ticket.png)

#### Scenario (Email Issue)
 - **Contact:** In this scenario, she put her email. In other ticketing systems, it could use the employee's information from Active Directory.
 - **Summary:** Usually the title of the ticket that the IT people see. In this scenario, it's numbered, but usually ticket systems will automatically do it.
 - **Description:** Here it's just her describing the issue she has.
 - **Assignee:** Picks the person who resolves her ticket. For those who work in teams, ticketing systems usually allow the IT person to pick their tickets.
 - **Priority:** She picks what she thinks is the priority for this issue. For her this is high because it directly impacts her work in a major way.
 - **Category:** Just choosing what this issue falls under


![Filling in Ticket](screenshots/Filling%20in%20Ticket.png)




### Closing a ticket and documentation
For this scenario, this was the troubleshooting process I used, but most importantly, how to close the ticket after the issue is resolved.

#### Process Summary
The technician reviewed the ticket, updated the status to In Progress, and performed standard email troubleshooting. After confirming the missing client emails were visible in Outlook on the Web (OWA), the desktop Outlook client was found to be set to Work Offline mode. Work Offline was toggled off under the Send / Receive tab, a manual sync was run, and all steps were documented in Spiceworks. Once Sarah verified that her inbox was up to date and syncing properly, the ticket was updated to Resolved and then officially closed after she confirmed everything was working as expected.

#### Closing the ticket

In Spiceworks, the notes made for a ticket are under the comments. Changing the default public comment to an internal note. 

![Internal Note](screenshots/Internal%20Note.png)

Then in this scenario, the ticket can be closed. It also gives the option to merge, clone or pause the ticket.

![Closing Ticket](screenshots/Closing%20Ticket.png)

## 📚 Resources
- [Create a free Spiceworks account](https://accounts.spiceworks.com/join/)

---
