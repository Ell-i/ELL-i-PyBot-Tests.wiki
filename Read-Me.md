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

Where the /test-suites folder contains sub-folder for its own repository such as:
* /ELL-i-PyBot-Tests.wiki

## Cloning
This section describes cloning the above repository structure into your local machine:
* For cloning the git repository for tests, please run the following command:

  git clone git@github.com:Ell-i/ELL-i-PyBot-Tests.git

  Note that for the above git clone, you should have git account and also SSH configured for your git in 
  your local machine. For configuring the git url over ssh, please refer to [SSH configuration] 
  (https://help.github.com/articles/generating-ssh-keys)
* For cloning the wiki pages for tests, such as cloning /ELL-i-PyBot-Tests.wiki in git repository folder /test-suites, please run the following command:

  git clone git@github.com:Ell-i/ELL-i-PyBot-Tests.wiki.git

# Running test cases
The test data in test suites containing different cases and the test scripts written for them in python have been targeted for its usage in Robot Framework Automation Testing. For running the test cases on Robot Framework (RF), you should have RF installed and configured on your local machine. For more information regarding the RF, please visit [Robot Framework](http://www.robotframework.org/)

If you have robot framework installed on your machine, you should change directory to ../ELL-i-PyBot-Tests/test-suites/ELL-i-PyBot-Tests.wiki and running test cases is as simple as running following on linux terminal window:

pybot TEST_SUITE_NAME.reST (e.g. pybot TimeMillis.reST)