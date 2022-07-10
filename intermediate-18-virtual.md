# Intermendiate 18: Virtual
So what it virtual function in C++?

- This is the keyword that used with inheritance and polymorphism.
- If there is a subclass/derived class implementation of this funnction, use that instead. Otherwise use this one.
- The syntax: put the virtual keyword before the return type on the function declaration.

But this still leaves one big question: I still can declare overriding function without using virtual keyword on the original (superclass) function. So what significance the virtual keyword will bring?

Well let's explore more:
## Basic Usage of Virtual
```c++
#include <iostream>
#include <string>

using namespace std;

class MyBase {
   /* 
      I will put virtual here and make default function 
      But since this is virtual I understand there should override function
      with the same name 

      The syntax of virtual is put in front of the type declaration of a function
      This syntax is mandatory in the first class that declared it
      BUT NOT mandatory in the next (derived) class that implement (override) it
      BUT it is a BEST PRACTICE TO add virtual in the derived part to remind developer
      this function is overriding another function declared as virtual somewhere else.
   */
  public:
      virtual void print() {
         cout << "inside Base" << endl;
      }
};

class MyDerived : public MyBase {
   /*  
      Now we know the main objective we make this class is to demonstrate the overriding the 
      virtual function.

      In this case I will use minimum requirement to override virtual function from the MyBase class:
      1. declare MyDerived class as subclass of the MyBase class
      2. make a public function with the same name and parameters as the virtual func in MyBase class
      3. I will not include virtual keyword at the moment.
      This is to demonstrate that virtual keyword in MyDerived is not mandatory
   */
  public:
      void print() {
         cout << "inside derived" << endl;
      }
};

int main() {
   /*  
      this is where we instantiate and test the result of overriding the virtual print function
   */

  // instatiate MyBase
   MyBase b;
   // instatiate MyDerived 
   MyDerived d;

   // now let's see how the results when each of them calls the print() function
   cout << "calling Base print:" << endl;
   b.print();
   cout << "calling Derived print:" << endl;
   d.print();
   return 0;
}

/*  RUN RESULT:
$ ./main
calling Base print:
inside Base
calling Derived print:
inside derived

*/
```
Now this result is just another example of overriding a public function of superclass on the sub-class in C++. Looks nothing special there but.. if I get some changes implemented in this part:
```c++
int main() {
   /*  
      this is where we instantiate and test the result of overriding the virtual print function
   */

  // instatiate MyBase
   MyBase b;
   // instatiate MyDerived 
   MyDerived d;

   // now let's see how the results when each of them calls the print() function
   cout << "calling Base print:" << endl;
   b.print();
   cout << "calling Derived print:" << endl;
   d.print();

   // I will make MyBase type object but I will reference this to the d (which is a MyDerived type)
   cout << "calling print from referenced MyBase type object referenced to MyDerived type object:" << endl;
   bRef.print();
   return 0;
}
/*  RUN RESULT:
$ ./main
calling Base print:
inside Base
calling Derived print:
inside derived
calling print from referenced MyBase type object referenced to MyDerived type object:
inside derived
*/
```
When we add the new `&bRef ` which originally MyBase type object but referenced to  `d` object which is a `MyDerived` type object. Thus as the `print()` fucntion is called the ones come out is the `MyDerived` class' `print()` function that surface rather than the `MyBase` class ones.

Thus additional information about `virtual` after this demo is:
- Tells subclass implementation, otherwise, call base class implementation.
- when `virtual` is added to subclasses, bottom most is called 

# Referenced Back to MyBase
What happen if I commented out the MyDerived class' print() function. This should make the compiler to refer the virtual print function defined in the Base class.
```c++
#include <iostream>
#include <string>

using namespace std;

class MyBase {
   /* 
     I will not change anything here since this will be the function to refer back
   */
  public:
      virtual void print() {
         cout << "inside Base" << endl;
      }
};

class MyDerived : public MyBase {
   /*  
     I will comment out this print function here to give example that
     In case of the bottom most overriding function is commented out
   */
  public:
      // void print() {
      //    cout << "inside derived" << endl;
      // }
};

int main() {
   /*  
      this is where we instantiate and test the result of overriding the virtual print function
   */

  // instatiate MyBase
   MyBase b;
   // instatiate MyDerived 
   MyDerived d;

   // now let's see how the results when each of them calls the print() function
   cout << "calling Base print:" << endl;
   b.print();
   cout << "calling Derived print:" << endl;
   d.print();

   // I will make MyBase type object but I will reference this to the d (which is a MyDerived type)
   MyBase &bRef = d;
   // let's see what comes out when we called print:
   cout << "calling print from referenced MyBase type object referenced to MyDerived type object:" << endl;
   bRef.print();
   return 0;
}

/*  RUN RESULT:
$ ./main
calling Base print:
inside Base
calling Derived print:
inside Base
calling print from referenced MyBase type object referenced to MyDerived type object:
inside Base
*/
```
All the results are pointing to the `print()` function from the `MyBase` class. This is because the `MyDerived` class does not specifiy the overriding function for the `MyBase` class `virtual print()` function.

## Pure Virtualization
So far we see the use of virtualization like the function that will be overriden later on. Different with the friend functions which means class member function that will be `defined` later on.
But in terms of overriden class member function other types of functions can be overriden by sub class member functions with the same name. 
Thus `virtual` must have deeper meaning than just a status designation.

