## CONST
- keyword used before variable name to label as unchanging or CONSTANT.
```c++
#include <iostream>

int main() {
    const int i = 5; // this is a constant (const key word)
    int j = 8; // this is a variable (vars)

    // let's try to change the value of i which is already set as const
    i = 4; // this will invoke errors! expression must be modifiable lvalue
    return 0;
}
```
Now as const is cannot be changed it can be used to determine the size of an array:
```c++
#include <iostream>

int main() {
    const int i = 5; // this is a constant (const key word)
    int j = 8; // this is a variable (vars)

    int arr1[i];
    int arr2[j]; // this will invoke error as j is a vars 

    // in order to be able to use j as size of an array then we use dynamic array
    int* arr3 = new int[j];
    return 0;
}
```
- const can be put before or after data type, but must be put before name
- const after * makes pointer unchangeable but the value inside the address can be changed
```c++
const int* a; // value stored in a is constant
int const* b; // value stored in b is constant
int* const c = new int(4); // address is constant but the value stored here can be changed.

void my_Function() const; // class vars cannot be changed.

const int x (y); // to make value const (which value? y?)
```

## CONST AND FUNCTIONS
- const in parameters designates as unchanging or `in-only` values.
- `in only` means once this parameter is filled with argument then that parameter value cannot be modified
```c++
#include <iostream>
#include <string>

void add_Ham_Ref(std::string& s){
    s += " ham"; // this is allowed since s is not const
}

// NOW: let's see when s is 'in-only' values
void add_Ham_Copy(const std::string s) {
    s += " ham"; // this invoke error: std::string type is const cannot be modified.
}

void add_Ham_Pointer(const std::string* s) {
    *s += " ham"; // error: *s is std::string type const cannot be modified
}

int main() {
    return 0;
}
```
so how we fixed this?
```c++
#include <iostream>
#include <string>

void add_Ham_Ref(std::string& s){
    s += " ham"; // this is allowed since s is not const
    std::cout << "sandwich ref: " << s << std::endl;
}

// NOW: let's see when s is 'in-only' values
void add_Ham_Copy(const std::string s) {
    std::cout << "sandwich const copy: " << s + " ham" << std::endl;
    // this fixed things since it will only cout the string const but added with "ham" but not modify the s itself. 
}

void add_Ham_Pointer(const std::string* s) {
    std::cout << "sandwich const copy: " << *s + " ham" << std::endl;
    // this fixed things since it will only cout the string const but added with "ham" but not modify the s itself.
    // I use *s since this is a pointer thus I need to get its value stored in s address.
}

int main() {
    std::string sandwich = "Sandwich";
    add_Ham_Ref(sandwich); // test the reference remember &s = sandwich NOT &s = &sandwich!!
    add_Ham_Copy(sandwich); // this is clear as it expect string not address of string value
    add_Ham_Pointer(&sandwich); // this is expecting pointer which is address = &sandwich
    return 0;
}
```
run:
```
$ ./main.exe 
sandwich ref: Sandwich ham
sandwich const copy: Sandwich ham ham
sandwich const copy: Sandwich ham ham
```
You see only the first has `Sandwich ham` correct after that all functions are wrongly print `Sandwich ham ham` why? Because at the first add_Ham_Ref function we alter the s string variable since it is not const thus no in only type argument.

- const reference should be used for large size datatypes like string, item collections or custom classes 
- Smaller size parameters should instead copy; example: `void add(int a, int b)`
- C++ Core Guidelines => [F.16](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-in), [F.17](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-inout)

## CONSTEXPR
- like const but specifies unchanging var for `compile time` only!! (not pointers)
- Run time is when programs executes 
    - const should always be used here
        > void f (const int i) {}
- compile time is when program builds the executable
    - constexpr may be used here
        > constexpr int i = 6;

I almost never see constexpr in action but it is there.

## INLINE
- keyword to be placed before short function's data type.
- tells the compiler to substitute the function's body anywhere function is called into code. 
- if function too long, keyword ignored 
- saves overhead but requires recompiling everytime code changed. 

I know the inline keyword meant to make the process goes faster than regular function calls. However, I need to take this with grain of salt. Like the demo here:
```c++
#include <iostream>
#include <string>
#include <boost/timer.hpp> // this is deprecated but I don't in mood to learn the newer boost/timer/timer.hpp

using namespace std;

inline string add_Ham_Inline(string s) {
    return s + "Ham";
}
string add_Ham_Reg(string s) {
    return s + "Ham";
}

int main() {
    boost::timer t; // this is the timer used to measure the time need to run
    string a = "Testing";
    cout << t.elapsed() << endl;
    for (int i = 0; i < 100000; i++)
        add_Ham_Inline(a);
    cout << t.elapsed() << endl;
    for (int i = 0; i < 100000; i++)
        add_Ham_Reg(a);
    cout << t.elapsed() << endl;
    return 0;
}
```
run;
```
$ ./main.exe
0
0.003
0.007
```
the difference of inline and regular is not really big, maybe because the code is simple. Moreover, the inline function is called first and the reugular later thus might add overhead to the regular function.

One thing I need to be mentioned here is the use of libs. This time it is boost, some of the functions are deprecated including timer here. The latest version (1.7.80) is timer/timer.hpp but I don't have time to learn about it right now. Thus I ignoring the warnings in compiler since boost/timer.hpp has deprecated header on it, I choose to use it still. 

## PRE/POST CONDITIONS
- This time we use GSL libs
- Precondition syntax : `Expects(args)`
- Postcondition syntax : `Ensures(args)`
- stop program when args is true 
    - said better than `assert()`

