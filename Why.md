# Why is it so difficult to analyze COBOL or PL/I code?

Ancient programming languages like COBOL, Fortran or PL/I are less strongly structured than e.g. Java or C#. In this context "structured" refers to the hierarchy of formal languges, famous linguist Naom Chomsky published in 1956:

![image](https://github.com/tgmz/sonar-xinfo-plugin/assets/6095745/19151687-15f3-4f51-b5e9-bc5810bfba6a)

Most custom scanners are based on tools like lex and yacc which require the language to be at least context-free.

* This makes it comparatively easy to write scanners for Java or C# based on tools like lex and yacc
* Fortran and PL/I are known to be context-sensitive and _not_ context-free.
* This means no such scanner will ever support PL/I in it‘s full strength

In 30 years of writing COBOL and PL/I code I came to the conclusion: The only reliable scanners are IBM‘s Enterprise compilers.
