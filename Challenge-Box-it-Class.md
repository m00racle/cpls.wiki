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
