---
aliases:
  - 
draft: false
tags:
  - Java
  - OOP
---
## Object
- **def:** an entity with a well-defined boundary and **identity** that encapsulates *state* and *behaviour*.
	- *state*: the attributes and relationships
	- *behaviour*: operations, methods and state machines
- An object is also an **instance** of a [[#Class]].

An object informally represents an entity, either:
- **physical** entity
  a truck
- **conceptual** entity
  chemical process
- **software** entity
  linked list
### State
- **def:** a condition or situation during the life of the object, information that it holds
- normallly ==changes== over time
### Behaviour
- **def:** determines how an object acts & reacts
- visible behavior of an object is modeled by a set of **messages** it can respond to (operations that the object can perform)
### Identity
Each object has a ==unique== identity, even if the state is *identical* to another object. 
### Objects in UML
A **rectangle** with an underlined name.
It can be represented as a *named* or *anonymous* object.
## Class
- **def:** description of a set of [[#Object|objects]] that share the same
	- attributes
	- operations
	- relationships
	- semantics
- Serves as a **template** for creating objects; only objects actually have *values* associated with them.
- A class is an **abstraction**, in the sense that it emphasises relevant characteristics and suppresses others; more specific characteristics tend ot be included in a **subclass** instead.

>[!Example] Course Class
>**Class:** Course
>
>**Properties**
>- Name
>- Location
>- Days offered
>- Credit hours
>- start time
>- end time
>  
>**Behaviour**
>- add a student
>- delete a student
>- get course roster
>- determine if 
### Classes in UML
**Rectangle** with 3 compartments:
- class name
- structure
- behaviour 
	- remember to add `()`
- Add **access specifiers** for both behaviour and structure, added right before their names
	- `#` for protected
	- `+` for public
	- `-` for private
	- even though classes also have access specifiers in coding, we don't represent that in UML

![[Class in UML.png|150]]
### Attributes
- **def:** named *property* of a class that describes the range of values it may hold
- a class can have any number of attributes or even none
- must define an **access specifier**
- an object has values for the attributes
![[Attributes in Classes and Objects.png|400]]
### Operations
- **def:** service that can be requested from an object to effect behaviour
- has a signature, restricting the actual parameters
- class can have any number of operations or even none
- must define an **access specifier**
### Writing a Class in Java
![[Writing a Class in Java.png|300]]
``` JAVA
class Student {
	//attributes
	private String name;
	private String studentID;
	
	//operations / methods
	public void registerCourse() {
		System.out.println("Course registered.");
	}
	
	public void viewResult() {
		System.out.println("Result displayed.");
	}
}
```
### Creating Objects From a Class
``` JAVA
Student s1 = new Student();
Student s2 = new Student();
//creates two separate objects with Student class
```
### Giving Objects Their Own State
``` JAVA
Student s1 = new Student();
s1.name = "Ali";
s1.studentID = "TP123456";

Student s2 = new Student();
s2.name = "Mei Ling";
s2.studentID = "TP654321";
```
### Calling Object Behaviour
``` JAVA
class Student {
	public String name;
	private String studentID;
	
	void submitAssignment() {
		System.out.println (name + " submitted assignment");
	}
}

//remember only one class should be declared as public
public class StudentMain {
	public static void main (String[] args) {
		Student.s1 = "Ali";
		s1.submitAssignment(); //calls the behaviour
	}
}
```
### Getter Setter Methods
``` JAVA
class Student  {
//private attribute
	private string name;
	
	//getter
	public String getName () {  
	    return name;  
	}  
	//setter
	public void setName (String name) {  
	    this.name = name;  
	}
}
```
## Packages
- **def:** General purpose mechanism for organizing elements into groups.
- A model element that can contain other model elements, including other packages and [[#Class|classes]].
- A package can be used:
	- To organize the model under development.
	- As a unit of configuration management.

![[Java Packages.png|300]]