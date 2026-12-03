---
aliases:
  - 
draft: false
tags:
  - Java
---
### Comments
``` JAVA
//This is a comment
/* This is a multi-
line comment*/
```
### Output Statement
``` JAVA
System.out.print(); //prints output and stays on the same line
System.out.println(); //prints output and moves to the next line
```
### Main Method
- `main` is the starting point of the program
- `String[] args` stores **command-line** arguments as text values
- Remember that the public class name should be the **same** as the file name, or it causes an error.
``` JAVA
public class Demo {
	public static void main(String[] args) {
		System.out.println("Hello Java!");
	}
}
```
### Loops
#### For Loop
```  JAVA
for (int i = 1; i < 4; i++) {
	System.out.println(i);
}
```
#### For-each Loop
*`for (type variableName : arrayName) {}`*
```JAVA
String[] cars = {"Volvo", "BMW", "Ford"};
for (String car : cars) {
	System.out.println(car);
}
```
#### While Loop
``` JAVA
int i = 1;
while (i<4) {
	System.out.println(i);
	i++;
}
```
#### Do-While Loop
``` JAVA
int i = 1;
do {
	System.out.println(i);
	i++;
} while (i < 4);
```
### Conditionals
#### if
``` JAVA
boolean isHuman = true;
if (isHuman) {
	System.out.println("Allow.");
}
```
#### if-else
``` JAVA
boolean isHuman = true;
if (isHuman) {
	System.out.println("Allow.");
} else {
	System.out.println("Kill.");
}
```
#### else-if
``` JAVA
boolean isHuman = false;
boolean isCat = true;
if (isHuman) {
	System.out.println("Allow.");
}else if (isCat = true) {
	System.out.println("Pet.");
} else {
	System.out.println("Kill.");
}
```
#### Shorthand if-else
Known as the **ternary operator** since it has three operands, commonly used for replacing simple if-else statements.

*`variable = (condition) ? expressionTrue : expressionFalse;`*
``` JAVA
int time = 20;
String result = (time < 18) ? "Good day." : "Good evening.";
System.out.println ("Good evening.");
```
`System.out.println()` can also be used without a temporary variable.
``` JAVA
int time = 20;
Sytem.out.println ( (time < 18) ? "Good day." : "Good evening.");
```
##### Nested Ternary
Handles more than two possible outcomes, but difficult to read and thus not recommended.
``` JAVA
int time = 22;
String message = (time < 12)  ? "Good morning."
				: (time < 18) ? "Good afternoon."
				: "Good evening.";
System.out.println(message);
```
#### Switch
`default` is for when there's no match, it doesn't need a `break` since it's the last to run.
``` JAVA
int drink = 3;
switch (day) {
	case 1:
		System.out.println("Coffee");
		break;
	case 2:
		System.out.println("Tea");
		break;
	case 3:
		System.out.println("Milk");
		break;
	default:
		System.out.println("Mysterious Potion");
}
```
## Maths
### Basic
``` JAVA
int x = 5, y = 7;
Math.max (x,y); //7
Math.min (x,y); //5

Math.pow(x); //25, always returns a double
Math.pow (x, y); //5^7 = 78125
Math.sqrt(64); //8

Math.abs(-1); //1, returns absolute value
```
### Rounding Methods
``` JAVA
Math.round(4.6); //5
Math.ceil(4.1);     //5.0
Math.floor(4.9);    //4.0
```
### Random Numbers
``` JAVA
int randomnum = Math.random(); 
//returns a double between 0.0 (inclusive) and 1.0 (exclusive)

int randomnum = (int) (Math.random() * 101;
//returns integer between 0 to 100
```
## Arrays
``` JAVA
//declaration
String[] cars = { "Volvo", "BMW", "Ford"};
int[] nums = {10,20,30};

//size specification with new
String[] cars = new String[3]; //size is 3
//possible to specify the elements
String[] cars = new String {"Volvo", "BMW","Ford"};
//but not possible to do both
String[] cars = new String[4] {"Volvo", "BMW", "Ford"}; // throws an error

//access elements
cars[0] = "Myvi";

//array length
System.out.println(cars.length); //outputs 3
```
## User Input
We use the `Scanner` class to get user input, so we must import it.
```  JAVA
import java.util.Scanner; //import scanner class

class Main {
	public static void main (String[] args) {
		Scanner myObj = new Scanner (System.in); //create a scanner object
		System.out.print("Enter username: "); 
		
		String username = myObj.nextLine(); //reads user input
		Ssytem.out.println("Username is: " + username);
	}
}
```
The `nextLine()` method here returns the string up to newline. 

Different data types have different methods, like `nextInt`, `nextDouble`.

Note that `next()` also returns string, but up to a whitespace.

>[!Warning] Mixing `nextLine()` and other Scanner Methods
>By default, the other scanner methods like `nextInt()` ignores newline (`\n`), but `nextLine()` is the sole exception.
>
>This means that using `nextLine()` after `nextInt()` wouldn't work as it simply accepts `\n` as the input and returns that.
>
>To work around it, we must put a throwaway `nextLine()` in the middle to eat up the `\n` so our actual `nextLine()` can function as intended.
## Classes
``` JAVA
class Student {
	//attributes
	private String name;
	private String age;
	
	//methods
	public void registerCourse() {
		System.out.println("Course registered.");
	}
}
```
### Constructor
``` JAVA
public student(String name, int age) {  
    this.name = name;  
    this.age = age;  
}
```
### Getter and Setter
``` JAVA
private string name;
//getter setter  
public String getName () {  
    return name;  
}  
  
public void setName (String name) {  
    this.name = name;  
}
```
### Print Object
Changes it what the object prints as so it's not gibberish.
`@Override` tells the compiler we're overriding an inherent method with our own, otherwise it might throw an exception.
``` JAVA
@Override  
public String toString() {  
    return "name: " + name + "\nage:" + age;  
}
```