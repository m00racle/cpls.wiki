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

<!-- : implement the const to the Get_Name() function and write the wiki about it. -->
## Solution for Returning Pointer
In order to still enable returning pointers but still preserving the principles of Encapsulation we need to use another keyword `const`. It is a bit confusing still since it is normal to assume that `const` will make the address of the pointer constant. In reality this is a bit different, even as `const` is placed in front of the function that returns pointer, it will make the value inside the address constant not the address itself.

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

        const string* Get_Name() { //<- by adding const it will force the value must be const when called...
            // ...into a variable.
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

    // this is what happen when we try to put string* into a variable *n:
    const string* n = w.Get_Name(); //<- this line of code now will be marked as error unless you add const
    // only after adding const the string* is able to put the pointer to *n 
    // this will make the value inside pointer n can't be changed from outside.
    
    // *n = "Skinny"; <- now this line of code will be ERROR since *n is const
    // now let' demonstrate what the content of _name in the Wallet class
    cout << "proof of altered name: " << *w.Get_Name() << endl;
    return 0;
}

/* RESULTS:
$ ./main
the bill data: 5
name of the bill: Fat     
proof of altered name: Fat
 */
```
The main focus on the source code above which is the solution is the:
```c++
    const string* Get_Name() { //<- by adding const it will force the value must be const when called...
            // ...into a variable.
            return &_name;
            // be careful NOTE this function returns pointer
            // &_name means reference to address on _name value
        }
```
REMEMBER: add the const before the string* because it is the value of the string* is the one to be kept constant. 

This is different with :
```c++
    int Get_Bill() const {return _bills[0];}
```
In this function to return the _bills variable's value is the one to kept constant NOT the address of the pointer to an int.

This hassle on positioning the const is somewhat annoying but a best practice since it will allows more deeper caution on how to define what is const and what is not.

So what is the main consequence of putting `const` in front of the Get_Name function? Well any variable which want to store the pointer (and thus have the ability to alter the content of the address) MUST also declared as `const`:
```c++
     const string* n = w.Get_Name();
```
This will ensure the content of the value inside the pointer returned by Get_Name() function will remain constant.

## Constructor
Another part that is essential with the concept of Encapsulation is Constructor. Basically this meant that while instantiating a class the programmer need to pass arguments needed. For instance, let say when creating a new Wallet you need to specify who owns the wallet.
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
        // creating constructor
        Wallet(string name, int init_bill = 0) {
            _name = name;
            _bills[0] = init_bill;
        }
        int Get_Bill() const {return _bills[0];}
        void Set_Bill(int v) {_bills[0]=v;}

        const string* Get_Name() { //<- by adding const it will force the value must be const when called...
            // ...into a variable.
            return &_name;
            // be careful NOTE this function returns pointer
            // &_name means reference to address on _name value
        }
        
        void Set_Name(string s) {_name = s;}
};

int main() {
    // instantiate Wallet
    Wallet w("Skinny"); //<- now that we have constructor we must pass argument string name.

    // directly print out the the bill
    cout << "the bill data: " << w.Get_Bill() << endl;

    // Set Bill to add _bill data
    w.Set_Bill(5);

    // directly print out the the bill
    cout << "the updated bill data: " << w.Get_Bill() << endl;

    // now we print out the name
    cout << "name of the bill: " << *w.Get_Name() << endl;

    // Set the name 
    w.Set_Name("Fat");

    // Now this is why returning pointer instead of value can be dangerous
    const string* n = w.Get_Name(); //<- this line of code now will be marked as error unless you add const
    
    cout << "proof of altered name: " << *n << endl;
    return 0;
}

/* RESULTS:
$ ./main
the bill data: 0
the updated bill data: 5  
name of the bill: Skinny  
proof of altered name: Fat
 */
```
We already learn about constructor but here we emphasis it again to show how to control access to variables which are private. 

Additional in this case is the introduction of default parameter argument. In this case besides name of the owner of the wallet we want to set its initial bill:
```c++
    Wallet(string name, int init_bill = 0) {
            _name = name;
            _bills[0] = init_bill;
        }
```
In our case the owner of the Wallet does not have any bill yet thus we don't need to pass the argument when instantiating the class:
```c++
    Wallet w("Skinny");
```
I only pass the name of the owner's (Skinny) when creating the instantiation of the class and his initial bill then set to = 0.

If the owner is already have bill when instantiated to the Wallet they can pass the argument like this:
```c++
    Wallet w("Skinny", 3);
```
When we do this the result will be:
```c++
/* RESULTS:
$ ./main
the bill data: 3
the updated bill data: 5  
name of the bill: Skinny  
proof of altered name: Fat
 */
```

## Preventing Variable To be Changed once Constructed
Imagine if the business owner changed it's policy that the owner of the wallet must be fixed. Meaning it can't be transferred to another individual. If the user want to transfer their bills he/she need to create another Wallet. 

To do this we can just eliminate the Set_Name() function. Thus, it will prevent the _name variable to be changed by the user. 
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
        // creating constructor
        Wallet(string name, int init_bill = 0) {
            _name = name;
            _bills[0] = init_bill;
        }
        int Get_Bill() const {return _bills[0];}
        void Set_Bill(int v) {_bills[0]=v;}

        const string* Get_Name() { //<- by adding const it will force the value must be const when called...
            // ...into a variable.
            return &_name;
            // be careful NOTE this function returns pointer
            // &_name means reference to address on _name value
        }
        
        // void Set_Name(string s) {_name = s;} <- prevent the user to change the _name variable
};

