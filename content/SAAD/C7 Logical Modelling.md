---
aliases:
  - Data Flow Diagram
  - DFD
  - Context Diagram
tags:
  - SAAD
---
# Data Flow Diagram (DFD)
- **def:** diagram that shows the processes that data undergoes
- shows how data **moves and changes** throughout the information system in a *graphical, top-down* fashion
- presents a **logical model** of the information system in a simple, direct way
## DFD Symbols
![[DFD Symbols.png|500]]
### External Entities
- **def:** person, department, outside organisation or other information system that supplies/receives the information system's data
- aka **terminators**
- can be a [[#Source]] or [[#Sink]] or both
#### Source
- **def:** external entity that ==supplies== data
- aka **origin**
#### Sink
- **def:** external entity that ==receives== data
- aka **destination**
### Process
- **def:** modifies or changes the data from one form to another form
- aka **bubble** or **transform**
- **name:** consists of an active verb followed by a singular noun, named by its function
- a diagram should have no more than **9** process symbols
	- doesn't mean there should be less than 9 processes;
	  At a lower level, subdivide the processes as you go further down, while at a higher level, keep it simple.
### Data Flow
- **def:** represents the transfer of data between other symbols
- **name:** consists of adjectives and a singular noun
- can represent a *specific* piece of data, or a set of data
  *ex: employee names, class list with student numbers and student names*
- detailed contents of a data flow are **not** shown in a DFD
- line can be curved or straight
### Data Store
- **def:** data repository so processes can use the stord data at a later time
- **name:** plural name consisting of adjectives and a noun
- only [[#Process|processes]] may connect to data 
## Basic Data Flow Diagramming Rules
![[basic DFD Rules.png]]
**TLDR:** data must go through a process when moving between different components.
![[Correct & incorrect Data Flows.png|350]]
## Common DFD Mistakes
![[Common DFD Mistakes 1.png]]

![[Common DFD Mistakes.png]]

- **black hole:** process has input flows but no output flows
- **miracle:** process has output flows but no input flows
- **grey hole:** process has outputs greater than the sum of its inputs

![[Common DFD Mistakes 2.png|600]]
# Context Diagram
- **def:** a [[#Data Flow Diagram|DFD]] of the **scope** of an organisation system
- ==top-level== view of the information system
- **displays the:** 
	- system boundaries
	- external entities that interact with the system
	- major information flows between the entities and the system
### Requirements
- one process symbol represents the **entire** information system
- the external entities are around the perimeter of the page, connected to the process via data flow
- data stores aren't shown
## Drawing a Context Diagram
1. Identify process; name of the system.
2. Identify external entities and draw it around the perimeter of the page.
3. Identify data flows.
### Guidelines
- Draw the context diagram so that it fits on one page
- Use the name of the information system as the process name in the context diagram
- Use **unique names** within each set of symbols
- Do not cross lines
- Provide a unique name and **reference number** for each process
- Ensure that the model is accurate, easy to understand, and meets the needs of its users
### Example Context Diagram
![[Context Diagram for an Order System.png]]
# Lower Level Diagrams
- aka **child diagrams**
- is exploded from parent diagrams
- When drawn, should be: 
	- **leveled**
		- aka exploded, partitioned and decomposed
		- drawn in a series of *increasingly detailed* diagrams until desired degree of detail is reached
	- **balanced**
	 maintain ==consistency== among the entire series of diagrams
## Drawing a Level 0 DFD
1. Identify related [[#Process|processes]].
2. Identify data flows to/from [[#External Entities|external entities]] to/from processes while also identifying [[#Data Store|data stores]] needed. (usually already done in [[#Context Diagram|context diagram]])

If same data flows in **both** directions, you can use a **double-headed** arrow.
Diagram 0 is an exploded view of process 0 (from the [[#Context Diagram]]).

![[DFD level 0 Example.png|400]]
## Drawing a Level 1 DFD
Below is the level 1 DFD of the Fill Order process. It's literally just the same stuff with more details.
![[DFD Level 1.png|500]]

Another side by side example of the level 1 DFD of Apply Payment and how it looks like in the Level 0 DFD. All the inputs and outputs must remain consistent.

![[DFD Comparison Level 0.png|300]] ![[DFD Comparison Level 1.png|320]]
# Case Study
Kitchen Gadgets sells a line of high-quality kitchen utensils and gadgets. When customer place orders, the system checks to see if the items are in stock, issues a status message to the customer, and generates a shipping order to the warehouse, and the warehouse will fill the order. When the order is shipped, the customer is billed. The system also produces inventory report to the accounting department.
## Case Study Context Diagram
### 1. Identify Process Names
- orders
- system
### 2. Identify External Entities
- customer
- warehouse
- accounting department
### 3. Identify Data Flows
Kitchen Gadgets sells a line of high-quality kitchen utensils and gadgets. When ==customer place orders==, the ==system checks to see if the items are in stock, issues a status message to the customer==, and ==generates a shipping order to the warehouse==, and the ==warehouse will fill the orders==. When the ==order is shipped==, the ==customer is billed==. The ==system also produces inventory report to the accounting department==.
### 4. Start Drawing
![[Case Study 1 Context Diagram.png]]

## Case Study DFD 
### 1. Identify Processes
Kitchen Gadgets sells a line of high-quality kitchen utensils and gadgets. When customer ==place orders==, the system ==checks to see if the items are in stock==, ==issues a status message== to the customer, and ==generates a shipping order== to the warehouse, and the warehouse will ==fill the orders==. When the order is ==shipped==, the customer is ==billed==. The system also ==produces inventory report== to the accounting department.
### 2. Start Drawing
![[Case Study 1 DFD Level 0.png]]
