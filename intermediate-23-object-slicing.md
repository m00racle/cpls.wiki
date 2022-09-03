# Object Slicing
In C++ programming, object slicing occurs when an object of a subclass (derived class) type is copied (assigned) to an object of superclass (base class) type: 
```c++
int main() {
    // instantiate derived class:
    derived d;
    // assigned or copy derived class to superclass type object:
    base b = d;
    return 0;
}
```
the superclass copy will not have any of the member variables defined in the subclass. These variables have, in effect, been "sliced off".

More subtly, object slicing can likewise occur when an object of a subclass type is copied to an object of the same type by the superclass's assignment operator, in which case some of the target object's member variables will retain their original values instead of getting copied over from the source object.

We will look at each scenario to demonstratrate what really happen.

## Slicing Derived Variables
When derived (sub) class add another variable as class member then it will be sliced whenever the derived class is being copied to the base class:

### Source Code 1
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        int start = 5;
        int result = start;

        virtual void Print() {
            cout << "the number: " << result << endl;
        }
};

class Derived : public Base {
    public:
        int end = 6; // <- this variable is only located in Derived
        int result = start + end;

        void Print() {
            cout << "the number: " << result << endl;
        }
};

int main() {
    // instantiate Derived type object
    Derived d;

    // copy the Derived type object to Base type object
    Base b = d;

    // now compare the print out put form b and d:
    cout << "output from d: \n";
    d.Print();
    cout << "output from b: \n";
    b.Print();
    
    return 0;
}

/* RESULT:
output from d: 
the number: 12 
output from b: 
the number: 5 
 */
```
From the output we can see that the output from d which is the result of start and end differs from the output of b which the result variable be the start only, despite the fact b is a copy of d. 

Note in this case Print() function is back to the Base's Print() function which we will talk about more later.

## Slicing By Using Base Values
This is the most important part of this subject on Object slicing. As mentioned that object slicing often comes unwanted as a form of a bug. This bug mostly a reasul of ACCIDENT where the programmer failed to recognize object slicing principle. This incident unfortunately works both ways for Base class and Derived class. 

Take the Source Code 1 above, what happen if I only use inherited function Print() from Base class. After all the content of both functions are contain exactly the same code:

### Source Code 2:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        int start = 5;
        int result = start++;

        void Print() { // <- no longer virtual since not overriden in Derived class
            cout << "the number: " << result << endl;
        }
};

class Derived : public Base {
    public:
        int end = 6; // <- this variable is only located in Derived
        int result = start + end;

        // void Print() { commented out to proof Object Slicing
        //     cout << "the number: " << result << endl;
        // }
};

int main() {
    // instantiate Derived type object
    Derived d;

    // copy the Derived type object to Base type object
    Base b = d;

    // now compare the print out put form b and d:
    cout << "output from d: \n";
    d.Print();
    cout << "output from b: \n";
    b.Print();
    
    return 0;
}

/* RESULT:
$ ./main
output from d: 
the number: 5  
output from b: 
the number: 5 
 */
```
As you can see both result from Print() function from Derived type d and Base type b are the same which is 5. This 5 is the result variable in the Base class not in the Derived class. 

This shows that the Object Slicing also affeceted the function. Meaning when d call the Print() function it uses the inherited Base class' Print() function which means it uses the argument from Base class not in the Derived class.

Now, let's take another look. What if the function Print() is overriden but the content is different. What will happen when we copy the derived type object but as base type object:

### Source Code 3:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        
        int result = 4;

        void Print() { // <- no longer virtual since not overriden in Derived class
            cout << "the number: " << result << endl;
        }
};

class Derived : public Base {
    public:
        
        int result = 17;

        void Print() {
            cout << "the number: " << result << endl;
        }
};

int main() {
    // instantiate Derived type object
    Derived d;

    // copy the Derived type object to Base type object
    Base b = d;

    // now compare the print out put form b and d:
    cout << "output from d: \n";
    d.Print();
    cout << "output from b: \n";
    b.Print();
    
    return 0;
}

/* RESULT:
$ ./main
output from d: 
the number: 17
output from b:
the number: 4
 */
