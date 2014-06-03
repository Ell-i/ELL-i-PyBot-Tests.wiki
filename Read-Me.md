# Robot Framework Setup
Conventions about the test suites, scripts and repository structure are discussed in the following sections.

* Environment Setup Prerequisites
* Repository Folder Structure
* Test Library Scripts
* Test Data Suites
* Git Cloning
* Run Tests

### Environment Setup Prerequisites
For detailed instruction of ***Robot Framework*** installation for particular operating system, please refer to [Installing Robot Framework][1]. For using Linux, please read below instructions.

- For using latest version (2.5 or higher) of ***Robot Framework*** test automation environment along with ***Python***, installing latest version (2.5 or higher) of ***Python*** is necessary. Latest version I am using is ***Python-2.7.6***.

- ***Robot Framework*** (version 2.7 or higher) needs to be installed. Package ***docutils*** is also necessary from *python documentation utilities for python* to read test suites written in ***.rest*** format. Please check latest version of ***docutils***, I am using version 0.11 from [docutils download][2]. These can be installed:

```
sudo pip install robotframework==2.8.4
cd /path/to/docutils
python setup.py install
```
### Repository Folder Structure
The git repository for tests itself contains the following folders:

* /run-tests
* /test-scripts
* /test-suites
* /arduino-functions

Where the /test-suites folder contains sub-folder for its own repository such as:

* /ELL-i-PyBot-Tests.wiki

**Note**
For using ***.rest*** file format, please install ***docutils*** package in your Linux Environment as mentioned earlier.

### Test Library Scripts
The test scripts for the test suites are written using python programming language ***.py*** extension.

### Test Data Suites
Each file in the wiki Pages (except for ***Home*** and ***Read Me*** pages) corresponds to the test suites for **Arduino** reference libraries and **Ell-i Runtime**, each containing several test cases. The test data follows one of the ***Robot Framework*** test data syntax, such as re-structured text format ***.rest*** extension for creating ***Setting***, ***Variable***, ***Test Case*** and ***Keyword*** tables.

### Git Cloning
Note that for the above git clone, you should have git account and also ***SSH*** configured for your git in your local machine. For configuring the git URL over ***ssh***, please refer to [SSH configuration][3]. This section describes cloning the above repository structure into your local machine:

The whole of ELL-i-PyBot-Tests as of now needs be git cloned to a certain folder structure:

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
Note the ***.wiki.*** part in clone URL for wiki pages. Also, the folders, such as ***/test-suites/*** which contains the wiki repository (requires its own commit, pull and push), ***test-results*** which is made locally after running the test suites and ***/arduino-functions/build/*** which contains ***.o*** & ***.so*** files are added to the ***.gitignore*** file, so that they are not committed to the repository and stay local to your machine.

```
# ELL-i Robot Framework
test-suites/
test-results/
arduino-functions/build/
```
**Useful links**
- Rebasing -> [Git best practices][5]
- Pull requests -> [Using pull requests][6]
- Git configuration -> [First time git setup][7]
- Git push configuration -> [Push.default matching or simple][8]

### Run Tests
The test data in test suites containing different cases and the test library scripts written for them in python have been targeted for its usage in ***Robot Framework Automation Testing***. For running the test cases on ***Robot Framework***, you should have it installed and configured on your local machine. For more information please visit [Robot Framework][4].

If you have ***Robot Framework*** installed on your machine, you should change directory to ***/absolute path to/ELL-i-PyBot-Tests/run-tests/*** and running test cases is as simple as running python scripts in Linux Command Line Interface e.g. Terminal:

```
./Test_Name (e.g. ./TimeMillis)
```
***Note:*** Please change the variable ***TESTPATH*** in every script file in folder ***/run-tests*** to change to your own absolute test path folder. Unfortunately, this has been hard coded until we find way to make it path independent.

For each test suite, executing a test suite as described above makes a separate folder with the name of test suite in local folder ***/test-results/*** which contains the test result files e.g. log.html, output.xml, report.html.

[1]: https://code.google.com/p/robotframework/wiki/Installation#Preconditions
[2]: https://pypi.python.org/pypi/docutils
[3]: https://help.github.com/articles/generating-ssh-keys
[4]: http://www.robotframework.org/
[5]: http://www.freelists.org/post/ell-i-developers/Git-best-practises-2-Rebasing-your-changes-on-the-elli-master
[6]: https://help.github.com/articles/using-pull-requests
[7]: http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup
[8]: http://stackoverflow.com/questions/13148066/warning-push-default-is-unset-its-implicit-value-is-changing-in-git-2-0