This course requires Python3.  This page describes how to install Python 3 on your computer.

## Windows computers

If Python is not already installed on your Windows computer, then see the [downloads page](https://wiki.python.org/moin/BeginnersGuide/Download) of the Python Beginner's Guide.

TODO: Video of installation, showing how to determine which installation package to download.

## OS X and Linux computers

Later version of Mac OS X and many distributions of Linux include Python pre-installed.  However, it's a good idea to check that Python is installed and ready for use.  To do this, open a command line window, also call a _terminal window_, and enter the command to run the Python command line interpreter as follows.

~~~
python
~~~

If it leaves you at the Python command line, signified by 3 _greater than_ symbols, then Python is installed.  You can exit the command line interpreter by holding down the control key and pressing the D key.  (This inserts an _end of file_ character into the command line's input stream.)

If instead you receive a message saying _command not found_, or something to that effect, then Python is not installed on your system.  See the [downloads page](https://wiki.python.org/moin/BeginnersGuide/Download) of the Python Beginner's Guide for installation instructions.

* [Windows demonstration video]()
* [OS X demonstration video]() 
* Linux is similar to OS X.

## How to install Python3 in Mac OS X to exist alongside pre-installed Python 2

The command line tools from Xcode are needed.  If you do not have Xcode, then you should install it from the App Store.

After installing Xcode, run `xcode-select --install` in the terminal command line to install the command line tools.

You need to install Brew.  Enter `brew` at the command line to see if you have Brew already installed.  If the command isn't found, install it with the following command.

~~~
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
~~~

Now, you can run python3 with the following command.

~~~
python3
~~~

## Virtual Python3 environment

If you will work in the lab machines, you may need to setup Python3 to run in a virtual environment.
At some point, you may need to install a Python module,
which requires administrator privileges.
Because you do not have administrator privileges in the lab,
you will need to do a _local install_ of Python3 and then run it in a _virtual environment_,
which is an instance of the command line interpreter that can be modified by a non-admin user account.

It is also a good way for a group of developers to work together because it allows the
developers to create a more uniform development environment.
See [[Working in a Python3 Virtual Environment]] for instructions on how to set this up.
