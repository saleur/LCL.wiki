# Language Reference Manual
## Applications Included:
a)[LCLAPP.py](https://github.com/saleur/LCL/blob/master/LCLAPP.py) - This translates the LCL code found in the ‘lclcode.txt’ file and creates the required Java files that need to be compiled and ran using the Java Compiler.
## Requirements:
1. LCL Code in the lclcode.txt file.
2. Latest Java JDK installed(Java 9 or higher).
3. Python 2.7 installed.
4. Files found in LCL repository.
## Application Execution:
When the above requirements are met run LCLApp.py and then run the following Java terminal commands from within the LCL directory:
1. javac -d runnable -sourcepath LCLCompilable LCLCompilable/app/LCLApplication.java
2. java -classpath runnable app.LCLApplication
Code Rules: 
Input and Circuit Declaration Name
-Both input and circuit declarations names must be a capital letter from  A-Z.
## Input Declaration:
-Input declaration follow the following scheme:

InputName = Value

## Value:
-A value can be either '1' or '0'
## Circuit Declaration:
* Circuit Declarations follow the following scheme:

CircuitName = ‘InputName or PreviousCircuitName’ ‘operation’  ‘InputName or PreviousCircuitName’
* Note: Circuit Declarations can have multiple operations chained together and the use of parentheses is allowed for clearer reading of the code.
## Operations:
-These are the valid operations which must be written in lowercase:
1. and - for AND operation
2. or - for OR operation
3. xor - for XOR operation
4. nand - for NAND  operation
5. nor - for NOR operation
6. xnor - for XNOR operation
