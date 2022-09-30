# Dynamic Array Part 2
In the previous wiki: Dynamic Array Part 1, we learn what the Dynamic Array is used for and how to construct then use it. 
Although, this method is not the most commonly used by the programmer it still useful to learn at least to know better about pointers.

Now, another part is how to create function that intended to return DYNAMIC ARRAYS. 
Then we will make the most difficult kind of array in programming, MULTI-DIMENSIONAL ARRAY.

## Function that Returns Dynamic Array
Here are some things you need to know when making a function that returns DYNAMIC ARRAY:
* Always remember the principles of pointers
* You only need to return a POINTER or address of the new entity
* According to the Guidelines :
* [F42](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md#f42-return-a-t-to-indicate-a-position-only) : Return a `T*` to indicate a position (only)
* [F43](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md#f43-never-directly-or-indirectly-return-a-pointer-or-a-reference-to-a-local-object) : Never (directly or indirectly) return a pointer or a reference to a local object.

The basic syntax will looks like this:
```c++
int* F() {
    int* p;
    return p;
}
```

### SOURCE CODE 1
```c++
int* CountToTen() {
    int* p; // <- declaring a pointer (permisible for pointer)
    p = new int[10]; //<- define it was empty pointer with 10 arrays
    cout << "input the numbers (1 to 10):\n";
    for(int i = 0; i < 10; i++){
        cout << "input index " << i << " value: " << i + 1 << '\n';
        p[i] = i + 1;
    }
    // REMEMBER: don't delete[] p yet! 
    // return it since it is still needed by main() function.
    return p;
}

int main() {
    // calling the Count to ten function
    int* ten = CountToTen(); //<- make sure the return type is correct (int*)
    cout << "\ntesting the output: \n";
    for (int k=0; k<10; k++){
        cout << "index " << k << " : " << ten[k] << endl;
    }
    // remember to delete the array referenced by pointer
    delete[] ten;
    // since p and ten address the same array then no delete[] p needed in the CountToTen()
    // this is why cleaning up is the responsibility of the caller function after they finish 
    // using it.
    return 0;
}
/* RESULT:
input the numbers (1 to 10):
input index 0 value: 1
input index 1 value: 2
input index 2 value: 3
input index 3 value: 4
input index 4 value: 5
input index 5 value: 6
input index 6 value: 7
input index 7 value: 8
input index 8 value: 9
input index 9 value: 10

testing the output:
index 0 : 1
index 1 : 2
index 2 : 3
index 3 : 4
index 4 : 5
index 5 : 6
index 6 : 7
index 7 : 8
index 8 : 9
index 9 : 10
 */
```
All steps and things worth notice already written in the SOURCE CODE comments. 
I just want to emphasis the responsibilities on cleaning up pointers' dynamic memories lays to the last function that used the dynamic memory. 
In this case that function in main() function.

## Multi-Dimensional Dynamic Arrays
This time we will up the level a bit.
Multidimensional array is useful tool to learn.
Most likely this will be useful to model a matrix.
Here are some characteristics:
* It model array inside an array to represent inner dimension(s)
* Created by a pointer to either pointers or an array (as inner array)

example:
```c++
int** p1 = new int*[5];
int* p2[4]
```
NOTE: int** means declaring pointer that points TO ANOTHER POINTER which points to an integer.

Seems complicated, let's get into practical example then:
### SOURCE CODE 2
```c++
int main() {
/* 
Parameter: none

Creating and testing (run) multi dimensional array

return int
 */    
    int* p1[5]; //<- this is not instantiated with NEW
    int** p2; 
    p2 = new int* [5];
    int p3[5][4];
    int numb = 5;
    
    for (int i = 0; i < 5; i++) {
        p1[i] = &numb; //<- this making p1[i] points to address in STACK
        p1[i] = new int(i); //<- even when p1[1] is filled with new it still address in STACK
        p2[i] = new int(i * 5); //<- p2 from the beginning always using new -> STACK must delete later
        for (int j = 0; j < 4; j++){
            p3[i][j] = i + j;
        }
    }

    cout << "test multi dimensional array: \n";
    cout << "p1 array 1st element: " << *p1[1] << endl;
    cout << "p2 array 1st element: " << *p2[1] << endl;
    cout << "p3 array 1st element: " << p3[1] << endl;
    //delete[] p1; //<- since p1 is not allocated using new it can't be deleted!
    //but the content of the p1 array is in HEAP;
    for (int i=0; i<5; i++){
        cout << "deleting p1's element no." << i << '\n';
        delete p1[i]; //<- IT NEEDS TO BE DELETED!
    }

    // now this is safer delete since I delete all HEAPs int(s) in p2
    for (int i=0; i < 5; i++) {
        delete[] p2[i];
    }
    // after that delete the array pointed by p2:
    delete[] p2; //<- since p2 points to address in STACK it must be delete[]
    // NOTE: I can just delete[] p2 and the whole HEAPs of int inside will be also deleted!
    // here is the example: since p2 array has been deleted we can assign it a new one:

    p2 = new int* [4]; //<- this time p2 will point to STACK address of 3 ints
    for (int k=0; k<3 ; k++) {
        // CAUTION: I prepare array of size 4 ints but only fill 3:
        p2[k] = new int(k + 3);
    }

    cout << "p2 reassigned 3rd element: " << *p2[2] << endl; //<- call for index 2 since the 4th element is NULL
    // if we call p[3] it will invoke SEGMENTATION ERROR EXCEPTION.

    // then we delete the p2 again:
    delete[] p2;


    return 0;
}
/* RESULT:
test multi dimensional array: 
p1 array 1st element: 1
p2 array 1st element: 5
p3 array 1st element: 0x8150bff750
deleting p1's element no.0
deleting p1's element no.1
deleting p1's element no.2
deleting p1's element no.3
deleting p1's element no.4
p2 reassigned 3rd element: 5
 */
```
Actually multi dimensional array is not the main point here. It can be build both by using pointer in the HEAP and references in STACK. All you need to know already presented in SOURCE CODE 2 above.