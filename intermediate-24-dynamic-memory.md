# Dynamic Memory
This is the concept that might get confusing at first. Moreover, I unconciously already using it few times without knowing it.
Thus, it present unintended side effect which potentially lead to bug called memory leak. However this will be explained after we discussed the basic of Dynamic Memory:
1. So far most of our code we've been working with has been from memory sector called "Stack"
1. Stack memory is automatically created and deleted.
1. In the other side of the Stack memory there is another type of memory called `heap`
1. While stack is what we called as static type memory, `heap` on the other hand is called `dynamic` memory
1. unlike Stack, Heap is managed manually, meaning created and deleted manually
1. This is created using `new` operatoer and returns and address.

From thos characteristics one might wonder what is the main usage of dynamic memory. 
Well this is will be useful if you want to input parameter of an object (for instance the size of an array) in the runtime. 
Stack only allows static assignment, meaning if you making an array in the code and specifiy its size in it before it was compiled then it is static memory or stack type.
Heap on the other hand offers flexibility for the user (not the developer) of the program to specify (through methods of reading user inputs) the parameter (for example size of an array) while the program running hence runtime.

However, developers must be very careful when dealing with dynamic memory. 
Their manual management is their upside and downside at the same time. 
Often there are two main concern related the usage of dynamic memory:

* Memory Leakage
* Dangling Memory

Mostly we will talk about those two and how to avoid them. Their definition and explanantion will be put alongside the case studies. Let's get going.

## How to Make Dynamic Memory
The components of DYNAMIC MEMORY are:
1. pointer
1. data type
1. new keyword
1. object identifier

Now let's try to make example to better explaining:
### Source Code 1:
```c++
int main() {
    // pointer
    int* med;//<- this pointer is to validate the address to try avoid memory leak
    
    // data type, pointer, new, object
    int* p = new int(1);
    med = p;

    // shift the pointer p:
    p = new int(20);
    // WARNING: this is a bad move will risk to create memory leak.

    // test
    cout << "check the transfer of pointer data:\n";
    cout << "pointer p: " << p << "\n";
    cout << "pointer med: " << med << "\n";
    cout << "content of p: " << *p << "\n";
    cout << "content of med: " << *med << endl;

    return 0;
}

/* RESULT:
$ ./main
check the transfer of pointer data:
pointer p: 0x22691eb2760
pointer med: 0x22691eb2740
content of p: 20
content of med: 1 
 */
```
The main part of the SOURCE CODE 1 is on this part:
```c++
// data type, pointer, new, object
    int* p = new int(1);
```
This has all the componenet needed to build DYNAMIC MEMORY. data type, pointer, new keyword, and the object.
In this case the object is only one integer which is MUST be this type as declared to be pointer designated to an address containing int type object.

In the SOURCE CODE 1 there is one more POINTER called med which is prepared to avoid MEMORY LEAK which is:
```c++
    int* p = new int(1);
    med = p;
```
In this part of the code, p value which is an address pointing to and int is copied to med which is int type pointer also. This is due to ensure that no address which still contain an object is left in there without any pointer which called MEMORY LEAK. 
This will be explained further in the next section.

## MEMORY LEAK and How to Avoid It
In the beginning that when using memory in stack the system will delete the object inside an address when the object is no longer used in the program.
However, in the HEAP memory this is not the case. 
When pointer p is assigned to another int object in SOURCE CODE 1  above:
```c++
 // shift the pointer p:
    p = new int(20);
    // WARNING: this is a bad move will risk to create memory leak.
```
The previous int with value 1 is still exist in the old address.
This is proven in the result:
```c++
/* RESULT:
$ ./main
check the transfer of pointer data:
pointer p: 0x22691eb2760
pointer med: 0x22691eb2740
content of p: 20
content of med: 1 
 */
```
The pointer med still pointing into the old address pointer by p and it still contain int with value of 1. 
Imagine if there is no med pointer, there will be no means of deleting this object since we don't have pointer to reference to that address after pointer p is assigned to new object. This is what is known as MEMORY LEAK.

