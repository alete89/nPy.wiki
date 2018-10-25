**nPy Sequence Table (ST)**

The ST represents the core of the nPy application. The table structure is a simple way to store information to configure system processes (it means is posible to put in order any proccess that you can run in a terminal) as much as to configure information to create a graphical menu.

The porpouse of its edditing table is to solve three diferents problems: firstone is to create a complex proccess sequence to run in a queue -with no maximum parameters defined-. Secondone is to create a graphical entrie in the main menu, and the thirdone is to do it friendly and a simple way.

The aim of it is to configure different proccesses needed, including any parameters for each one, and run all those process one after another, in a single click. The correct configuration will create an entrie in the main menu, and will create context menu for each parameter seted in the table.


**Sequence table: Properties**

This table has been designed with 7 columns:
- id: simple autonumeric id
- menu: is the first level name menu, is a string value
- submenu: is the second level name menu (submenu), is a string value
- submenu position: indicates the submenu position, is a integer value 
- sequence order: indicates the order of this proccess in the list, is a integer value 
- command: the system command will run, is a string value
- loop: to set how many times to run a proccess brefore to the next in the list, is an integer value

In the ST application, one proccess must be defined in one row. So, we define a list of proccess in ST. We number it, and execute in that ascending order.


**The Syntax of the Command String**

As simple as it looks, is posible to fill every gap in the command column. You can run a simple system command filling the cell. You can also run a complex command using parameters, exactly the same as you do in a regular system terminal. 

Is posible to create a context menu to set any diferent parameters on the fly for any command. To set a correct row in the ST is needed to know a simple syntax rule to define the string in the command column to create properly an a useful context menu. A tipical running command presents a very simple structure in a terminal. Usually we write commands as follows:

`user@I7-system ~ $ program [par 1] [par 2] ... [par n]`

In the command field the syntax is very similar with a small diference: replace [] for <>, and describe the parameter between them. Finally the command before must be written as follows:

`program <explanation for parameter 1> <explanation for parameter 2> ... <explanation for parameter n>`

The string beteween the < > will be shown in the graphic context menu as a short message, in a built dynamic form.
After those settings, nPy will be ready to launch lists of programs, commands, scrips, and so on. Anything you can launch from a terminal.


**ST and the Main Menu**

When a proccess is seted in the ST, one button is added in de the main menu. If the command seted in a row is a simple system command or program, nPy will launch immediately and will show the standard output. If the command has been seted with parameters, nPy will create a context menu before launching. 

At the Proccess tab, nPy shows two fields: Current Procsess and Standard Output. The firstone shows the current proccess in the list seted in ST. The second one is the Standard Output for each proccess in the list. 

Is posible to stop the proccess in the list and to continue with the next, using the 'kill proccess' button.




