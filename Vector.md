# Vector
Vectors are sequence containers representing arrays that can change in size. This is the main difference from vector to array.
Just like array, vectors use contiguous storage locations for their elements. However, in order to grow its size arrayu to be reallocated when new elements are inserted. Meaning making new array with larger size the put the existing array add with the new inserted element. This is an expansive taks in terms of processing time.
Therefore, vectors do not reallocate each time an element is added to the container.
Instead, vector containers may allocate some extra storage to accomodate for possible growth, and thus the container may have an actual capacity greater than the storage strictly needed to contain its elements(i.e. its size). 

## Construct Vector
Intitializing its contents depending on the constructor version used. There are two version of constructor based on the compiler version. The C++ 98 has:
1. empty container constructor (default constructor)
1. fill constructor, which is a container with `n` elements. Each element is a copy of `val`
1. range constructor, which construct a container with as many elements as the range [first, last), with each element from its `corresponding element in that range` in the same order. Thus this need another container which already has element to be used as reference.
1. copy constructor which a copy of each in the elements in `x` (collection) in the same order.

Then for C++ 11 they add two more constructors:
1. move constructor (and moving with allocator) which acquires the elements of other container (`x`) but move them making `x` still valid container but with no elements inside it.
1. initializer list constructor, which manke a container with a copy of each of the elements in `il` in the same order.

Here is example:
```c++
#include <iostream>
#include <string>
#include <vector>
using namespace std;

int main() {
    vector<int> first; // <- empty vector designated for ints
    vector<int> second (4,100); // <- four ints with value 100 each fill constructor
    vector<int> third (second.begin(), second.end()); // <- iterate through second, range constructor
    vector<int> fourth (third); //<- copy the third vector, copy constructor.

    // the iterator constructor can also be used to construct from arrays:
    int arrInts[] = {17,19,23};
    vector<int> fifth (arrInts, arrInts + sizeof(arrInts) / sizeof(int));
    // now why it is needed to be divided with sizeof(int) ?
    cout << "the size of array: " << sizeof(arrInts) << endl;
    cout << "the size of int: " << sizeof(int) << endl;
    cout<< "the size of fifth: " << fifth.size() << endl;
    // iterator
    cout << "the content of third: ";
    for (vector<int>::iterator it = third.begin(); it != third.end(); it++) {
        // iterator can't be cout
        // the value of the iterator can be printed using dereference operator *
        cout << *it << " ";
    }

    cout << endl;

    for (int& i : third) {
        cout << &i << " ";
        cout << i << " ";
    }
    cout << endl;
    return 0;
}

/* output:
 $ ./main.exe 
the size of array: 12
the size of int: 4
the size of fifth: 3
the content of third: 100 100 100 100
0x1f835392760 100 0x1f835392764 100 0x1f835392768 100 0x1f83539276c 100 
 */
```
Note: Be careful when using iterator as reference to copy. In the array sizeof it is a bit complicated. The size is the number of element * the size memory takes or 1 int (4 bytes) that is why for an array with 3 integers as elements have size of 12 instead of 3. This is because the size of array is the number of element (3) times the size of one int (4) = 12.

## The Perk of Vector Iteration
There are many method on how to iterate through the vector's element. According to the [cpp reference on vector constructor](https://cplusplus.com/reference/vector/vector/vector/), the use iterator type of a method class:
```c++
for (vector<int>::iterator it = third.begin(); it != third.end(); it++) {
        // iterator can't be cout
        // the value of the iterator can be printed using dereference operator *
        cout << *it << " ";
    }
```

This for loop using the traditional (begin; condition; increment) parameters. Inside we use variable type iterator `it` as iteration pointer. NOTE that `it` is a pointer. Therefore, `it` can be placed in the beginning of `third` vector. Then as long as it has not reach the end of the address of the `third` vector, `it` will be incremented one place in the pointer.

Since `it` is a pointer to print out the value in the address we need to use `*` or dereference operator in `cout << *it << " "` part of the code.

But there is also another format of for loop which can directly refer to a Container type of object to be iterated according to the element type.
```c++
for (int& i : third) {
        cout << &i << " ";
        cout << i << " ";
    }
```
Since the second for loop type is simpler it is more popular to use. However, there is one thing that must be noted when using this type of iterator. When using for loop iterator there are two type argument there are argument with reference operator `int& i` and the other is using value type argument `int i`. Thus the for loop above will become like this:
```c++
for (int i : third) {
        cout << &i << " ";
        cout << i << " ";
    }
```
However, when both for loop iterators are run the result will be different:
```c++
0x227db1b2760 100 0x227db1b2764 100 0x227db1b2768 100 0x227db1b276c 100
0x2fc6dffc34 100 0x2fc6dffc34 100 0x2fc6dffc34 100 0x2fc6dffc34 100
```
As we know third vector consist of four ints with value all 100. But the address of those ints are different. The result above on the top is for loop with argument type with reference operator `int& i : third` and the bottom is the argument is just `int i : third`.