How to avoid this MEMORY LEAK problem? Well by using keyword delete on the pointer. 
### SOURCE CODE 2:
```c++
int main() {
    // pointer
    int* med;//<- this pointer is to validate the address to try avoid memory leak
    
    // data type, pointer, new, object
    int* p = new int(1);
    med = p;
    delete p;

    // test
    cout << "check the pointers data after deleting p:\n";
    cout << "pointer p: " << p << "\n";
    cout << "pointer med: " << med << "\n";
    cout << "content of p: " << *p << "\n";
    cout << "content of med: " << *med << endl;

    // shift the pointer p:
    p = new int(20);
    // WARNING: this is a bad move will risk to create memory leak.

    // test
    cout << "check the pointers data after reassign p:\n";
    cout << "pointer p: " << p << "\n";
    cout << "pointer med: " << med << "\n";
    cout << "content of p: " << *p << "\n";
    cout << "content of med: " << *med << endl;

    return 0;
}

/* RESULT:
$ ./main
check the pointers data after deleting p:
pointer p: 0x201d5412740
pointer med: 0x201d5412740
content of p: -717150288
content of med: -717150288
check the pointers data after reassign p:
pointer p: 0x201d5412740
pointer med: 0x201d5412740
content of p: 20
content of med: 20
 */
```
In the SOURCE CODE 2 after the `delete p` command the content of p and med is pointed to jibberish which looks like the overflow of the int. Then when pointer p is reassigned to value int 20 the med following it. This is maybe because the delete p command also delete med thus kept them together walking as reference pointer. 

<!-- TODO: REVISE POINTER EXPLANATION STARTS FROM HERE   -->
Let's proof this by shifting delete after p reassigning and then see the result after reassignment. After that I will delete both p and med:
### SOURCE CODE 3:
```c++
int main() {
    // pointer
    int* med;//<- this pointer is to validate the address to try avoid memory leak
    
    // data type, pointer, new, object
    int* p = new int(1);
    med = p;

    // test
    cout << "check the pointers data after copy p to med:\n";
    cout << "pointer p: " << p << "\n";
    cout << "pointer med: " << med << "\n";
    cout << "content of p: " << *p << "\n";
    cout << "content of med: " << *med << endl;

    // shift the pointer p:
    p = new int(20);
    // WARNING: this is a bad move will risk to create memory leak.

    // test
    cout << "check the pointers data after reassignment of p:\n";
    cout << "pointer p: " << p << "\n";
    cout << "pointer med: " << med << "\n";
    cout << "content of p: " << *p << "\n";
    cout << "content of med: " << *med << endl;

    // delete to avoid MEMORY LEAK:
    delete p;
    delete med;
    // test
    cout << "check the pointers data after delete p and med:\n";
    cout << "pointer p: " << p << "\n";
    cout << "pointer med: " << med << "\n";
    cout << "content of p: " << *p << "\n";
    cout << "content of med: " << *med << endl;


    return 0;
}

/* RESULT:
$ ./main
check the pointers data after copy p to med:    
pointer p: 0x23fef7a2740
pointer med: 0x23fef7a2740
content of p: 1
content of med: 1
check the pointers data after reassignment of p:
pointer p: 0x23fef7a2760
pointer med: 0x23fef7a2740
content of p: 20
content of med: 1
check the pointers data after delete p and med:
pointer p: 0x23fef7a2760
pointer med: 0x23fef7a2740
content of p: -277207120
content of med: -277207120
 */
```
It is confirmed few things:
1. We need to be CAREFUL when dealing with REFERENCE AND POINTERS
1. When pointer p is reassigned to other addresses then it let go its reference to the old addresses and thus let go the reference to pointer med also.
1. Thus, whatever happen to pointer p will not affect pointer p and vice versa
1. After that we can AVOID MEMORY LEAK by passing the reference of the int 1 to med to be deleted later on which proven in result by still maintaining old address and make content of med (in old pointer address) not in range of int.
1. The delete of pointer p also does the same thing.
1. The delete of pointer med and pointer p only delete the content of the address they pointed to, it did NOT DELETE THE POINTER ITSELF as proven it still has address value in it after the delete command in SOURCE CODE 3 RESULT.

