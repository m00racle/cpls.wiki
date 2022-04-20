## INTRO
This is based on [Let's Learn C++ ~ Basics: 14 of 14 ~ Classes p1](https://youtu.be/B9Q87mnLJ20) YouTube course video.

## CLASSES DEFINITION
- Package together data and functions together which give more features when creating custom data types with behaviors.
- Instances referred to as *objects*, *identities* or *valid indentities* which I only recognize the first of the three. But well....
- Functions within classes also called as **member functions**, **member behaviors**, or **member methods**.
- Variables within classes also called as ***member variables***, ***member characteristics***, ***member attributes*** or ***member data***.

simple class definition example:
```c++
#include <iostream>

// simples example of creating a class:
int main() {
    // this example declaring and defining class inside the main function (it is possible)
    class Cat {};
    // NOTE declaring class begin with keyword class followed with class name  Cat 
    // NOTE in the end of the class declaration after {} ends with ;

    // now here is how to instantiate the class
    Cat cee;
    // NOTE the class name followed with object's (instantiated) name usually start with lower case.
    
    return 0;
}
```
This run with no outputs since it just declare the class and instantiate it but there is no methods or attributes in it that able to output anything from the object.

Here are some basic guidelines for class:
- Names of classes should start **capitalized** (class Cat)
- End the *class* declaration / definition with a semicolon ;
- Classes can be created anywhere but must be called within scope

## Class Variables (Attributes)
Now let's see how to add class' member variable or attribute. The terms variable and attribute here can be use interchangibly. I just more familiar using *member attribute* when it comes to class. 

This is the example of the class member attribute and how to call it:
```c++
#include <iostream>

// example for the use of class variable

int main() {
    class Cat {
        int x;
    };

    // instantiate the object type Cat
    Cat tom;
    // try to access the tom's member attribute x:
    std::cout << "try to access x directly: " << tom.x << std::endl;
    // CAUTION: this will invoke error!!
    // REASONS: by default (unless declared otherwise) all member attributes in the class are private, thus it cannot be directly called by its object instantiation.

    return 0;
}
```
CAUTION: This source code when compiled will invoke error. This is because the int x attribute inside the Cat class is by default private. Meaning tom as object type Cat cannot directly access it!<br>
In order to enable tom to access the Cat's class member attribute int x we need to change the access specifiers on the attribute.

## Access Specifiers
By default each class member attributes/variables are set to be private, meaning instances of the class cannot directly access the value in it. In order to change this we use *Access Specifiers*. Here is the example to fix the code before this to allow the attribute x to be accessed from the object instantiated from the class.
```c++
#include <iostream>

// example for the use of class variable access specifiers

int main() {
    class Cat {
        public:
            int x;
    };

    // instantiate the object type Cat
    Cat tom;
    // try to access the tom's member attribute x:
    std::cout << "try to access x directly: " << tom.x << std::endl;
    // this will output 0 since no value assigned to int x yet
    
    return 0;
}
```
The result after run :
```
$ ./main.exe 
try to access x directly: 0
```

There are three type of access specifiers:
1. private: can only accessed by operation within the class
1. public : can be accessed by operation outside classes 
1. protected : can only be accessed by objects inherited or instantiated of class (learn more later)

Good practice when specifying acess to attibutes is to group them by each type of specifiers and put the private attributes at the top, then the public attributes group below it, and the last the protected types.
```c++
#include <iostream>

// create class with different types of access specifiers:
class Cat {
    private: // put private attributes first
        int y;
        int z;
    public:
        int x;
};

int main() {
    Cat tom; // instantiate Cat type object called tom
    
    // access the attributes int x from tom
    std::cout << "accessing x: " << tom.x << std::endl;
    return 0;
}
```
the run result is similar to the source code before this. Note there are two main differences in this code:
1. the class declaration is located outside the main function but still in one scope.
1. there are private attributes and public attribute which only public attibute that can be accessed by operation in the main function.

## Class Functions
Class can declare and define function to add behavior into its data type. Just like the main function the body often closured in {} and does not require semicolon ; in the end.
```c++
#include <iostream>

// declare and define class with a funcion:
class Cat {
    private:
        int y;
    public: // temember to put public access specifier, this will include attributes and also functions under it!
        int x;
        
        void print() {
            std::cout << "I am a cat" << std::endl;
        }
};

int main() {
    // call the print function from instantiated object type Cat
    Cat tom;
    tom.print(); // remember since this is a function must have () with params if required
    return 0;
}
```
run result:
```
$ ./main.exe 
I am a cat
```
NOTE: in order for the member functions of a class to be accessed from outside operation (in this case main function) the function must also located under the `public:` access specifier.<br>
Here are Class Function guidelines:
1. Use `.` (dot separator) to access memebers of a class just like in Python.
1. Do NOT add `self` in parameters
1. Can be defined in class OR declared in class then defined later 

Here is the example of class definition in other place after its declaration:
```c++
#include <iostream>

// declare and define class with a funcion:
class Cat {
    private:
        int y;
    public: // temember to put public access specifier, this will include attributes and also functions under it!
        int x;
        
        // this is only function declaration in this class:
        void print();
};

int main() {
    // call the print function from instantiated object type Cat
    Cat tom;
    tom.print(); // remember since this is a function must have () with params if required
    return 0;
}

// defining Cat class function print :
void Cat::print() { // make sure it is also void function same as its declaration inside class Cat

    // NOTE: when defining class function outside the class body always start with class name scope and `::` then followed with function name and params then its definition
    std::cout << "I am a cat" << std::endl;
}
```
If this code runs the result is the same as above!<br>
Here are two rule of thumbs when it comes to class members:
1. Keep most member attributes/variable (if possible all) `Private`
1. Most member functions `Public`

This is why `private:` should put on top of the `public:` access specifier since most functions are located below attributes.

## Class Constructors
- Designated by creating function with name of class and NO return type
- Different from `__init__` in python.
- You can overload constructor class also like in Python and Java

Here is the complete example on how to make constructor and use functions to access and set private attributes:
```c++
#include <iostream>
#include <string>

class Cat {
    private:
    std::string fur_Color; // note this attribute is private
    public:
        int x;
        Cat() {} // this is constructor but with no passed parameters
        Cat(std::string color) {fur_Color = color;} // this is Cat constructor function overloaded

        void set_Fur_Color(std::string color) {
            // set or change color of the cat's fur.
            fur_Color = color;
        }

        std::string get_Fur_Color() {
            // this function is used to access the fur_Color attribute of the Cat
            // guard if the fur_Color is null then return "undefined instead of null to avoid unintended bugs
            if (fur_Color.size() == 0) return "undefined";
            // if fur_color is not a null the retunr the fur color attribute.
            return fur_Color;
        }
};

int main() {
    // instantiate Tom as a cat with black fur
    Cat tom("black");
    std::cout << "tom's fur color: " << tom.get_Fur_Color() << std::endl;
    //instantiate Jerry Cat with no defined fur color
    Cat jerry;
    std::cout << "jerry's fur color: " << jerry.get_Fur_Color() << std::endl;

    // set jerry's fur color:
    jerry.set_Fur_Color("orange");
    std::cout << "jerry's set fur color: " << jerry.get_Fur_Color() << std::endl;

    // modify tom's fur color
    tom.set_Fur_Color("calico");
    std::cout << "tom's modified fur color: " << tom.get_Fur_Color() << std::endl;
    return 0;
}
```
run result:
```
$ ./main.exe 
tom's fur color: black
jerry's fur color: undefined
jerry's set fur color: orange
tom's modified fur color: calico
```
On the source code above there are two constructors, which is the example of constructor overloading. You can instantiate Cat object type with specified fur color like in the case of Tom or no fur color specified like in the case of Jerry. Although already set the fur color can be set or modify later for each Cat type object using the `set_Fur_Color` function.

There is one other way to write constructor when it is not an empty constructor function body. 
```c++
#include <iostream>
#include <string>

class Cat {
    private:
    std::string fur_Color; // note this attribute is private
    public:
        int x;
        Cat() {} // this is constructor but with no passed parameters
        Cat(std::string color):fur_Color(color) {} // this is Cat constructor function overloaded with inline attribute assignment...

        void set_Fur_Color(std::string color) {
            // set or change color of the cat's fur.
            fur_Color = color;
        }

        std::string get_Fur_Color() {
            // this function is used to access the fur_Color attribute of the Cat
            // guard if the fur_Color is null then return "undefined instead of null to avoid unintended bugs
            if (fur_Color.size() == 0) return "undefined";
            // if fur_color is not a null the retunr the fur color attribute.
            return fur_Color;
        }
};

int main() {
    // instantiate Tom as a cat with black fur
    Cat tom("black");
    std::cout << "tom's fur color: " << tom.get_Fur_Color() << std::endl;
    //instantiate Jerry Cat with no defined fur color
    Cat jerry;
    std::cout << "jerry's fur color: " << jerry.get_Fur_Color() << std::endl;

    // set jerry's fur color:
    jerry.set_Fur_Color("orange");
    std::cout << "jerry's set fur color: " << jerry.get_Fur_Color() << std::endl;

    // modify tom's fur color
    tom.set_Fur_Color("calico");
    std::cout << "tom's modified fur color: " << tom.get_Fur_Color() << std::endl;
    return 0;
}
```
this source code will run and result the same thing as the above source code before this. The only difference here is the constructor assigning the fur color attribute in inline format. If the constructor parameters are more than one it is NOT recommended to use this method. Use the {} block constructor which allows multi lines assignments.

## Class Pointers
- Member Access Operators allows you to get/set class member from a pointer. Of course as long as the member attributes are in public access specifier.
- Noted by `->` or hyphen and greater than sign instead of `.` (dot separator) which we used ro reguar variables/attributes.

Now using the existing Cat class let's try to access int x and string fur_Color attributes using pointer operator.
```c++
#include <iostream>
#include <string>

class Cat {
    private:
    std::string fur_Color; // note this attribute is private
    public:
        int x;
        Cat() {} 
        Cat(std::string color):fur_Color(color) {} 

        void set_Fur_Color(std::string color) {
            // set or change color of the cat's fur.
            fur_Color = color;
        }

        std::string get_Fur_Color() {
            // this function is used to access the fur_Color attribute of the Cat
            // guard if the fur_Color is null then return "undefined instead of null to avoid unintended bugs
            if (fur_Color.size() == 0) return "undefined";
            // if fur_color is not a null the retunr the fur color attribute.
            return fur_Color;
        }
};

int main() {
    //instantiate Jerry Cat with no defined fur color
    Cat jerry;
    std::cout << "jerry's fur color: " << jerry.get_Fur_Color() << std::endl;
    // now let's try to use pointer to alter or set Jerry's fur color
    // first set jerry_Add pointer Cat class and assign it to jerry's address
    Cat* jerry_Add = &jerry;
    
    // jerry_Add -> fur_Color = "green"; // this will invoke error since even as it is accessed through pointers the fur_color attribute is private thus unable to be accessed from outside the class definition.

    // now we will just focus on attribute int x which is public, we will modify it in two ways :

    (*jerry_Add).x = 4; // NOT a best practice to access class pointer, you should avoid this

    std::cout << "Jerry's x variable: " << (*jerry_Add).x << std::endl; // proof this can be done just not recommended

    jerry_Add -> x = 5; // this is best practice You should use this class pointer operator to avoid confusion

    std::cout << "Jerry's x variable: " << jerry_Add->x << std::endl; // proof 
    return 0;
}
```
NOTE the fur_Color cannot be accessed for modification or read the value even using the class pointer operator since it is private attribute of Cat class. The int x attribute is public thus it can be accessed for modification and read by class pointer operators. Just be mindful on which class pointer operator format you use. The run result:
```
$ ./main.exe 
jerry's fur color: undefined
Jerry's x variable: 4
Jerry's x variable: 5
```

## FINAL CHALLENGES
1. Create a class for three different vegetables with an int called 'fiber' set to different amounts.

1. Create a class called 'Fighter' with two private double member variables called 'health' and 'attack'. Create a public constructor that sets each to 50. Create a public function called 'print_Info' with void return type and no parameters. Then have it print out the health and attack. Create an instance and test the function.

1. Create a class called 'Unicorn_Spottings' with a single private int called count. Then create three public functions called 'get_Count', 'add_Spottings' and 'remove_Spottings'. Return types and parameters should be appropriate. Create a pointer to a class instance and test/output each function result.

[Answer in GitHub repo](https://github.com/m00racle/cpls/commit/e50372f785fe154043e7d488ff3b77a7d6f356f0#diff-718fefa8649e6b94b8283813c71efe66e4cba4052e2140a9f5460a6551e23302)

### Hackerrank Challenges (Class)
We can store details related to a student in a class consisting of his age (int), first_name (string), last_name (string) and standard (int).

You have to create a class, named Student, representing the student's details, as mentioned above, and store the data of a student. Create setter and getter functions for each element; that is, the class should at least have following functions:

* get_age, set_age
* get_first_name, set_first_name
* get_last_name, set_last_name
* get_standard, set_standard

Also, you have to create another method to_string() which returns the string consisting of the above elements, separated by a comma(,). You can refer to stringstream for this. This time the main point here is the stringstream class which part of the <sstream> header.
```c++
#include <iostream>
#include <sstream>
//sstream is the header that contains the stringstream class
using namespace std;

/*
Enter code for class Student here.
Read statement for specification.
*/
class Student {
    private:
        int age;
        // create stringstream <sstream> instance called ss_age
        // this later on will be used to convert age as int to string
        stringstream ss_age;
        
        string first_name;
        string last_name;
        
        int standard;
        //crete stringstream <sstream> instace called ss_standard
        // this later will be used to convert standard as int to string.
        stringstream ss_standard;
    public:
        //getter
        int get_age() {
            //remember C++ does not have self.
            return age;
        }
        
        string get_first_name() {
            return first_name;
        }
        
        string get_last_name() {
            return last_name;
        }
        
        int get_standard() {
            return standard;
        }
        
        //setter
        void set_age(int input_age) {
            age = input_age;
        }
        
        void set_first_name(string input_first_name) {
            first_name = input_first_name;
        }
        
        void set_last_name(string input_last_name) {
            last_name = input_last_name;
        }
        
        void set_standard(int input_standard) {
            standard = input_standard;
        }
        
        // to string
        string to_string() {
            // this is where stringstream <sstream> come into useful
            ss_age << age;
            ss_standard << standard;
            
            //sstream.str() function from stringstream class will return string version of the 
            // content of sstream instance
            // thus ss_age.str() will return the value of student.age but in string format not int!
            // same goes with ss_standard.str()
            return ss_age.str() + "," + first_name + "," + last_name + "," + ss_standard.str();
        }
};

int main() {
    int age, standard;
    string first_name, last_name;
    
    cin >> age >> first_name >> last_name >> standard;
    
    Student st;
    st.set_age(age);
    st.set_standard(standard);
    st.set_first_name(first_name);
    st.set_last_name(last_name);
    
    cout << st.get_age() << "\n";
    cout << st.get_last_name() << ", " << st.get_first_name() << "\n";
    cout << st.get_standard() << "\n";
    cout << "\n";
    cout << st.to_string();
    
    return 0;
}
```
Note all notes especially related to stringstream or sstream. This is part of a method on C++ to make other types of object into string. But it is a bit tricky. NOTE: once you store an object into an instance of stringstream the variable will stay unless you declare stringstream.str(""). 
```
Input (stdin)
    15
    john
    carmack
    10

Your Output (stdout)
    15
    carmack, john
    10
    15,john,carmack,10
```