The answer to this is available in the next session in the course. 
It is the backbone for prototyping and the main feature of interface. In this session we focus more on what is called `Pure Virtualization` which designate the main purpose on having a `virtual function` in the first place. An empty function which should be implemented as part of inheritance requirements.

NOTE: in this part we will also put the best practice of putting `virtual` keyword onto the overriding sub class member function. Remember this is not mandatory but still recommended to remind the developers that the function overriding super class member function with the same name.

This part is the base for the [GitHub Commit on Intermediate 18: Virtual](https://github.com/m00racle/cpls/commit/03752536645dfc78b9d072f2fe35c32a95045a4d)
```c++
#include <iostream>
#include <string>

using namespace std;

class MyBase {
   /* 
     I will convert the super class print() function to empty pure virtual function 
     which consist of assigning zero to the virtual function declaration.

     NOTE: since we now declare MyBase has pure virtual function NO ONE CAN 
     INSTATIATE THIS CLASS AND ONLY CAN INSTATIATE OTHER CLASS THAT INHERIT IT
     AND IMPLEMENT (DEFINED) ITS print pure virtual function. 

     I STILL CAN INSTANTIATE THE TYPE CLASS MyBase BUT THAT OBJECT MUST REFER TO
     OTHER CLASS TYPE OBJECT THAT INHERIT MyBase CLASS (In this case MyDerived)

     See example in main function below!!
   */
  public:
      virtual void print() = 0;
      // NOTE: this kind of assignment of zero only works for virtual!
};

class MyDerived : public MyBase {
   /*  
     Then I will define (override) the pure virtual function here:
   */
  public:
      virtual void print() {
         cout << "inside derived" << endl;
      }
};

int main() {
   /*  
      this is where we instantiate and test the result of overriding the virtual print function
      NOTE: now since 
   */

  // comment out MyBase since now this is merely an interface:
   // MyBase b;
   // instatiate MyDerived 
   MyDerived d;

   // now let's see how the results when each of them calls the print() function
   // but first commented out the MyBase b print function callings.
   // cout << "calling Base print:" << endl;
   // b.print();
   cout << "calling Derived print:" << endl;
   d.print();

   // BUT I CAN STILL USE THE TYPE CLASS MyBase HOWEVER I NEED TO REFERENCE IT TO A MyDerived TYPE OBJECT:
   // I will make MyBase type object but I will reference this to the d (which is a MyDerived type)
   MyBase &bRef = d;
   // let's see what comes out when we called print:
   cout << "calling print from referenced MyBase type object referenced to MyDerived type object:" << endl;
   bRef.print();
   return 0;
}

/*  RUN RESULT:
$ ./main.exe 
calling Derived print:
inside derived
calling print from referenced MyBase type object referenced to MyDerived type object:
inside derived
*/
```
The result will all refer to the MyDerived class member print function results. 

NOTE: take a good look all comments in the code since this is starting point of understanding another main feature of Object Oriented Programming, interface.

## HACKERANK CHALLENGE: VIRTUAL
The main objective in this challenge is to create several instances of Proffessor and Student classes. Both classes inherit the Person class. Inside each class it must contain two function (at least) getdata and putdata which is the virtual class from Person to be overriden in each inherited class.

The main challenge is not making virtual function in the class but rather one more challenge to make unique id for each Professor different from id for each Student and both auto increment each time I instantiate any of those classes.

```c++
#include <cmath>
#include <cstdio>
#include <vector>
#include <iostream>
#include <algorithm>
using namespace std;

// create 3 classes: Person, Professor, Student
class Person {
    public:
        string name;
        int age;
        
        virtual void getdata() = 0;
        virtual void putdata() = 0;
};
class Professor : public Person {
    public:
        int publications;
        int cur_id;
        static int counter;
        Professor()  {
            cur_id = ++counter;
        }
        virtual void getdata() {
            cin >> name >> age >> publications;
        };
        virtual void putdata() {
            cout << name << ' ' << age << ' ' << publications << ' ' << cur_id << endl;
        };
};
// here is the Professor::counter is defined (REMEMBER THIS NEXT TIME YOU WANT TO MAKE STATIC VARIABLE)
int Professor::counter = 0;

class Student : public Person {
    public:
        int marks[6];
        int cur_id;
        static int counter;
        
        Student() {
            cur_id = ++counter;
        }
        
        int sum_marks(int mark_in[]) {
            int sum = 0;
            for (int i = 0; i < 6; i++) {
                sum += mark_in[i];
            }
            
            return sum;
        }
        
        virtual void getdata() {
            cin >> name >> age >> marks[0] >> marks[1] >> marks[2] >> marks [3] >> marks [4] >> marks[5];
        };
        virtual void putdata() {
            cout << name << ' ' << age << ' ' << sum_marks(marks) << ' ' << cur_id << endl;
        };
};
// here the Student::counter is defined: This is only for the static variables
int Student::counter = 0;

int main() {
    return 0;
}
```
The main hinderance when I solve this challenge is using static variable. I need to make additional static int variable called counter for each Professor and Student classes. This is because when I use the `cur_id` as the static variable I forgot static variable cannot be changed thus each time I instantiate Professor or Student the `cur_id` will all incremented for all instance rather one `cur_id` for each. On other word this cur_id will show the same number as it is declared as static on all Professor and Student instances.

That is why I must create new static int variable called counter for Professor and Student classes each. This `Professor::counter` and `Student::counter` are the one incremented and assigned to cur_id for each instance of each class.
