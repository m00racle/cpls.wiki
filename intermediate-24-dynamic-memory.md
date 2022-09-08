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

This is DANGEROUS since it means the process of the sytem stopped. The fact that no warning is pop up or compiler warnings open means this is a BUG. This is our first introduction on Dangling Pointer. 
More on DANGLING POINTER in the next section.

## D

In the next section I will have another CASE STUDY from previous Intermediate 23 Object Slicing which I use function to AVOID object slicing. 
This function required to pass argument of type Base pointer. Thus it has risk on two incident of reference and memory leak.

## Case Study: Function with Dynamic Memory
