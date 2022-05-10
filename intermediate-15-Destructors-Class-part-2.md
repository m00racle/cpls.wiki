## DESTRUCTORS
- Handle how class is destroyed
- Designated like constructor BUT with one main difference of using `~` (`tilda`) in front of the name.
    - Remember that constructor is designated as function inside a class which: have the same name as the class, and not returns anything!
- One of the special characteristic on destructor is it does not take any parameters
    - example : ~My_Class() { }

here is the practical example of the code:
```c++
/* 
    INTERMEDIATE - 15: CLASS -- DESTRUCTOR
    Destructors handle how a class is destroyed. 
    It has similar properties as constructor but with ` (tilda) operator in front of the name.
    same as constructor: same name as the class, return nothing,
    BUT unlike constructor, destructor DOES NOT TAKE ANY PARAMETER!!!   
 */
#include <iostream>
#include <string>

class RipTire {
    
    public:
        // constructor is just a function with the same name as the class
        // constructor is always public and have nothing to return
        // constructor will be automatically called when class is instantiated
        RipTire()
        {
            std::cout << "Fire in the Hole" << std::endl;
        }
        // destructor is all what a constructor is about but with '~' tilda in front of it
        // destructor will be called in the end of the class lifecycle.
        ~RipTire() noexcept { // <- noexcept is to ensure that destructor never failed
            // NOTE destructor begin with ~
            std::cout << "BOOOM!" << std::endl;
        }
};

int main() {
    // instantiate class
    RipTire rip = RipTire();
    // this should just instantiate, construct, and finally destructed.
    return 0;
}
```
run result:
```
$ ./main.exe 
This will be ripped
BOOOM!
```
## GUIDELINES
By default all class will be destructed in the end of its usages. However, C++ looks like given more power on making sure or in our case above run procedures or functions in the destruction phase of an object instantiated from class. 
- [C.30](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-dtor): Define a destructor if a class needs an explicit action at object destruction.
    - this is what it means in the end all class instantiation will come to destruction thus destructor (most often) is not needed UNLESS there are other procedures or function needed to run when destructors are run.
- [C.31](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-dtor-release): All resources acquired by a class must be released by the class’s destructor
    - this will be used later on, I hope.
- [C.32](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-dtor-ptr): If a class has a raw pointer (T*) or reference (T&), consider whether it might be owning
- [C.33](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-dtor-ptr2): If a class has an owning pointer member, define a destructor
- [C.35](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-dtor-virtual): A base class destructor should be either public and virtual, or protected and non-virtual
- [C.36](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-dtor-fail): A destructor must not fail
    - this is why it needs noexecpt.
- [C.37](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rc-dtor-noexcept): Make destructors noexcept

The main point here is the destructor must not fail. The main reason is in general there is no exact way how to handle exception when destructor is called. Thus it is by design that all class by default have destructor which is compiler generated. However, if we choose to add function in it we can define the destructor ourselves as exampled above. 

On the other hand to ensure that a destructor must not failed by default it is implicitly declared noexcept independently of what code is in its body. However, certain cases might caused the destructor to be noexcept(false) which is dangerous. Thus as precaution developer should explicitly add `noexcept` after the destructor name declaration.