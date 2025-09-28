## Currently implemented BMS protocols:
* BYD BMS (CAN)
* Daly BMS (CAN / RS485 (& UART / RS232))
* Growatt BMS (CAN)
* Growatt HV BMS (CAN)
* Huawei BMS (Modbus)
* JBD BMS (RS485 (& UART / RS232)) 
* JK BMS (CAN / RS485 (& UART / RS232) / ModBus)
* Megarevo BMS (CAN)
* LIA BMS (CAN)
* Luxpower (CAN)
* Narada BMS (ModBus)
* PACE BMS (CAN)
* PylonTech low voltage BMS (CAN / RS485 (& UART / RS232) / ModBus)
* PylonTech high voltage BMS (CAN)
* SacredSun BMS (RS485)
* Samsung BMS (CAN)
* Seplos BMS (CAN)
* SMA BMS (CAN)
* Tian BMS (ModBus)
* Vertiv BMS (CAN)

*_**NOTE**_*: If your BMS is not listed, it doesn't mean its not supported. Many BMS support different protocols. And in the worst case just open an issue and provide the protocol then I can implement a binding.

I'm trying to create a list of BMS models that are supported by each implemented protocol binding and would greatly appreciate any help to fill this list!

<table>
    <tbody>
        <tr>
            <th>Protocol</th>
            <th>Supported BMS Models</th>
            <th>Description</th>
        </tr>
        <tr>
            <td>BYD_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>DALY_CAN / DALY_RS485</td>
            <td>
                <ul>
                    <li>Daly CAN/RS485/Serial</li>
                    <li>Daly HV CAN/RS485/Serial</li>
                </ul>
            </td>
            <td>
                CAN RJ45 Pins:
                <ul>
                    <li>Pin 1 = CAN H</li>
                    <li>Pin 2 = CAN L</li>
                </ul>
                and/or
                <ul>
                    <li>Pin 4 = CAN L</li>
                    <li>Pin 5 = CAN H</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>GROWATT_CAN</td>
            <td>
                <ul>
                </ul>
            </td>
            <td>
                CAN RJ45 Pins:
                <ul>
                    <li>Pin 4 = CAN H</li>
                    <li>Pin 5 = CAN L</li>
                    <li>Pin 2 = GND</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>GROWATT_HV_CAN</td>
            <td>
                <ul>
                </ul>
            </td>
            <td>
                CAN RJ45 Pins:
                <ul>
                    <li>Pin 4 = CAN H</li>
                    <li>Pin 5 = CAN L</li>
                    <li>Pin 2 = GND</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>JBD_RS485</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>JK_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>JK_RS485</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>LIA_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td>
               <ul>
                    <li>Pin 6 = CAN H</li>
                    <li>Pin 7 = CAN L</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>LUXPOWER_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td>
            </td>
        </tr>
        <tr>
            <td>MEGAREVO_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td>
               <ul>
                </ul>
            </td>
        </tr>
        <tr>
            <td>NARADA_MODBUS</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>PACE_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>PYLON_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>PYLON_RS485</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>PYLON_HV_CAN</td>
            <td>
                <ul>
                    <li>PylonTech PowerCube X1/X2</li>
                </ul>
            </td>
            <td></td>
        </tr>
        <tr>
            <td>SACREDSUN_RS485</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>SAMSUNG_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td>Supports also the Vertiv BMS</td>
        </tr>
        <tr>
            <td>SELPLOS_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>SMA_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>TIANPOWER_MODBUS</td>
            <td>TP-BMS48100-LT-06 (used in YouSolar 51.2V server-rack battery)</td>
            <td>
               <ul>
                    <li>Pin 2 = RS485A</li>
                    <li>Pin 3 = RS485B</li>
                </ul>
            </td>
        </tr>
</table>

