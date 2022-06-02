# C++ Challenge: Custom Exception Class for Inherited Code Case

[The challange web page](https://www.hackerrank.com/challenges/inherited-code/problem?isFullScreen=true)

## The Problem
You inherited a piece of code that performs username validation for your company's website. The existing function works reasonably well, but it throws an exception when the username is too short. Upon review, you realize that nobody ever defined the exception.

The inherited code is provided for you in the locked section of your editor. Complete the code so that, when an exception is thrown, it prints Too short: n (where is the length of the given username). 

## Initial Code that Lead to Problem
Here is the initial code :
```c++
#include <iostream>
#include <string>
#include <sstream>
#include <exception>
using namespace std;

/* Define the exception here */

bool checkUsername(string username) {
	// check if username is valid.
	// NOTE: to be valid username must be at least 5 char(s) long
	// to be valid the username does not contain two or more 'w' side by side (I know this is ridiculous)
	bool isValid = true;
	int n = username.length();
	if(n < 5) {
		throw BadLengthException(n); // <- this required a custom exception handler with input parameter int n (n is the length of the given invalid username)>
	}
	for(int i = 0; i < n-1; i++) {
		if(username[i] == 'w' && username[i+1] == 'w') {
			isValid = false;
		}
	}
	return isValid;
}

int main() {
	int T; cin >> T;
	while(T--) {
		string username;
		cin >> username;
		try {
			bool isValid = checkUsername(username);
			if(isValid) {
				cout << "Valid" << '\n';
			} else {
				cout << "Invalid" << '\n';
			}
		} catch (BadLengthException e) { //<- when too short username is detected this catch will be called>
			cout << "Too short: " << e.what() << '\n'; //<- this will invoke compiler error since BadLengthException.what() member function is not defined!>
		}
	}
	return 0;
}
```
Our main task is to make a custom exception handler. The exception handler must inherit the superclass Exception and then override (some) inherited member functions to suit our needs.

In our case the exception should be able to show the length of the username that makes the system throws exception.

## Solution
Here are the steps to provide solution.
1. In order to create custom exception handler we can opt to make struct or class that inherit the superclass exception (std::exception)

The `class std::exception` has two constructor which are default (no params) and parameterized constructor. 
The other member functions outside constructors that are public are:

1. `overloading operator=` which is the copy exception like if exception e = (exception) f thus e copied f
2. `virtual ~exception` which is the destructor of the exception instance
3. `virtual what()` which is the function to handle exception, this can range from print out message or make calculation.

Here is the class BadLengthException which instatiated when exception is catched:
```c++
class BadLengthException: public exception {
	//class BadLengthException extends superclass std::exception class
	private:
		int n; //<- this is the username char length variable>
	public:
		// constructor
		BadLengthException(int length)
		{
			// this catch the username char length to be displayed later in the message.
			n = length;
		}

		//override what() member function which is called when displaying exception error.
		int what() //<- this is anomali since what supposed to be const char* type>
		{// <- this is not really override rather than creating new member function from scratch and not implement virtual function what() from superclass>
			return n;
			// NOTE: we don't print out the whole sentence "invalid char length=" 
			// instead the exception handler only limited to return the length of username char(s) 
			// that makes the username invalid
		}
};
```
See there are still some thing to clear up. However, the class above will handle all the challenge requirements just fine. It will return the number of char(s) the username have that makes it invalid. That is the requirement as exception handler in this case.

However, the main question for further research is that the overidden the `what()` member function of the `std::exception` class should not change the return type. Even as the `what()` member function in a virtual but its return type is already specified as char*. In my case I altered the return type for the `what()` member function for the `BadLengthException` class as the exception handler. 

This should not be possible if any, and at least even it can be done it is not a best practice I presume. 

## FULL CODE (SOLVED)
Here is the full solved code:
```c++
#include <iostream>
#include <string>
#include <sstream>
#include <exception>
using namespace std;

/* Define the exception here */
class BadLengthException : public exception {
    int n;
    public:
        BadLengthException(int length)
        {
            n = length;
        }
        
        int what()
        {
            return n;
        }
        
};

bool checkUsername(string username) {
	bool isValid = true;
	int n = username.length();
	if(n < 5) {
		throw BadLengthException(n);
	}
	for(int i = 0; i < n-1; i++) {
		if(username[i] == 'w' && username[i+1] == 'w') {
			isValid = false;
		}
	}
	return isValid;
}

int main() {
	int T; cin >> T;
	while(T--) {
		string username;
		cin >> username;
		try {
			bool isValid = checkUsername(username);
			if(isValid) {
				cout << "Valid" << '\n';
			} else {
				cout << "Invalid" << '\n';
			}
		} catch (BadLengthException e) {
			cout << "Too short: " << e.what() << '\n';
		}
	}
	return 0;
}
```