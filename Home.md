Welcome to the Wattown wiki! Here you can read about how Wattown is implemented in case you would like to modify the program yourself.

# Circuitry
The circuit includes an ADC for sensing whether the windmills are being blown and whether the solar panels have light shining on them, 6 BJT half bridges to allow the 5 windmills on the board to be driven without interfering with the ADC, a level shifter chip to convert the Pi’s 3.3V signals to 5V for the addressable LEDs and a socket for the Pi’s GPIO pins to plug into. 

# Addressable LEDs
Wattown currently has 118 addressable RGB LEDs (Neopixels) on it. The address range of each component which uses the LEDs is given in the table below. The LEDs end at the Wattown Sign and the end connections have been left open if you want to add more LEDs. Wattown currently draws approximately 2.7A at 5V, and the power adapter it uses can support up to 10A. The battery should also be able to support the full current capacity of the adapter. 

|Address Range (both ends inclusive)|Component|
|-----------------------------------|---------|
|             0-11	            |Reservoir|
|             12-98	            |City     |
|             99-100	            |Fuel Cell|
|             101-104	            |Middle Distribution Line|
|             105-109               |Right Distribution Line|
|             110-112               |Substation|
|             113-115               |Transmission Line|
|             116-117  	            |Wattown Sign|

# Program
To run the program some additional dependencies which can be installed using the Python Package index are required. These are:
•	Adafruit Circuitpython (installation instructions: https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/installing-circuitpython-on-raspberry-pi)
•	Adafruit MCP3xxx library (installation instructions: https://learn.adafruit.com/mcp3008-spi-adc/python-circuitpython)
•	Adafruit Neopixel library (installation instructions: https://learn.adafruit.com/neopixels-on-raspberry-pi/python-usage)
•	Kivy UI library (installation instructions: https://kivy.org/doc/stable/installation/installation-rpi.html)
•	Pyshark (only required on substation Pi – use pip to install)
•	Pigpio (installation instructions: http://abyz.me.uk/rpi/pigpio/download.html)
•	Scapy (installation instructions: https://scapy.readthedocs.io/en/latest/installation.html) 

These dependencies need to be installed on a Python 3 environment on a Raspberry Pi. You will also need to make the Pi start the pigpio daemon service and run the provided initialise.py file when it boots using the rc.local method. This is done to prevent short circuiting the half bridge BJTs for too long after the Pi boots. Once this is all setup, you can run the program by running mainPi.py.

## Components
ach component on the Wattown board has its own Python file which contains a class which provides an interface to control the component. The component files are:
•	city.py
•	distributionLines.py
•	fuelcell.py
•	reservoir.py
•	solarPanels.py
•	substation.py
•	transmissionLines.py
•	wattownSign.py
•	windmills.py
You may edit any of these files to add/change the behaviour of the components. When adding new components, if they use addressable LEDs, their classes must take in the neopixel LED handle as an argument in their constructor and store it. Likewise, if they use the Pi’s GPIO or the ADC chip, they must take in the appropriate handle as an argument in their constructor and store it.

If the new component animates and needs to make changes to itself quickly (i.e. distribution line power flow) then the component’s class must provide an update method which takes in the current time in milliseconds as an argument. This update method must implement code to go from the current frame of the animation to the next and may use the current time to determine whether enough time has passed to make a change. When making changes to the addressable LEDs do not call the show() function on the LED handle, this is done in the WattownBoard class so that all LED changes are done at the same time. 

## Wattown Board Class
A class to represent the Wattown board and act as a container for all of the board components above is provided in the board.py file. Every time the Wattown program is run, a single instance of this class is made and passed to the current running simulation object if there is one to give the simulation access to all the components. One of the main functions of the class is to obtain the handles to the ADC, the neopixels and the pigpio daemon in order to be able to instantiate the component objects. Another main function is to provide an update method which is called regularly. Within this method, the current time in is obtained which is then passed to the update functions of the component objects which require fast animation. The neopixels’ show() function is also called to make the physical LEDs update with their new colours. The WattownBoard class inherits from the Python thread class so that the board animations can be ran on their own thread in order to prevent the main thread from being blocked. The class also provides general control over the board (i.e. resetting it after a simulation and releasing software resources when the program is quit) and some additional functions to maintain old interfaces to components being used by simulations. For future extensions however, the WattownBoard class should not implement any methods in order to control the individual components - these methods should be implemented within the relevant component classes mentioned above. 

## Simulation Classes
Each simulation mode (interactive, cycle, substation) has its own class which stores information about the simulation state and provides methods for the UI to update itself with, to animate the components on the board and to initially configure the simulation before it starts if required. Along with each simulation class, there is also a simulation thread class given which is used to run the simulation on a separate thread to avoid blocking the main thread. The simulation classes implement an iterate loop function which would normally be inside a blocking loop structure, however in this case, this function is called by the simulation thread which contains the loop in order to run the simulation. An improvement here would be to have the simulation classes inherit the Python thread class in order to merge the simulation and simulation thread classes into one. There are currently 3 files containing the simulation and simulation thread class for each of the 3 simulation modes: interactiveMode.py, cycleSim.py and substationmode.py.

## User Interface
The user interface for Wattown was originally created using the built in Python Tkinter library, along with Matplotlib in order to produce animated graphs showing energy and power levels. The files for these (ui_old.py and plotting.py) are still present in the GitHub repository. Now, there are no graphs, and the entire UI is provided using the Kivy library. This library uses a separate .kv file (wattown.kv) written in Kivy language to define the layout and appearance of the UI and a Python file (ui_new.py) to define the UI behaviour. The Python file essentially behaves as the main for the Wattown Program as it is responsible for instantiating the WattownBoard object and simulation objects and starting and stopping simulations based on user input.

## Extra Files for Substation Mode
There are two extra files for use with substation mode, the first file is communication.py which provides functions and classes for the Wattown Pi and Substation Pi to communicate with each other using HTTP. The second file is packets.py which uses the pyshark library to sniff and analyse packets on the substation network and the scapy library to inject packets into the network.

## Main and Miscellaneous Files
There are three main files provided: mainWattown.py, mainSubstation.py, and mainWindows.py. These files should be used to start the Wattown program on the Wattown Pi, to start the substation program on the Substation Pi and to run tests on Windows. Note that Windows cannot use many of the libraries which are used to interface with the board, so any tests will need to run without these libraries. There are 3 other important files used in Wattown: __init__.py, initialise.py, and values.py. The first is used to tell the Python interpreter to use the files inside the Wattown folder as modules so that implementations from one file can be imported into another. The second is used to initialise the windmill drive and battery pins to low after the Wattown Pi boots in order to prevent damage to the transistors used. The last file is used to store constants such as LED colour values and program parameters.





