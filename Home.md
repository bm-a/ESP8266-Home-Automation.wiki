wiki:
NOTE --> I MADE THIS CODE USING GENERIC ESP8266 IN MIND
PLEASE CHOOSE YOUR BOARD BEFORE PROCEEDING.
## Introduction
This is an Arduino sketch for an ESP8266-based device that controls relays and provides a web interface for managing them. It includes features such as logging, NTP time synchronization, Wi-Fi configuration, hotspot settings, and OTA firmware updates.

## Getting Started
To use this code, you'll need an ESP8266-based device and the Arduino IDE. Follow these steps to get started:

1. Install the Arduino IDE from the official website.
2. Connect your ESP8266 device to your computer.
3. Open the Arduino IDE and navigate to "File" -> "Preferences".
4. In the "Additional Boards Manager URLs" field, add the following URL: `http://arduino.esp8266.com/stable/package_esp8266com_index.json`.
5. Click "OK" to save the preferences.
6. Go to "Tools" -> "Board" -> "Boards Manager".
7. Search for "esp8266" and install the "esp8266" board package.
8. Select your ESP8266 board from the "Tools" -> "Board" menu.
9. Install the required libraries listed in the code.
10. Copy the code from the provided sketch and paste it into a new Arduino sketch.
11. Modify the Wi-Fi and network settings according to your setup.
12. Upload the sketch to your ESP8266 device.

## Code Explanation
The code consists of several components and functionalities. Let's go through them:

1. Libraries
   - The code uses various libraries to enable specific functionalities, such as Wi-Fi connectivity, HTTP requests, web server implementation, time synchronization, file system handling, and OTA updates.

2. Pin Definitions
   - The pin definitions section specifies the pin numbers for the relays and switches connected to the ESP8266 device.

3. Wi-Fi and Network Settings
   - This section contains the configuration for connecting to a Wi-Fi network and setting up a hotspot network.

4. NTP Settings
   - The NTP settings define the NTP server to synchronize time with and the interval at which to update the time.

5. Log File Settings
   - This section includes settings related to the log file, such as the filename and the maximum age of log entries to keep.

6. Web Server Settings
   - Here, you can configure the web server settings, including the port number, admin and user access credentials.

7. Variables
   - The code defines various variables used throughout the sketch, including instances of libraries, timestamps, and an NTP client.

8. Helper Functions
   - These functions assist in performing specific tasks, such as toggling the state of a relay, deleting old log entries, and writing log entries.

9. Web Server Handlers
   - This section defines functions that handle specific web server requests, such as toggling relays, handling Wi-Fi configuration, displaying logs, and handling unknown URLs.

10. OTA Update Handlers
    - The OTA update handlers handle firmware upload and restart requests for OTA updates.

11. `setup` Function
    - The `setup` function initializes the necessary components, such as the file system, Wi-Fi connection, NTP client, relay and switch pins, web server, and OTA updates. It also deletes old log entries.

12. `loop` Function
    - The `loop` function continuously runs and handles web server requests, OTA updates, NTP time updates, and checks the state of switches for logging purposes.

Make sure to read through the code comments and fill in any required information or customization according to your specific needs.

## Usage
After uploading the code to your ESP8266 device and connecting it to power, you can access the

 web interface by navigating to the IP address of the device in a web browser. From the web interface, you can toggle the state of relays, view and clear logs, configure Wi-Fi settings, and perform OTA firmware updates.

Remember to handle the device with caution, especially when working with high voltage relays.

## Conclusion
This Arduino sketch provides a basic framework for controlling relays and managing them through a web interface using an ESP8266-based device. It can be customized and extended to suit your specific requirements. Feel free to explore the code and add additional functionality as needed.