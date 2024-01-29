## How to use

### Download the Configurator<
Download the [`Configurator application`](https://github.com/ai-republic/bms-to-inverter/blob/main/configurator/current/configurator-0.0.1-SNAPSHOT.jar) and run the commands:

```
java -jar configurator-0.0.1-SNAPSHOT.jar
```
This will start the configurator. You can do this on any platform that has a Java JDK 17+ installed. It does not necessarily need to be the destination platform where you will run the bms-to-inverter application.

### General settings
![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/fd2758e7-5652-4d34-904f-b7544817640d)

Please first select the installation folder for you application, e.g. `bms-to-inverter` by clicking the `Choose` button.
If necessary create a folder where the application is to be installed. You can also choose an existing installation folder if you just want to update your configuration or installation.

Then choose your OS platform of the destination device, e.g. `AARCH64 `for Raspberry Pi 4(B) running Raspian 64bit or `X86 64bit (Unix)` for a PC running Ubuntu or ARM7 for a Raspberry PI 3, etc.<br/>**NOTE**: if you select _Windows_ as your target platform you will **NOT** be able to use the CAN protocol to communicate to your BMS(es) or inverter.

You can also choose the log-level for the application. Recommended is to leave it at _info_ level for your first installation. You can change it anytime later (_debug_ if you run into problems, _warning_ or even only _error_ if everything is running smoothly).


### BMS configuration
Next you need to configure your BMS(es) on the _BMS_ tab.

![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/e23c97e0-db2b-495d-b9a8-7013f3a58c52)

Click the `Add` button to add and configure a BMS. This will open the following BMS configuration dialog:

![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/1e67ad1a-bd1e-4faf-826d-91624f33f3e6)

Here you must select your type of BMS, e.g. Daly, JK, Pylon, Seplos with their corresponding protocol (CAN or RS485 (UART, RS232)).
For example, select _DALY_CAN_ if you have a Daly BMS using the CAN protocol, select _DALY_RS485_ if you have a Daly BMS using the RS485, UART or RS232 protocol.

Next enter the _port_ which the BMS is connected, e.g. /dev/ttyUSB0, can0, com3, or similar. Please check the manual of your CAN or RS485 hardware manufacturer.

The _poll interval_ configures what delay in seconds is between each reading round of BMS data.<br/>
The _delay after no bytes received_ can help to solve problems if the BMS is too slow to put data on the wire. So if no data was available when reading, it will wait the configured milliseconds before reading again.

If you have multiple BMSes configured on the same port using the same bus, you can just select the BMS and click the `Duplicate` button.

![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/669da52c-9c9b-4563-86fa-3baaac9a8322)

Use the `Edit` button to make changes to a BMS. The `Remove` button will delete the BMS from the list.


### Configure inverter
On the next tab you can configure your inverter.

![image](https://github.com/ai-republic/bms-to-inverter/assets/53671587/99f1d6ad-717a-4db0-9151-31dcb6fd5721)

Select _NONE_ if you only want to read your BMSes values. Otherwise select your inverter brand. If your brand is not in the list but supporta the PlyonTech CAN protocol you can try the _SOLARK_CAN_ (PylonTech). (If you have problems or need an implementation of a missing inverter - just contact me!)

----------

## Notes
I will be doing a lot of updates to the documentation and current code and structure but if you have questions or need support feel free to contact me or raise an issue.


*I do not take any responsiblity for any damages that might occur by using this software!*
