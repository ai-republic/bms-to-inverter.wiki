## How to use

### Download the Configurator
Download the [`Configurator application`](https://github.com/ai-republic/bms-to-inverter/blob/main/configurator/current/configurator.jar) and start it:

```
java -jar configurator.jar
```
This will start the configurator. You can do this on any platform that has a Java JDK 17+ installed. It does not necessarily need to be the target platform where you will run the bms-to-inverter application.

### General settings
![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/f8d8bc04-ae4f-42fc-a71e-765d11674e0c)

Please first select the installation folder for your application, e.g. `bms-to-inverter` by clicking the `Choose` button.
If necessary create a folder where the application is to be installed. You can also choose an existing installation folder if you just want to update your configuration or installation.

Then choose the OS platform of the * ***target*** * device, e.g.:
* _AARCH64_ for Raspberry Pi 2Bv1.2/3A+/3B/3B+/4B/5 or Mac M1/M2/M3 running a 64bit OS
* _X86 32bit (Unix)_ for a Linux/MacOS system running on Intel/AMD x86_32 bit
* _X86 64bit (Unix)_ for a Linux/MacOS system running on Intel/AMD x86_64 bit
* _ARM7_ for a Raspberry PI 2B running 32bit OS
* etc.

**NOTE**: if you select _Windows_ as your target platform you will **NOT** be able to use the CAN protocol to communicate to your BMS(es) or inverter.

Also choose the log-level for the application. Recommended is to leave it at _info_ level for your first installation. You can change it anytime later (_debug_ if you run into problems, _warning_ or even only _error_ if everything is running smoothly).


### BMS configuration
Next you need to configure your BMS(es) on the _BMS_ tab.

![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/a9916171-f0d1-46b2-80da-f3b8035006af)

The _poll interval_ on the buttom configures the delay (in seconds) between each reading round of BMS data.<br/>

Click the `Add` button to add and configure a BMS. This will open the following BMS configuration dialog:

![image](https://github.com/user-attachments/assets/a8f2f548-dd99-4cc2-9b4d-ba30768ae534)

Select your type of BMS, e.g. Daly, JK, Pylon, Seplos, etc. with their corresponding protocol (CAN or RS485 (UART, RS232)).
For example, select _DALY_CAN_ if you have a Daly BMS using the CAN protocol, select _DALY_RS485_ if you have a Daly BMS using the RS485, UART or RS232 protocol.

Assign an ID for the BMS. Usually this starts with ID 1 and increments with each additional BMS. Often the ID is also configured on the BMS hardware via a DIP switch or manufacturers software setting. If you're not sure start with ID 1.

Next enter the _port_ which the BMS is connected to, e.g. /dev/ttyUSB0, can0, com3, or similar. Please check the manual of your CAN or RS485 hardware module manufacturer.

If your _baudrate_ differs from the default, then you can change the value to the BMS specific value.

The _delay after no bytes_ can help to solve problems if the BMS is too slow to put data on the wire. So if no data was available when reading, it will wait the configured milliseconds before reading again.

If you have multiple BMSes configured on the same port using the same bus, you can just select the BMS and click the `Duplicate` button.

![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/5009b676-a23e-43ce-be55-ce4b8533842b)

Use the `Edit` button to make changes to a BMS. The `Remove` button will delete the BMS from the list.


### Configure inverter
On the _Inverter_ tab you can configure your inverter.

![image](https://github.com/user-attachments/assets/df123af2-dd29-4377-8dff-abf956ba9635)

Select _NONE_ if you only want to read your BMS(es) values. Otherwise select your inverter brand. If your brand is not in the list but supports the PlyonTech CAN protocol you can try the _SOLARK_CAN_ (PylonTech).<br/>(If you have problems or need an implementation of a missing inverter - just contact me!)

Next enter the _port_ which the inverter is connected to, e.g. /dev/ttyUSB0, can0, com3, or similar. Please check the manual of your CAN or RS485 hardware module manufacturer.

If your _baudrate_ differs from the default, then you can change the value to the inverter specific value.

The _send interval_ defines in what intervals (in seconds) the BMS data is sent to the inverter.

### Configure optional services
The _Services_ tab provides multiple optional services that you can activate.

![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/b199765b-de02-41bc-b670-bc61e04cd339)

#### Email notification
If you like to be notified when there are alarms or warnings from you BMS, you can have them sent as email. Configure the properties according to your email provider.

#### MQTT services
Use the _MQTT producer_ to connect to external MQTT brokers, e.g. Home Assistant, etc. If you use the _webserver_ service, this will automatically be activated. In that case be sure that it matches with the _MQTT broker_ settings.<br/>
Use the _MQTT broker_ to provide BMS data to external MQTT clients. If you use the _webserver_ service, this will automatically be activated. In that case be sure that it matches with the _MQTT producer_ settings.<br/>

#### Webserver
If you like to monitor all your BMS(es) data like voltages, currents, balancing, warnings and alarms, you can select this option. If you use the _webserver_ service, this will automatically activate the _MQTT broker_ and _MQTT producer_. In that case be sure that both MQTT settings match. 


## Installation
If you're just editing your configuration you only need to click the _Update Configuration_ button.<br/>
If you're installing for the first time or want to update the application you can create a fresh installation using the current configuration by pressing the `Clean install` button. 

![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/6083c2e8-7324-4872-aeb5-e57ff1e3c891)


When you see the succesfull message you will have everything you need in your installation folder. If you need to transfer this to your target machine, e.g. like a Raspberry PI you can use something like WinSCP to copy the installation folder to your target machine.
If your installing directly on the target system you will not need to do anything, but if you copy the files from a Windows system to a Linux system (like the PI) you need to change the file permissions of the start scripts in your installation folder:

```
chmod 744 start.sh
chmod 744 startWebserver.sh
chmod 744 configurator.sh
```

That's it - now you're ready to go!


### Starting the application
You can now start the application from your installation folder by calling:
```
./start.sh
```

To start the webserver after the application has started call:
```
./startWebserver.sh
```

To re-configure or update the application call:
```
./configurator.sh
```

On windows call the respective file with the _.cmd_ file ending.

To access the webserver, e.g. on port 8080 just type the IP of your target machine into your browser like similar: `192.168.0.1:8080`.

----------

## Notes
If you have questions or need support feel free to contact me or raise an issue or discussion.
If you like to support me testing the application on all different BMSes and inverters please contact me!

_**--> Finally, if you like this project and like to support my work please consider sponsoring this project [`Sponsor`](https://github.com/sponsors/ai-republic) button on the right :)**_