To emphasis more on reference, pointer and Memory leak as mentioned in points above, let's see what happen if I try to delete the content of address twice. Note: in this case I will maintain the reference between pointer p and pointer med. Let's see what happen if I deleted both without reassigning pointer p:
### SOURCE CODE 4:
```c++
int main() {
    // pointer
    int* med;//<- this pointer is to validate the address to try avoid memory leak
    
    // data type, pointer, new, object
    int* p = new int(1);
    med = p;

    // test
    cout << "check the pointers data after copy p to med:\n";
    cout << "pointer p: " << p << "\n";
    cout << "pointer med: " << med << "\n";
    cout << "content of p: " << *p << "\n";
    cout << "content of med: " << *med << endl;

   // NO RE-ASSINGING POINTER p HERE THUS MAINTAIN REFERENCE ON med and p into the same pointer

    // delete to avoid MEMORY LEAK:
    delete p;
    delete med;
    // test
    cout << "check the pointers data after delete p and med:\n";
    cout << "pointer p: " << p << "\n";
    cout << "pointer med: " << med << "\n";
    cout << "content of p: " << *p << "\n";
    cout << "content of med: " << *med << endl;


    return 0;
}

/* RESULT:
$ ./main
check the pointers data after copy p to med:
pointer p: 0x1a750292740
pointer med: 0x1a750292740
content of p: 1
content of med: 1
 */
```
In the result of SOURCE CODE 4 RESULT test stopped on the when pointers data after copy p to med. This means after the delete of pointer med, the process stopped. 
This SIGNIT exception occurs because we attempted to delete already empty HEAP memory address.
Remeber pointers med and p point to the same address : 
```c++
pointer p: 0x1a750292740
pointer med: 0x1a750292740
```
Thus, when you delete p meaning you empty this address of its value, the med also points to empty HEAP memory address. 
Then when we attempted to delete med, it invokes error because basically nothing there to delete.

This is DANGEROUS since it means the process of the sytem stopped. The fact that no warning is pop up or compiler warnings open means this is a BUG. This is our first introduction on Dangling Pointer. 
More on DANGLING POINTER in the next section.

In the next section I will have another CASE STUDY from previous Intermediate 23 Object Slicing which I use function to AVOID object slicing. 
This function required to pass argument of type Base pointer. Thus it has risk on two incident of reference and memory leak.

