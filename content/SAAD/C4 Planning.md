---
aliases:
  - Preliminary Investigation
tags:
  - SAAD
---
# System Planning Phase
- **def:** fundamental process of understanding **why** an information system should be built and determine **how** the project team will go about building it
- 2 major steps: 
	- Project Initiation (Project Identification) 
	- Preliminary Investigation (Feasibility Study)
# First step: Project Initiation
- Begins with identification that there is a ==need to improve== an existing system or a implement a new system
- most ideas come from outside the IT department,
  *ex:* marketing, accounting etc. in the form of a [[#System Request]]
- several sub-steps: 
	- System Request
	- Reasons for System Request (new or enhancement)
	- Sources of System Request
## System Request
- **def:** formal way of asking for assistance from the information systems department
- documents the **business reasons** for building the system and the **value** that the system is expected to provide
- the ==starting point== for system modification
- upon project initiation, business users complete this form as part of the **system approval process**
- might propose:
	- **enhancements** for existing systems
	- the **corrections** of problems
	- the development of a **new** information system
![[System Request Form.png|500]]
### Benefits of System Request Forms
- Streamlines the request process
- Ensures ==consistency==
- Easy to understand
- Includes clear instructions
- Indicates what supporting documents are needed
- Most companies use online system request forms that users submit electronically
### Systems Review Committee
- **def:** used by large companies to **evaluate** systems request
- **Advantages:**
	- broader viewpoint can establish priorities more effectively than an individual
	- one person’s bias is less likely to affect the decision
- **Disadvantages:**
	- action on requests must ==wait== until the committee meets
	- members might favor projects requested by their own departments
	- Internal political differences could delay important decisions
### Reasons for System Change Requetss
1. **improved service**
	- improved user experience
	- *ex:* can check balance, can register online
2. **reduced costs**
	- old system is expensive to maintain & operate
	- a new system can be more cost-effective and better support long-term objectives
3. **stronger controls**
	- needs better security and support functionalities
	- *ex:* password, encryption
4. **more information**
	- current system produces information that is **incomplete, insufficient** or unable to meet the company's changing needs
	- *ex:* unable to analyse market trends
5. **better performance**
	- current system might not meet performance requirements
	- *ex:* 
		- slow to respond to data inquiries
		- unable to support company's growth
		- is obsolete due to new hardware
### Factors Affecting System Requests
#### Internal Factors
- top management executivs
- user requests
- IT department
- existing systems
#### External Factors
- software and hardware vendors
- technology
- suppliers
- customers
- competitors
- the economy
- government
# 2nd Step: Preliminary Investigations Overview
- **def:** investigation to study the [[#System Request]] and recommend specific action
- includes:
	- [[#Defining Project Scope|project scope]] and [[#Defining Project Constraints|constraints]]
	- the [[#Problem Statement|problem]] and objectives
	- project benefits and costs
	- estimated development time
- end product is a report delivered to management
- meet with **key managers, users, and IT staff**;
   describe the project, explain responsibilities, answer questions, and invite comments
### Typical Report Format
1. Introduction
2. Systems Request Summary
3. Findings
4. Case for Action
5. Project Roles
6. Time and Costs Estimates
7. Expected Benefits
8. Appendix
## Problem Statement
- **def:** defines the problems and objectives of the system
- forms the foundation of determining what needs to be accomplished by the system.
- **problem definition:** usually contains some sort of problem statement, summarized in a paragraph or two, followed by a series of **issues**, or major, independent pieces of the problem
- **issues:** the current situation
### Problem Statement Example 1: Library Management System
   In our existing system, all the transaction of books are done **manually**, so transactions like borrowing or returning a book and searching of members and books were **time-consuming**.
   Another major disadvantage is that preparing the list of the books borrowed and the available books in the library will take more time. The current system is doing a one day process for verifying all records.
   So after conducting the feasibility study, we decided to computerise the manual Library management system.
### Problem Statement Example 2: Hostel Management System
All the work is done **manually**. Different copies of the student information are keep for **different departments**.
Room is allotted according to the room requirements and other special facilities demanded by the student.
- **Room categories:** Single, Double, Air-Conditioned and Corner
- **Payment mode:** Cash, Cheque and Draft
Hostel facilitates and charges and other information are all kept in a **booklet**.
Student’s information, staff information, fee records, student check-in and check-out, room status, staff’s salary all these information are kept in **registers**.
All calculations relating to student’s fee, staff salary, fines and penalties, hostel funds are done **manually**.
## Project Objectives
- **def:** goals that match the issues point by point
- objectives are the **desired situation**
- may be very specific or worded using a general statement
- follow-up interview to obtain more objectives info if necessary
### Defining Project Objectives
1. ask **users** to assign a **weight** to each issue/objective of the problem definition
	- **reason:** users are the ==domain experts== in their business area and how they work best with tech in the organisation
2. **resequence** problem definition issues & objectives according to importance
3. create a **user requirement** based off each objective
### Objectives Example
- To provide a Web system for customers to obtain pricing information and place orders.
- To create or purchase a human resources system with a scheduling component.
- To provide Web access to their account and a means for them to update the number of guests. Notify management of changes.
- To provide a means to determine overall quantities of supplies for events occurring within a concurrent time frame.
- To provide a system for communicating changes to key personnel at event facilities.
- To store all event data and make summary information available in a variety of formats.
## Defining Project Scope
- **def:** defining the specific boundaries of the project
- *General ex:* 
	- *payroll is inaccurately produced.*
	  ***Project Scope:** modify the accounts receivable system.*
- *Specific ex:* 
	- *Overtime pay is not being calculated correctly for production workers on the second shift at the Yorktown plant.*
	- ***Project Scope:** allow customers to inquire online about account balances and recent transactions.*
- sometimes helpful to make a list with sections: 
  *Must Do, Should Do, Could Do, Won't Do*
- reviewed later, during the **systems analysis** phase, when the [[C6 System Requirements|systems requirement]] doc is developed
- **project scope creep:** risk of projects with general scopes expanding gradually
- use a **graphical model** to show the affected:
	- systems
	- people
	- business processes
## Defining Project Constraints
- **constraints:**  requirement or condition that the system must satisfy or an outcome that the system must achieve
- can involve hardware, software, time, policy, law, or cost
- *ex:*
	- The system must operate with existing hardware, that is a constraint that affects potential solutions.
	- The order entry system must accept input from 15 remote sites.
	- The HR information system must produce **statistics** on hiring practices.
	- The new website must be operating by March 1.
# Project Management Tools and Techniques
## Gantt Chart
- horizontal bar chart that **graphically displays the time relationships** between the different tasks in a project
- effective for communicating a schedule
![[Gantt Chart Example.png]]
  ![[Schedule Feasibility Gantt Chart.png|300]]
### Gantt Chart Explanation
- **Horizontal axis:** time and duration 
- **Vertical axis:** Activities - arranged from top to bottom in the order of their start date.
- **Horizontal position:** start and end of the activity
- **Length:** Duration
- **Darkened portion:** part of the activity that has been completed; “c” is marked when the activity is fully completed
### Gantt Chart Colours
- **black bars:** summary tasks, project phases
- **red bars:** tasks ==critical== to the schedule; any extension to the duration will delay other 	tasks
- **blue bars:** tasks that are ==not critical== to the schedule; they have slack time, delays won't affect other tasks & project as a whole
- **red arrows:** prerequisites between two ==critical== tasks
- **blue arrows:** prerequisites between two ==non-critical== tasks
- **teal diamonds:** milestones that signify the end of some significant task/deliverable
## Work Breakdown Structure
- **def:** process of dividing project into manageable tasks and logically ordering them to ensure a smooth transition between tasks
- hierarchical decomposition of project into phases, activities & tasks
- **Decomposition:**
- 1. Project Phase 1
	- 1.1 Activity of Phase 1
		- 1.1.1 Task 1 of Activity 1 in Phase 1
		- 1.1.2. Task 2 of Activity 2 in Phase 1
	- 1.2 Activity 2 of Phase 1
- 2. Project Phase 2
# Project Success and Failure
## Successful Systems
must:
- satisfy business requirements
- Meet users’ needs
- Stay within budget
- Be completed on time
## Project Failure Reasons
- Unclear requirements, targets, or scope
- Shortcuts or sloppy work
- Poor design choices
- Insufficient testing or test procedures
- Lack of software change control
- Changes in culture, funding or objectives
- Unrealistic cost estimates
- Poor monitoring and control of progress
- Inadequate reaction to early signs of problems
- Failure to recognize activity independencies
- Personality conflicts and employee turnover

