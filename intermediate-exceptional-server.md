# Intermediate Challenge: Multi Exception in Exceptional Server

By default C++ has multiple type of exception which the main objective is to enable the developers to handle them accordingly. It is a good practice to handle the raised exception (with catch) with approproate response in order to prevent runtime errors which will make the program crash.

Some will argue that the exception catching and handling is bad practice since the developers need to know if the program source code raised errors. However, when it comes to production phase it is imperative to make sure the program will still run correctly even as error or exception raised to ensure no further damage occurs.

## Where is the Exception Defined
All exception in C++ must adhere to its most base class the std::exception class. Meaning exception is exist in the std namespace. 
Meaning in the default setting to call exception requires the inclusion of syntax `std::` prior to the exception type. In order to make it easier developer can add `using namespace std;` on top of the source code. This will omit the `std::` syntax each time we want to throw exception.

From the [documentation of std::exception](https://en.cppreference.com/w/cpp/error/exception) there are some member function that must be also defined to each subclass of the exception.

* constructor
* destructor (virtual)
* operator= 
* what (virtual)

The most important here is `what` member function as this will be the most used. This function main objective is to returns an explanatory things on what is the exception is all about. 

## CHALLENGE: Exceptional Server
In the challenge there will be a class called `Server` which as the name explain it all to simulate a server. This is the code for the server.
```c++
#include <iostream>
#include <exception>
#include <string>
#include <stdexecpt>
#include <vector>
#include <cmath>

using namespace std;

class Server {
    private:
        static int load;
        /* 
        this private data type int is static thus can be accessed without any instantiation of 
        Server class into object
        */
    public:
        static int compute(long long A, long long B) {
            load += 1;
            //each time the server is called the load data will incremented to 1

            if(A <0) {
                // if the argument parameter A is negative then throw exception
                throw std::invalid_argument("A is negative");
                // exception is invalid_argument with argument msg="A is negative"
            }
            /* 
            Since the throw if executed will automatically push out the scope out from Server class
            thus else is not needed.

            Thus, when the A is not negative then the compute process is executed.
            */
           vector<int> v(A, 0);
           int real = -1, cmplx = sqrt(-1);
           if (B==0) throw 0;
           real = (A/B)*real;
           int ans = v.at(B);
           return real + A - B*ans;

        }
};
```
I know the notation on what the server is doing is less important compared to what it will throw. However, it is a good thing on find out why it will throw exception. 

The most clear is they will throw invalid_argument exception when the value of argument A is less than zero (negative). 

NOTE: The most peculiar in this code is using `std::invalid_argument` since you already declared `using namespace std;` earlier in the top of the code.

For information `std::invalid_argument` is a standard built in exception as inferred in the name using the `std::` namespace. Here is [documentation on std::invalid_argument](https://en.cppreference.com/w/cpp/error/invalid_argument).
The `throw std::invalid_argument("A is negative);` line above uses the constructor `invalid_argument(const char* what_arg);` from the class.

## CHALLENGE: Multiple (other) Exceptions
Here are some other challenges for catching these various exception and handling it:

- If the compute function runs fine with the given arguments, then print the result of the function call.
- If it fails to allocate the memory that it needs, print Not enough memory.
- If any other standard C++ exception occurs, print Exception: S where S is the exception's error message.
- If any non-standard exception occurs, print Other Exception.

As you can see that there are multiple types of exceptions, and in this challenge not all specific exceptions are mentioned. That is why we have standard C++ exception and non-standard exception handler in this challenge to address the appropriate all possible exception. This is important to avoid runtime error in the real world scenario.

Note that these exception unlike the exception thrown by the Server class above were thrown by the system in runtime. Depending often by the user inputs (where most exception risk comes from), the exception thrown can be so different. Meaning there are must be multiple alternative to handle different exception.

## FULL SOLUTION CODE
After examining the challenge here is the full code including the Server class to make it easier to read. NOTE that most of the member class function and data are static thus it can be accessed and used without any instantiation.
```c++
#include <iostream>
#include <exception>
#include <string>
#include <stdexcept>
#include <vector>
#include <cmath>
using namespace std;

class Server {
private:
	static int load;
public:
	static int compute(long long A, long long B) {
		load += 1;
		if(A < 0) {
			throw std::invalid_argument("A is negative");
		}
		vector<int> v(A, 0);
		int real = -1, cmplx = sqrt(-1);
		if(B == 0) throw 0;
		real = (A/B)*real;
		int ans = v.at(B);
		return real + A - B*ans;
	}
	static int getLoad() {
		return load;
	}
};
int Server::load = 0;

int main() {
	int T; cin >> T;
	while(T--) {
		long long A, B;
		cin >> A >> B;

		/* Enter your code here. */
        try {
            cout << Server::compute(A, B)<< endl;
			// NOTE: Server::compute is a static function thus does not need to instantiate Server
			// you can just call it right away usind namespace quotes Server::
			// Same is true fro Server::getLoad()

			// NOTE: catch here means detect any exception thrown anywhere in the calls from this body and handle it!

        } catch (std::invalid_argument const& e) {
			// catch std::invalid_argument exception thrown by the Server::compute function
            cout<< "Exception: " << e.what() << endl;

        } catch (const std::bad_alloc &aexc) {
			// catch the bad_alloc exception which is the error on memory allocation
			// this is because the Server::compute take long long as input parameter but returns int
            cout << "Not enough memory" << endl;
			// NOTE: this exception is thrown by compiler after we call Server::compute function 
			// this is not specified by ourselves in the try body

        } catch (const std::exception &exc) {
			// this catch handle all standard exception (there are many) that are not yet handled by other 
			// catches defined above!
			// Handle it by just printing what is the exception plus the word Exception: in front of the what() messange

            cout << "Exception: " << exc.what() << endl;

        } catch (...) {
			// this catch handles all NON-Standard exceptions (I suspect there also many)
			// handle it by printing "other exception"
            cout << "Other Exception" << endl;
        }

	}
	cout << Server::getLoad() << endl;
	return 0;
}
```