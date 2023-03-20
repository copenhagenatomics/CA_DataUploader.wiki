This page describes how the IO.conf file is used and what values / options can be used. 

This is an example of one of the most basic IO.conf file. 

![Image of basic IO.conf file](https://github.com/copenhagenatomics/CA_DataUploader/blob/master/ScreenShots/basicIOconf.png?raw=true)

The IO.conf uses a very simple configuration file syntax. Each line start with an identifier (Account, LoopName, Map, TypeK, Valve, etc.)<br />
Each of these identifiers allow different parameters as explained in the following. <br />
Note that you can also simply review the code. Each identifier has its own file (class) which parse that particular identifier type. <br />

Semicolon (';') is a special character in the IO.conf file and it can only be used as the seperator. <br />
Double slash ('//') will comment out things on that line. Except when it is part of an url. <br />

Examples:<br />
**LoopName**<br />
`2. parameter is the name of the webchart`<br />
`3. parameter is the log level, e.g. Normal or Debug`<br />
`4. parameter is the URL of the server when the data will upload to`<br />

**Account**<br />
`2. parameter is your full name`<br />
`3. parameter is your email address`<br />
`4. parameter is your password for the webchart`<br />

**Map**<br />
`Each device connected to the system via USB must be listed with a Map identifier`<br />
`2. parameter is the serial number or the USB port or COM port of the device`<br />
`3. parameter is the name of the device. This is a name that you choose. `<br />
`4. parameter is the baud rate. But is optional. `<br />

**TypeK**<br />
`2. parameter is the prefix name of the typek thermocouple data in the webchart`<br />
`3. parameter is the name of the device, which collect date from the thermocouple .`<br />
`4. parameter is the port number on the device, which collect date from the valve.`<br />


**TypeJ**<br />
`2. parameter is the prefix name of the typej thermocouple data in the webchart`<br />
`3. parameter is the name of the device, which collect date from the thermocouple .`<br />
`4. parameter is the port number on the device, which collect date from the valve.`<br />


Check the code here:<br />
[https://github.com/copenhagenatomics/CA_DataUploader/tree/master/CA_DataUploaderLib/IOconf](https://github.com/copenhagenatomics/CA_DataUploader/tree/master/CA_DataUploaderLib/IOconf)