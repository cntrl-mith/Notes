---
tags:
  - Courses
  - SDM
aliases:
  - SDM
---

![[System Development Methods.base]]


**Assessment:**
- Group Assignment 50% (3-5 members)
- Final Exam 50%
  (MCQ, subjective)
  past year questions will be given for practice

Expects us to cover additional, outside topics.

**Essential Reading:**
- Satzinger, J. W., Jackson, R. B., & Burd, S. D. (2015). *Systems Analysis and Design in A Changing World.* Cengage learning.
- Shelly, G. B., & Rosenblatt, H. J. (2012). *Systems Analysis and Design.* Boston, MA: Course Technology.
- Whitten, J. L., Bentley, L. D., & Dittman, K. C. (2005). *Systems Analysis and Design Methods (7th Ed.).* McGraw-Hill/Irwin

## Assignment
[[SDM Assignment Guidelines.pdf]]

1. **Project Planning**
	1. **Introduction**
	   Brief intro about the company including stakeholders, users, current business process etc.
	   > Main issue here is that we don't really know very much about the current business process or the stakeholders. We know who the business-people and users are, and what the new system should have, that's about it.
	2. **Problem Statement**
	   Discuss the existing business problems of the system.
	   > I'd love to get this done this very meeting, but similar issue in that we don't really know what the existing business problems are?
	3. **Suggested Systems**
	   Briefly explain the new system we're suggesting, include a conceptual diagram (like a context diagram~~, yeah, from last year, you forgot about it don't lie to me~~).
	   >Let me solo it `:D`
	4. **Scopes & Objectives**
	   Define the project scope and the objectives for the new system.
	   > Easy.
	5. **Project Scheduling**
	   Develop a Gantt Chart following a selected [[Agile Methodologies]] workflow. 
	   This part should be done *after* the conclusions of 7.2.
	   >We can mostly ignore this for now, but I think we should agree on the methodology.
	   >
	   >I want to go with [[scrum]] since we don't have a tight timeline that justifies [[Agile Methodologies|RAD]] nor a complex project justifying [[Extreme Programming (XP)|XP]], and RUP is obsolete.
	   >
	   >Main reasons to NOT do this is Scrum requires training and isn't necessarily the best option for smaller teams (which I assume this dev team is).
