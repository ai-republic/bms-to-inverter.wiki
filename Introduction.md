# BMS to Solar Inverter communication
(Use, monitor and control any battery brand with any inverter)

This application is reading data from one or multiple BMSes (aggregating) and sending it to an inverter. This way you have no restriction on what battery brands you can use with your inverter, since inverter manufacturers only allow batteries from certain battery manufacturers and certain models.

This project enables you to read your BMS's data using any of the defined protocols (RS485, ModBus or CAN (preferred)) and write the battery data to the inverter in a protocol specification that the inverter accepts.

You can monitor each of your battery packs cells and view alarm states on the included webserver or hook up via the MQTT broker on your smart home.
Or you can just read out your BMS's data and use the optional MQTT broker or Webserver to monitor your batteries packs and cells wherever you are.

The (reference) project uses a Raspberry Pi 4 with a [Waveshare RS485/CAN](https://www.waveshare.com/rs485-can-hat.htm) hat or [Waveshare 2-Channel CAN FD HAT](https://www.waveshare.com/2-ch-can-fd-hat.htm)(preferred) module but you can use any CAN or RS485 module for your PI that provides ports like `can0` or `ttyS0` or similar.
The appplication supports _multiple_ battery packs, aggregating them and sending the data to the configurable inverter.

This way _you_ control what gets send to the inverter.


Any BMS or inverter can be supported in a very short time by just mapping the manufacturers protocol specification extending the [`BMS`](https://github.com/ai-republic/bms-to-inverter/blob/main/core-api/src/main/java/com/airepublic/bmstoinverter/core/BMS.java) or [`Inverter`](https://github.com/ai-republic/bms-to-inverter/blob/main/core-api/src/main/java/com/airepublic/bmstoinverter/core/Inverter.java) class respectively.

**NOTE:** If you would like me to add a BMS or inverter module just let me know! 
Some BMS and inverter tests are still outstanding. If you would like to support me to test the BMS and inverter bindings please drop me a line!