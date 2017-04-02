This page describes how to install Python on your computer.

## Windows computers

If Python is not already installed on your Windows computer, then see the [downloads page](https://wiki.python.org/moin/BeginnersGuide/Download) of the Python Beginner's Guide.

VIDEO of installation, showing how to determine which installation package to download.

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

## How I installed Python3 alongside pre-installed Python 2 in Mac OS X

I already had Xcode installed, so I didn't need to do this.  If you do not have Xcode, then you should install it from the App Store.  It's free.  I believe the Xcode command line tools are now installed by default. You could heck this by entering `C++` at the command line; if it reports _command not found_, then you need to install the Xcode command line tools.

I followed [Install Python 3 on Mac OS X and use virtualenv and virtualenvwrapper](http://www.marinamele.com/2014/07/install-python3-on-mac-os-x-and-use-virtualenv-and-virtualenvwrapper.html).  The following is a summary of the commands I issued to get this done.

First, I entered `brew` at the command line to see if I had Brew already installed.  I didn't, so I installed brew with the following command.

~~~
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
~~~