## Case Study: Function with Dynamic Memory
In the previous Intermediate 23: Object Slicing we have these code in SOURCE CODE 7:
```c++
void Print_out(Base* a) {// <- use pointer Base type as parameter
    cout << "Printed from function Print_out: \n";
    a->Print(); // <- because using parameter we use -> to access class member function
}

int main() {
    Derived d;
    Derived* id = &d; //initiate id as Derived pointer type object

    Print_out(id); // <- pass id into Print_out function.
    
    
    return 0;
}
```
In this Object Slicing SOURCE CODE 7 we basically assign Base pointer type a into Derived type id (which is the sub class of Base class).
This method manages to evade Object Slicing but at the same time it raising the risk of MEMORY LEAK. 
This is because the pointer Base* a basically assigned a value of Derived type object. 
However, after the process of the function is finished and the pointer return to the main function but the Base* a pointer address memory is still persist. 
Remember when using pointer in Base* a is different with using reference Base& a. 
In the later when the function is finished and return to main function, the content of address referenced by &a is cleared. 
In the pointer this is not happening. 
To prove this we need to modify the origina SOURCE CODE 7 a bit:
### SOURCE CODE 5:
```c++
class Base {
    public:
        int numb = 1;
        string result = "Base class";

        virtual void Print() { 
            cout << "the position: " << result << endl;
        }

        virtual void Incr() {numb++;}
        virtual void Print_num() {cout << "numb value in Base: " << numb << endl;}
};

class Derived : public Base {
    public:
        int numb = 11;
        string result = "Derived class";

        void Print() override {
            cout << "the position: " << result << endl;
        }

        void Incr() override {numb++;}
        void Print_num() override {cout << "numb value in Derived: " << numb << endl;}
};

void Print_out(Base* a) {// <- use pointer Base type as parameter
    a->Incr();
    cout << "Printed from function Print_out: \n";
    a->Print_num();
    
    a->Print(); // <- because using parameter we use -> to access class member function

    // print the a inners of a pointer
    cout << "pointer address: " << a << endl;
    if (a) {
        cout << "content inside"<< endl;
    } else { cout << "content empty" << endl;}

    // now delete a:
    // delete a;

    // test by creating new Base class memory allocation using pointer a to proof the deletion 
    // only delete the content but not the pointer itsef:
    cout << "\nafter reassigning pointer a: \n";
    a = new Base();
    a->Incr();
    a->Print_num();
    a->Print();
    // test after delete:
    cout << "pointer address: " << a << endl;
    if (a) {
        cout << "content inside"<< endl;
    } else { cout << "content empty" << endl;}
}

int main() {
    Derived d;
    Derived* id = &d; //initiate id as Derived pointer type object

    Print_out(id); // <- pass id into Print_out function.
    // delete id;
    cout << "\nPrinted from main function: \n";
    cout << "d numb: " << d.numb << endl;

    // pointer id:
    cout << "pointer address: " << id << endl;
    if (id) {
        cout << "content inside"<< endl;
    } else { cout << "content empty" << endl;}

    return 0;
}

/* RESULT:
$ ./main.exe 
Printed from function Print_out: 
numb value in Derived: 12
the position: Derived class
pointer address: 0xf5571ff790
content inside

after reassigning pointer a:
numb value in Base: 2
the position: Base class
pointer address: 0x224641d2760
content inside

Printed from main function:
d numb: 12
pointer address: 0xf5571ff790
content inside
 */
```
As seen in this case the result shows that after reassigning pointer a and finish the whole function Print_out() and return to main function both addresses pointed by pointer a have not been cleared.
This is prime example of most likely scenario on how MEMORY LEAK happens in code.

The function calls scenario is most complicated step in C++ I guess.
Many things can happen since most programmers tend to just follow the function input and output while the content of the function is not examined. 
Besides, this is the main objective of a function as part of encapsulation method.

Thus the main question is "Who's responsible to make sure that the memory are safely cleared when the function is finished its process?"

THE ANSWER IS NO ONE!! 
Why? Because you don't need to clear anything in this case!

Remember in order to create a dynamic memory we need to use keyword `new` in the definition and assigning the pointer.
Meanwhile in the SOURCE CODE 5:
```c++ 
int main() {
    Derived d;
    Derived* id = &d; //initiate id as Derived pointer type object
```
Pay attention that pointer type Derived `id` is assigned to the address of object type Derived d using reference operator `&` on it.
Consequently, this will make pinter `id` to point to `d` BUT `d` address is located in STACK and NOT IN HEAP.
Therefore, when the program finished running or when a function scope is done used then the modern C++ garbage collector will clean the STACK.
Thus, you don't have to (or to be EXACT MYUST NOT) delete pointer `id` in this case because it will invoke ERROR when you try to clear the content of STACK memory manually.

Now in order to use `delete` syntax into a pointer we need to assign `Derived* id` pointer to an object of type Derived but located in HEAP memory.
This is done by using `new` keyword as used in SOURCE CODE 6 below:

