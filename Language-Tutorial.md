# Language Tutorial
## The LCL code consists of the following parts:
1. Assigning the variable values
2. Writing the logical expressions
## Assigning the variable values

In order to declare a new variable you need to open the lclcode.txt file. Then you can start assigning values to the variables you create following the LCL Syntaxis. An example input would look like this:

A=1
B=0

-Note that the variable names, need to be uppercase in order to work, and values must be either 1 or 0.

In the case of assigning new variables in the GUI, you need to press the edit button on the top left corner. This will open a new screen where you can edit or assign new variables(See figure 2 in the GUI Instructions section). Once you are done, press the run button and the simulation will update.

## Writing the Logical Expressions
In order to declare a circuit in the simulation, the user must write the logical expression in the lclcode.txt file. Once open, the user can start declaring circuits following the LCL Syntaxis. An example circuit declaration would look like this:

E=CorD

M=DandNorG

F=(AxorE)nor(BandC)

-Note that variable names must be in uppercase letters and operations in lowercase, this will allow the LCL program to differentiate between variables and operations. 

In the case of declaring circuits in the GUI, the user must press the edit button in the top left corner of the screen. This will prompt a new screen where the user can start declaring or editing circuits (See figure 2 in the GUI Instructions section). Once done, press the run button and the simulation will update.

## Full Example LCL Code:

A = 1

B = 0

C = 1

D = AandBorC

E = CorD

F = (AxorE)nor(BxnorC)

## LCL Compilation and Execution Instructions:

1)Download zip file of LCL repository.

2)Unzip LCL repository file in an adequate location.

3)Open Terminal and cd into the directory containing the LCL files.

4)To create your LCL code, open and edit the text file: ‘lclCode.txt’

5)Save your changes to the ‘lclCode.txt’ file.

6)Now in the Terminal write: python LCLAPP.py and press ‘Enter’

7)After receiving successful confirmation message the your Java intermidiate code is ready
to be compiled and executed.

8)For Java compilation, in the Terminal write: 

‘javac -d runnable -sourcepath LCLCompilable LCLCompilable/app/LCLApplication.java’ and press ‘Enter’

9)To run your Java compiled code, in the Terminal write:

‘java -classpath runnable app.LCLApplication’ and press ‘Enter’.

10)You will be presented with a GUI showcasing your logical circuit simulation.

## GUI Instructions:
	
1)If you want to edit the inputs values or edit the logical circuit created, press the Edit Inputs button in right side of the navigation bar (See figure 1) .

2) You will be presented with a GUI showcasing your input values and the logical circuit code (See Figure 2).

3) Make the desired changes following the LCL code syntax.

4) Once finished press the Run button, a message will appear indicating either a successful Circuit Simulation or an error (See figure 3 & 4).

5) If there was no errors, you should see your new circuit shown in the GUI.

![](https://github.com/saleur/LCL/blob/master/Project%20Images/GUI_1.png)

Figure 1: LCL Circuit GUI

![](https://github.com/saleur/LCL/blob/master/Project%20Images/GUI_2.png)

Figure 2: Edit Circuit GUI.

![](https://github.com/saleur/LCL/blob/master/Project%20Images/GUI_3.png)

Figure 3: Success Message.

![](https://github.com/saleur/LCL/blob/master/Project%20Images/GUI_4.png)

Figure 4: Error Message.














