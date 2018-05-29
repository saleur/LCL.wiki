# Language Architecture
![](https://github.com/saleur/LCL/blob/master/Project%20Images/Language%20Architecture.jpg)

## LCL Code
The code written by the user. Here the user specifies the inputs and logical circuits it he wants to simulate.

## PLY
This is an implementation of a lexer and parser tools written for Python.

## Lexer
This tokenizes everything in the LCL Code and sends it to the parser.

## Parser
The parser verifies the language grammar rules and uses a translator script to transform the LCL code into the Java code.

## Java Intermediate Code
This holds the essential LCL application. Here the GUI is built along with all the logical circuits given by the parser.

## Java Compiler and LCL GUI Application
Even though this isn’t technically part of the translation, the Java compiler takes the java intermediate code and generates a java file that contains the LCL GUI Application which can be ran to simulate the logical circuits.

# How the LCL Module Interfaces Work
## The LCL Architecture works in the following way:
1. First the user writes code in the lclcode.txt file following the LCL grammar.
2. Then the user runs the LCL translator which reads the LCL code in the lclcode.txt file and is sent to the PLY Lexer which tokenizes the code and which is later sent to the PLY Parser which parses it.
3. When the PLY Parser finishes the Java Intermediate is created.
4. The Java Intermediate Code creates the GUI and logical circuits.
5. After the code is ready, the user can compile it using the Java Compiler.
6. The LCL GUI Application can be executed to simulate the logical circuits.

