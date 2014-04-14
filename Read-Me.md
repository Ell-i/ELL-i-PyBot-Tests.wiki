Conventions about the test cases, scripts and repository structure is discussed in the following sections.

# Test Cases
Each file in the wiki Pages (except for 'Home' and 'Read Me' pages) corresponds to the test suites for arduino reference libraries, each containing several test cases. The test data follows one of the robot framework test data syntax, such as re-structured text format (.reST extension) for creating Setting, Variable, Test Case and Keyword tables.

# Test Scripts
The test scripts for the test suites are written using python programming language '.py extension'.

# Repository Structure
The git repository for tests itself contains the following folders:

* /test-scripts
* /test-resources
* /test-libraries
* /test-suites

Where the test-suites folder contains sub-folder for its own repository such as:
* /ELL-i-PyBot-Tests.wiki

## Cloning