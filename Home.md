Welcome to the sonar-xinfo-plugin wiki!

# History
In 1992 I started working as a PL/I developer. PL/I (Programming Language One) was developed by IBM in the 1960's. It is a multi purpose programming language designed for data processing, numerical computation and system programming. It is still heavily used for writing code which runs on IBM's Mainframe operating system "z/OS".

In these times developing PL/I code was a stressful process:
* Edit your [code](https://github.com/tgmz/sonar-xinfo-plugin/wiki/PL-I-Helloworld)
* Compile it by running a [script](https://github.com/tgmz/sonar-xinfo-plugin/wiki/JCL-Helloworld) which invokes the compiler
* In 9 out of 10 times this script ends with a return code 8 or higher which means the compiler detected an error
* You browse the [compile listing](https://github.com/tgmz/sonar-xinfo-plugin/wiki/Compilelisting-Helloworld)
and scroll to the end where the compiler message summary is located.
* Especially when writing whole new code you see a bunch of "E-level messages" ("E" for "Error"). 
* You make a mental note of the line numbers of all errors. Or at least some if there are to many.
* Switch back to step 1, correct as many errors you can and start again
* Repeat the process until your compile script ends with return code 4 or 0.

Believe it or not: Many developers still work that way although modern tooling provides much better ways.

About 2010 when I have already switched to Java I stumbled across SonarQube and I use its community version ever since. When I found out there was also a PL/I plugin for SonarQube I tried it out but became disappointed soon.
* There are only 21 out-of-the-box rules
* Most of them are either trivial or do not apply to z/OS code

So i thought: I can write a better one.

# Principle: Let the compiler do the job!
I soon found out that the default way of SonarQube plugins (simply parsing the source code) will not work for ancient languages like PL/I or COBOL. If you are interested, here are my thoughts on [why](https://github.com/tgmz/sonar-xinfo-plugin/wiki/why). On the other hand the Enterprise PL/I Compiler can provide all the information necessary.

## Make the compiler noisy
### Example
Consider this piece of PL/I code:

```
 COND: PROC OPTIONS(MAIN); /* Equivalent to 'public static void main(String args[])' in Java */
 DECLARE I0 BIN FIXED(31) INIT(1); /* A integer variable with value 1 */

 IF (IO = 1) /* Notice the typo: "O" instead of zero! */
 THEN
    PUT SKIP LIST ("I0 = " || I0); /* Equivalent to 'System.out.println("I0 = " + I0)' in Java */

 END COND;
```

If you run this code the output will be empty and it will take you some time to figure out why, until you look at the compile listing where you find the answer:

```
  IBM1039I I       7.0    Variable IO is implicitly declared.
```

If the PL/I compiler stumbles across an undeclared variable it implicitly declares it with attributes depending on its first letter. In this case, IO becomes a ``smallint`` variable with value zero which explains why the THEN clause isn't executed. The compiler issues a message but only as information (an "I level message"). And _no_ PL/I developer looks at the compile listing if its return code is 0 ;-). Even return code 4 which means the compiler issued at least one warning (or "W level message") is considered as "Fine. Maybe I have a look at the warning later on but now I have to test the code".

Since version 4 IBM's compiler provides options designed for quality assurance. They are all suboptions to the ``RULES`` directive. E.g. ``RULES(NOLAXDCL)`` let the compiler flag undeclared variables. If you would have invoked the PL/I compiler with this option, you would have received a slightly different message:

```
 IBM1373I E       7.0    Variable IO is implicitly declared.
```

The text is the same but this time it is an error or "E level message" and you as the developer are forced to deal with it because in this case the compiler does not produce executable code.

To be honest this example refers to a time long gone: ``RULES(NOLAXDCL)`` is now the default. But it serves well for explaining the idea.

## Don't parse the source code, parse the compile listing
The compiler output is meant to be read by humans. It differs with every compiler release and changing a single option can lead to a completely different output. Now it's the time to introduce another option: ``XINFO(XML)``.

This option let the compiler produce an additional listing, containing a small extract of the original listing, but _in XML format_. And parsing XML is easy. This is what this option produces for the example above::

```
<PACKAGE> 
   <FILEREFERENCETABLE> 
      <FILECOUNT>1</FILECOUNT> 
      <FILE> 
         <FILENUMBER>1</FILENUMBER> 
         <FILENAME>ZXP.ZDEV.PLI(COND)</FILENAME> 
      </FILE> 
   </FILEREFERENCETABLE> 
   <MESSAGE>
      <MSGNUMBER>IBM1373I E</MSGNUMBER>
      <MSGLINE>7</MSGLINE>
      <MSGFILE>0</MSGFILE>
      <MSGTEXT>Variable IO is implicitly declared. </MSGTEXT>
   </MESSAGE>
</PACKAGE>
```

# The SonarQube command line client
Assume you are familiar with invoking SonarQube in a Maven build (or Gradle respectivly). How to to do this for PL/I? The answer is the SonarQube command line client. Simply download it [here](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/sonarscanner/) and execute ``sonar-scanner.bat -h`` to receive further instructions.