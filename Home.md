# Welcome to the Zigital wiki!

Zigital is my first attempt at a combinational logic simulator and maybe one day a digital logic simulator or finite-state machine. At the very least, it can be used as a logic gate diagramming applet.

Zigital will use React and plain old vanilla HTML5 canvas as a writing applet.

## Wireframe
![alt text](https://github.com/9ziggy9/Zigital/blob/main/Wireframe.png?raw=true)

A user should be able to sign up conveniently and efficiently via use of an extremely simple and intuitive UI; namely the upper right application drop down. This will be the same location of user login for registered members. It will also be the location of authorized actions; change of password, deactivation of account.

A logged in and authorized user will be able to to select components from the left dropdown menu and place them on the grid. Components can be connected and current initialized on switch of output components (switches at first, clocks could be the next step). At this early stage of development, simple bulbs will be the endpoints of circuits.

A logged in user will however be able to save configurations as a custom component and use those components themselves as a black-box abstraction in other circuits. This can be accomplished by simply generating the relevant truth table and storing it in the database.

Users can share their custom components and this is accomplished easily through an association table.

In addition, users may save their projects so that they may resume them later. This will be accomplished by noting canvas coordinates of given components and noting their class attributes in a json file. On resume a user will be returned to their most recent project. A user may delete these projects via their account settings.

Users will be able to download an image rendering of their schematics. Worst case scenario, this application will do circuit diagrams and I will then expand the set of digital logic elements to those that I cannot implement within a week.