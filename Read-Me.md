# Robot Framework Setup
Conventions about the test suites, scripts and repository structure are discussed in the following sections.

* Environment Setup Prerequisites
* Folder Structure
* Repository Structure
* Test Scripts
* Test Suites
* Git Cloning
* Run Tests

### Environment Setup Prerequisites:

For detailed instruction of Robot Framework installation for particular operating system, please refer to [Installing Robot Framework][1]. For using Linux, please read below instructions.

- For using latest version (2.5 or higher) of *Robot Framework* test automation environment along with *Python*, installing latest version (2.5 or higher) of *Python* is necessary. Latest version I am using is Python-2.7.6.

- Robot framework (version 2.7 or higher) needs to be installed. Package *docutils* is also necessary. Please check latest version of docutils, I am using version 0.11 from [docutils download][2] from These can be installed like:

```
sudo pip install robotframework==2.8.4
sudo pip install docutils
```
### Folder Structure

The whole of ELL-i-PyBot-Tests as of now needs be git cloned to a very specific folder structure:

```
cd ~
mkdir Ell-i
cd Ell-i
git clone git@github.com:Ell-i/ELL-i-PyBot-Tests.git
cd ELL-i-PyBot-Tests
mkdir test-suites
cd test-suites
git clone git@github.com:Ell-i/ELL-i-PyBot-Tests.wiki.git
```
Note the *.wiki.* part in clone URL for wiki pages.

### Repository Structure

The git repository for tests itself contains the following folders:

* /run-tests
* /test-results
* /test-scripts
* /test-resources
* /test-libraries
* /test-suites

Where the /test-suites folder contains sub-folder for its own repository such as:

* /ELL-i-PyBot-Tests.wiki

**Note**
For using *.rest* file format, please install *docutils* package in your Linux Environment.

### Test Scripts
The test scripts for the test suites are written using python programming language '.py extension'.

### Test Suites
Each file in the wiki Pages (except for 'Home' and 'Read Me' pages) corresponds to the test suites for Arduino reference libraries, each containing several test cases. The test data follows one of the robot framework test data syntax, such as re-structured text format (.rest extension) for creating Setting, Variable, Test Case and Keyword tables.

### Git Cloning
This section describes cloning the above repository structure into your local machine:
- For cloning the git repository for tests, please run the following command:
  git clone git@github.com:Ell-i/ELL-i-PyBot-Tests.git

  Note that for the above git clone, you should have git account and also SSH configured for your git in 
  your local machine. For configuring the git url over ssh, please refer to [SSH configuration] 
  (https://help.github.com/articles/generating-ssh-keys)

- For cloning the wiki pages for tests, such as cloning /ELL-i-PyBot-Tests.wiki in git repository folder /test-suites, please run the following command:
  git clone git@github.com:Ell-i/ELL-i-PyBot-Tests.wiki.git

### Run Tests
The test data in test suites containing different cases and the test scripts written for them in python have been targeted for its usage in Robot Framework Automation Testing. For running the test cases on Robot Framework (RF), you should have RF installed and configured on your local machine. For more information regarding the RF, please visit [Robot Framework](http://www.robotframework.org/)

If you have robot framework installed on your machine, you should change directory to /absolute path to/ELL-i-PyBot-Tests/run-tests/ and running test cases is as simple as running the scripts on linux terminal window:

./Test_Name (e.g. ./TimeMillis)

Note: Please change the variable 'TESTPATH' in every script file in folder /run-tests to change to your own absolute test path folder.

For each test suite, a seperate folder with the name of test suite is made in /test-results/ which contains the test result files e.g. log.html, output.xml, report.html.


[1]: https://code.google.com/p/robotframework/wiki/Installation#Preconditions
[2]: https://pypi.python.org/pypi/docutils