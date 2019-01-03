**nPy Sequence Table (ST)**
---------------------------
The ST represents the core of the nPy application. The table structure is a simple way to store information to configure system processes (it means is possible to put in order any process that you can run in a terminal) as well as to configure information to create a graphical menu.

The purpose of its editing table is to solve three different problems: first one is to create a complex process sequence to run in order, with no maximum parameters defined. Second one is to create a graphical options in the main menu, and the third one is to do it friendly and a simple way.

The aim of it is to configure different processes needed, including any parameters for each one, and run all those process one after another, in a single click. The correct configuration will create a button in the main menu, and will create context menu for each parameter setted in the table.


**Sequence table: Properties**
------------------------------
This table has been designed with 7 columns:

- _id_: simple auto numeric id
- _menu_: is the first level name menu, is a string value
- _submenu_: is the second level name menu (sub menu), is a string value
- _submenu position_: indicates the sub menu position, is a integer value 
- _sequence order_: indicates the order of this process in the list, is a integer value 
- _command_: the system command will run, is a string value
- _loop_: to set how many times to run a process before to the next in the list, is an integer value

In the ST application, one process must be defined in one row. So, we define a list of process in ST. We number it, and execute in that ascending order.


**Command String Syntax**
-------------------------
As simple as it looks, is possible to fill every gap in the command column. You can run a simple system command filling the cell. You can also run a complex command using parameters, exactly the same as you do in a regular system terminal. 

Is possible to create a context menu to set any different parameters on the fly for any command. To set a correct row in the ST is needed to know a simple syntax rule to define the string in the command column to create properly an a useful context menu. A typical running command presents a very simple structure in a terminal. Usually we write commands as follows:

`user@I7-system ~ $ program [par 1] [par 2] ... [par n]`

In the command field the syntax is very similar with a small difference: replace [] for <>, and describe the parameter between them. Finally the command must be written as follows:

`program <explanation for parameter 1> <explanation for parameter 2> ... <explanation for parameter n>`

The string between the < > will be shown in the graphic context menu as a short message, in a built dynamic form.
After those settings, nPy will be ready to launch lists of programs, commands, scripts, and so on. Anything you can launch from a terminal.


**Setting and ordering the main menu**
---------------------------------------
Is possible to configure the main menu arbitrarily filling correctly the columns _menu_, _submenu_, _submenu position_ and _sequence order_.

If we consider a menu and its submenus as a set and subsets system, we can order the information as levels. nPy has been create to configure until a second level (as a third level we have the context menu).

The _menu_ column is a string type value, and will show the text at the front of the main menu. This is the first level.

A second level is given by the values _submenu_ and the _submenu position_: _submenu_ is a string type value and its button will be shown inside the first level. Its corresponding _submenu position_ indicates the position in that menu and it is marked with a integer value.

_A Simple Example_

The next exmaple will creat two buttons in the main menu: _Draw program_ and _Example Menu_. Inside the _Example Menu_ option, will be listed three buttons: _Sequence test_, _Python parameters test_ and _Python GPS_.

Inside the _Sequence test_ submenu nPy will run three process ordered by _submenu position_.

`
id;menu;submenu;posicion en menu;orden en secuencia;comando;loop
1;Draw program;gimp;1;1;gimp;1
2;Example Menu;Sequence test;1;2;python /home/alete/git/PyCGI/scripts/simple_print.py;1
3;Example Menu;Sequence test;2;3;python ./scripts/print_loop.py;1
4;Example Menu;Sequence test;3;4;python ./scripts/donde.py;1
5;Example Menu;Python parameters test;2;1;python ./scripts/parameters.py <un param><otro param>;1
6;Example Menu;Python GPS;4;1;python ../../Desktop/donde.py;1
`

Finally, there is no limit defined to add files to theST.


**ST and the Main Menu**
------------------------
When a process is setted in the ST, one button is added in the main menu. If the command setted in a row is a simple system command or program, nPy will launch immediately and will show the standard output. If the command has been setted with parameters, nPy will create a context menu before launching. 

At the process tab, nPy shows two fields: _Current Process_ and _Standard Output_. The first one shows the current process in the list setted in ST. The second one is the standard output for each process in the list.

Is possible to stop any process and to continue with the next, using the _kill process_ button.


**A single execution process**
------------------------------
A list of processes will be executed in order, one after another. It means something important: nPy can't launch more than one process setted in the ST at a time. This point has been a design decision to guarantee nPy -as a launcher program- does not modify or interfere anything on a running current process.

A single execution program will create a simple button with no context menu. It means the sequence will start immediately showing the output. 


**The Standard Output**
-----------------------
nPy will show the standard output for the current process, which one is running. When a process listed ends and continue with the next, nPy will notice to the user and will start to send de new current process to the standard output. 

Is possible to catch all the output in the field because is a text field. So, is possible to copy and edit using the text editor. Many times is necessary to know the complete output. nPy provides a simple solution to capture all the outputs in sequence, one after another.


**Customizing the ST**
----------------------
The ST application writes a simple .csv file saved in the nPy main directory. If its necessary to change the settings for a complete different lists of processes, it can be setted by beforehand and simply switchintg the .csv files, one by another.




