# **ESP8266 Home Automation Wiki**

Welcome to the ESP8266 Home Automation project wiki! This guide provides information on setting up and using the home automation system using an ESP8266 device.

## Overview
The ESP8266 Home Automation system is designed to control relays, monitor manual switches, and perform various tasks such as pinging Google.com, maintaining a hotspot, and logging system events. The web interface allows users to toggle relays, change WiFi credentials, manage the hotspot, and view logs. Additionally, an authentication webpage provides separate access levels for administrators and users. 
Note -> I am using a wifi that requires a login page and also disconnects if there is internet activity for 15 minutes hence I have set pinging to Google.com

## Setup Guide
Follow the steps below to set up the ESP8266 Home Automation system:

1. **Hardware Requirements**: Gather the necessary hardware components, including the ESP8266 device, relays, and manual switches.
2. **Wiring Instructions**: Connect the relays to pins 1, 2, 3, and 4, and wire the manual switches to pins 5, 6, 7, and 8.
Change the gpio pins according to your requirements this is just a sample
3. **Firmware Installation**: Flash the firmware onto the ESP8266 device.
Using Arduino IDE

## Usage Instructions
Once the system is set up, you can use the ESP8266 Home Automation system as follows:

1. **Accessing the Web Interface**: Open the web interface on a device connected to the same network as the ESP8266 device.
YOU WILL GET THE IP IN THE SERIAL MONITOR
2. **Toggling Relays**: Use the web interface to toggle the relays on and off.
3. **Changing WiFi Credentials**: Change the WiFi credentials through the web interface to connect the ESP8266 to your desired network.
4. **Hotspot Configuration**: Configure the hotspot settings through the web interface.
YOU CAN COMMENT OUT THSI PART IF YOU ONLY NEED WIFI SUPPORT 
5. **WiFi Hostel Login Page**: Access the WiFi Hostel login page within the web interface by navigating to [http://192.168.1.1:8090/httpclient.html](http://192.168.1.1:8090/httpclient.html).
6. **Viewing Logs**: Logs are stored in a container on the web page, accessible to the administrator (username: REPLACE WITH YOUR USERNAME). Logs contain information about relay toggles, WiFi password changes, and user logins.

## Troubleshooting
If you encounter any issues during the setup or usage of the ESP8266 Home Automation system, refer to the following troubleshooting tips and error messages for assistance.

## Contributing
We welcome contributions to the ESP8266 Home Automation project. If you encounter bugs or have feature requests, please follow the guidelines below:

- **Bug Reports**: Submit detailed bug reports, including steps to reproduce the issue.
- **Feature Requests**: Suggest new features or improvements for consideration. I WOULD LOVE TO READ ABOUT ANY NEW IDEAS
- **Pull Requests**: Contribute to the project by submitting pull requests.

## License
The ESP8266 Home Automation project is released under the [LICENSE](link-to-license-file) license. Please review the license for more information.

Feel free to explore and utilize the ESP8266 Home Automation system. For further assistance or questions, please refer to the project documentation or contact the project maintainers.

Happy home automating!