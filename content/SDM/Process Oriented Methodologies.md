---
aliases:
  - RAD
draft: false
tags:
  - SDM
  - System_Design
---
Divided into 
- **process-oriented**
  Automates the process. Take a shopping mall for example, the process of putting things in your cart and checking out.
  *ex:* Scrum, XP, RAD, Kanban, DSDM
- **people-oriented**
  Doesn't have a fixed process; different people might use it differently. Like instagram, an influencer, a casual user, and a lurker isn't going to use it the same way.
  
  Can be a bit more challenging to make. 
  *ex:* RUP, Cats, Spiral, DSDM (it's both)
## Rapid Application Development (RAD)
Enables ==faster== development with certain penalties.
### Phases
1. Requirements Analysis and Quick Design
2. Prototype Cycles
   (Develop, Demonstrate, Refine)
3. Testing
4. Deployment

Notice how there's no **Planning** and **Maintenance** phase.
### Strategies
1. Use experts.
	- "expert" here means someone who has experience doing similar work. They make less mistakes and complete work faster, but will cost more money.
2. Remove unnecessary process.
	- Non-essential items like documentation can be skipped.
	- Can cause issues down the line.
	- Different from [[C5 Agile Methodologies#10. Simplicity, the art of maximising the amount of work not done, is essential.|simplicity]].
3. Use tools (CASE tools).
	- CASE stands for Computer Aided Software Engineering.
	- Case tools refers to any kind of software tools used for the project, like MS word, gantt chart etc.
	- This includes using AI.
4. Face-to-face Communication.
	- For approval and testing on the spot.
	- Getting approved can take a while, like asking for access to the database means writing an email and waiting for the other person to write back. Face-to-face communications avoids that.
5. Use prototyping cycle.
	- Also known as an **iterative** and **incremental** cycle.
	- You're *developing* a website with 10 pages, delivery 2 pages a week. Build page 1 & page 2's user interface, *demonstrate*  them to the customer. 
	  Customer gives feedback, you *refine* pages accordingly and add the rest of the code and send for testing.
6. Use evolutionary prototype.
	- Two types of prototypes:
		- throwaway
		  cheap & easy design, show off then discard and start the real project.
		- evolutionary
		  Prototype becomes the final product through constant modification.
7. Necessary Testing only
	- 23 different types of tesing. Choose only 2 or 3 most important ones: unit testing and system testing, maybe integration testing.
	- Problems may arise from areas not tested.
8. Reuse previous project templates.
	- Where your expert comes in.
	- Imagine your Java assignment is basically the same as your Python project, then reuse the report or templates from back then.
9. More manpower.
### Pros and Cons
**Advantages:**
- System developed more quickly with significant cost savings.
- Cut development time and expense by involving users in every phase of development.
- Because it's a continuous process, RAD allows the dev team to make changes quickly as the design evolves.

**Disadvantages:**
- Stresses the mechanics of the system itself and does not emphasise the company's strategic business needs.
- The risk is that while the system works well in the short-term, corporate and long-term objectives aren't met.
- Accelereated time cycles allows less room to develop quality, consistency and design standards.
## Rational Unified Process (RUP)
Lect's not gonna over this since it's obsolete.

Made popular by IBM in the 80s. They came up with it for their internal process; after all, if you're using their systems you tend to also use their methodologies.

IBM started focusing on supercomputers and mainframes instead of small enterprises, and stopped using RUP.

==It won't be covered in exams or assignment.==
## Extreme Programming (XP)
- very flexible methodology
- adopts most of the agile principle
- Used for projects that requires a lot of code, like:
	- games
	- AI
	- statistical software
### Framework
It's a bit messy in the sense that you can move into any stage at any time, there's no proper flow.

![[Extreme Programming Framework.png|400]]

If you're developing 7 levels of a game, XP treats every level as a separate process. You can plan for, budget, finish, and sell level 1 before doing it all over again with level 2, even with separate teams.

One of the biggest problems, consequently, is that you can't estimate what the final budget of the entire project will be.

- iteration plan: the prototyping cycle from before
- Acceptance Testing: test everything with the customer
- Pair negotiation: negotiate with customers about everything
- Unit Testing: **thorough** testing
- pair programming: for *complex* parts of the code, have two people working on one computer
- stand up meeting; short meeting devs have among themselves
### Core Values
- Communication
- Simplicity
- Feedback
- Courage
### Practices
- refactoring the code
- owning the code collectively
- continuous integration
- on-site customer
- system metaphor
- small releases
- forty-hour week
- coding standards
### Techniques
## Spiral