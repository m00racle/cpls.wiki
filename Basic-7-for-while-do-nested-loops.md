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
- Not used often in C++
    - Often pattern is better option (since loop is such algorithmicly tend to be heavy fast)
- [C++ core guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#main) suggest patterns over simple loops

## WHILE LOOP
Here is the basic form of while loop:
```c++
int main() {
    while (/* condition */)
    {
        /* code */
    }
    
}
```
- use while loop if unclear how many times looping or no clear loop variable.
- curly braces are not necessary if looping consequence can be fitted by a single line of code.


## DO WHILE LOOP
Here is the basic form of do-while loop:
```c++
int main() {
    do
    {
        /* code */
    } while (/* condition */);
    
    return 0;
}
```
- This basically a while loop that no matter what the condition is, the consequence will be run at least once. 
- this is because the condition checker `while` is run after the body code.


## FOR LOOPS
Here is the basic form of `for loops` in C++:
```c++
int main() {
    for (size_t i = 0; i < count; i++)
    {
        /* code */
    }
    
    return 0;
}
```
- for loop executes a limited number of times 
- size_t = the type of variable i which in this case used as index of for loop most likely int.
- i++ increment value of i by one.
### Loop with Break
Sometimes, it is usable to `break` from the loop if certain condition is met. Here is the example:
```c++
    int main() {
    int i = 0;
    cout << "print i from 0 to 10" << endl;
    
    for (;;) // see here no i is declared here thus unless any other condition in the consequence body it will loop infinitely
    {
        cout << i++ << ", "; // i++ means i is output first then incremented

        // here is the limit for the loop:
        if (i > 10)
            break; // this will get the pointer out or this loop and thus stop the loop.
    }
    cout << endl;
    int k = 0;
    cout << "print k from 1 to 11" << endl;

    for (;;) // see here no i is declared here thus unless any other condition in the consequence body it will loop infinitely
    {
        cout << ++k << ", "; // ++k means i is increment first then output

        // here is the limit for the loop:
        if (k > 10)
            break; // this will get the pointer out or this loop and thus stop the loop.
    }
    cout << endl;
    return 0;
}
```
```
$ ./main.exe 
print i from 0 to 10
0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10,
print k from 1 to 11
1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11,
```
### Loop with continue
Another case if we want to skip one step in a number we use `continue`:
```c++
int main() {
    cout << "print numbers from 0 to 10 but skip 5:" << endl;
    for (int i = 0; i < 11; i++) // now we set the for limits and increments here 
    {
        if (i == 5) // this put in front of cout to detect if i is 5
            continue; // if it is 5 it will skip the cout once but continue the next iteration

        cout << i << ", "; // print numbers
    }
    cout << endl;    
    return 0;
}
```
```
$ ./main.exe 
print numbers from 0 to 10 but skip 5:
0, 1, 2, 3, 4, 6, 7, 8, 9, 10,
```

## NESTED LOOPS

This is simply a nested loop both for, while, or do-while.
```c++
int main() {
    cout << "print tens and once but using nested loop:"<< endl;
    for (int tens=0; tens < 30; tens += 10) {
        cout << "TENS IS AT:" << tens << ", ";

        // this is the nested loop:
        for (int ones = 0; ones < 10; ones++)
            cout << tens + ones << ", ";
    }
    cout << endl;
    return 0;
}
```
Run:
```
$ ./main.exe 
print tens and once but using nested loop:
TENS IS AT:0, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, TENS IS AT:10, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, TENS IS AT:20, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29,
```

## Final Notes
Pay attention to these final notes about nested if. 
Also about another type of flow control which is Goto and why it is not recommended to use. 
- You can also next `if`, `else` and `switch` statements
- `goto` acts similar to loops BUT 
    - it is confusing to read as code
    - not user friendly
    - SHOULD BE AVOIDED 

## FINAL CHALLENGE

[final challenge](./images/final_challenges_loop.png)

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