```
As expected the Base type object (b) will print out 4 instead of 17 regardless the Print() function is also available in Derived class which also output the result variable value. This is the direct proof of Object Slicing.

Also this is the one factor that make Object Slicing dangerous. In a long complicated code it is easy to forget that inherit a class might invoke slicing if we are not careful. 

It is not just direct inheritance that makes ACCIDENTAL object slicing bug take place. There also the risk arise from passing argument of derived type on superclass type parameter. This will be discussed in the next section.

## Object Slicing by Passing Argument
Now when we call a function and pass argument to it, there are two possible process follows:
1. The argument is being copied to the parameter variable.
1. The parameter uses reference type or pointer type which it will reference to the same address as the argument passed to it.

We will first look at passing argument as value which will be copied to the parameter variable. Form this passage we can make hypothesis since it involving copying then most likely the same effect of Object Slicing will apply to it. Here is the code:

### Source Code 4:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        
        string result = "Base class";

        virtual void Print() { // 
            cout << "the position: " << result << endl;
        }
};

class Derived : public Base {
    public:
        
        string result = "Derived class";

        void Print() override {
            cout << "the position: " << result << endl;
        }
};

void Print_out(Base a) {
    cout << "Printed from function Print_out: \n";
    a.Print();
}

int main() {
    Derived d;
    
    Print_out(d); 

    cout << "Printed using Derived class Print function: \n";
    
    d.Print();
    
    return 0;
}

/* RESULT:
$ ./main
Printed from function Print_out:
the position: Base class
Printed using Derived class Print function: 
the position: Derived class 
 */
```
Source code 4 is simplified from previous source code. It only print out Base class or Derived class based on the value of variable called result in each class.

As expected the run result of the Print_out function stil print Base class. Meaning in this case Object Slicing applies.

## Passing Reference as Argument
Thus by relevance if we pass reference type as argument to Print_out function the Object Slicing should not work since it does not involve any copying to parameter variable. It will run the content of the reference address which in this case Derived type object. 

### Source Code 5:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        
        string result = "Base class";

        void Print() { // <- no longer virtual 
            cout << "the position: " << result << endl;
        }
};

class Derived : public Base {
    public:
        
        string result = "Derived class";

        void Print() {
            cout << "the position: " << result << endl;
        }
};

void Print_out(Base& a) {
    cout << "Printed from function Print_out: \n";
    a.Print();
}

int main() {
    Derived d;
    
    Print_out(d); //<- pass d but it will be referenced by Base& which has reference operator &

    cout << "Printed using Derived class Print function: \n";
    
    d.Print();
    
    return 0;
}

/* RESULT:
$ ./main
Printed from function Print_out:
the position: Base class
Printed using Derived class Print function: 
the position: Derived class
 */
```
But wait, in Source Code 5 the run result is still the same as in Source Code 4. Meaning even as we are using reference type parameter for Print_out function: 
```c++
void Print_out(Base& a) 
```
The Object Slicing still affecting this source code but how? We are using reference thus it should not involving any copying argument to parameter variable.

The answer is in the Classes:
```c++
class Base {
    public:
        
        string result = "Base class";

        void Print() { // <- no longer virtual 
            cout << "the position: " << result << endl;
        }
};

class Derived : public Base {
    public:
        
        string result = "Derived class";

        void Print() {
            cout << "the position: " << result << endl;
        }
};
```
In this Source Code 5 the classes are a bit different. The Print function in Base class is not a virtual function. Thus in the Derived class the Print function is not labelled override. 

Although without the virtual and override keywords in Source Code 2 the normal Derived type object Print function as long as not copied to Base type object will still print Derived class result, in this case since this is not virtual then it is not override. 

Let's modify it.

## Solution Passing Reference as Argument
Looks like the main factor on why the reference parameter function still failed to avoid Object Slicing process is because the Base class Print function is not virtual. Now let's make Base class print function virtual and Derived class Print function override it:

### Source Code 6:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        
        string result = "Base class";

        virtual void Print() { 
            cout << "the position: " << result << endl;
        }
};

class Derived : public Base {
    public:
        
        string result = "Derived class";

        void Print() override {
            cout << "the position: " << result << endl;
        }
};

void Print_out(Base& a) {
    cout << "Printed from function Print_out: \n";
    a.Print();
}

int main() {
    Derived d;
    
    Print_out(d); //<- pass d but it will be referenced by Base& which has reference operator &

    cout << "Printed using Derived class Print function: \n";
    
    d.Print();
    
    return 0;
}

/* RESULT:
$ ./main
Printed from function Print_out:
the position: Derived class
Printed using Derived class Print function: 
the position: Derived class
 */
```
This time we manage to avoid Object Slicing affecting the print outputs. Both output from Print_out function which use referenced type parameter, and Derived class Print function output the same thing: Derived class.

Using the same analogy, the pointer type parameter should give the same output. We will look into it in the next section.

## Passing Pointer Type as Argument
This time we will modify the source code 7 to simplify the process. We only need the output of Print_out function to find out which Print function (from Base or from Derived class) is used:

### Source Code 7:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        
        string result = "Base class";

        virtual void Print() { 
            cout << "the position: " << result << endl;
        }
};

