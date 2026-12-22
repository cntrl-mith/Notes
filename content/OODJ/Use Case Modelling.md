---
aliases:
  - Use Case Specification
  - Use Case Diagram
  - UML
draft: false
tags:
  - java
---
## UNified Modeling Language (UML)
Language for:
- **Visualising**
  Communicating conceptual models to other people is difficult if you aren't using a common language.
- **Constructing**
  UML Model can be tied to a variety of programming languages.
- **Documenting**
  The UML can be used for documentation of system architecture, requirements, tests, project planning, and release management.
- **Specifying**
  UML Models are precise, unambiguous and complete.

Without UML, we'd have difficulty trying to get the requirements we need for the system we're trying to build. 

Additionally, the diagram helps prevent people from **taking advantage** of you; the customer can't just change up requirements on you when you have the diagram to finalise and articulate the design. If they try, we can refer back to the diagram and "sorry that isn't within the diagram's scope :)".

>[!Info] UML is best suited to OOP

## Use Case Diagram
Used for describing a set of user scenarios by showing the **relationships between actors and use cases** in a system for capturing user requirements.

It works like a contract between the end user and software developers. It's great for conveying user requirements to people from *non-technical* background due to how intuitive it is.
### Components of a Use Case Diagram
#### 1. Actors
- A *role* that a user plays with respect to the system. 
- Includes ==human users== and ==other systems== (inanimate physical objects like robots); an external system that needs some information from the current system.
- representation: A *stick figure*.
#### 2. Use Case
- A set of ==scenarios== that describe an interaction between a user and a system, including **alternatives**. 
- Sequence of use case shows **timing** of events/operations.
- Begin with a *verb*.
- representation: An *oval*.
#### 3. System Boundary
- The ==boundary== between the actors and the system.
- representation: A *rectangle* box.
#### 4. Association
- ==Communication== between an actor and a use case.
- representation: A *solid line*.
#### 5. Generalisation
- Establishes an =="is-a"== connection between two use cases, which indicates that one use case is a *specialized* version of another. 
- representation: A line with a *triangular arrow head* pointing inward from the specialised use case to the general use case.
- For example, "rent car" and "rent bike" are specialised vers. of the general "rent vehicle".
#### 6. Include
- When it's something that ==always happens== as part of the use case.
  **ex:** When you withdraw money, you must always verify your pin first.
- representation: A *dotted line* labeled \<\<include>> which begins at the base use case and ends with an *arrow* outwards to the include use case.
  ![[Use Case Diagram Include.png|400]]
#### 7. Extend
- When it's an ==optional== part of the use case.
  **ex:** When you borrow a book, you pay a late fine *if* the book is overdue.
- A *dotted line* labeled \<\<extend>> with an *arrow* inwards to the base case (opposite direction of Include). The base case declares "extension points".
  ![[Use Case Diagram Extend.png|400]]

>[!Question] Difference between Generalisation and Extend?
>Whether it's **mandatory**.
>
>Generalisation means one of the options must be chosen; if *registration* is a generalisation of *premium registration* and *normal registration*, you need to pick one of the two options.
>
>When it comes to extend, the options aren't necessary; *pay late fine* is an extension of *borrow book*, but you're not paying a late fine every single time you borrow a book; just when it's overdue.

### Guidelines and Cautions
1. Use Case MUST always begin with a **verb** – i.e generate report.
2. Avoid showing communication between actors.
3. Actors should be named as **singular**. i.e student and NOT students. 
4. Do NOT show workflow in a use case diagram; instead only depict **only system functionality**.
5. Avoid showing include and extends as much as possible unless you have to.
6. Keep It Small and Simple.
### Examples
![[Use Case Diagram Example 1.png|400]]
![[Use Case Diagram Example 2.png|400]]
### Use Case Specification
Since a Use Case Diagram cannot show every scenario or it'd get too crowded, the Use Case Specification is for writing **detailed steps** of each use case. 

In the real world, not *every* use case needs specifications, only the important ones.

![[Use Case Specification.png|500]]