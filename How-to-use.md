## How to use

The reference project [`bms-to-inverter-main`](https://github.com/ai-republic/bms-to-inverter/blob/main/bms-to-inverter-main) shows how to communicate with Daly BMS to a Sunny Island inverter. Please make sure you have the right ports/devices configured in [`config.properties`](https://github.com/ai-republic/bms-to-inverter/blob/main/bms-to-inverter-main/src/main/resources/config.properties).

#### *<ins>1. Choose your BMS and inverter with the appropriate protocol</ins>*
In the [`pom.xml`](https://github.com/ai-republic/bms-to-inverter/blob/main/bms-to-inverter-main/pom.xml) file of the [`bms-to-inverter-main`](https://github.com/ai-republic/bms-to-inverter/blob/main/bms-to-inverter-main) project you'll find the dependencies which BMS and which inverter to use. If you're not using Daly BMS to SMA Sunny Island both communicating via CAN protocol you'll have to change the following dependencies according to your BMS, inverter and optional services.

```

<!-- #################### !!!!!!!!	Choose BMS 	!!!!!!!! ###################### -->
		
		<!-- ####################  DALY(CAN) ################### -->
		<dependency>
			<groupId>com.ai-republic.bms-to-inverter</groupId>
			<artifactId>bms-daly-can</artifactId>
			<version>${project.version}</version>
		</dependency>
		
		<!-- ####################  DALY (RS485)  ################### -->
<!--		<dependency>-->
<!--			<groupId>com.ai-republic.bms-to-inverter</groupId>-->
<!--			<artifactId>bms-daly-rs485</artifactId>-->
<!--			<version>${project.version}</version>-->
<!--		</dependency>-->

		<!-- ####################  PYLONTECH (CAN)  ################### -->
<!--		<dependency>-->
<!--			<groupId>com.ai-republic.bms-to-inverter</groupId>-->
<!--			<artifactId>bms-pylon-can</artifactId>-->
<!--			<version>${project.version}</version>-->
<!--		</dependency>-->

		<!-- ####################  JK (CAN)  ################### -->
<!--		<dependency>-->
<!--			<groupId>com.ai-republic.bms-to-inverter</groupId>-->
<!--			<artifactId>bms-jk-can</artifactId>-->
<!--			<version>${project.version}</version>-->
<!--		</dependency>-->

		<!-- ####################  SEPLOS (CAN)  ################### -->
<!--		<dependency>-->
<!--			<groupId>com.ai-republic.bms-to-inverter</groupId>-->
<!--			<artifactId>bms-seplos-can</artifactId>-->
<!--			<version>${project.version}</version>-->
<!--		</dependency>-->


<!-- #################### !!!!!!!!	Choose Inverter 	!!!!!!!! ###################### -->

		<!-- ####################  SMA Sunny Island (CAN)  ################### -->
		<dependency>
			<groupId>com.ai-republic.bms-to-inverter</groupId>
			<artifactId>inverter-sma-can</artifactId>
			<version>${project.version}</version>
		</dependency>
		
		<!-- ####################  GROWATT (CAN)  ################### -->
<!--		<dependency>-->
<!--			<groupId>com.ai-republic.bms-to-inverter</groupId>-->
<!--			<artifactId>inverter-growatt-can</artifactId>-->
<!--			<version>${project.version}</version>-->
<!--		</dependency>-->

		<!-- ####################  DEYE (CAN)  ################### -->
<!--		<dependency>-->
<!--			<groupId>com.ai-republic.bms-to-inverter</groupId>-->
<!--			<artifactId>inverter-deye-can</artifactId>-->
<!--			<version>${project.version}</version>-->
<!--		</dependency>-->

		<!-- ####################  SOLARK (CAN)  ################### -->
<!--		<dependency>-->
<!--			<groupId>com.ai-republic.bms-to-inverter</groupId>-->
<!--			<artifactId>inverter-solark-can</artifactId>-->
<!--			<version>${project.version}</version>-->
<!--		</dependency>-->



<!-- #################### !!!!!!!!	Choose optional services 	!!!!!!!! ###################### -->

		<!-- optionally add MQTT services -->
		<dependency>
			<groupId>com.ai-republic.bms-to-inverter</groupId>
			<artifactId>service-mqtt-broker</artifactId>
			<version>${project.version}</version>
		</dependency>

		<dependency>
			<groupId>com.ai-republic.bms-to-inverter</groupId>
			<artifactId>service-mqtt-client</artifactId>
			<version>${project.version}</version>
		</dependency>

		
		<!-- optionally add Email service -->
		<dependency>
			<groupId>com.ai-republic.email</groupId>
			<artifactId>email-javamail</artifactId>
			<version>1.0.5</version>
		</dependency>



```

So if you like to use RS485 protocol to communicate with the Daly BMS you can just change the `bms-daly-can` to `bms-daly-rs485`.

#### *<ins>2. Choose your target architecture (!!! only if using CAN protocol !!!)</ins>*
In the [`native`](https://github.com/ai-republic/bms-to-inverter/blob/main/protocol-can/src/main/resources/native) folder of the  [`protocol-can`](https://github.com/ai-republic/bms-to-inverter/blob/main/protocol-can) project you have sub-folders for all the supported architectures. Choose your target architecture and copy the `libjavacan-core.so` file from the appropriate architecture folder to the [`native`](https://github.com/ai-republic/bms-to-inverter/blob/main/protocol-can/src/main/resources/native) folder.

#### *<ins>3. Configuration</ins>*
Once you have your right dependencies and target architecture defined check the [`config.properties`](https://github.com/ai-republic/bms-to-inverter/blob/main/bms-to-inverter-main/src/main/resources/config.properties) to define the number of battery packs, port assignments and MQTT properties.

```
numBatteryPacks=8

###### RS485 properties ######
RS485.baudrate=9600
RS485.startFlag=165
RS485.frameLength=13


##### ModBus properties #####
ModBus.baudrate=9600


##### BMS port properties #####
#bms.portProtocol=RS485
#bms.portLocator=com3
#bms.portLocator=/dev/ttyS0

### simple single port configuration
bms.portProtocol=CAN
bms.portLocator=can0

### or for multiple BMSes connected to multiple ports 
#bms.0.portProtocol=CAN
#bms.0.portLocator=can0
#bms.1.portProtocol=CAN
#bms.1.portLocator=can1
#bms.2.portProtocol=CAN
#bms.2.portLocator=can2
#etc...


##### Inverter port properties #####
inverter.portLocator=can1


##### Service properties #####

### MQTT properties
mqtt.locator=tcp://127.0.0.1:61616
mqtt.topic=energystorage

### Email properties
mail.out.debug=true
mail.out.host=smtp.gmail.com
mail.out.port=587
# smtp for TLS, smtps for SSL
mail.out.type=smtp
mail.out.username=
mail.out.password= 
# disable if using TLS
mail.out.sslEnable=false
# disable if using SSL
mail.out.tlsEnable=true
mail.out.defaultEmail=
mail.recipients=
```

If you intend to use the [`webserver`](https://github.com/ai-republic/bms-to-inverter/blob/main/webserver) project to monitor your BMSes you might want to review the [`application.properties`](https://github.com/ai-republic/bms-to-inverter/blob/main/webserver/src/main/resources) to define the server port and make sure that the MQTT properties match those in your `config.properties`.

```
# Webserver properties
server.port=8080

# MQTT properties
mqtt.locator=tcp://localhost:61616
mqtt.topic=energystorage
```


#### *<ins>4. Building the project</ins>*

Once your project is configured you can simply build it with `mvn clean package` to produce a `zip` file found under the `target` directory.
The `zip` file contains the main jar plus all dependencies in a lib folder.
Copy this to your target machine, e.g. a Raspberry, unpack it and start it with `java -jar bms-to-inverter-main-0.0.1-SNAPSHOT.jar`.

If you're using the [`webserver`](https://github.com/ai-republic/bms-to-inverter/blob/main/webserver) then you'll have to copy the `webserver-0.0.1-SNAPSHOT.jar` found in the `webserver/target` folder to your target machine and start it with `java -jar webserver-0.0.1-SNAPSHOT`.