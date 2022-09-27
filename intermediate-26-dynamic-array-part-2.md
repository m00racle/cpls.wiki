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