This is why I need to download the GSL libs many of code after this uses this libs a lot.
```c++
#include <iostream>
#include <gsl>

void square_Root(double x) {
    Expects(x >= 0); // since if x less than 0 then the square root is not defined
}

int area(int w, int h) {
    int a = w * h;
    Ensures(a >= 0); // since if it is less than 0 it is impossible.
    return a;
}

// let's test them:
int main() {
    area(2, -3);
    return 0;
}
```
run:
```
$ ./main.exe 
terminate called without an active exception
```
In my VSCode system it does not really make any difference with asserts. Both stops the run but not really give the line position and reasons.

But the most useful feature here is the usage of header and still preserve the Expects and Ensures function to perform. Let's start to build:
> ../headers/square_Root.h
```c++
#ifndef SQUARE_ROOT_H
#define SQUARE_ROOT_H
void square_Root(double x);
#endif
```
> square_Root.cpp
```c++
#include <gsl> // we include gsl here since this is the implementation which requires Expects function
#include "square_Root.h"

void square_Root(double x) {
    Expects(x >= 0); // since if x less than 0 then the square root is not defined
}
```
main.cpp
```c++
#include <iostream>
#include "square_Root.h"

// let's test them:
int main() {
    square_Root(-3);
    return 0;
}
```
## RECURSION
This is begin to too familiar topic. Recursive function called its own function within itself.
```c++
#include <iostream>
#include <gsl>
// recursion
long long int factorial(long long int i) {
    Expects(i > 0);
    if (i <= 1) return 1;

    return factorial(i - 1) * i;
}

int main() {
    std::cout << factorial(3) << std::endl;
    return 0;
}
```
This run will output 6 as 3! = 6.

## OVERLOADING
- multiple functions of the same name but different parameters
- prefer default params to overloading.
```c++
int add(int a, int b) {
    return a + b;
}

int add(int a, int b, int c) {
    return a + b + c;
}
```
both functions have the same name add but the top has two int parameters while the bottom has three, thus:
```c++
add(2,3); // this will call the top add function

add(2.3,4); // this will call the bottom add function
```
However, the best practice is using default params since both top and bottom add function can be written as one function as:
```c++
int add(int a, int b, int c = 0) { // here int c has default value of 0 unless the caller pass non zero as argument to c!
    return a + b + c;
}
```

## FINAL CHALLENGE
1) Create const variables for an int, char, string, and double
2) Create const pointers for an int, char, double (so that addess cannot change)
3) Create an inline function that takes in a const int reference, has a precondition of it being greater than 0 and returns 5 more than that value
4) Create a const int const pointer set to 5
5) Create an inline function that takes in a const string const pointer and has a postcondition that ensures the string is not empty
6) Create constexpr variables for an int, char, string, double
7) Create a function that creates a constexpr variable within it, but does nothing with it
8) Create a recursive function that removes a letter from a string, then returns the reverse of the string
9) Create overloaded inline functions for subtracting 1, 2 and 3 numbers away from the first number passed in
```c++
#include <iostream>
#include <string> // this is needed to make function returns string later on
#include <gsl>
    
    // 9. Create overloaded inline functions for subtracting 1, 2 and 3 numbers away from the first number passed in
int subs_Multi(int a, int b, int c) {
    return a - b - c;
}

int subs_Multi(int a, int b) {
    return a - b;
}

// 7. Create a function that creates a constexpr variable within it, but does nothing with it
void create_Constexpr() {
    constexpr int made_Constexpr = 19;
}

// 5. Create an inline function that takes in a const string const pointer and has a postcondition that ensures the string is not empty
inline void string_Not_Empty(const std::string* str){
    //  add gsl postcon here ensure string is not empty
    int string_Length = str->length();
    Ensures(string_Length > 0);
}

// 3. Create an inline function that takes in a const int reference, has a precondition of it being greater than 0 and returns 5 more than that value
inline int add_Five(const int input_Num) {
    //  I have not downloaded gsl libs for precon in MacOS
    Expects(input_Num > 0);
    return input_Num + 5;
}

// 8. Create a recursive function that removes a letter from a string, then returns the reverse of the string

std::string reverse_Str(std::string& s, std::string rest = ""){

    // NOTE: I use string& s since I want to change the input text thus s and input text must be refer to the same address. This way input will also erased not just s
    //  WARNING: if you use string s then input will be copied and s and input will have different memory address thus erasing s will not erase the input string.
    
    if (s.length() == 0)
    {
        return rest;
    }
    rest += s[s.length()-1];
    return reverse_Str(s.erase(s.length()-1), rest);
}

int main(){
    // 1. Create const variables for an int, char, string, and double
    const int j = 5;
    const char chr = 'c';
    const std::string str = "String";
    const double doub = 3.1415;

    // 2. Create const pointers for an int, char, double (so that addess cannot change)
    int* const pointerInt = new int(5);
    char* const pointerChar = new char('t');
    double* const pointerDouble = new double(3.5698989586);

    // test challenge number 3
    std::cout << "test add_Five: " << add_Five(10) << std::endl;

    // 4. Create a const int const pointer set to 5
    const int* const fix_Pointer = new int(11);
    std::cout << "fix_Pointer: " << fix_Pointer << std::endl;
    std::cout << "fix_Pointer value: " << *fix_Pointer << std::endl;

    // 6. Create constexpr variables for an int, char, string, double
    constexpr int expr_Int = 6;
    constexpr char expr_Char = 'h';
    constexpr char expr_String[] = "constexpr";
    constexpr double expr_Double = 3.556789;
    std::cout << "expr_String: " << expr_String << std::endl;

    // test challenge 8:
    std::string input = "Hellow";
    std::cout << "input word :" << input << std::endl;
    
    std::cout << "result: " << reverse_Str(input) << std::endl;
    std::cout << "input length after: " << input.length() << std::endl;
    return 0;
}
```