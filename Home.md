Welcome to the ESP32mPython wiki!


Install esptool 
- pip3 install esptool
install thonny
- sudo pip3 install thonny
install tk
-sudo apt install python3-tk
type thonny on terminal
-thonny
Download micropython firmware for esp32 from : https://micropython.org/download/esp32/
Thonny UI: Tools>Options...>Interpreter>Select Micropython(ESP32)
press and hold the onboard boot button until download start
if you encountered error like "[Errno 13] could not open port /dev/ttyUSB0: [Errno 13] Permission denied '/dev/ttyUSB0'" the follow below steps
1. $ls -l /dev/ttyUSB0
crw-rw---- 1 root dialout 188, 0 Aug 28 20:18 /dev/ttyUSB0
2. sudo usermod -a -G dialout <user>
Example: sudo usermod -a -G dialout pinakimishra
3. sudo chmod a+rw <port>
Example: sudo chmod a+rw /dev/ttyUSB0

http://docs.micropython.org/