2. **Analysis Phase (Task Engineering & System Analysis)**
	1. **Product Backlog Creation**
	   Compile & prioritise user stories (created in 6.1, which doesn't exist, so I assume they mean 7.1) into a structured product backlog.
	   Use a *Kanban*/*Scrum* Board approach to present the Product Backlog.
	   > Minor concern here is in what medium we're going to present the Kanban board. While I'm all for using Keith's drawing tablet, the assignment might prefer something like Clickup a bit more.
	   > ~~go go 20 mithraans~~
	   > 
	   > We could also throw in a timebox for some brownie points.
	2. **Functional and Non-Functional Requirements**
	   Define key system features, security needs, and performance expectations.
	   > Once again a holdover from last year. Shouldn't be too hard.
3. **Design phase (System Design)**
	1. **Use Case & System Modelling**
	   Create a Use Case Diagram and descriptions detailing system functionalities.
	   (3 Use Case Descriptions max)
4. **Development Phase (Execution & Prototype Development)**
	1. **Prototype**
	   Create a basic, interactive prototype or proof-of-concept demonstrating core functionality. This can range from a clickable wireframe, a functional mockup, or a simple coded prototype (using tools like Figma, Adobe XD, or Balsamiq).
	   Include screenshots and explain design choices/principles.
	   > Just like last year's SAAD.
	2. **Testing Strategy**
	   Discuss two testing methods for our system.
	3. **Test Plan**
	   Develop an initial test plan, demonstrate at least 3 functionalities.
	   > Test plan is clear, demonstrate functionalities is a bit vague. Still seems easy enough after we finalise everything.
5. **Deployment Phase (System Deployment Strategy & Final)**
	1. **Deployment Strategy**
	   Compare and select the best deployment strategy (phased or parallel). Briefly describe how it'd be carried out.
	2. **Final Sprint Review & Retrospective**
	   Evaluate the project's agile implementation and overall system development process.
6. **~~it's missing. Missing from the document. *sigh*~~**
7. **User Story Creation & Processing (Complete b4 2.)**
   Create TWO user stories, each must follow the format:
   As a \[user role] I want to \[action] so that \[goal].
   Include acceptance criteria for each, they'll be reviewed and integrated into the project backlog in 2.
   > 2 per member works out to 12 user stories to turn into features, assuming that all of them passes review.
8. **Agile Principles & Reflection (Ongoing throughout)**
	1. Select TWO agile principles and explain how they can be applied to improve project agility.
	   > 12 principles, 2 per member, perfect. We must immediately battle royale to see who gets which principle so we can start working on it.
	   > 
	   > I mean it doesn't say we *can't* clash with each other but ehhh could don't mean should.
	2. Compare & Contrast a few IS Methodology which could be used for this project. Conclude which choice is better.
	   > This one I don't mind clashing so no issues.
9. **System Design**
   Every member each selects a complete module or specific functional component of the system and create a detailed design model/diagram to represent it. It should clearly illustrate the structure, interactions, and behaviour of the chosen part.
   
   Students can use [[Use Case Modelling|UML]] diagrams (like Use Case, Class, Sequence, or Activity diagrams) or traditional system design diagrams (like ERD or Flowcharts).
   
   >Probably the hardest part of this entire assignment, but still not that bad.
### Introduction
Tripzo Tour is a company that offers travel and tour packages to customers. It wants to computerise its current system to utilise modern technology in its services by creating an information system. To aid in this venture, the owner has allocated RM 100,000 and set an estimated 5 month timeline.

#### Business People
- **Internal Staff**
	- adminstrators
	- tour coordinators
	- customer service offciers
	- tour guides
	- drivers
	- marketing executives
	- sales representatives
	- finance officers
- **Vendors**
	- hotel accomodation
	- transportation
	- restaurants
	- travel insurance
	- entertainment
	- adventure activities
	- local sightseeing services
#### Suggested System
- **Vendors**
	- Vendors must register in the system.
	- Vendors must be approved before becoming official partners.
	- Approved vendors are listed in the system and available to be assigned for tour operations.
	- Charged a small service fee for each completed service engagement.
	- Tripzo calculates amount payable to vendors based on agreed service rates & completed services at the end of each month.
	- Generate vendor statements.
	- Process necessary payments.
- **Customers**
	- Create account & log in.
	- Browse tour packages (which have different types).
	- Select preferences like:
		- destination
		- travel dates
		- participants
		- accomodation options
		- transportation
		- meal packages
		- additional services (insurance, airport transfers, photography etc).
	- Provisional invoice once booking submitted.
	- Customers must make payment within specified time or it's auto-cancelled.
	- Once paid, booking confirmation is generated and customer assigned to the tour.
	- Can request additional services.
	- Make changes to their bookings.
	- Communicate with tour coordinators.
	- Leave reviews & ratings.
- **Staff**
	- Relevant staff are notified for each confirmed customer booking.
	- Tasks are assigned, like;
		- transportation arrangements
		- accommodation reservations
		- meal arrangements
		- activity scheduling
		- preparations of tour itineraries
- **Tour Manager and Administrator**
	- Oversee tour package management, customer reservation, tour guide assignment, staff scheduling, vendor management, transportation arrangements, billing and payments.
	- Generate various business reports:
		- booking summaries
		- popular tour destinations
		- revenue reports
		- customer feedback reports
		- vendor payment reports
		- tour performance reports



| Member   | Agile Principle | User Stories<br>As a \[user role] I want to \[action] so that \[goal]. |
| -------- | --------------- | ---------------------------------------------------------------------- |
| mithraan | 9,10            |                                                                        |
| Santtosh | 11, 12          |                                                                        |
| keith    | 1,2             |                                                                        |
| liyi     | 3,4             |                                                                        |
| joshua   | 5,6             |                                                                        |
| thant    | 7,8             |                                                                        |
User stories due end of this week. 
## Questions for Lect
1. The assignment mentions an existing system, are we meant to assume the problems related to the existing system?
2. Mysterious 6.0
3. Can we use the existing issues presented in the scenario for our user stories or should we come up with new issues for them?