# Decision Making in C/C++ (if, if..else, Nested-if, if-else-if)
source: [Decision Making in C/C++](https://www.geeksforgeeks.org/decision-making-c-c-else-nested-else/)
Here is the diagram of decision making methods in C++:

![decision-making-in-c++](./images/CPP-Decision-Making.png)

## The if Statements Variations
If statement is the most basic decision making statement. Syntax:
```c++
if(condition) 
{
   // Statements to execute if
   // condition is true
}
```
here is the practical example:
```c++
// C program to illustrate If statement
#include <stdio.h>

int main() {
	int i = 10;

	if (i > 15)
	{
	printf("10 is less than 15");
	}
	
	printf("I am Not in if");
}
```
the result will be "I am not in if".

The next variant is if - else statement:
```c++
if (condition)
{
    // Executes this block if
    // condition is true
}
else
{
    // Executes this block if
    // condition is false
}
```
here is the practical exmaple:
```c++
// C program to illustrate If statement
#include <stdio.h>

int main() {
	int i = 20;

	if (i < 15){
	
		printf("i is smaller than 15");
	}
	else{
	
		printf("i is greater than 15");
	}	
	return 0;
}
```
The output will be "i is greater than 15".

Next is nested if:
```c++
if (condition1) 
{
   // Executes when condition1 is true
   if (condition2) 
   {
      // Executes when condition2 is true
   }
}
```
here is the practical example:
```c++
// C program to illustrate nested-if statement
#include <stdio.h>

int main() {
	int i = 10;

	if (i == 10)
	{
		// First if statement
		if (i < 15)
		printf("i is smaller than 15\n");

		// Nested - if statement
		// Will only be executed if statement above
		// is true
		if (i < 12)
			printf("i is smaller than 12 too\n");
		else
			printf("i is greater than 15");
	}

	return 0;
}
```
the output will be two lines: "i is smaller than 15"  
"i is smaller than 12 too"

The next variant is if - else if ladder which consist on other conditional if in the same level as the previous if:
```c++
if (condition)
    statement;
else if (condition)
    statement;
.
.
else
    statement;
```
Here is the practical example:
```c++
// C program to illustrate nested-if statement
#include <stdio.h>

int main() {
	int i = 20;

	if (i == 10)
		printf("i is 10");
	else if (i == 15)
		printf("i is 15");
	else if (i == 20)
		printf("i is 20");
	else
		printf("i is not present");
}
```
the output will be "i is 20"

## Jump Statement in C++
These statements are used in C or C++ for the unconditional flow of control throughout the function in a program. 
They support four types of jump statements:

### C break
This ***loop control*** statement is used to terminate the loop.
As soon as the break statement is encountered from within the loop, the loop iterations stop there, and control returns from the loop immediately to the first statement after the loop.
Here is the algorithm of a break situation:

![break](./images/break.png)

Here is the practical example:
```c++
// C program to illustrate
// Linear Search

#include <stdio.h>

void findElement(int arr[], int size, int key)
{
	// loop to traverse array and search for key
	for (int i = 0; i < size; i++) {
		if (arr[i] == key) {
			printf("Element found at position: %d", (i + 1));
			break;
		}
	}
}

int main() {
	int arr[] = { 1, 2, 3, 4, 5, 6 };
	
	// no of elements
	int n = 6;
	
	// key to be searched
	int key = 3;

	// Calling function to find the key
	findElement(arr, n, key);

	return 0;
}
```
The code above will print: "Element found at position: 3"  
But it is not the printed output that matters most here, it is how it got there.
The break statement stops the loop iterations and then return to the main function to continue to return 0;

### Continues
This ***Loop Control*** statement is the opposite of the break statement.
Instead of terminating the loop iterations, it forces to execute the next iteration of the loop.
But with one caveat, if the condition for continue statement is fulfilled it will skip the iteration state to the next and the commands of the loop body under the continue statement will be skipped for this iteration but executed in the next assuming the next iteration does not satisfy the specification of the continue test statement.
Here is the algorithm structure for continue:

![continue](./images/continue.png)

Here is the practical example:
```c++
// C program to explain the use
// of continue statement
#include <stdio.h>

int main() {
	// loop from 1 to 10
	for (int i = 1; i <= 10; i++) {

		// If i is equals to 6,
		// continue to next iteration
		// without printing
		if (i == 6)
			continue;

		else
			// otherwise print the value of i
			printf("%d ", i);
	}

	return 0;
}
```
This will print all numbers between 1 to 10 EXCEPT 6!

#### NOTE: 
If you create a variable inside if-else statement or loop block in C/C++, it will be local to the block only. You can use global variable inside the if-else and loop block. However, if the name of the global variable is the same as the name of the local variable, as long as the pointer is inside the block then the priority will be the local variable.

## C GOTO
This is old school non conditional jump statement. It can be used to jump from one point to another within a function.
However, it require a label is declared as reference to where it needs to jump to.

# If Else Switch Course Video
Visit the source: [Trevor Payne Let's Learn C++ Basics](https://www.youtube.com/watch?v=-6ZkRmhL3QY)

## C++ if statement
```c++
int main() {
```
> linear style if is possible if the consequence is short so that one line code is enough to process it.
```c++
    if(1) cout << "ham"; // indentation is not required thus if(1) is valid as too if (1)
    if (-1) cout << " Sandwich"; // but indentation is preferrable
    if ('a') cout << " with" ;
```
non linear if syntax is clearer but still need the consequence is short enough to be written into one line:
```c++
    if (5 > 4)
        cout << " lettuce";
    if (5 >= 4)
        cout << " tomatoes";
    if (3 != 3) 
        cout << " pickles";
    if (3 == 3) 
        cout << " on wheat";
    if (3 && 3) 
        cout << " with";
    if (true) 
        cout << " ham... " << endl;
    
    // if the consequence when if is true have more than one line use {} :
    if (1) {
        cout << " is so delicious";
        cout << " and nutricious";
        cout << ".";
        int x = 5;
    }

    // now what if I dont want to don't do anything when the if requirement is true:
    if (9) 
        ; // this is the same as pass in python
    // or maybe if still in loop then we can use continue;
    return 0;
}
```
Here is the run result:
```
$ ./main.exe 
ham Sandwich with lettuce tomatoes on wheat with ham... 
 is so delicious and nutricious.
```

In this if statement we can pass the execution (like in Python pass syntax) but in this case we just put ; and does not put any command in the if consequence or else consequence body.

## C++ if. lese  and if else
Take a look on the example it is pretty standard. Also use `{}` if the consequence of the conditional statement consisted of more than one lines of code.
```c++
int main() {
    // linear style but newline
    if (4 > 5) 
        cout << "You'll never going to see this";
    else 
        cout << "here is the result you will see";
    
    // now let's use else if and then else in the end:
    if (0)
        cout << "nope";
    else if (1) 
        cout << "this is means 1";
	else
		cout << "well nothing";
    return 0;
}
```
```
$ ./main.exe 
here is the result you will seethis is means 1
```
## C++ Ternary Operator or Conditional Operator
Same as many other programming language when it comes to if else statement, C++ also has ternary operator. The operator also combination of two most recognizable ternary operators `? and :`. Here is the formula form:
> (boolean condition) ? (consequense if true) : (consequence if false)
```c++
int main() {
    // ternary / conditional operator
    cout << "example 1: conditounal print output: ";
    5 > 4 ? cout << 'a' : cout << 'b';
    cout << endl;

    // ternary operator is best used to assign value to certain condition.
    // for example:
    int a = 4;
    int x = a > 5 ? 1 : 2;
    cout << "value of x is : " << x << endl;
    return 0;
}
```
```
$ ./main.exe 
example 1: conditounal print output: a
value of x is : 2
```
## C++ Switch
`Switch` is used to substitute the if else statement when the options are too many thus using if and else if will not be practical. Here is the standard format:
```c++
switch (expression)
    {
    case /* constant-expression */:
        /* code */
        break;
    
    default:
        break;
    }
```

Here is the example:
```c++
int main() {
    switch (1)
    {
    case 1:
    case 2: 
    // since switch(1) then it is qualify to case 1
    // but since it does not have break statement it goes to case 2: 

        // both at 1 and at 2 will be printed since break comes after that!
        // the same is happen when switch(2)
        cout << "at 1" << endl;
        cout << "at 2" << endl;

        break; // break will pull out the pointer to the command after the switch body

    case 3: // this will happen if switch(3)
        cout << "at 3" << endl;
        break;
    default:
        cout << "none" << endl;
        break;
    }
}
```
```
$ ./main.exe 
at 1
at 2
```
Charactesitic of Switches in C++:
- Matches two equal values together
- Only works wiht int and chars

## Final Challenge

```c++
//FINAL CHALLENGES
    //1. Create 3 "if" statements with '1', true and false as the arguments but DO NOTHING!
    if (1) ;
    if (true)
        ;
    if (false) {
        ;
    }

    // 2. Create 3 'if' 'else if' statements that check an int to see if it's >, == or < 0. Then output each as a statement 
    if (5 > 0) {
        cout << "5 > 0" << endl;
    }
    else if (5 == 0) {
        cout << "5 == 0" << endl;
    }
    else if (5 < 0) {
        cout << "5 > 0" << endl;
    }

    // 3. Create an if else statement that checks if a variable is odd/even and output just that along with lots of other random days of the week in a block of code using {}
    if (x % 2 == 0){
        cout << "x is even" << endl;
    }
    else {
        cout << "x is odd" << endl;
    }
```