## Currently implemented inverter protocols:
* Deye inverters (CAN)
* Goodwe HV inverters (CAN)
* Growatt low voltage inverters (12V/24V/48V) inverters (CAN / ModBus)
* Growatt high voltage inverters (CAN)
* Huawei inverters (Modbus)
* Luxpower (CAN)
* PylonTech low voltage inverters (CAN / RS485 (UART / RS232)
* PylonTech high voltage inverters (CAN)
* SMA Sunny Island inverters (CAN)
* SolArk inverters (CAN)
* Solis inverters (CAN)

*NOTE*: If your inverter is not listed, it doesn't mean its not supported. Many inverters support different protocols. And in the worst case just open an issue and provide the protocol then I can implement a binding.

I'm trying to create a list of inverter models that are supported by each implemented protocol binding and would greatly appreciate any help to fill this list!

<table>
    <tbody>
        <tr>
            <th>Protocol</th>
            <th>Supported Inverter Models</th>
            <th>Description</th>
        </tr>
        <tr>
            <td>DEYE_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td>pinout for BMS RS485 / CAN are as follows :
PIN 1 - RS485 B
PIN 2 - RS485 A
PIN4 - CAN HIGH
PIN5 - CAN LOW
PIN6 - GND Ground
PIN7 - RS485 A
PIN8 - RS485 B
<img width="1474" height="737" alt="494793818-09355921-5b9d-49b6-ada8-f8d8cc67f149" src="https://github.com/user-attachments/assets/edbca4d3-bdd4-432f-8eaa-ae80cc68cadd" /></td>
        </tr>
        <tr>
            <td>GOODWE_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>GROWATT_CAN</td>
            <td>
                <ul>
                    <li>SPF 5000 ES</li>
                    <li>ES 5000</li>
                </ul>
            </td>
            <td>
                CAN RJ45 Pins:
                <ul>
                    <li>Pin 4 = CAN H</li>
                    <li>Pin 5 = CAN L</li>
                    <li>Pin 2 = GND</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>GROWATT_HV_CAN</td>
            <td>
                <ul>
                    <li>SPH Series</li>
                </ul>
            </td>
            <td>
                CAN RJ45 Pins:
                <ul>
                    <li>Pin 4 = CAN H</li>
                    <li>Pin 5 = CAN L</li>
                    <li>Pin 2 = GND</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>GROWATT_MODBUS</td>
            <td>(Please help provide info/test supported Models)</td>
            <td>
            </td>
        </tr>
        <tr>
            <td>HUAWEI_MODBUS</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>LUXPOWER_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>PYLON_CAN</td>
            <td>
                <ul>
                    <li>Growatt SPH TL3 BH UP</li>
                    <li>many chinese inverters</li>
                </ul>
            </td>
            <td>PINS 1-3 MUST BE NULL - NOT CONNECTED
PIN4 - CAN H
PIN5 - CAN L
PIN6 - GND
PIN7 - RS485 A
PIN8 - RS485 B.
<img width="1395" height="640" alt="494793776-7c4e1eab-615f-4940-ac03-6367db5eaa0b" src="https://github.com/user-attachments/assets/8d0249b0-6565-4740-bce7-ea075b2df38f" />
            </td>
        </tr>
        <tr>
            <td>PYLON_RS485</td>
            <td>
                <ul>
                    <li>Growatt SPF 3000 ES (setting 36 set to L52)</li>
                    <li>many chinese inverters</li>
                </ul>
            </td>
            <td>PINS 1-3 MUST BE NULL - NOT CONNECTED
PIN4 - CAN H
PIN5 - CAN L
PIN6 - GND
PIN7 - RS485 A
PIN8 - RS485 B.
<img width="1395" height="640" alt="494793776-7c4e1eab-615f-4940-ac03-6367db5eaa0b" src="https://github.com/user-attachments/assets/f30c668f-7471-4919-8919-6bdaac3b9e38" />
            </td>
        </tr>
        <tr>
            <td>SMA_CAN</td>
            <td>
                <ul>
                    <li>Sunny Island 4.0H / 6.0H / 8.0H</li>
                    <li>Sunny Island 4548-US / 6048-US</li>
                </ul>
            </td>
            <td>
                CAN RJ45 Pins:
                <ul>
                    <li>Pin 4 = CAN H</li>
                    <li>Pin 5 = CAN L</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>SOLARK_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
        <tr>
            <td>SOLIS_HV_CAN</td>
            <td>(Please help provide info/test supported Models)</td>
            <td></td>
        </tr>
</table>

**_**NOTE:**_** **If your BMS or inverter is not in the list just open an issue!**<br/>
\* need testing on real hardware - I'd be very grateful! Please contact me!