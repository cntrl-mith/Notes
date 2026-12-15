---
aliases:
  - Association
  - Aggregation
  - Composition
  - Generalisation
  - Transaction Class
draft: false
tags:
  - java
---
## Class DIagram Definition
- Describes the structure & behaviour in the [[Use Case Modelling#2. Use Case|use cases]].
- Conceptual model of the system in terms of **entities** and their relationships.
- Used in requirement capture, end-user interaction.
  
![[Class Diagram Template.png|400]]
>[!Note] Empty Attributes or Methods
>It's fairly common to see a class have empty attributes or methods.

>[!Example] Senior Devs do Class Diagram
>According to the lecturer, his company's senior devs did the class diagram, and then handed it off to the junior devs (him) to code up.

>[!Info] Class Diagram vs Entity Relationship Diagram (ERD)
>ERD shows the relationship between your *data*, whereas class diagram shows the relationship between your *classes*.
### Presenting Objects and Classes
- Class
  ![[Class Diagram Class.png|200]]
- Object of a Class
  ![[Class Diagram Object of a Class.png|200]]
- Object
  ![[Class Diagram Object.png|200]]
- Anonymous Object of a Class
  ![[Class Diagram Anonymous Object of a Class.png|200]]
## Attributes and Methods
![[Class Diagram Template.png|400]]
![[Class Diagram Example.png|400]]


| Symbol | Means     | Seen by                     |
| ------ | --------- | --------------------------- |
| +      | public    | Any                         |
| -      | private   | Own Class                   |
| #      | protected | Own and Child Classes       |
| ~      | default   | Classes in the Same Package |

>[!Info] 
>Generally, attributes are *hidden* and methods are *visible*.

>[!Example] A reason to use Private
>Lect didn't specify private modifier for an e-commerce tax method. His coworker named a different method the same thing, which caused a conflict since it would access lect's variable instead.
>
>Changing the access modifier to public fixed the issue.
## OO relationships
1. [[#Generalisation]]: Parent-Child Relationship
2. [[#Association]]: objects are co-related

Aggregation is a *stronger* type of association, which itself can be further classified as:
- [[#Aggregation]]
- [[#Composition]]

>[!Info] Instances
>"Instances" are essentially just another word for objects.


|            | Association               | Aggregation                                                                          | Composition                                                                          | Generalisation                                               |
| ---------- | ------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| Definition | Classes are **related**.  | *Stronger* association; one class is **part of** another class but stil independent. | *Strongest* association; one class **belongs to** and is dependent on another class. | Parent-child relationship.                                   |
| Examples   | Lecturer teaches student. | A player can be part of a team.                                                      | A page belongs to a book.                                                            | eAnimals and plants are generalisations of living creatures. |

### Association
- Represents a relationship between instances of classes. **ex:**
	- Student enrols in a course.
	- Courses have students.
	- Courses have exams.
- Association has **two ends**.
	- Role names (*enrols*)
	- Multiplicity (*One course can have many students*)
	- Navigability (*unidirectional, bidirectional*)
	  (it's actually always bidirectional?)

![[OO Relationship Association Example.png|400]]
#### Multiplicity
Shows the **minimum & maximum** of how many objects of one class can be connected to an object of another.
~~ERD flashbacks....~~

| Multiplicity | Meaning              |
| ------------ | -------------------- |
| 1            | Exactly One          |
| 0..1         | Zero or One          |
| \*           | Many                 |
| 0..\*        | Zero or Many         |
| 1..\*        | One or Many          |
| 2            | Exactly Two          |
| 1..5         | Between One and Five |

> [!Example] Customer and Order
> A customer may place zero or many orders.
> Each order belongs to exactly one customer.
> 
> ![[Multiplicity Customer and Order.png|500]]

### Aggregation
- *Stronger* type of [[#Association]] showing that a class ==can be part of== another class.
  (called the *part* and *whole* respectively)
- Kind of a "Container-Containee" relationship.
- The part can still exist **independently** of the whole.
- Represented by a *colourless diamond*, pointing from the part to the whole/container class.
![[Aggregation Representation.png|500]]
### Composition
- *Strongest* type of [[#Association]] showing that a class ==belongs to== another class.
  (called the *part* and *whole* respectively)
- The part cannot exist without the whole; live or die with the owner.
- The part has **only one** owner.
- Represented by a *coloured diamond*, pointing from the part to the whole/container class.
![[Composition Representation.png|500]]
### Generalisation
- A parent-child relationship between related classes.
  (called the *superclass/parent class* and *subclass/child class* respectively)
- Subclasses can **inherit** the public & protected attributes & methods from the superclass.
	- The superclass doesn't inherit from the subclass.
	- *Private* attributes & methods aren't inherited.
- Used for **abstracting** details in several layers; a subclass doesn't need to restate the properties it inherited.
- Represented by a *triangular arrowhead* pointing to the superclass.
![[Generalisation Representation.png|400]]
## How to Find Classes
**Underline the nouns**, but keep in mind that not every noun is a class.

Ask: *Does it have its own identity? Its own information?*

If yes, then it's probably a class. Remove nouns that only describe another objects, since these are attributes.
## Transaction class
- Stores the **details of an action** that happens between two objects.
- It records:
	- what happened
	- when
	- other related info

**TLDR: If the relationship's asking a lot of questions you probably need a transaction class for it.**

>[!Example] Student Registers for a Course
>Suppose that when a student registers for a course, a uni wants to store the:
>- registration date
>- semester
>- grade
>  
>Then they'd create a transaction class *Registration* to record that.
>`Student ------ Registration --------- Course`
### Transaction Class Scenario
A library member borrows books. Each book has a title, author and ISBN. The librarian records the borrowing transaction and its due date.
#### 1. Identify Nouns
- Library Member
- Book
- Title
- Author
- ISBN
- Librarian
- Borrowing Transaction
- Due Date
#### 2. Select Classes
- Member
- Book
- Librarian
- Borrowing
#### 3. Select Attributes
**Book:**
- title
- author
- ISBN

**Borrowing:**
- borrowingDate
- dueDate
#### 4. Identify Methods
**Member:**
- borrowBook()

**Librarian:**
- recordBorrowing()

**Borrowing:**
- calculateDueDate()
#### 5. Add Relationships
``` 
Member 1 ---------- 0..* Borrowing
Book 1 --------------- 0..* Borrowing
Librarian ------------ 0..* Borrowing
```
#### End Result Class Diagram
![[Transaction Class Scenario.png]]