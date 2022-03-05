source: [YouTube: Let's Leran C++ Basics: 5 of 14 ~ Reference & Pointers](https://www.youtube.com/watch?v=DvUYbUn9uQ4&list=PL82YdDfxhWsCyZLsg_kXhH8sy5ixQNras&index=5)

here is a slide in reference:
## What is Reference in C++
![reference](./images/references.png)

## & Operator in C++
In C++ `&` is called reference operator. Since this is a difficult term, it is better to define `&` operator as `Address of operator`. This operator is used to:
- get an address from a variables
- able to create a reference variable

Here is an example: (4.1)
```c++
int main() {
    int a = 5;
    cout << "value of a: " << a << endl;
    cout << "mem address of a: " << & a << endl;
    return 0;
}
```
```
result:
value of a: 5
mem address of a: 0x77bfbff68c
```
in the & a operation on the C++ code example 4.1 the & a will return the memory address of a. Which is the address in RAM which contains the value of a = 5.
> NOTE: the & operator must NOT BE NULL in value! More on this in the next section.
## Reference Variable
Now this is one of the most confusing part when learning about C++. It is said that `& operator` can be use to make what is called reference variable. Here is the example: (4.2)
```c++
int main() {
    int a = 5;
    int b = a;
    int& my_ref = a;
    // focus on the difference between b and my_ref
    cout << "compare value of each!" << endl;
    cout << "value of a: " << a << endl;
    cout << "value of b: " << b << endl;
    cout << "value myref: " << my_ref << endl;
    cout << "compare memory address!" << endl;
    cout << "memory address of a : " << &a << endl;
    cout << "memory address of b : " << &b << endl;
    cout << "memory address of my_ref: " << &my_ref << endl;
    return 0;
}
```
```
$ ./main.exe 
compare value of each!
value of a: 5
value of b: 5
value myref: 5
compare memory address!
memory address of a : 0x32cabff704
memory address of b : 0x32cabff700
memory address of my_ref: 0x32cabff704
```
From the result we learn that a, b, and my_ref are having the same value which is 5. However, the main difference here is the address of where that value 5 is stored in memory. As we can see a and my_ref have the same memory address. Meanwhile, b despite having the same value 5, store its value of variable b in different location than its previous source which is a. All as demonstrated in the compare memory address section in example 4.2 above.

What does this means? Well:
1. both b and my_ref initially took the same value from a which is int 5.
1. However, the way the took this value is different
    - b copy the value stored in memory address of a and paste (put) it into its own memory address (&b).
    - my_ref on the other hand just put reference (link if you will in easier to understand term) to memory address of a (&a) thus if one what to check the value of my_ref it will go to the same address as a and find the same value of a in this case int 5.

Okay, this might be a bit trivial for us, but the implication is big. let's continue to explore example 4.2 above and add some code as in example 4.3:
```c++
int main() {
    int a = 5;
    int b = a;
    int& my_ref = a;
    // focus on the difference between b and my_ref
    cout << "compare value of each!" << endl;
    cout << "value of a: " << a << endl;
    cout << "value of b: " << b << endl;
    cout << "value myref: " << my_ref << endl;
    cout << "compare memory address!" << endl;
    cout << "memory address of a : " << &a << endl;
    cout << "memory address of b : " << &b << endl;
    cout << "memory address of my_ref: " << &my_ref << endl;
    // change the value inside &a
    a = 7;
    // focus on the difference between b and my_ref
    cout << "compare value of each variable after alteration of a!" << endl;
    cout << "value of a: " << a << endl;
    cout << "value of b: " << b << endl;
    cout << "value myref: " << my_ref << endl;
    // alter value inside my_ref
    my_ref = 10;
    // focus on the difference between b and my_ref
    cout << "compare value of each variable after alteration of my_ref to 10!" << endl;
    cout << "value of a: " << a << endl;
    cout << "value of b: " << b << endl;
    cout << "value myref: " << my_ref << endl;
    return 0;
}
```
```bash
$ ./main.exe 
compare value of each!
value of a: 5
value of b: 5
value myref: 5
compare memory address!
memory address of a : 0x1d175ff8f4
memory address of b : 0x1d175ff8f0
memory address of my_ref: 0x1d175ff8f4
compare value of each variable after alteration of a!
value of a: 7
value of b: 5
value myref: 7
compare value of each variable after alteration of my_ref to 10!
value of a: 10
value of b: 5
value myref: 10
```
in the `example 4.3` above I change the value of a and the resul can be seen in the last part. The value of my_ref is also changing from 5 to 7 as did a, but the value of b remains the same as before which is 5! The same happens again when I change the my_ref value from 7 to 10 and again value of b remains while value of a changes to 10.

So what does this means? Well, for sure if we `alter the value of a it will also alter the value of my_ref as it has reference to the same memory address`. This sound like a `dangerous thing to do since it is like giving two keys to the same door and two access can change the value without the other one aware`. Yes indeed that is a risk. But when the `algorithm gets complicated and the data to be manipulated grows exponentially large` the memory address reference will be a better and faster way to solve it.

So What is reference variable characteristics:
1. has the exact same memory address and data to the original variable.
1. it is not a copy of the original variable it REFER ti the same data as the original variable!
1. the `& operator` must be placed between the data type and variable during its declaration:
```c++
double& b = a;
double & b = a;
double &b = a;
```
all of those example refer to the same method to declare reference variable of a data type of double called b!

Here is what you need to PAY ATTENTION when using reference variables:
- It has to be initialized meaning it cannot be NULL when declared:
```c++
double& b;
```
this is not allowed since b will be declared but no value has assigned to it!
```c++
double& b = 3.141856; 
```
This also creates arror since b required reference while 3.141856 is a value and has no memory address assigned to it to store. It has to be like this:
```c++
double a = 3.141856;
double& b = a;
```
This is good since 3.141856 is assigned to variable a thus a has memory address to store the value 3.141856. The memory address then used to initialize b as a already have value and address.

How about:
```c++
    double x;
    double& y = x;
```
This is allowed since x although declared as if it does not have initial value but x is not a NULL. It has value which is the smallest value in limit to zero since it is double typre. If x is int type it will just have value of 0.

Why then it is not:
```c++
    double x;
    double& y = &x;
```
the main objective of double& y is to still access the value stored at &x memory address not to save the memory address of &x itself (formatted in hexadecimal) this is the task of another operator and variable using `* operator` called `dereferenced operator` and when used as variable declaration it is called `pointer`. Both will be discussed in the next section, which will gave another headache!

## Dereference Operator *

Star(*) is like `&` has different name and function when used as operator and as type declaration. When used as operator `*` is known as dereference operator as the opposite of `&` as reference operator. While `&` is used to reveal the address of certain variable, the `*` as operator is used to reveal the value stored in certain memory address.

But when `*` is used in variable declaration like:
```c++
int* f;
double* g;
```
this means f and g are pointers. They were intended to store memory addresses in hex format. That is why : Why then it is not:
```c++
    double x;
    double& y = &x;
```
Since this is the job of the pointer to store the address not the value inside the address. Here is example 4.4:
```c++
int main() {
    int a = 5;
    int* b = &a;
    cout << "check the value of a and b" << endl;
    cout << "value of a : " << a << endl;
    cout << "value of b : " << b << endl;
    cout << "check memory address of a and b" << endl;
    cout << "memory address of a: " << &a << endl;
    cout << "memory address of b: " << &b << endl;
    cout << "now use * as operator" << endl;
    cout << "let's see what *b is: " << *b << endl;
    cout << "let's see what *&a is: " << *&a << endl;
    cout <<"how about &*&a be: " << &*&a << endl;
    cout << "let's try with my_ref now:" << endl;
    int* c; // this is allowed since pointer alllowed to have NULL as initial value;
    // int* d = 5; this is not allowed since 5 is and int while int* expect hex formatted address type.
    int& my_ref = a;
    c = &my_ref;
    cout << "value of c: " << c << endl;
    cout << "address of my_ref is: " << &my_ref << endl;
    cout << "address of a is: " << &a << endl;
    return 0;
}
```
```
$ ./main.exe 
check the value of a and b
value of a : 5
value of b : 0xd3a8bff6fc
check memory address of a and b
memory address of a: 0xd3a8bff6fc
memory address of b: 0xd3a8bff6f0
now use * as operator
let's see what *b is: 5
let's see what *&a is: 5
how about &*&a be: 0xd3a8bff6fc
let's try with my_ref now:
value of c: 0xd3a8bff6fc
address of my_ref is: 0xd3a8bff6fc
address of a is: 0xd3a8bff6fc
```
<!-- TODO: MORE ON THESE POIINTER AND DEREFERENCE OPERATOR * -->
Pointer specs:
1. address can have multiple pointers connecting to it or non at all
1. pointer can point to one or no address 
1. pointer can be null, switched and don't need to be initialized

```c++
//CHALLENGE: 
    // 1. Create 5 different variables of different data types. Output each their values and addresses
    // 2. Create 5 different variables of different data types. Create 5 different
    // 3. Create 3 different variables of the same type, Create 3 reference variables to those types and store them in an array. Output the values in the array.

    cout << "Final Challenge" << endl;
    cout << "challenge number 1" << endl;
    bool v1 = true;
    int v2 = 2;
    float v3 = 3.45;
    double v4 = 5.783466639498;
    string v5 = "Hello World";

    cout << "variable 1= " << v1 << endl;
    cout << "addres v 1= " << & v1 << endl;
    cout << "variable 2= " << v2 << endl;
    cout << "addres v 2= " << & v2 << endl;
    cout << "variable 3= " << v3 << endl;
    cout << "addres v 3= " << & v3 << endl;
    cout << "variable 4= " << v4 << endl;
    cout << "addres v 4= " << & v4 << endl;
    cout << "variable 5= " << v5 << endl;
    cout << "addres v 5= " << & v5 << endl;

    // Challange 3
    cout << "challenge 3" << endl;
    string s1 = "We got a problem";
    string s2 = "Houston Hello";
    string s3 = "1..2...3...Mayday";

    // make array of its reference variables
    string* sparray[]{&s1, &s2, &s3};
    // test 
    cout << "sparray address: " << sparray << endl;
    cout << "sparray 0 address: " << &sparray[0] << endl;
    cout << "sparray[0] value: " << sparray[0] << endl;
    cout << "deref sparray[0]: " << *(*sparray) << endl; // the address of the array is the address of its first (0th) element!
    cout << "deref sparray[1]: " << **(sparray + 1) << endl;
    cout << "deref sparray[2]: " << *sparray[2] << endl;
```