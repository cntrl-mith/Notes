---
tags:
  - SAAD
aliases:
  - Test Plan
---
# Implementation
Code not only needs to do its job well, but must also be **easy to add to, maintain and debug**, which doesn't happen if every developer is vibe-coding their own fucked-up way.
## Coding Standards
- **def:** tells developers how they must write their code
- **importance:**
	- consistent look
	- improved readability
	- simplifies copying, editing and maintenance
	- company wide standardisation
## Principles of Good Programming
- **KISS:** Keep It Short & Simple
- **DRY:** Don't Repeat Yourself
- **Abstraction**
  Each significant piece of functionality in a program should be implemented in ==just one place== in the source code.
- **Open/Closed Principle**
	- Software entities (*classes, modules, functions etc*) should be:
		- open for ==extension==
		- closed for ==modification==
	- don't write classes that people can modify, write classes people can build on
- **Single Responsibility Principle**
  A component of code (*ex: class or function*) should only perform a ==single==, well-defined task.
- **Minimise Coupling**
  Any section of code (code block, function, class, etc) should minimize the ==dependencies== on other areas of code. 
  *ex: use shared variables as little as possible*
- **Maximise Cohesion**
  Code that has *similar* functionality should be found within the ==same== component.
## Naming Conventions
- **No abbreviations**
  *ex: OnButtonClick vs OnBtnClk*
- **Meaningful Names**
  Names should be **descriptive, but concise**; typing extra characters is always better than wondering what exactly a certain variable is for. Intention-revealing.
  *ex:* `int t; //Time to complete a single lap`
  *ex:* `int singleLapTime;`
- **Variable Names**
  Should be in ==all lowercase==, separated by underscore `_`.
  *ex:* 
  correct: `$current_user`
  incorrect: `$currentuser`, `$currentUser`
## Loop Indices
``` 
for ($i = 0; $i < $outer_size; $i++)
{
     for ($j = 0; $j < $inner_size; $j++)
     {
          foo($i, $j);
     }
} 
```
## Code Smells
- Duplicated code
- Large classes
- Long methods
- Long parameter list
## Refactoring
- **def:** safely improve your software internal structure without changing/adding /removing behavior or external interfaces
- **benefits:**
	- readable, simplified code
	- easier to change and add new values
	- reduced redundancy
	- advises on how to keep improving software
	- automatic tests

![[Refactoring.png|500]]
# Testing
## Software Testing
- **def:** process of exercising a program with the specific intent of ==finding errors== prior to delivery to the end user
- each program must tested to ensure it functions correctly
- groups of 3-5 IT staff members participate in code review 
- **objective:** to have a peer group identify errors, apply quality standards, and verify that the program meets the requirements of the system design specification
- **desk checking:** process of reviewing the program code to spot logic errors, which produce incorrect result
### Unit Testing
- **def:** the testing of an ==individual== program or module 
- **objective:** identify and eliminate execution errors that could cause the program to terminate abnormally, and logic errors that could have been missed during desk checking
- test data should contain **both correct & erroneous** data and test all possible situations that could occur
- programs that interact with other programs and files are tested individually *before* they are integrated into the system
- Someone *other than the programmer who wrote the program* usually creates the test data and reviews the results.
  This helps avoid: 
- usually done by **the programmers**
### Integration Testing
- **def:** testing two or more programs that ==depend== on each other to ensure they work together properly
- usually done by **testing team**
### System Testing
- **def:** verify that all system components are ==integrated properly== and that actual processing situations will be handled correctly
- confirm that the IS can handle predicted volumes of data in a timely and efficient manner
- usually done by **customer**
## Test Plan
- **def:** a guide to test software
- uses ‘dummy data’ (sample data)
- usually prepared before software is built
- prepared by ‘software testers’
### Test Plan Example
![[Test Plan Example.png|600]]
![[Test Plan Example 2.png|600]]