The top result have address that changing for each value of 100, while the bottom the address pointers are constant. The top address pointers are separated exactly 4 bytes apart which consistent with the size of one int value. Thus, I am confident to suggest that this is the address pointer which each value of 100 in the third vector is located in memory.

Meanwhile, in the bottom result I can say which address the pointer referred to in this case.

Thus it will be a best practice when using for loop iterator to use the pointer variable as referenced operator `int& i : third` to ensure we can access the pointer for each value.

## Passing Vector as Function Argument
As vector is also a data type then it can be used as argument to fill the function parameter. However, just like any other data type in C++ there are two ways to put vector as argument:
1. argument as copy of the original vector
1. argument as reference to original vector

In this part I will show the difference and the effect of each choice to the original vector. First we need to see this code:
```c++
#include <iostream>
#include <string>
#include <vector>
using namespace std;

void print_copy(vector<int> feed) {
    feed.push_back(200);
    cout << "print copy: ";
    for (int& i : feed) {
        cout << &i << " ";
        cout << i << " ";
    }
    cout << "\n";
}

void print_mod(vector<int>& feed) {
    feed.push_back(300);
    cout << "print mod: ";
    for (int& i : feed) {
        cout << &i << " ";
        cout << i << " ";
    }
    cout << "\n";
}

int main() {
    vector<int> first; // <- empty vector designated for ints
    vector<int> second (4,100); // <- four ints with value 100 each fill constructor
    vector<int> third (second.begin(), second.end()); // <- iterate through second, range constructor
    vector<int> fourth (third); //<- copy the third vector, copy constructor.

    // the iterator constructor can also be used to construct from arrays:
    int arrInts[] = {17,19,23};
    vector<int> fifth (arrInts, arrInts + sizeof(arrInts) / sizeof(int));
    
    // iterator
    cout << "the content of third: " << "\n";

    print_copy(third);
    cout << "after print copy: ";
    for (int& i : third) {
        cout << &i << " ";
        cout << i << " ";
    }
    
    cout << "\n";

    print_mod(third);
    cout << "after print_mod: ";
    for (int& i : third) {
        cout << &i << " ";
        cout << i << " ";
    }

    cout << "\n";

    return 0;
}

/* output:
$ ./main.exe 
the content of third:
print copy: 0x2df8b0f2810 100 0x2df8b0f2814 100 0x2df8b0f2818 100 0x2df8b0f281c 100 0x2df8b0f2820 200      
after print copy: 0x2df8b0f2760 100 0x2df8b0f2764 100 0x2df8b0f2768 100 0x2df8b0f276c 100
print mod: 0x2df8b0f27f0 100 0x2df8b0f27f4 100 0x2df8b0f27f8 100 0x2df8b0f27fc 100 0x2df8b0f2800 300      
after print_mod: 0x2df8b0f27f0 100 0x2df8b0f27f4 100 0x2df8b0f27f8 100 0x2df8b0f27fc 100 0x2df8b0f2800 300 
 */
```
Let's analyze the code first. I make two function the first one is `print_copy`:
```c++
void print_copy(vector<int> feed) {
    feed.push_back(200);
    cout << "print copy: ";
    for (int& i : feed) {
        cout << &i << " ";
        cout << i << " ";
    }
    cout << "\n";
}
```
When I call this function it will add element of int in the last of feed vector. If we use this function and pass third vector as argument, it will copy the third vector and put it as feed vector. Thus whatever we do to the feed vector in this function will not affect the original third vector as this result shown:
```c++
the content of third:
print copy: 0x2df8b0f2810 100 0x2df8b0f2814 100 0x2df8b0f2818 100 0x2df8b0f281c 100 0x2df8b0f2820 200      
after print copy: 0x2df8b0f2760 100 0x2df8b0f2764 100 0x2df8b0f2768 100 0x2df8b0f276c 100
```
The printed out from print copy and the original third vector after print copy have different addresses as pointers. Moreover, the print copy print out have additional element value 200 while the original third vector not.

The next function is `print_mod` which uses vector reference as parameter. Inside this function the feed vector will be modified by adding one element with value 300 in the back of the feed vector.

Since I pass thrid vector as argument to this function it will take the reference and NOT COPY of the third vector. Whatever we do to feed vector inside this function will affect the original third vector. Seen here in this result:
```c++
print mod: 0x2df8b0f27f0 100 0x2df8b0f27f4 100 0x2df8b0f27f8 100 0x2df8b0f27fc 100 0x2df8b0f2800 300      
after print_mod: 0x2df8b0f27f0 100 0x2df8b0f27f4 100 0x2df8b0f27f8 100 0x2df8b0f27fc 100 0x2df8b0f2800 300 
```
Both the print out from print mod and the original third vector shown in after print mod have additional element of 300 in the back of their vector. Moreoever, both print out have exactly the same addresses as pointers for each element. Meaning this is passing the third vector for argument as reference. 

NOTE: the addresses in all vectors both copy and referenced incremented by 4 bytes signifies that int size per object takes 4 bytes in memory size.