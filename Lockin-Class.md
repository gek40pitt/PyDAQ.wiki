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

### Example:
    import PyDAQ as DAQ
    DAQ.Lockin.find_device()

    >>>Device options are:('USB0::0xB506::0x2000::003770::INSTR', 'USB0::0x0957::0x2507::MY57101071::INSTR', 
    'ASRL1::INSTR', 'ASRL6::INSTR'). Set the device name to its connected name (ex. ASRL5::INSTR)

## assign_dev(dev,term)
Once the devices list has been found we can assign the device to a 
variable to control it. Note you must enter the device name and the 
termination. Try '\r' or '\n'. 

### dev:
Set this to the device name you are trying to connect to. They are generally something like, ASRL5::INSTR or USB0::0x0957::0x2507::MY57101071::INSTR.

### term:
This is the termination required for the device. Generally, the available terminations are '\r', '\n', or '\t'. This may take a couple times to get correct.

### Example:  

     import PyDAQ as DAQ
     DAQ.Lockin.assign_dev('ASTL5::INST', '\r')

     >>> Stanford_Research_Systems,SR830,s/n49188,ver1.07  found: Lockin connection was successful. Proceed 
     with initialization.
## sinout(amp)
This command will set the output amplitude of a sin wave in mV.

### amp:
Set the amplitude of your sin wave in mV.

### Example:
     import PyDAQ as DAQ
     DAQ.Lockin.sinout(50) #This will set the amplitude of wave to 50mV

## Query(quest)
This will read and then write to the device you would like to connect to. There are a few commands you can place in this query command but the most common is '*IDN?'. To see the other avable commands please refer to the pyvisa package documentation

### quest:
Enter a string for the question you would like to ask the device you are connected to

### Example:
     import PyDAQ as DAQ
     DAQ.Lockin.Query('*IDN?')

     >>> Stanford_Research_Systems,SR830,s/n49188,ver1.07 

     
