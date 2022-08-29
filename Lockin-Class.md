# Available Functions:
The following are the available functions to control the a standard lock-in amplifier. Note: You **must follow the initialization process** to find the device before you can directly communicate with the device.
* find_device()
* assign_dev
* sinout() 
* Query()
* freq()
* time_constant()
* sensitivity()
* harm()
* AC_DC()
* Filter()
* shield()
* current()
* source()
* initialize_lockin()
## find_device()
This function will find all devices connected to the PC through USB or
RS-232 ports. Then it will list the available devices to the user.
## assign_dev()