# Coding Standard(Python)
### Introduction:
Coding standards are the set of guidelines defined for a specific language that recommend style, practices to be followed for each piece of code in a programming language.Generally it includes guidelines for naming conventions for variables, formatting and indentations, comments, file naming etc.

### Why coding standards?
* Your peer programmers have to understand the code you produce.A coding standard acts as the blueprint for all the team to decipher the code.

* Simplicity and clarity achieved by consistent coding saves you from common mistakes.

## (i) Indentation:
Python uses indentation to indicate a block of code.Use 4 spaces per indentation level.

**Example:**

if (this_is_one_thing and

….that_is_another_thing):

….do_something()

 
 
### (ii)Comment:
Comments starts with a #, and Python will ignore them:

**Example**

#This is a comment

print("Hello, World!")


### (iii)File Naming Conventions:
**(a) Variable Name:**
A variable can have a short name (like x and y) or a more descriptive name (age, carname, total_volume). Rules for Python variables:

* A variable name must start with a letter or the underscore character

* A variable name cannot start with a number

* A variable name can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ )

* Variable names are case-sensitive (age, Age and AGE are three different variables)

**Example:**

customer_profile

_customer_profile

For Boolean type variables start with “is/has/have”. (if it’s not necessary then you can use a general naming convention).

**Example:**is_customer = False

**(b)Constants Name:**
Constants are usually defined on a module level and written in all capital letters with underscores separating words.

**Example:**

PI = 3.14

GRAVITY = 9.8

SPEED_OF_LIGHT
 
**(c)Method Name:**

There are certain rules we need to follow while naming a function in Python.

**Rule-1:** We should write the Python method  name with all lower case characters.

**Rule-2:** Do not use uppercase characters while naming a function in python.

**Rule-3:** Use underscore(_) in between the words instead of space while naming a function.
 
**Example:**

def my_function():

print("This is the way we should use the function name")
 
 
**(d)Package and Module Names:**

Package or module name should in lower case and short. For multiple word variable the should in “lower_case_with_underscores”.

**(e)Class Name:**

Class names should normally use the Pascal Casing convention.

**Example:**

class MyClass:

….x = 5

**(f)Exception Names:**
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

