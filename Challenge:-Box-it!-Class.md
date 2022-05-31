This is a challenge from the [Hackerank Box it!](https://www.hackerrank.com/challenges/box-it/problem?isFullScreen=true)

# The Challenge
Design a class named Box whose dimensions are integers and private to the class. The dimensions are labelled: length , breadth , and height.
## Constructors
There will be three types of constructors:
1. The default constructor: Box(); sets l=b=h=0
1. The parameterized constructor: Box(int l, int b, int h); sets l to int l, b to int b, and h to int h.
1. The copy constructor: Box(Box &B); set l=B.l, b = B.b, and h = B.h.

## Member Functions
Apart from the above, the class should have these functions:

1. int getLength( ) - Return box's length
1. int getBreadth( ) - Return box's breadth
1. int getHeight( ) - Return box's height
1. **long long CalculateVolume( ) - Return the volume of the box**

**NOTE** that _CalculateVolume( )_ has long long format but the components to calculate this has int type values (l,b,h).

## Operator Overloads
First we need to overload the `Box1 < Box2` operator.

# Tests
Here is the part of the test used in this challenge

# Code
