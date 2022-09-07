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

## Example of Memory Leak