### SOURCE CODE 6
```C++
#include <iostream>
#include <string>

using std::cout; using std::cin; using std::endl; using std::string;

class Base {
    public:
        int numb = 1;
        string result = "Base class";

        virtual void Print() { 
            cout << "the position: " << result << endl;
        }

        virtual void Incr() {numb++;}
        virtual void Print_num() {cout << "numb value in Base: " << numb << endl;}
};

class Derived : public Base {
    public:
        int numb = 11;
        string result = "Derived class";

        void Print() override {
            cout << "the position: " << result << endl;
        }

        void Incr() override {numb++;}
        void Print_num() override {cout << "numb value in Derived: " << numb << endl;}
};

void Print_out(Base* a) {// <- use pointer Base type as parameter
    a->Incr();
    cout << "Printed from function Print_out: \n";
    a->Print_num();
    
    a->Print(); // <- because using parameter we use -> to access class member function

    // print the a inners of a pointer
    cout << "pointer a points to: " << a << endl;
    cout << "pointer a address: " << &a << endl;
    delete a; //<- test delete pointer content in function
}

int main() {
    Derived* id = new Derived(); //initiate id as Derived pointer type object

    Print_out(id); // <- pass id into Print_out function.
    
    cout << "\nPrinted from main function: \n";
    cout << "d numb: " << id->numb << endl; //<- since we use id which is pointer the assignment now -> instead of .

    // pointer id:
    cout << "pointer id points to: " << id << endl;
    cout << "pointer id address: " << &id << endl;
    cout << "end of run" << endl;

    return 0;
}
```
The main differences between SOURCE CODE 5 and 6 are the simplification of ommiting pointer a re-assignment and checking if content is inside.
However, the most important changes is this part:
```c++
int main() {
    Derived* id = new Derived(); //initiate id as Derived pointer type object

    Print_out(id); // <- pass id into Print_out function.
    
    cout << "\nPrinted from main function: \n";
    cout << "d numb: " << id->numb << endl;
```
Here we use `new Derived()` for assignment for pointer `id`. Also as `id` is a pointer to access data in Derived we CAN'T use dot (`.`) operator, instead it uses `->` operator.

Now the question who supposedly resopnsible for cleaning the pointer content becomes essential in SOURCE CODE 6 above.
In SOURCE CODE 6 above I gave example that clearing on called function still works when the function returns nothing (void).
As seen this is working in the result of the run:
```c++
/* RESULT SOURCE CODE 6:
Printed from function Print_out:
numb value in Derived: 12
the position: Derived class
pointer a points to: 0x27d3de82800
pointer a address: 0x97c81ffa40

Printed from main function:
d numb: -17891602
pointer id points to: 0x27d3de82800
pointer id address: 0x97c81ffaa0
end of run
 */
```
As seen here when function Print_out(Base* a) is done it ended with `delete a;` command which cleared the content of the HEAP memory pointed by `pointer a` and `pointer id` as the `d numb` value returns not and integer value intended. Meaning the object type Derived was already deleted from the HEAP memory.

So is this means it is the responsibility of the called function to delete the content of the HEAP memory once the process is done as long as it returns void? Well NOT REALLY, since this will rising another problem. 
Our example was a small chunk of code, imagine a complex code which a lot of different programmer wrote the sections. 
When one programmer wrote Print_out(Base* a) function and another wrote main() function this scenarion in SOURCE CODE 7 could occurs:

### SOURCE CODE 7
```c++
void Print_out(Base* a) {// <- use pointer Base type as parameter
    a->Incr();
    cout << "Printed from function Print_out: \n";
    a->Print_num();
    
    a->Print(); // <- because using parameter we use -> to access class member function

    // print the a inners of a pointer
    cout << "pointer a points to: " << a << endl;
    cout << "pointer a address: " << &a << endl;
    delete a;
}

int main() {
    Derived* id = new Derived(); //initiate id as Derived pointer type object

    Print_out(id); // <- pass id into Print_out function.
    
    cout << "\nPrinted from main function: \n";
    cout << "d numb: " << id->numb << endl;

    // pointer id:
    cout << "pointer id points to: " << id << endl;
    cout << "pointer id address: " << &id << endl;
    // delete the HEAP content of id:
    delete id;
    cout << "end of run" << endl;

    return 0;
}
```
I only put the part which involving Print_out(Base* a) function and main() function.
The problem here is the programmer of the main() function also thinks he must cleared the pointer id content in HEAP memory.
Thus, he execute the `delete id;` command and this lead to ERROR since it tried to delete a content that was already being deleted.

WARNING: There are no default method to check if a pointer (content) has been deleted or not!!

