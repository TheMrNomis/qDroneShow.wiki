# Class Architecture
![UML diagram for qDroneShow](https://raw.githubusercontent.com/TheMrNomis/qDroneShow/master/doc/UML.png)

# Class Documentation

##MainWindow
It is the main window of the application. It handles the menu bar, the tool menus, and the placement of the different widgets (such as DroneList and MapWidget).
##AboutWindow
This is the window that shows up when you click the "About" Button. It displays a new pop-up window, containing information about the author, and the software (build date, licensing...)
##MapWidget
This is the main part of the application. For now, it just displays the position of the first UAV in the list and a little form to change that position, but soon it will be much more important.

It will contain 2 different modes : plannification mode and show mode.
* __Plannification mode__ : this widgets will contain a map of the location of the future show. It will also display tools to add UAVs to the show, to move the current UAVs, to add _keyframes_, to change the UAVs effects at a given time, etc.
* __Show Mode__ : this widget will display in real-time the position of the connected UAVs, and their state (effect, health...). It will also provide a mean to understand when we are in the show (begin, middle, end...), and ghost position to understand the next UAVs movements.

##DroneList
This widget contains the UAVWidgets associated to the UAVs that are currently connected. It is used to display them, and also to provide an interface for the signals and slots between the UAVWidgets and MapWidget (by adding an ID corresponding to the sending UAV to the signals).

##UAVWidget
This widget is used to display the GUI associated with an UAV. It displays the UAV name, the current state of the UAV (arming state, GPS fix, connectivity, battery...), and displays several buttons used to communicate with the UAV (arm, stop, take-off, land and restart)

##ConnectivityHandler
This class is used to calculate the connection status between the ground station and the UAV. It takes informations about the number of messages lost, the number of messages that arrive ill-formatted, and has a time-out timer used to declare that the connection is dead.

The final connection percentage is the mean between the Rx (receipt) status ant the Tx (transmit) status. Each status is calculated by this formula : `status = 100 - 100 * log(1+<number of lost messages>+<number of ill-formatted messages>)`. Using a logarithm is useful to drop a lot of percent in one shot (at the first lost or ill-formatted message received), but does not "burn" all the remaining percent for each lost message. (For example : it is bad that we lost 1 message, but there is no real difference between losing 20 or 21 messages).

##UAV
This class represents one UAV. It updates itself when the real-life UAV updates, and is used to store all the information relative to the UAV.

It is also used to give orders to the real-life UAV.

##Link
This represents a connection between the ground control station and the UAVs. It is used to receive and to send MAVLink messages across a connection.

This is an abstract interface, and each inheriting class represent a real link (for example, SerialLink, UDPLink, ...)

##SerialLink
This is an implementation of the link interface. It represents a link across a serial port (USB-direct connection, or via telemetry).