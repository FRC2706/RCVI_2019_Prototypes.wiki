1. Set up python environment
* Download latest python (we tested with 3.7.1) 
* In terminal type: python -m pip installpygame
* Type more: python -m pip installpynetworkTables
* Open python code

2. Set up Plyboy Jr 
* Connect with USB to roboRio
* Turn roboRio on
* Connect to router with ethernet or wirelessly (Wifi: AndroidServerWiFi) 
* Plug in xbox controller to computer

3. Test the program
* Go to anaconda prompt
* Type conda activate ntstub
* cd /Bob/FRC/brian
* Enter python joystick -crosshairs2.py (or whichever file works for the ip address)
* Joystick tester came up right away-no waiting
* Start a dos terminal
* Go to dos terminal and type: ping 10.27.6.100 (check everything's connected)
* cd /Bob/FRC/Outline Viewer
* Run OutlineViewer by entering java -jar OutlineViewer
* Set server location to 10.27.6. (whichever ip address works: 2 / 240 / 100 / 101)
* Start it and scroll down to PathFinder 
* If you press the right button on the controller, the distance and heading should change
* Deploy vs code pathfinder and open message console
* When you press button on controller, message console should print out that the heading and distance has changed