This might not be in the Guidelines but in my opinion the best method is designate the responsibility to clear the content of pointer to the function that called Print_out(Base* a) function.
In other word, in this case the responsibility to delete pointer content falls to the main() function. 
The main reason is to avoid error like what happen in SOURCE CODE 7 above!

The other reason is more important: as seen in both SOURCE CODE 5 and 6 above pointer can either points locations (addresses) in STACK and HEAP. 
However, on which case the pointer points to an address in STACK memory like in SOURCE CODE 5 above, the method in SOURCE CODE 6 will be problematic as seen in SOURCE CODE 8.

### SOURCE CODE 8
```c++
void Print_out(Base* a) {// <- use pointer Base type as parameter
    a->Incr();
    cout << "Printed from function Print_out: \n";
    a->Print_num();
    
    a->Print(); // <- because using parameter we use -> to access class member function

    // print the a inners of a pointer
    cout << "pointer a points to: " << a << endl;
    cout << "pointer a address: " << &a << endl;
    delete a;
}

int main() {
    Derived d;
    Derived* id = &d; //initiate id as Derived pointer type object

    Print_out(id); // <- pass id into Print_out function.
    // delete id;
    cout << "\nPrinted from main function: \n";
    cout << "d numb: " << d.numb << endl;

    // pointer id:
    cout << "pointer address: " << id << endl;
    if (id) {
        cout << "content inside"<< endl;
    } else { cout << "content empty" << endl;}

    return 0;
}
```
The code in SOURCE CODE 8 will invoke ERROR as mentioned in the explanation in SOURCE CODE 5: you can't delete content in STACK which pointed by pointer.

Thus it make sense to put the responsibility to delete pointer content to main() function since the programmer knows best which memory the pointer created points to (STACK or HEAP) and take appropriate action afterwards. 

Here is the example on the implementation:
### SOURCE CODE 9
```c++
void Print_out(Base* a) {// <- use pointer Base type as parameter
    a->Incr();
    cout << "Printed from function Print_out: \n";
    a->Print_num();
    
    a->Print(); // <- because using parameter we use -> to access class member function

    // print the a inners of a pointer
    cout << "pointer a points to: " << a << endl;
    cout << "pointer a address: " << &a << endl;
}

int main() {
    Derived* id = new Derived(); //initiate id as Derived pointer type object

    Print_out(id); // <- pass id into Print_out function.
    
    cout << "\nPrinted from main function: \n";
    cout << "d numb: " << id->numb << endl;

    // pointer id:
    cout << "pointer id points to: " << id << endl;
    cout << "pointer id address: " << &id << endl;
    // delete the HEAP content of id:
    delete id;
    cout << "end of run" << endl;

    return 0;
}
```
In SOURCE CODE 9 the programmer assign pointer id to Derived type object in HEAP memory as the `new` keyword used here.
Thus the main() function then take the appropriate action of deleting the content of pointer id which also delete content of pointer a.

Thus, this run with no ERROR:
```c++
/* RESULT SOURCE CODE 9:
Printed from function Print_out: 
numb value in Derived: 12
the position: Derived class
pointer a points to: 0x2be35f12800
pointer a address: 0xe8b67ffc40

Printed from main function:
d numb: 12
pointer id points to: 0x2be35f12800
pointer id address: 0xe8b67ffcb0
end of run
 */
```

## Dangling Pointers
Another aspect of the danger when it comes to Dynamic Memory is the opposite of MEMORY LEAK.
It is called Dangling Pointers which can result:
* Accessing deleted pointer raises Runtime Error.
* Results in data corruption and crashes or in our cases HALT.

This is not always consistent for every runtime. 
Maybe exception is not being catched or even detected but one thing for sure it will produce BUG.
Here one demo:
### SOURCE CODE 10:
```c++
/* 
This is to demonstratrate simple dangling pointer case
 */
int main() {
    int* p = new int(10); //declare int pointer p and define it in HEAP as int 10
    delete p; // <- delete the content of address target of pointer p
    cout << "the pointer address: " << &p << '\n';
    cout << "the pointer target: " << p << '\n';
    cout << "the content of target: " << *p << endl;
    return 0;
}

/*RESULT:
Test the pointer p:
initial p target: 0x20975212800
initial content of target: 10

after delete p command:
the pointer address: 0x8549dff7a0
the pointer target: 0x20975212800
the content of target: 1965115600
*/ 
```
When I run this code on Windows Visual Studio Code I DON'T get RUNTIME ERROR. 
Instead the RESULT of the program run is INVALID. 
This is the example of CORRUPTED DATA in the program run. 

