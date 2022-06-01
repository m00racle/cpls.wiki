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

```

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