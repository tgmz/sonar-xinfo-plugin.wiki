Welcome to the sonar-xinfo-plugin wiki!

## History
In 1992 I started working as a PL/I developer. PL/I (Programming Language One) was developed by IBM in the 1960's. It is a multi purpose programming language designed for data processing, numerical computation and system programming. It is still heavily used for writing code which runs on IBM's Mainframe operating system "z/OS".

In these times developing PL/I code was a stressful process:
* Edit your [code](https://github.com/tgmz/sonar-xinfo-plugin/wiki/PL-I-Helloworld)
* Compile it by running a [script](https://github.com/tgmz/sonar-xinfo-plugin/wiki/JCL-Helloworld) which invokes the compiler
* In 9 out of 10 times this script ends with a return code 8 or higher which means the compiler detected an error
* You browse the [compiler listing](https://github.com/tgmz/sonar-xinfo-plugin/wiki/Compilelisting-Helloworld)
and scroll to the end where the compiler message summary is located.
* Especially when writing whole new code you see a bunch of "E-level messages" ("E" for "Error"). 
* You make a mental note of the line numbers of all errors. Or at least some if there are to many.
* Switch back to step 1, correct the errors and start all over
* Repeat the process until your compile script ends with return code 4 or 0.

Believe it or not: Many developers still work that way although modern tooling provides much better ways.

About 2010 when I have already switched to Java I stumbled across SonarQube and I use its community version ever since. When I found out there was also a PL/I plugin for SonarQube I tried it out but became disappointed soon.
* There are only 21 out-of-the-box rules
* Most of them are either trivial or do not apply to z/OS code

So i thought: I can write a better one.


