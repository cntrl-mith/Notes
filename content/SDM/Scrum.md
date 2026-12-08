---
aliases:
  - Scrum
draft: false
tags:
  - System_Design
  - InfoSys_Methodology
---
- Incredibly **popular**.
- Flexible, can be scaled up.
- Less-used by small companies who prefer [[Rapid Application Development (RAD)|RAD]], but still seen due to regulation or company policy.
- [SCRUM master certification](https://www.scrum.org/assessments/professional-scrum-master-i-certification) is a good way to get hired as a developer (there's also SCRUM product owner)
	- training: shortest 1 week, longest 2 weeks
	- RM2000+
	- used to be offered by APU, not sure if they do anymore
## Product Owner
### Origin of the Product Owner
Within the prototype cycle, the demo should be done by an expert.

Normal users can't really give you *detailed* or *technical* explanation of what they require, which is why we use **experts** instead.

Imagine trying to create a payment page, a regular user would be okay so long as the payment goes through. An expert would be concerned with customer security, encryption etc.

The issue is that experts are generally much *busier* and unable to give feedback expediently, or they give a rushed, improper feedback. Also, the expert we select might be biased.

The **Product Owner** aims to solve this issue. 
### Product Owner Tasks
- Acts as a representative of the **customer**'s needs.
- Since they're working within the company, they can provide ==immediate feedback for all minor decisions==, as opposed to having to constantly ask the customer.[^1]
- Posses *some* technical expertise and knowledge.
- They must **closely study** the customer (their likes, dislikes, habits, tolerance) and conduct interviews to properly represent them.
- Shouldn't be on the same dev team to avoid bias.
- Selected by the project director.
- Posses a good amount of **power** over the project: they can suspend the project if it doesn't meet customer requirements.

>[!Question] Can we have multiple product owners?
>It's possible to have *multiple* product owners for a big company, but they must be **synchronised**.
>
>No matter how much they discuss amongst themselves behind closed doors, they have to give the dev a single, unified decision when giving feedback.
## Scrum Master
- Plays the role of an **advisor** or consultant.
- Must be an **expert**.
- Whenever the project encounters an issue, especially due to a lack of knowledge, the Scrum Master is meant to give advice on the solution.
- Doesn't necessarily have to be *within* the organisation.
- Not there on a daily basis, only **when they're needed**.
- The Scrum Master and the Product Owner cannot be the same person.
## Development team
### Mixed Skills vs Traditional Dev Teams
Traditionally, dev teams are divided **based on skill**; you have a team specialising in java, a python team, security team etc.

Scrum instead promotes going with a **mixed skills** dev team, which, as the name implies, has a mix of specialists, for instance 2 python devs, a java dev, 2 security specialists etc.

Mixed skill teams allows us to give our projects to *any* team regardless of what the project is about, since they're jack of all trades. Juxtapose this with traditional dev teams, where the java team assigned may be *more efficient* but the other teams would be *idle* while they work.

It's also more beneficial in the long term due to the **transfer of knowledge** and avoids overloading one particular team (principle 8). After all, the java dev can do pair programming with members who aren't specialised in it, training them in the process.

Remember, it's not that SCRUM can't have specialised teams, it's just recommended to have mixed teams.
## Project Manager
Some devs argue that the [[#Product Owner]] and [[#Scrum Master]] can handle the entire project. This is wrong. 

The project manager's **tasks** include:
- hiring people
- managing resources and budget
- making plans for the project
- keeping track of progress

It is possible to get the project manager to *also* be the project manager for small projects, but it's inadvised.
## User Stories
### Origin of User Stories
**Requirement elicitation** or **requirement engineering** is the terminology for the requirement gathering methods that we learnt about previously like *interviews*, *observation*, *questionnaire*, *research* etc.

A problem here is the **loss in translation** that happens. If the customer says they want the first page to blue, and the 2nd page to be green, but the devs hear "I need a blue page and a green page", the result they create won't be accurate. Scrum tries to prevent this with **user stories**. 
### Process of User Stories
1. dev gives user card
2. user writes their story and passes it back
3. dev addes acceptance criteria

Traditionally physical cards but now also done through whatsapp, the customer gives a "narration" from their own perspective of what the system needs.

It has to be the dev team that does this, not the product owner. It also has to come directly from the customers, not the product owner.

It's done at the end of planning before analysis.

An **Epic** is a collection of user stories of the same type. 
*ex: admin epic, user epic, payment epic etc.*

>[!Example]
>The first draft of a user story might go:
>As a customer, I want to be able to select and compare products side by side.
>
If the info is not clear, tThe dev can ask for more precision: What comparisons do you want? Why?
>
>As a customer, I want to be able to select and compare products prices, specifications and reviews side by side to make better purchasing decisions.

>[!Example] APU Automated Marking System
>Lect was part of a project done by APU to automate marking, but the user stories they received from the lecturers were only 15 out of 200. 
>
>After making the system, they received over 50 complaints. Goes to show that human nature doesnt'change regardless of their level of education.
### Accceptance Criteria
The acceptance criteria is the output when the developer converts the user story into a technical functions. 

It can also be whether the user story is accepted or rejected, and why.
## Product Backlog
Once we've collected product stories, we compile them into a product backlog, in epics.

It follows **MOSCOW** rule:
- must have
- should have
- could have
- would have
## Sprint
- Roughly 2-4 weeks.
- Essentially follows the [[Rapid Application Development (RAD)#Prototype Cycle|prototype cycle]].
	- We can substitute the user with the product owner for the demonstration part in Scrum.
- During a sprint, the developer team should also do 
- A **sprint review** and **retrospective** is done after each sprint.
### Daily Stand UP Meetings
Everyone must stand in a circle, then depending on the meeting time, take turns to talk about 3 things.

If it's early in the **morning**:
1. What I Did Yesterday
   *I finished the customer payment page*
2. What I'll Do Today
   *I'll be testing the customer payment page*
3. Do I Need Help
   *I'm not very good at testing.*

If it's at **5pm** and everyone's about to clock out:
1. What I Did Today
2. What I'll be Doing Tomorrow
3. Do I Need Help

For the last step, someone else can step in and offer, *"I'll be done with my part by 3pm so I'll come help you then"*.

The reason to stand is twofold: standing means we all want to get this **done asap**, and it **shows equality** since everyone regardless of seniority is standing.

- 10-15 minutes, done daily during the sprint.
- NOT a replacement for **regular meetings**.
- Used often by Google.
- Done by the dev team, the [[#Scrum Master]] can attend as an observer.

principle 1, 3, 12

[^1]: The customer still gives direct input when it comes to major decisions.
