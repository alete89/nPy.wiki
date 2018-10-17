Sequence Table (ST)

The ST represents the core of the nPy application. The table structure is a simple way to store information to configure system processes (it means is posible to put in order any proccess that you can run in a terminal) as much as to configure information to create a graphic menu.

The porpouse of its edditing table is to solve three diferents problems: firstone is to create a complex proccess sequence to run in a queue, with no maximum parameters defined, secondone is to create a graphic entrie in the main menu, and the thirdone is to do it in a graphic and a simple way.

The aim of it is to configure different proccess needed including any parameters for each process, and run all those process one after another, in a single click. The correct configuration will create an entrie in the main menu, and will create context menu for each parameter seted in the table.


Sequence table: Properties

This table has been designed with 7 columns:
- column id: is a single autonumeric id
- column menu: is the first level name menu, is a string value
- column submenu: is the second level name menu (submenu), is a string value
- column submenu position: indicates the submenu position, is a integer value 
- column sequence order: indicates the order of this proccess in the list, is a integer value 
- column command: the system command will run, is a string value
- column loop: to set how many times to run a proccess brefore to the next in the list, is an integer value



