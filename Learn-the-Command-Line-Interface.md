At a minimum, you should learn the following UNIX commands for this course.

command |        description       |  example
--------|--------------------------|---------------------------
pwd     | print working directory  | pwd
cd      | change directory         | cd basics
cp      | copy file or directory   | cp ex2.cpp ex3.cpp
mv      | move file or directory   | mv hello.cpp bye.cpp
rm      | remove file or directory | rm a.out
mkdir   | make directory           | mkdir basics
rmdir   | remove directory         | rmdir basics

You also need to know how to use the following special symbols inside file system path names.

symbol |       meaning     | example
-------|-------------------|---------------
   .   | current directory | ./a.out
  ..   | parent directory  | cd ..
   ~   | home directory    | rm ~/a.out

__command completion__

One helpful feature of the terminal window is called _command completion_. If you press tab in the command line, the system will try to complete what you are typing by looking for a matching filename.

__command history__

Another helpful feature is called _command history_. This feature allows you to access a record of commands that you previously entered. Use the up and down arrow keys to scroll through the command history. Press enter at any previously entered command to run it again.

### Experience Working Python


TODO from here

This section explains how to write, compile and run a simple C++ console program in your remote Cloud9 workspace. The program is called a _hello program_ because when it runs, it prints _hello_.

Create a file named _hello.cpp_ in your Cloud9 workspace and fill it with the following contents.

~~~
#include <iostream>

using namespace std;

int main(int argc, char * args[]) {
    cout << "hello\n";
    return 0;
}
~~~

From a Cloud9 terminal window, run the following command to compile _hello.cpp_.

~~~
c++ hello.cpp
~~~

The above command generates an executable file named _a.out_. To run this file, issue the following from the command line.

~~~
./a.out
~~~