The main point here is after the `delete p;` command the content of the address pointer by the pointer p is deleted. Thus that address will have empty content.
This is what it is called DANGLING POINTER: pointer that points to an address with empty content. 

## Bad Practice Using Dynamic Memory and Pointer
Here is another risk when using dynamic pointer. This is related to the C++ Core Guidelines:

* [F42](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md#f42-return-a-t-to-indicate-a-position-only) : Return a `T*` to indicate a position (only)
* [F43](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md#f43-never-directly-or-indirectly-return-a-pointer-or-a-reference-to-a-local-object) : Never (directly or indirectly) return a pointer or a reference to a local object.

Now I need to define what is local object is. When we assign a pointer a value inside a function and the return that pointer then it means we return a pointer that points to local object. The local object is the assigned object inside the function.

Remember, when we return the pointer meaning the function is finished and then it will be cleared. Meaning the object assigned to the returned pointer also cleared. Thus the pointer will be a dangling pointer (points to empty object).

Let's put this into practical example:
### SOURCE CODE 11
```c++
int* WorstFunctionEver() {
    int* f = new int(5);
    return f;
}

void Set7(int* p) {
    *p = 7;
}
/* 
test using main function
 */
int main() {
    int* p = WorstFunctionEver();
    cout << "\ntest pointer p:\n";
    cout << "value of p: " << *p << '\n';
    cout << "target of p: " << p << '\n';
    cout << "address of p: " << &p << endl;

    Set7(p);
    cout << "\ntest reinstate p:\n";
    cout << "value of p: " << *p << '\n';
    cout << "target of p: " << p << '\n';
    cout << "address of p: " << &p << endl;

    int* t = WorstFunctionEver();
    cout << "\ntest pointer t:\n";
    cout << "value of t: " << *t << '\n';
    cout << "target of t: " << t << '\n';
    cout << "address of t: " << &t << endl;
    delete p;
    delete t;
    return 0;
}
```
The WorstFunctionEver() should be unuseable but in reality it works just fine. 
Despite its direct violation of returning pointer which assigned to local object in a function that is about to be deleted.

However, the Guideline F43 is clearly implemented in the next code:
### SOURCE CODE 12
```c++
int* Create8() {
    int e = 8;
    return &e;
}

void Set7(int* p) {
    *p = 7;
}
/* 
test using main function
 */
int main() {
    int* p = Create8();
    cout << "\ntest pointer p:\n";
    cout << "value of p: " << *p << '\n';
    cout << "target of p: " << p << '\n';
    cout << "address of p: " << &p << endl;
    
    Set7(p);
    cout << "\ntest reinstate p:\n";
    cout << "value of p: " << *p << '\n';
    cout << "target of p: " << p << '\n';
    cout << "address of p: " << &p << endl;

    int* t = Create8();
    cout << "\ntest pointer t:\n";
    cout << "value of t: " << *t << '\n';
    cout << "target of t: " << t << '\n';
    cout << "address of t: " << &t << endl;
    delete p;
    delete t;
    return 0;
}
```
When source code 12 is compiled it will invoke WARNING: address of stack memory associated with local variable 'e' returned [-Wreturn-stack-address].

When the code is run the result is a BUG:
```
test pointer p:
value of p: 0
target of p: 0x1ec5dff704
address of p: 0x1ec5dff740

test reinstate p:
value of p: 0
target of p: 0x1ec5dff704
address of p: 0x1ec5dff740

test pointer t:
value of t: 0
target of t: 0x1ec5dff704
address of t: 0x1ec5dff738
```
All the values are 0 for pointer p and t which is WRONG. 
Plus the WARNING in the compile time it means this example gives the proof of BAD PRACTICE.