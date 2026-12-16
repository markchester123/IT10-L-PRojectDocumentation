3.2
Required Software and Libraries:
Software / Library	Purpose
Arduino IDE	Used for writing and uploading the Arduino program.
Arduino Uno Board Package	Allows the Arduino IDE to recognize and program the Arduino Uno.
DHT Sensor Library	Reads temperature and humidity from the DHT11.
Servo Library	Controls the servo motor.
LiquidCrystal / LiquidCrystal_I2C	Controls the LCD display, depending on its type.
SoftwareSerial	Enables serial communication with the HC-05 module using selected digital pins.
Setup Instructions:
1. Install the Arduino IDE on the computer.
2. Connect the Arduino Uno to the computer using a USB cable.
3. Install the required libraries through the Arduino IDE Library Manager.
4. Open the Smart_House.ino source code.
5. Select Arduino Uno under the Boards menu.
6. Select the correct COM port.
7. Upload the program to the Arduino Uno.
8. Connect the power supply and check the operation of all components.
9. Turn on Bluetooth on the smartphone.
10. Pair the smartphone with the HC-05 module.
11. Open a compatible Bluetooth terminal application.
12. Send the programmed commands to control the window.

3.3
The project does not use cloud services, MQTT, or HTTP communication. Instead, it uses direct Bluetooth serial communication through the HC-05 module.

The following table presents example commands that may be used to control the window.
Bluetooth Command	Function
OPEN	Opens the window using the servo motor.
CLOSE	Closes the window using the servo motor.
The actual commands must match the strings or characters programmed in the Arduino source code.
