# Challenge: Box it! Class
This is the challenge from [Box It! | HackerRank](https://www.hackerrank.com/challenges/box-it/problem?isFullScreen=true).

## The Challenge
Make a class named Box whose dimensions are integers and private to the class. The dimensions are labelled:
1. length _l_
1. breadth _b_
1. height _h_

### Constructors
There are three types of constructors in this challenge:
1. default constructor: _*Box( )*_; This constructor should set _l = b = h = 0_
1. parameterized constructor: _*Box(int l, int b, int h)*_; which put the parameter to existing variables
1. copy constructor: _*Box(Box &B)*_; which make a copy of existing box type object.

Note that in the case of copy constructor `Box(Box &B)` must set the respective _*l,b,h*_ into copied (existing) `B box's l,b,h`.

### Member Functions
Apart from the constructors here are some member function in the class:
+ `int getLength( )` => return the box's length
+ `int getBreadth( )` => return box's breadth
+ `int getHeight( )` => return box's height
+ `long long CalculateVolume( )` => return box's volume in long long number format.

*NOTE*: the long long format in the CalculateVolume( ) member function will give higher maximum number limit to display as returned result compared to the integers which are the data type of lenght, breath, and height of the Box class.

### Operator Overload
Here we wil overload two kinds of operator:
1. The internal *less than* operator (<)
1. The << operator

The `<` operator have return boolean type value on `Box A < Box B` it true on three consideration:
1. A length < B length
1. A breadth < B breadth and A length == B length
1. A height < B height and A lenght == B length and A breadth == B breadth

The `<<` operator should print out the lenght, breadth, and height of the Box in single line separated by single space.

## Test Method
The testing on this challenge uses specific non class memeber function. 
```c++
void check2()
{
	int n;
    // n here is to determine how much test sampling case (user defined)
	cin>>n;
	Box temp; //<- creating Box type object called temp which all l,b,h = 0>
	for(int i=0;i<n;i++)
	{ //test each user defined samples
		int type;
		cin>>type; //<- select what type of test (this step will be done n times according to how many samples the user defined)>
		if(type ==1)
		{
			cout<<temp<<endl; //<- print out temp should print out 0 0 0 >
		}
		if(type == 2)
		{
			int l,b,h;
			cin>>l>>b>>h; //<- type 2 test specified the l,b,h as user input, ie: 200 300 400>
			Box NewBox(l,b,h); //<- create Box type object using parametered constructor>
			temp=NewBox; //<- pass the object to temp (this is type Box object with default (all zero) constructor)>
			cout<<temp<<endl; //<- should print the user specified l, b, h>
		}
		if(type==3)
		{
			int l,b,h;
			cin>>l>>b>>h;//<- type 3 specified user input l,b,h>
			Box NewBox(l,b,h);//<- creates NewBox using Box class parameterized constructor>
			if(NewBox<temp) //<- test the overloaded operator < 
			{
				cout<<"Lesser\n"; //<- if the type2 test already done this might be the result>
			}
			else
			{
				cout<<"Greater\n";//<- if temp still use the first default constructor box class most likely this is the result>
			}
		}
		if(type==4)//<- test the CalculatedVolume() member function>
		{
			cout<<temp.CalculateVolume()<<endl; //<- if still using default constructed Box class for instantiating temp then the volume will be 0; otherwise it depends on user specified l,b,h>
		}
		if(type==5)//<- test Box instantiating using copy constructor of Box class>
		{
			Box NewBox(temp);//<- instantiating NewBox using Box class copy constructor by copying temp box object>
			cout<<NewBox<<endl; //<- if temp still using default constructor it shoul print 0 0 0; otherwise depends on user specified l,b,h>
		}

	}
}
```
This check2 function will be called by the `int main( )` function. If you don't need to understand how the testing works and choose to focus more how to solve the challenge can skip this part.

## Challenge Solution
This section consist of part by part solution. The whole code to the challenge as a full solution and test can be seen in the 
<!-- put the link to the Full Code Section here -->
1. Create class named Box:
```c++
class Box {};
```
2. There are three integers as private variables _length, breadth, width_
```c++
class Box{
    private:
        long long int l, b, h;
}
```
`NOTE:` 
1. The l,b,h are variable names for length, breadth, and height respectively
1. the use of `long long int` instead of just `int` as declaration of variable type is related to later member function called `CalculateVolume()` which returns type long long.

The `long long` type have bigger number limit but if l,b,h variables are type `int` then the return of the `CalculateVolume()` member function will still uses int limit in the calculation. Thus, to ensure the return of `CalculateVolume()` function will be `long long` type the inputs must be `long long int` to combine both `long long` higher number limit and non fractioned numbers of `int`.

3. Create constructors of the Box Class:

There are three types of constructors in this challenge:
1. default constructor: _*Box( )*_; This constructor should set _l = b = h = 0_
2. parameterized constructor: _*Box(int l, int b, int h)*_; which put the parameter to existing variables
3. copy constructor: _*Box(Box &B)*_; which make a copy of existing box type object.
```c++
class Box{
    private:
        long long int l, b, h;
    
    public:
        Box() //<- default constructor>
        {
            l = 0;
            b = 0;
            h = 0;
        }
    
        Box(int l_input, int b_input, int h_input) //<- parameterized constructor>
        {
            l = l_input;
            b = b_input;
            h = h_input;
        }
    
        Box(Box& B) //<- copy constructor>
        {
            l = B.l;
            b = B.b;
            h = B.h;
        }
}
```
4. Member Functions
Apart from the constructors here are some member function in the class:
+ `int getLength( )` => return the box's length
+ `int getBreadth( )` => return box's breadth
+ `int getHeight( )` => return box's height
+ `long long CalculateVolume( )` => return box's volume in long long number format.
```c++
class Box{
    private:
        long long int l, b, h;
    
    public:
        Box() //<- default constructor>
        {
            l = 0;
            b = 0;
            h = 0;
        }
    
        Box(int l_input, int b_input, int h_input) //<- parameterized constructor>
        {
            l = l_input;
            b = b_input;
            h = h_input;
        }
    
        Box(Box& B) //<- copy constructor>
        {
            l = B.l;
            b = B.b;
            h = B.h;
        }

        // methods
        int getBreadth() {return b;}
        int getLength() {return l;}
        int getHeight() {return h;}
        long long CalculateVolume() {return b*l*h;}
}
```
`NOTE:` 

1. The `CalculateVolume()` class member function returns `long long` type but this still depends on the b,l,h variables' type.
1. If l,b,h all are `int` type, then although the `CalculateVolume()` still returns `long long` type number but the result of `b * l * h` are still in `int` type thus still having lower limit than `long long` type.
1. This will be visible when the result of the `CalculateVolume()` is negative although the result of `b * l * h` operation is still under the `long long` type number limit.

To solve this problem then in the variable declaration of `l, b, h` must be declared as `long long int` to gain the feature of both types, the higher limit of `long long` type and the non fractionable of `int` type.

5. Operator Overload

Overloading operator basically looks alike making function which must have return type but the naming of this function must have `operator` keyword and combined with which operator symbol we want to alter its function (overload).

Here we wil overload two kinds of operator:
1. The internal *less than* operator (<)
```c++
// overload operators
        bool operator<(const Box& B) {//<- Box A < Box B is true if:>
            if (l < B.l) //<- A.l < B.l >
            {
                return true;
            }
            if (b < B.b && l == B.l) // <- A.b < B.b and A.l == B.l >
            {
                return true;
            }
            if (h < B.h && b == B.b && l == B.l) // <- A.h < B.h and A.l == B.l and A.b == B.b>
            {
                return true;
            }
            return false; // otherwise as default return false
            
        }
```
This will handle the operator if we want to compare two Box type objects. The return type is `boolean` but the implementation for instace in `cout<<` the `true` boolean value will printed as `1` and `false ` will be printed as `0`.
This `less than (<)` operator overload located as member function in public section of the `Box` class. The next operator overload is a bit different. 

2. The << operator

This `shift left (<<)` operator overload is a bit different. It required us to declare the overload as class member but define the feature outside the class. 

The class member declaration need to express it as `friend` as it is class member that will be defined later outside the class. 
```c++
friend ostream& operator<<(ostream& out, Box& B);
```
Then outside the class Box we define how the `cout<<Box` should print the length, breadth, and height values separated by single space.
```c++
ostream& operator<<(ostream& out, Box& B) {
    out << B.getLength() << " " << B.getBreadth() << " " << B.getHeight() << endl;
    return out;
}
```
This function definition is a free function which is not a member of any class or other entities. Thus this will be connected as `friend` inside the Box class. Fail to do this then the `<<` operator overload will invoke error that said: `operator overload << must be binary which requires three parameters`.

Combine the whole operator overload and all other component of class Box we get:
```c++
class Box{
    private:
        long long int l, b, h;
    
    public:
        Box() //<- default constructor>
        {
            l = 0;
            b = 0;
            h = 0;
        }
    
        Box(int l_input, int b_input, int h_input) //<- parameterized constructor>
        {
            l = l_input;
            b = b_input;
            h = h_input;
        }
    
        Box(Box& B) //<- copy constructor>
        {
            l = B.l;
            b = B.b;
            h = B.h;
        }

        // methods
        int getBreadth() {return b;}
        int getLength() {return l;}
        int getHeight() {return h;}
        long long CalculateVolume() {return b*l*h;}

        // overload operators
        bool operator<(const Box& B) {
            if (l < B.l)
            {
                return true;
            }
            if (b < B.b && l == B.l)
            {
                return true;
            }
            if (h < B.h && b == B.b && l == B.l)
            {
                return true;
            }
            return false;
            
        }

        friend ostream& operator<<(ostream& out, Box& B);
};

ostream& operator<<(ostream& out, Box& B) {
    out << B.getLength() << " " << B.getBreadth() << " " << B.getHeight() << endl;
    return out;
}
```
See that the `ostream&` need to be referenced type so as the `Box&` which will be defined how the information will be printed out.

## Full Code
```c++
#include <iostream>
#include <string>
using namespace std;

class Box {
    private:
        long long int l, b, h;
    
    public:
        Box() {
            l = 0;
            b = 0;
            h = 0;
        }
        Box(int lin, int bin, int hin) {
            l = lin;
            b = bin;
            h = hin;
        }
        
        Box(Box &B) {
            l = B.l;
            b = B.b;
            h = B.h;
        }

        // methods
        int getBreadth() {return b;}
        int getLength() {return l;}
        int getHeight() {return h;}
        long long CalculateVolume() {return b*l*h;}

        // overload operators
        bool operator<(const Box& B) {
            if (l < B.l)
            {
                return true;
            }
            if (b < B.b && l == B.l)
            {
                return true;
            }
            if (h < B.h && b == B.b && l == B.l)
            {
                return true;
            }
            return false;
            
        }

        friend ostream& operator<<(ostream& out, Box& B);
};

ostream& operator<<(ostream& out, Box& B) {
    out << B.getLength() << " " << B.getBreadth() << " " << B.getHeight() << endl;
    return out;
}

void check2()
{
	int n;
	cin>>n;
	Box temp;
	for(int i=0;i<n;i++)
	{
		int type;
		cin>>type;
		if(type ==1)
		{
			cout<<temp<<endl;
		}
		if(type == 2)
		{
			int l,b,h;
			cin>>l>>b>>h;
			Box NewBox(l,b,h);
			temp=NewBox;
			cout<<temp<<endl;
		}
		if(type==3)
		{
			int l,b,h;
			cin>>l>>b>>h;
			Box NewBox(l,b,h);
			if(NewBox<temp)
			{
				cout<<"Lesser\n";
			}
			else
			{
				cout<<"Greater\n";
			}
		}
		if(type==4)
		{
			cout<<temp.CalculateVolume()<<endl;
		}
		if(type==5)
		{
			Box NewBox(temp);
			cout<<NewBox<<endl;
		}

	}
}

int main() {
    check2();
    return 0;
}
```