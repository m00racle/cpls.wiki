# C++ loop.md
source: [Looops in C and C++](https://www.geeksforgeeks.org/loops-in-c-and-cpp/?ref=lbp)

Loop in programming come into use when we need to repeatedly execute a block of statemens.
There are two types of loop:
1. **Entry Controlled Loops:** In this type of loops the test condition is tested before entering the loop body. **For Loop** and **While Loop** are entry controlled loops.
2. **Exit Controlled Loops:** In this type of loops the test condition is tested or evaluated at the end of loop body. Therefore, the loop body will execute at least once, irrespective of whether in test condition is true or false. **do-while loop** is exit controlled loop.

![c++-loops](./images/Cpp-loops.png)

**Syntax**:
```c++
for (initialization expr; test expr; update expr)
{
    // body of the loop
    // statements we want to execute
}
```
here is the practical example:
```c++
// C program to illustrate for loop 
#include <stdio.h> 

int main() 
{ 
	int i=0; 
	
	for (i = 1; i <= 10; i++) 
	{ 
		printf( "Hello World\n");	 
	} 

	return 0; 
} 
```
It will print Hello world for 10 times.

For while loop is much simpler but you have to make sure to include update expression in the loop body!!
Also the initialization expression must be stated outside the loop body.
Here is the practical example:
```c++
// C program to illustrate while loop 
#include <stdio.h> 

int main() 
{ 
	// initialization expression 
	int i = 1; 

	// test expression 
	while (i < 6) 
	{ 
		printf( "Hello World\n");	 

		// update expression 
		i++; 
	} 

	return 0; 
} 
```
It will print "Hello World" 5 times.

Now for a different kind of loop this is the do-while loop. Please don't mistaken this as while loop:
```c++
initialization_expression;
do
{
   // statements

   update_expression;
} while (test_expression);
```
Here is the practical example:
```c++
// C program to illustrate do-while loop 
#include <stdio.h> 

int main() 
{ 
	int i = 2; // Initialization expression 

	do
	{ 
		// loop body 
		printf( "Hello World\n");	 

		// update expression 
		i++; 

	} while (i < 1); // test expression 

	return 0; 
} 
```
notice this will still print "Hello World" once even the initializing expression failed to meet the test expression. 

Final warning: beware of the risk creating infinite loop! Always make sure to have invariants and converging variables inside the loop to ensure finite loop!

# LOOP in C++ Course Video
source: [Let's Learn C++ Basics: If, Else, Switch](https://www.youtube.com/watch?v=-6ZkRmhL3QY&list=PL82YdDfxhWsCyZLsg_kXhH8sy5ixQNras&index=6)

There are For, While, Do, Nested loops.

![loop in C++](./images/loops_in_Cpp.png)

## WHILE LOOP
use while if unclear how many times the loop will persist.

![While loop](./images/while_loop.png)


## DO WHILE LOOP
loop will be occur at least one since the checker is in the last after the code block.

![do while loop](./images/do_while_loop.png)


## FOR LOOPS
this is loop executed in a limited number of times (specified in the code)

![for loop](./images/for_loop.png)

![for loop in other form](./images/for_loop2.png)


## NESTED LOOPS

Here is nested loop

![nested loop](./images/nested_loop.png)

## Final Notes
Pay attention to these final notes about nested if. 
Also about another type of flow control which is Goto and why it is not recommended to use. 

![final notes](./images/final_notes_loop.png)

## FINAL CHALLENGE

![final challenge](./images/final_challenges_loop.png)

```c++
// final challenge:
    // 1. Create a for loop that prints out 0-10 (done on example above 2 in fact)
    // 2. Create a for loop that prints out 0-100, but only even number
    cout << "0-100 but even number only: " << endl;
    for (int i = 0; i <= 100; i++)
    {
        /* code */
        if (i % 2 == 0)
        {
           cout << i << endl;
        }
        
    }

    // 3. Create a for loop that prints out 0-100 but only odd numbers
    cout << "0-100 but only odd numbers: " << endl;
    for (int i = 0; i <= 100; i++)
    {
        /* code */
        if (i % 2 == 0)
        {
           continue; // not printed the nubmer and continue to the next iteration
        }
        cout << i << endl;
    }

    // 4. Create a while loop that removes a letter from a string until there are no letters remaining.
    
    string s = "Hello";
    cout << "the string: " << s << endl;
    int r = 0; //this is the index to char in string
    while (r < s.length()) {
        s[r] = ' '; //subs the char with whitespace
        r++;
    }
    cout << "the string after: " << s << endl;
```

Revision on answer number 4:
```c++
// 4. Create a while loop that removes a letter from a string until there are no letters remaining.
    
    char s[] = "Hello";
    cout << "the string: " << s << endl;
    
    while (strlen(s)) {
        s[strlen(s) - 1] = '\0';
        cout << s << endl;
    }
    cout << "the string length after: " << strlen(s) << endl;
```