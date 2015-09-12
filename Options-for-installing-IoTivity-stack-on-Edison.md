By: Kiveisha, Yevgeniy

There are three options to install IoTivity stack on Edison. Below instructions for these options.

1.	Download the image for Edison with meta-oic layer inside and flash it to Edison. This will delete all your previous work on the Edison.
Image location - https://drive.google.com/open?id=0B-SiknyVRvTkVVRSZW4wU0J1aFk
Flashing Edison tutorial - http://www.intel.com/support/edison/sb/CS-035280.htm

2.	Get the libraries and include files, copy them to correct location. IoTivity depend on Boost so you will need it as well.
IoTivity and Boost libraries (shared objects) located here – https://github.com/ykiveish/oic
	boost – All needed header files.
	lib – All needed shared objects (boost and iotivity)
	simple-iotivity and simple-oic – Example code.
Please note, the version of the IoTivity libraries in this repo is 0.9.0.

2.1.	Using Git clone the OIC folder from the repo to the Edison. PLEASE NOTE, DO NOT COPY ALL THE REPO TO /home/root because it will consume your storage in this partition.
2.1.1.	git clone https://github.com/ykiveish/oic
2.1.2.	Or you can just download it as a Zip file and copy the content to Edison using SCP.
2.2.	Copy all the libraries to “/usr/lib”.
2.2.1.	If you have the repo on your machine - scp oic/lib/* root@<ip_address>:/usr/lib
2.3.	All Boost header files located in oic/boost folder and used by the examples.

3.	Follow the tutorial located here - https://videoportal.intel.com/media/Iotivity+Tutorial+-+Linux+%26+Edison/0_3fmerocs


-	To make your own image for Galileo please follow instructions made by great guy Brendan Le Foll.
https://software.intel.com/en-us/blogs/2015/03/04/creating-a-yocto-image-for-the-intel-galileo-board-using-split-layers
Please add meta-oic layer which located here - http://git.yoctoproject.org/cgit/cgit.cgi/meta-oic
README - http://git.yoctoproject.org/cgit/cgit.cgi/meta-oic/tree/README

-	Interfacing sensors using GPIOs, Buses (I2C/SPI/UART) please use MRAA library.
https://github.com/intel-iot-devkit/mraa
There is a UPM library which contain sensors wrappers. This will help you to avoid reading lots of spec to understand how to communicate with sensor.
https://github.com/intel-iot-devkit/upm
Language used for programming with MRAA/UPM are C/C++, Python, Javascript and Java.
