# Encapsulation
What is encapsulation?
According to [Wikipedia](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)) encapsulation refers to the bundling of data with the methods that operate on that data, or the restricting of direct access to some of an object's components.

In object-oriented programming language, and other related fields, encapsulation refers to one of two related but distinct notions, and sometiems to the combination thereof:
1. A language mechanism for restricting direct access to some of the object's componenets.
1. A language construct that facilities the bundling of data with the methods (or other functions) operating on that data.

Some points related to Encapsulation:
* Information hiding
* Make members (variables or functions) accessible ONLY as is NECESSARY
* Setup through accessors/mutators, aka *Getters* and *Setters*
* mostly will utilize the access specifiers (PRIVATE and PUBLIC) to specify which members accessible and not.

## Code Example
We begin with simple class example called Wallet. I need to remind you that in class unless it is specified as PUBLIC the other members are by default PRIVATE.

```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Wallet {
    private:
    // I add private to highlight this is private only
    // you don't have to do this 
        int _bills[3]; // array of int size 3 ints
        string _name; 
    // all private members name in this class begins with '_' 

    public:
        int Get_Bill() const {return _bills[0];}
        void Set_Bill(int v) {_bills[0]=v;}

        string* Get_Name() {
            return &_name;
            // be careful NOTE this function returns pointer
            // &_name means reference to address on _name value
        }
        
        void Set_Name(string s) {_name = s;}
};

int main() {
    // instantiate Wallet
    Wallet w;

    // Set Bill to add _bill data
    w.Set_Bill(5);

    // directly print out the the bill
    cout << "the bill data: " << w.Get_Bill() << endl;

    // Set the name 
    w.Set_Name("Fat");

    // now we print out the name
    cout << "name of the bill: " << *w.Get_Name() << endl;
    return 0;
}

/* RESULTS:
$ ./main.exe 
the bill data: 5     
name of the bill: Fat
 */
```
Some notable points:

1.  Encapsulation makes decided that _name and _bills can be modified but _bills can only be modified in the first element.
1. `Get_Name()` function returns pointer, this will be important later.
1. There is a inherit danger on returning pointer since it can be accessed from outside and this is dangerous

## The Danger of Returning Pointer
This part will focus on the `Get_Name()` function from the above class `Wallet`
```c++
    string* Get_Name() {
            return &_name;
            // be careful NOTE this function returns pointer
            // &_name means reference to address on _name value
        }
```
This function returns `string*` which means it returns the pointer of the value instead of value itself. That is why in order to access the value when called you need to use:
```c++
    cout << "name of the bill: " << *w.Get_Name() << endl;
```
The `*w.Get_Name()` means it told to go to the address of the referenced pointer and get the value stored inside it.
However, this method of returning pointer instead of the value has its own risk which contradict the main principle of Encapsulation which is the restriction of outside access. Here is one example.
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Wallet {
    private:
    // I add private to highlight this is private only
    // you don't have to do this 
        int _bills[3]; // array of int size 3 ints
        string _name; 
    // all private members name in this class begins with '_' 

    public:
        int Get_Bill() const {return _bills[0];}
        void Set_Bill(int v) {_bills[0]=v;}

        string* Get_Name() {
            return &_name;
            // be careful NOTE this function returns pointer
            // &_name means reference to address on _name value
        }
        
        void Set_Name(string s) {_name = s;}
};

int main() {
    // instantiate Wallet
    Wallet w;

    // Set Bill to add _bill data
    w.Set_Bill(5);

    // directly print out the the bill
    cout << "the bill data: " << w.Get_Bill() << endl;

    // Set the name 
    w.Set_Name("Fat");

    // now we print out the name
    cout << "name of the bill: " << *w.Get_Name() << endl;

    // Now this is why returning pointer instead of value can be dangerous
    string* n = w.Get_Name();
    // this means now I get the address where it stores the name (which now should be Fat)
    // but then I can also access the address to change the value
    *n = "Skinny";
    // now let' demonstrate what the content of _name in the Wallet class
    cout << "proof of altered name: " << *w.Get_Name() << endl;
    return 0;
}

/* RESULTS:
$ ./main.exe 
the bill data: 5
name of the bill: Fat        
proof of altered name: Skinny
 */
```
As you can see in this sequences:
```c++
     // Now this is why returning pointer instead of value can be dangerous
    string* n = w.Get_Name();
    // this means now I get the address where it stores the name (which now should be Fat)
    // but then I can also access the address to change the value
    *n = "Skinny";
    // now let' demonstrate what the content of _name in the Wallet class
    cout << "proof of altered name: " << *w.Get_Name() << endl;
```
I can change the value of `_name` value without using `Set_Name()` function. This is direct violation of the Encapsulation principle because we returns pointer which can be accessed and modified from the outside. 

On the other hand there are many cases that returning pointer is required. Thus prohibiting programmers to returns pointer from Getter function is non productive suggestion.

There are one solution that is already being implemented in the `Get_Bill()` function which is making the Getter function constant using the keyword `const`. 

<!-- TODO: implement the const to the Get_Name() function and write the wiki about it. -->