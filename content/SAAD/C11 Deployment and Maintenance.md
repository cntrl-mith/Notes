---
tags:
  - SAAD
aliases:
  - System Changeover
---
# System Change-over Strategies
- **def:** how the old system will be replaced with a new one
- **Direct Cutover:** New system replaces old system immediately
- **Parallel Operation:** (aka parallel running) both old and new system are run simultaneously for a period
- **Pilot Operation:** new system is introduced in just one branch of a organisation
- **Phased Operation:** new system is added a bit at a time
![[System Change-over Strategies.png|300x300]]


|              |         Direct Cutover          |                              Parallel Operation                              |                 Pilot Operation                 |                                Phased Operation                                |
| :----------: | :-----------------------------: | :--------------------------------------------------------------------------: | :---------------------------------------------: | :----------------------------------------------------------------------------: |
|  **Speed**   |              quick              |                                time-consuming                                |         long time for total changeover          |                         long time for total changeover                         |
|   **Risk**   | risky; could disrupt operations | safe, built-in safety; provides a way of verifying results of the new system | less risky than direct, not as safe as parallel | less risky than a single direct;<br>any problems are self-contained in an area |
|   **Cost**   |   minimal; costly if it fails   |                     costly, two systems must be operated                     |            less costly than parallel            |                                       -                                        |
| **Workload** |             minimal             |                             additional workload                              |                        -                        |        interfaces between parts of the system may make this impractical        |
# Software Maintenance
- **def:** process of modifying a software system or component after delivery
- **purpose:** 
	- correct faults
	- improve performance or other attributes
	- adapt to a changed environment
## Maintenance Tasks
- **Maintenance Expenses**
	 - ==varies significantly== during the system’s operational life
	   (as opposed to operational costs, which are relatively constant)
	- includes spending to support maintenance activities
- **Maintenance Activities**
	- programs, procedures or documentation to ensure correct system performance
	- adapt the system to changing requirements 
	- makes the system operate more ==efficiently==
### Types of Maintenance Tasks
#### Corrective Maintenance
- **def:** diagnoses and corrects errors in an operational system
- Respond to errors in various ways, depending on nature 
- worst-case situation is a **system failure**
- when the system is operational again, the maintenance team:
	1. determines the causea
	2. analyzes the problem
	3. designs a permanent solution
#### Adaptive Maintenance
- **def:** adds enhancements to an operational system and makes the system easier to use
- procedure for minor AMs is similar to routine corrective maintenance
- can be more difficult than new systems development because enhancements must work within the constraints of an existing system

![[Adaptive Maintenace Priority Level.png|350]]
#### Perfective Maintenance
- **def:** involves changing an operational system to make it more efficient, reliable and maintainable
- **cost-effective** during the middle of the system’s operational life
- programs that need a large number of maintenance changes are good candidates for reengineering
- the more a program changes, the more likely it is to become **inefficient & difficult to maintain**
- *ex: better colours, new looks, less loading time*
#### Preventive Maintenance
- **def:** proactive maintenance to prevent unexpected issues in the future
- requires analysis of areas where trouble is likely to occur
- normally initiated by IT department
- often results in increased user satisfaction, decreased downtime
- tends to not receive the high priority that it deserves

![[Maintenance Tasks Examples.png]]
![[Maintenance Task Type Comparison.png]]
## Maintenance Management
### Management Team
- **System administrator**
  manages computer and network systems
- **Systems analysts** 
  investigate and rapidly locate the problem source via analysis and synthesis skills
- **Programmers**
	- **Applications Programmers:** new systems development and maintenance
	- **Systems Programmers:** operating system software and utilities
	- **Database Programmers:** creating and supporting large-scale database systems

**Organisational issues:** maintenance team vs. new systems development team
### Maintenance Requests
Involves a series of steps, and all work must be covered by a **specific request**.

1. **Initial Determination**
   System administrator judges if request is justifiable.
2. **The System Review Committee**
   Either approves the request and assigns a priority to it, or rejects it.
3. **Task Completion**
   System administrator usually assigned the task to individuals or to a maintenance team.
4. **User Notification** 
   Users who initiate maintenance requests expect a ==prompt response==, especially if the situation directly affects their work
#### Establishing Priorities
In many companies, systems review committee **separates** maintenance requests from new systems development requests. Some IT managers believe that evaluating all projects together leads to the best possible decisions.

**Objective:** Have a procedure that *balances* new development and necessary maintenance work.