class Derived : public Base {
    public:
        
        string result = "Derived class";

        void Print() override {
            cout << "the position: " << result << endl;
        }
};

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

/* RESULT:
$ ./main
Printed from function Print_out: 
the position: Derived class
 */
```
As expected from the pointer type argument passed the Object Slicing is avoided in this Source Code 7. The output shows that the output of Print_out function comes from Derived class Print not from the Base class.

Thus, I can conclude when using Virtual super class function which is overriden in Sub Class, we can use the pattern of function that uses Super Class pointer or Super Class reference types parameter to avoid Object Slicing.

## Use Virtual Clone to Supress Copying
<!-- : continue this  form the Notepad and GitHub issues.-->
Okay after seeing all the previous source code above, it is easy why Object Slicing might be a potential cause of a bug. 
One thing is this bug is not detected by linter nor compiler since the syntax and structure are accetable and valid. 
However, this is where semantic bugs persist as their main characteristic is harder to catch by linter and compiler.

The bug rooted in Object Slicing will be visible when the run result is not as we expected. 
Using test will be essential if not the only way to catch this kind of error.

We can see as the structure of calling a function is correct on Source Code 4 through 7. The only difference is what the type parameter involved. 

This is also the main reason many function use referenced type parameters. 
The part or objcet which call the function can pass its derived type of the type declared in parameter and still maintain the appropriate type without getting Object Slicing. 

However, this is not iron clad solution since often in a big team many funcitons are made by different teams.
There are chances that the fucntion does not put referenced type parameter instead using the copy variable as parameter.

According to C++ Core Guidelines :

* `C-67`: The Base class should SUPRESS COPYING and provide a VIRTUAL CLONE instead if copying is desired.

<!-- : trial for the code for the clone -->
### Source Code 8:
```c++
#include <iostream>
#include <vector>
#include <string>

using std::cout;
using std::endl;
using std::string;
using std::vector;

class Base {
    public:
        string result = "Base Class";
        virtual void Print() {
            cout << "position: " << result << endl;
        }

        virtual Base* Clone() {
            return new Base();
        }
};

class Derived : public Base {
    public:
        string result = "Derived class";
        void Print() override {
            cout << "position: " << result << endl;
        }
        Base* Clone() override {
            return new Derived();
        }
};

int main() {
    // initiate Derived class d
    Derived d;
    
    // test the clone:
    Base* b_clone = d.Clone();
    cout << "using Clone of d result: ";
    b_clone->Print(); // use -> since this is Base* pointer type

    // test the copy
    Base b_copy = d;
    cout << "using copy of d result: ";
    b_copy.Print(); // uses dot since this is copy 
    return 0;
}

/* RESULT:
source git:(main) ./main.out
using Clone of d result: position: Derived class
using copy of d result: position: Base Class
*/
```

This however will result in dangling (loose) pointer. I need to do more research on this. 
However, the fact that they use pointer means they need to return new object type Derived or Base depending on which class the Clone funciton is located.
```c++
virtual Base* Clone() {
            return new Base();
        }
```
This will create new pointer in object with Base type. However, when we instantiate object type Derived the Clone funtion will return something different:
```c++
Base* Clone() override {
            return new Derived();
        }
```
This function which Derived class member override the above function which Base class member.

The main difference it returns new Derived object and put it into pointer referenced address. 

This might be conflict here as the pointer set to having Base type but Derived is subclass of Base thus it is allowed?

The result run as expected while b_clone result as Derived type while b_copy is Base type:
```c++
   // test the clone:
    Base* b_clone = d.Clone();
    cout << "using Clone of d result: ";
    b_clone->Print(); // use -> since this is Base* pointer type

    // test the copy
    Base b_copy = d;
    cout << "using copy of d result: ";
    b_copy.Print(); // uses dot since this is copy 

/* RESULT:
source git:(main) ./main.out
using Clone of d result: position: Derived class
using copy of d result: position: Base Class
*/
```
Now this is prevent copy and subtitute it with clone. However, what is the different with Source Code 7 above?

My hypothesis is Source Code 7 use derived type d address as reference, thus whatever we modify variable Base* a it will affect d as well.

## Comparison Source Code 7 and 8
The main difference is in Source Code 8 it is the same as copying but maintaining the type of the copied object as Derived type. Meaning whatever we do to the b_clone object in Source Code 8 will not affect any variable in object d. Here is the proof:
```c++
#include <iostream>
#include <vector>
#include <string>

using std::cout;
using std::endl;
using std::string;
using std::vector;

class Base {
    public:
        string result = "Base Class";
        int numb = 1;
        virtual void Print() {
            cout << "position: " << result << endl;
        }

