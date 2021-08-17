# Unittest — Framework unit testing:

## Unittest :
Unit Testing is the first level of software testing where the smallest testable parts of a software are tested. This is used to validate that each unit of the software performs as designed.The unittest unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, unittest supports some important concepts in an object-oriented way:

### Test Fixture:
A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.
### Test Case:
A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. Unittest provides a base class, TestCase, which may be used to create new test cases.
### Test Suite:
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.
### Test Runner:
A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.
### Usage:
* Import unittest
* Test name must start with test_
* From terminal run command: python file_name.py
### Basic Test Structure :

Unittest defines tests by the following two ways :
* Manage test “fixtures” using code.
* test itself.
### Outcomes Possible :

There are three types of possible test outcomes :
* OK – This means that all the tests are passed.
* FAIL – This means that the test did not pass and an AssertionError exception is raised.
* ERROR – This means that the test raises an exception other than AssertionError.

### Unit Testing Sample:

![Testing](https://user-images.githubusercontent.com/61469465/129766896-cdbf3ed5-8a1a-4786-a1af-efad5b19011a.JPG)