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