        virtual Base* Clone() {
            return new Base();
        }

        virtual void Incr() {numb++;}
        virtual void Print_num() {cout << "numb value in Base: " << numb << endl;}
};

class Derived : public Base {
    public:
        string result = "Derived class";
        int numb = 11;
        void Print() override {
            cout << "position: " << result << endl;
        }
        Base* Clone() override {
            return new Derived();
        }
        void Incr() {numb++;}
        void Print_num() {cout << "numb value in Derived: " << numb << endl;}
};

int main() {
    // initiate Derived class d
    Derived d;
    
    // test the clone:
    Base* b_clone = d.Clone();
    cout << "using Clone of d result: ";
    b_clone->Print(); // use -> since this is Base* pointer type

    // test the copy
    Base b_copy = d;
    cout << "using copy of d result: ";
    b_copy.Print(); // uses dot since this is copy 

    // test the clone pointer:
    cout << "b_clone after incremented: \n";
    b_clone->Incr();
    b_clone->Print_num();
    cout << "d numb value: \n";
    d.Print_num();
    return 0;
}

/* RESULT:
$ ./main
using Clone of d result: position: Derived class
using copy of d result: position: Base Class    
b_clone after incremented:
numb value in Derived: 12
d numb value:
numb value in Derived: 11
 */
```
We add two more virtual functions in Base class:
```c++
        virtual void Incr() {numb++;}
        virtual void Print_num() {cout << "numb value in Base: " << numb << endl;}
```
This then overriden in Derived class as:
```c++
        void Incr() override {numb++;}
        void Print_num() override {cout << "numb value in Derived: " << numb << endl;}
```
Basically those are fucntions to increment and print the numb variable. However as seen in the result of the modified Source Code 8 above the numb variable in b_clone is different to d's numb variable. Meaning b_clone is a copy of d but manage to maintain its type as Derived type instead, thus it manage to avoid Object Slicing.

On the othe hand modified Source Code 7 gets us:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

class Base {
    public:
        int numb = 1;
        string result = "Base class";

        virtual void Print() { 
            cout << "the position: " << result << endl;
        }
};

class Derived : public Base {
    public:
        int numb = 11;
        string result = "Derived class";

        void Print() override {
            cout << "the position: " << result << endl;
        }
};

void Print_out(Base* a) {// <- use pointer Base type as parameter
    a->numb++;
    cout << "the numb: " << a->numb << endl;
    cout << "Printed from function Print_out: \n";
    a->Print(); // <- because using parameter we use -> to access class member function
}

int main() {
    Derived d;
    Derived* id = &d; //initiate id as Derived pointer type object

    Print_out(id); // <- pass id into Print_out function.
    cout << "d numb: " << d.numb << endl;
    return 0;
}

/* RESULT:
$ ./main
the numb: 2
Printed from function Print_out: 
the position: Derived class      
d numb: 11
 */
```
Well so far the conclusion is False the numb is 2 while in the d object the numb variable is still 11. Meaing no increment operation is done to it. 
This is because int numb is a variable thus can't be virtual. I think if the base has virtual function that increment the numb variable it will be overriden by the Derived. Here is the case:
```c++
#include <iostream>
#include <string>

using std::cout;
using std::getline;
using std::string;
using std::endl;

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
    a->Print_num();
    cout << "Printed from function Print_out: \n";
    a->Print(); // <- because using parameter we use -> to access class member function
}

int main() {
    Derived d;
    Derived* id = &d; //initiate id as Derived pointer type object

    Print_out(id); // <- pass id into Print_out function.
    cout << "d numb: " << d.numb << endl;
    return 0;
}

/* RESULT:
$ ./main
numb value in Derived: 12
Printed from function Print_out: 
the position: Derived class
d numb: 12
 */
```
This time Base class has additional two function as class member:
```c++
        virtual void Incr() {numb++;}
        virtual void Print_num() {cout << "numb value in Base: " << numb << endl;}
```
This then overriden in Derived class as:
```c++
        void Incr() override {numb++;}
        void Print_num() override {cout << "numb value in Derived: " << numb << endl;}
```
This making the in the Print_out function when a calls both functions above now it is will refer to the Derived type object. 

This is the proof how dangerous pointer dangling is. We set *Base type but pass address which consist of Derived class. When we are careful we get what we want meaning we limit ourselves to use virtual functions that were overriden in Derived class to do things. However, if we make mistakes to call non virtual functions in Base Class then there will be semantic error due to Object Slicing.
Again this semantic bug will not be detected by linter and compiler. Thus this is included to risk of object slicing which mostly happen due to accidental calls without checking if it is properly overriden or not.