int main() {
    // instantiate Wallet
    Wallet w("Skinny"); //<- now that we have constructor we must pass argument string name.

    // directly print out the the bill
    cout << "the bill data: " << w.Get_Bill() << endl;

    // Set Bill to add _bill data
    w.Set_Bill(5);

    // directly print out the the bill
    cout << "the updated bill data: " << w.Get_Bill() << endl;

    // now we print out the name
    cout << "name of the bill: " << *w.Get_Name() << endl;

    // Set the name 
    // w.Set_Name("Fat"); <- this will invoke Error since Set_Name is already deleted.

    // Now this is why returning pointer instead of value can be dangerous
    const string* n = w.Get_Name(); //<- this line of code now will be marked as error unless you add const
    
    cout << "variable name from n : " << *n << endl;
    return 0;
}

/* RESULTS:
$ ./main
the bill data: 0
the updated bill data: 5     
name of the bill: Skinny     
variable name from n : Skinny
 */
```
By eliminatin (commented out) `void Set_Name(string s)` function we prevent the user to change the owner's name of the Wallet. Thus the result of the name of the bill and variable name from n will remain the same. 

This is the usefullness of Encapsulation. Separation of concern is the main tag line of Encapsulation principle.

## Another Use of Encapsulation (Altering Class Member code)
The separation of concern matter most when there is alteration of class member code. It can be because of code improvement or change in business logic. 

In our case we can see that the use of array of int as variable type for bills is not used at all. We basically only pass the total bill to the call `Get_Bill()` function. Meaning the use of Array is waste of memory. We can improve this. 

If we don't use encapsulation in this case, we must change the code in `main()` function that want to alter the _bills since it must use:
```c++
    w._bills[0] = 5;
```
instead it uses :
```c++
    w.Set_Bill(5);
```
by the use of encapsulation it is up to the class member how to process the argument (int 5) so that it can be suitable to the type int array. By the same logic when there are changed to the code for improvement we only need to change the class memeber and not any outside code from the class:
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
        int _bill; // <- we change this to int
        string _name; 
    // all private members name in this class begins with '_' 

    public:
        // creating constructor
        Wallet(string name, int init_bill = 0) {
            _name = name;
            _bill = init_bill; // <- we change this to int _bill
        }
        int Get_Bill() const {return _bill;} //<- we change this to int _bill
        void Set_Bill(int v) {_bill=v;} //<- we change this to int _bill

        const string* Get_Name() { //<- by adding const it will force the value must be const when called...
            // ...into a variable.
            return &_name;
            // be careful NOTE this function returns pointer
            // &_name means reference to address on _name value
        }
        
        // void Set_Name(string s) {_name = s;} <- prevent the user to change the _name variable
};

int main() {
    // instantiate Wallet
    Wallet w("Skinny"); //<- now that we have constructor we must pass argument string name.

    // directly print out the the bill
    cout << "the bill data: " << w.Get_Bill() << endl;

    // Set Bill to add _bill data
    w.Set_Bill(5);

    // directly print out the the bill
    cout << "the updated bill data: " << w.Get_Bill() << endl;

    // now we print out the name
    cout << "name of the bill: " << *w.Get_Name() << endl;

    // Set the name 
    // w.Set_Name("Fat"); <- this will invoke Error since Set_Name is already deleted.

    // Now this is why returning pointer instead of value can be dangerous
    const string* n = w.Get_Name(); //<- this line of code now will be marked as error unless you add const
    
    cout << "variable name from n : " << *n << endl;
    return 0;
}

/* RESULTS:
$ ./main
the bill data: 0
the updated bill data: 5     
name of the bill: Skinny     
variable name from n : Skinny
 */
```
All we change in the last source code are located within Wallet class and NO other part of the code is changed:
```c++
class Wallet {
    private:
    // I add private to highlight this is private only
    // you don't have to do this 
        int _bill; // <- we change this to int
        string _name; 
    // all private members name in this class begins with '_' 

    public:
        // creating constructor
        Wallet(string name, int init_bill = 0) {
            _name = name;
            _bill = init_bill; // <- we change this to int _bill
        }
        int Get_Bill() const {return _bill;} //<- we change this to int _bill
        void Set_Bill(int v) {_bill=v;} //<- we change this to int _bill

        const string* Get_Name() { //<- by adding const it will force the value must be const when called...
            // ...into a variable.
            return &_name;
            // be careful NOTE this function returns pointer
            // &_name means reference to address on _name value
        }
        
        // void Set_Name(string s) {_name = s;} <- prevent the user to change the _name variable
};
```

## Summary and Guidelines
Why would we use encapsulation principle?
1. Classes easier to use
1. Simplifies your code
1. Prevent misuse
1. Easier to alter

Other languages may handle this better (such as C#), but the main principles are remain the same. 

The core guidelines on encapsulation:
I.30 : Encapsulation (isolate) rule violations
C.9: Minimize exposure of Members
