# Dynamic Array part 1

Similar with dynamic memory, Dynamic array is something that is created in RUNTIME. 
Meaning this is can be used to create custom array size depending on user inputs.
Heare are some characteristics:

* Array that is created at RUNTIME
* Rarely used by pros
* created by using a pointer and []
* Like any Array the size defined CANNOT be changed:
`double* p = new int[size]`
* use `delete[]` syntax to release memeory

## Introduction
Here is demo on DYNAMIC ARRAY declaration:
### SOURCE CODE 1:
```c++
#include <iostream>
#include <string>

using std::cout; using std::endl; using std::string; using std::cin;

int main() {
    int* p1 = new int[5]; // <- this creates new dynamic array with size of 5 int(s)
    // int* p2 = new int[]{1,2,3}; this declaration is not allowed!
    int* p2 = new int[6]; //<- just stick to this type of dynamic array declaration

    // compare it to the non dynamic array declaration and definition:'
    int a[] {1,2,3}; // <- this is allowed since it will fixed by the stack as array size 3 ints
    int b[4]; //<- this declaration put the stack array with empty member but with size 4 ints

    // always remember to clean up:
    // delete p1; WRONG: 'delete' applied to a pointer that was allocated with 'new[]'; did you mean 'delete[]'? [-Wmismatched-new-delete]
    delete[] p1;
    delete[] p2;
    cout << "end of run" << endl;
    return 0;
}
```

Okay let's begin with the most obvious:
```c++
int* p2 = new int[]{1,2,3}; //<- this declaration is not allowed!
```
This declaration will be immediately flagged by the linter as error. 
I think this is because the DYNAMIC POINTER is used to handle something in the RUNTIME. Thus defining the content immediately is prohibited?
However, we can define the content using written code but the process of inserting those content must be done in RUNTIME, as we'll see in the next section.

The next thing that often counts for many syntax error is:
```c++
    delete[] p1;
    delete[] p2;
```
When we create DYNAMIC ARRAY the pointer release must include `[]`. 
This is often forgotten since we might forget which pointer assigns array and which assigns dynamic memory.
This begs question, what will happen if we assign pointer that previously have dynamic memory to point into dyanmic array?

## User Defined Array Size
As mentioned above the main advantage of having Dynamic Array is allowing the user to determine the size of the array.
Moreover, they can decide for themselves the content of the array is.
Here is one example:
### SOURCE CODE 2
```c++
int main() {
    int arraySize, inputNumber;
    // begin by asking the user their intended array size:
    cout << "Define array size: ";
    cin >> arraySize;

    // create Dynamic Array as user's size intended:
    int* p = new int[arraySize];

    // ask user to input their numbers into the array:
    for (int i = 0; i < arraySize; i++)
    {
        switch (i)
        {
        case 0:
            cout << "Enter 1st number: ";
            break;
        case 1:
            cout << "Enter 2nd number: ";
            break;
        case 2:
            cout << "Enter 3rd number: ";
            break;
        default:
            cout << "Enter " << i + 1 << "th number: ";
            break;
        }
        cin >> inputNumber;
        p[i] = inputNumber;
    }

    // test the Dynamic Array:
    cout << "\ntest dynamic array output: \n";
    for (int k=0; k < arraySize; k++)
    {
        switch (k)
        {
        case 0:
            cout << "1st number: " << p[k] << '\n';
            break;
        case 1:
            cout << "2nd number: " << p[k] << '\n';
            break;
        case 2:
            cout << "3rd number: " << p[k] << '\n';
            break;
        default:
            cout << k + 1 << "th number: " << p[k] << '\n';
            break;
        }
    }

    delete[] p;
    
    cout << "\nend of run" << endl;
    return 0;
}

/* RESULT:
Define array size: 5
Enter 1st number: 1
Enter 2nd number: 2
Enter 3rd number: 3
Enter 4th number: 4
Enter 5th number: 5

test dynamic array output:
1st number: 1
2nd number: 2
3rd number: 3
4th number: 4
5th number: 5

end of run
 */
```
A bit long code but the main point here is in the RUNTIME user can define their own Array Size.
Then they can define the content of the array by inputing numbers in it. 

All of these works are done in RUNTIME which is impossible to do using conventional array.

The main difference here is the ability for the users to define ARRAY SIZE which differentiate the DYNAMIC ARRAY from conventional array.
