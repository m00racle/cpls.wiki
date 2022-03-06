## INTRO
What is function? 
This is the [core guidelines of C++ on functions](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-functions). This is a good reference.

The slides in this wiki mostly sourced from this [Let's Learn C++ ~ Basics: 9 of 14 ~ Functions p1: Input, Output, ](https://www.youtube.com/watch?v=K6qgajOzybc) YouTube course video.

## FUNCTION DEFINITION
Let's start with function definition at least the syntax:

![Function definition](./images/functions-definition-example.png)

source: [Let's Learn C++ ~ Basics: 9 of 14 ~ Functions p1: Input, Output, ](https://www.youtube.com/watch?v=K6qgajOzybc)

I think this is pretty clear on the subject of function syntax in C++. This also includes on how to call a function. some notes though about the difference between parameter vs arguments.

> it is called parameters when it is defined in the function 
```c++
void proj_Seq_Shot_Aset(char this_is_param) {
    cout <<this_is_param << endl;
    return;
}

int main() {
    char this_is_argument = 'a'
    proj_Seq_Shot_Aset(char this_is_argument)
}
```
> it is called argument when it is used in code as part of data passed to call the function.

## FUNCTION NAMING GUIDELINES
The [core guidelines of C++ on functions](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-functions) have naming guidelines for functions in C++, here are some:
- NL.1: Don't say in comments what can be clearly stated in code
- NL.10: Avoid CamelCase
- NL.8: Use consistent naming style.

Hoever, you need to remember that this is not mandatory if your project have specific rules on naming functions withing the project, then that rules will overruled these guidelines.

## INPUT OUTPUT OF FUNCTIONS
This is the main focus of making a function. Consideration what are needed as inputs and what are expected as output.

The input definition is parameters/arguments passed into function. 

The output in this case defined as one of three alternatives:
1. Changes made to references 
1. Changes made to pointer
1. just a value returned from function

input and output can be one of these types: void, char, int, string, arrays, reference/pointers, templates, etc.

This means that in C++ you can modify values in the caller variable scope by just change the value of the address (pointer or reference) it send as input to the called function.

This sounds counter intuitive at first, I mean the main idea on creating function is to separate scope of variable. Well that is why I need to see the example of usage using pointer to change the value or content of the data.
### EXAMPLE USING POINTER
This is the function which pass pointer and then use that pointer data to change the value stored inside them which is a variable in calling function.

The function in the example above is specified to void return thus it supposed not to return anything. However, the main feature is done in the parameter which typed int*. 
```c++ 
#include <iostream>
#include <string>

using namespace std;

void add_One(int* i) {
    cout << "func init i: " << i << endl;
    // I want to fetch the value in *i address pointer and increment:
    cout << "func_add value: " << (*i)++ << endl;


    // I want to shift the address 1:
    *i++;
    cout << "func_address: " << i << endl;

    cout << "shift address val: " << (*i)++ << endl;
    // this las line is bad since it means increment the value in the next address in memory. 
    // in my case the memory init value is 0 maybe because it is null then incremented to be 1.
}

int main() {
    int x = 5;

    add_One(&x);
    // add_One expect address as argument since it uses dereference or pointer as parameter
    cout << "final_x_value: " << x << endl;
    return 0;
}
```
AS you can see the add_One function does not return anything but `in the process it manage to change the x value in the main function.`
```c++
func init i: 0x8a377ffbec
func_add value: 5
func_address: 0x8a377ffbf0
shift address val: 1
final_x_value: 6
```
### EXAMPLE USING ARRAY AS PARAMETER
We can pass almost anything to function as long as you can put the correct type. This also including array. However, there is one caveat when it comes to array in C++; by default array in C++ does not have size attribute attached to it thus when use as argument it needs to define the size:
```c++
 void mult_Array(double* arr, int size, double multiplier) {
        for (int i = 0; i < size; i++)
        {
            // multiply each component of the array by multiplier
            arr[i] = arr[i] * multiplier;
            // NOTE: arr[i] is the same as shifting pointer around starting from pointer of first component of the array
        }
        
    }
```

> Array sucks because it does not have size attribute on it.

## BAD PRACTICE MAKING FUNCTION
Since C++ give the developer high degree of freedom on writing the syntax some bad practice often pop up as side effect. It is important to learn about this.

### SEVERE: RETURNING ADDRESS AS OUTPUT OF A FUNCTION
```c++
int* AVOID_THIS() { // the function expect to return pointer int*
    // it expect to return memory address
    int a = 2;

    // yes this return memory address but this will not work!!
    // since the memory address returned is in the scope of function
    return &a;
    // after this return the memory address &a most likely will be overwritten 
}
```
In the slide we see the function AVOID_THIS returns &a which means it returns memory address instead of the value stored inside that memory address. The problem here is since the main function which called the AVOID_THIS function is in different memory scope, whenever the function AVOID_THIS finishes it process then the address used to store the process result will be freed and it will be able to be overwritten. The consequence is clear IT MIGHT RETURN GARBAGE.

Here is another bad example which also involving returning address. However there is one different in this case which it put pointer and make a new object in its address:

```c++
int* AVOID_THIS_TOO() { // expect to return pointer -> memory address hex format.

    int* b = new int[5]; // this is the main source of the problem explained below
    
    return b;
}
```
Okay the main problem here is when using keyword `new` the compiler will set new memory to put the variable. The upside is the developer can set and control the memory object. The MAIN PROBLEM is when using `new` keyword the developer have OBLIGATION to DELETE the created object. FAILED TO DO SO will result what is known as MEMORY LEAKAGE.

Another example is returning & (reference) in the function definition.

```c++
int& AVOID_THIS_ALSO() { // it is valid for reason it also expect to return address in hex
    int c = 4;

    return c; // but ir return int?? don't worry this is same as int$ return = c;
    //refer back to basic 5 reference and pointers for more info
}
```

I know this is looking so similar to the first bad example but this example is important to highligh. The biggest different is in this case we define function use type `int& instead int*`. This will always return reference although in the above example we clearly return c which supposed to be int type. 

## MORE CORE GUIDELINES
There are so many core guidelines when it comes to writing C++ code. It is a good reference and use it as much as possible. 

- [NL.18](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#nl18-use-c-style-declarator-layout): C++ style declarator layout, address of operators left next to type.
- [I.4](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i4-make-interfaces-precisely-and-strongly-typed): make Parameters strongly typed.
- [NL.25](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#nl25-dont-use-void-as-an-argument-type): Don't use void as an argument type 
- [I.11](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i11-never-transfer-ownership-by-a-raw-pointer-t-or-reference-t): Never transfer ownership by raw pointer. <--read this more
- [I.23](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i23-keep-the-number-of-function-arguments-low): Keep the number of args low.
- [I.24](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#i24-avoid-adjacent-parameters-that-can-be-invoked-by-the-same-arguments-in-either-order-with-different-meaning): Never place unrelated same type args next to each other since risking creating confusions.
- [F.3](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#f3-keep-functions-short-and-simple): Keep functions short and simple, Less than 10 code lines (excluding comments).
- Should be able to fit on screen
- Identify chunks of code that repeat
- Break up further if necessary

For me I highlighted guidelines NL.18 which which includes pointer, dereference and reference operators, `should put exactly next to type declaration`. 

```c++
T& operator[](size_t);   // OK
T &operator[](size_t);   // just strange
T & operator[](size_t);   // undecided

// good practice:
int* a;
double& b = a;

// bad practice:
int *a;
double &b = a;
//remember reference operator must not be null unlike pointers.
```
Still reccomended to check the whole guidelines: [core guidelines of C++ on functions](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-functions)

## CHALLENGES
1) Create a function called 'times_Ten' that takes an int as a parameter, then returns the product of it times ten. No references or pointers.
2) Create a 'print' function that takes a string with default value of "ham" and simply prints out the value of the string
3) Create a 'mult_Array' function that takes in: a pointer to an array, the size of the array, and a double called 'multiplier'. Create a loop within the function that multiplies every value in the array by the multiplier
4) Create a 'combine_Arrays' function that takes in two pointers to arrays of the same size and a int parameter for size. Create a loop that adds thes the second array to the first and then sets the seconds values to zero. 

Here is the challenge answer: 
```c++
#include <iostream>
#include <string>

using namespace std;

    // Create a function called 'times_Ten' that takes an int as a parameter, then returns the product of it times ten. No references or pointers.
    int times_Ten(int x) {
        return x * 10;
    }

    // Create a 'print' function that takes a string with default value of "ham" and simply prints out the value of the string
    void print(string x) {
        cout << x << endl;
    }

    // Create a 'mult_Array' function that takes in: a pointer to an array, the size of the array, and a double called 'multiplier'. Create a loop within the function that multiplies every value in the array by the multiplier
    void mult_Array(double* arr, int size, double multiplier) {
        for (int i = 0; i < size; i++)
        {
            // multiply each component of the array by multiplier
            arr[i] = arr[i] * multiplier;
            // NOTE: arr[i] is the same as shifting pointer around starting from pointer of first component of the array
        }
        
    }

    // Create a 'combine_Arrays' function that takes in two pointers to arrays of the same size and a int parameter for size. Create a loop that adds thes the second array to the first and then sets the seconds values to zero.
    void  combine_Arrays(double* arr_1, double* arr_2, int size) {
        for (int i = 0; i < size; i++)
        {
            arr_1[i] = arr_1[i] + arr_2[i];
            arr_2[i] = 0;
        }
        
    }


int main() {
    // test the challenge:
    // Create a function called 'times_Ten' that takes an int as a parameter, then returns the product of it times ten. No references or pointers.
    cout << "times_Ten(10)= " << times_Ten(10) << endl;

    // Create a 'print' function that takes a string with default value of "ham" and simply prints out the value of the string
    cout << "print(string) = " ;
    print("Hellow World");
    // NOTE: I can't directly put print("Hellow World") to the cout since print function returns void thus nothing to out from cout!!
    cout << endl;

    // Create a 'mult_Array' function that takes in: a pointer to an array, the size of the array, and a double called 'multiplier'. Create a loop within the function that multiplies every value in the array by the multiplier
    double arr_0[]{1,2,3,4,5};
    mult_Array(arr_0, 5, 10);
    cout << "mult_Array with multiplier 10 = " << endl;
    for (int i = 0; i < 5; i++)
    {
        cout << arr_0[i] << ", ";
    }
    cout << endl;

    // Create a 'combine_Arrays' function that takes in two pointers to arrays of the same size and a int parameter for size. Create a loop that adds thes the second array to the first and then sets the seconds values to zero.
    double arr_1[] {1,2,3,4,5};
    combine_Arrays(arr_1, arr_0, 5);
    cout << "combine array 1 = " << endl;
    for (int i = 0; i < 5; i++)
    {
        cout << arr_1[i] << ", ";
    }
    cout << endl;

    cout << "combine array 0 = " << endl;
    for (int i = 0; i < 5; i++)
    {
        cout << arr_0[i] << ", ";
    }
    cout << endl;
    return 0;
}
```