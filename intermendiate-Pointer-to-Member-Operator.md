# Pointer to Member Operator
The pointer-to-member operators `.*` and `->*` return the value of a specific class member for the object specified on the left side of the expression. The right side must specify a member of the class. The following example shows how to use these operators:

## Basic Exmaple
We will make a class and then make two syntaxes outside the class to access the class member using pointers:
```c++
#include <iostream>

using namespace std;

/* 
	learn about pointer to member operator
	.* and ->*
 */

// let's make a class for this test purpose
class Testpm
{
	public:
		// make some class member functions here 
		void m_func1() {
			// returns void no parameter needed
			// only cout this function name
			cout << "m_func1" << endl;
		}
		// next is class member but public variable
		int m_num; //<- this seems not a good practice.
};

/* 
now here is why we want to have pointer to member operator
pointer to member means it has the ability to access public class member
meaning I can access the class member of the Testpm class and refer to each address
of its public members (function and variable)

now let's have new function called pmfn which is essentially just do what m_func1 
in class Testpm do. */

void (Testpm::*pmfn)() = &Testpm::m_func1;

/* 
let's dissect the syntax above

Testpm:: means the next syntax exist in Testpm namespace thus it limits its scope inside the Testpm class
*pmfn means it declare 'pointer' called pmfn which means
it can refer to address of an object to access the value inside its memory address.

BUT in order to make this access the value not the address instead the right side declaration must be
reference type thus it uses '&' in &Testpm::m_func1

NOTE: Testpm:: namespace needed since we want to access non static function m_func1 which 
when not instantiated means it exist only in Testpm class scope.

why the assignment Test::*pmfn uses () to enclose them? 
ANSWER: because '*' binds less tightly than the function call 
thus in order to ensure that the  */

/* 
Now using the pointer to member on variable
*/
int Testpm::*pmd = &Testpm::m_num;

/* 
let's dissect the syntax above

Testpm:: means the next syntax exist in Testpm namespace thus it limits its scope inside the Testpm class
*pmd means it declare 'pointer' called pmd which means
it can refer to address of an object to access the value inside its memory address.

BUT in order to make this access the value not the address instead the right side declaration must be
reference type thus it uses '&' in &Testpm::m_num

NOTE: Testpm:: namespace needed since we want to access non static function m_func1 which 
when not instantiated means it exist only in Testpm class scope.*/

// now we will show how to call the pointer to member

int main() {
	/* 
	First I still need to instantiate the class Teestpm since non of the class member is static
	
	I will create two type instantiation, the direct and the pointer class instatiation */

	// conventional direct instantiation
	Testpm AtestPm;

	// pointer instatiation 
	Testpm *pTestPm = new Testpm;

	/* 
	NO constructor thus no parameters need to be set in instatiations
	
	Now this is the main part of this course how to access the member pointer function (pmfn) and data (pmd)
	
	REMEMBER for conventional instantiation the operator is '.*'
	and for pointer instantiation the operator is '->*' */

	// access the member function pmfn
	(AtestPm.*pmfn)();
	(pTestPm->*pmfn)();
	// NOTE: parentesis needed as the * is less tightly than the function call

	// assign and access the member function data
	AtestPm.*pmd = 1;
	pTestPm->*pmd = 2;

	cout << AtestPm.m_num << endl << pTestPm->m_num << endl;

	/* 
	NOTE: as pmd is pointer to class member when I call cout for 
	m_num for each AtestPm and pTestPm it still print out each assigned values:
	1 for AtestPm m_num
	2 for pTestPm m_num
	
	as the pTestPm is instatiated with pointer thus dynamically allocated its memory 
	we can call delete to clear this pointer*/
	delete pTestPm;
	return 0;
}
```
Here is the run result
```
USER@DESKTOP-M00RACLE MINGW64 /e/Cpls/sandbox/source (main)
$ ./main
m_func1
m_func1
1 <-this is the cout of AtestPm.m_num
2 <- this is the cout of pTestPm->m_num
```

