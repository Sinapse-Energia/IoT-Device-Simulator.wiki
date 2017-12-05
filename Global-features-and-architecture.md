# Sinapse IoT Device Simulator

The goal of this web application is to simulate all the Sinapse IoT devices. 
Basically, a Sinapse IoT Device is a MQTT Client that subscribes to several topics, receive messages, process the messages and publish the result. 
The real Device, after process a message normally ACT over the Hardware (HW), for example turning ON a relay or reading the value of some sensor. The simulator should simulate all the Hardware actions in order to publish logic messages. 

# Architecture of the Application

## User Interface
- Login: The user can login
- List of devices: Displays the list of devices of the connected user. The user can create or remove devices
- Device: Management of the device. Configuration of the pins. Import of the MQTT API. Configuration of the MQTT Client of the device. Enable / Disable
- Management: Users management and type of device management

## Business Rules

- At first the device is a generic one
- Then, the user import a JSON file describing the device and the API that is understood by the device
- After import the JSON, the device understands an API
- The user can Enable or Disable the device
- Each device with status enable is connected to a given broker and listening in the API topics
- When a message arrives to a device is processed - simulated. 
- If the arrived message is a on-demand message, then a answer will be published after the simulation of the message
- If the arrived message is a periodic message, then a answer will be published periodically after the simulation of the message 

## Database

The database should save: 
- The users 
- The generic devices
- The devices of the users
- The configuration of each device
- The current status of each device
- Historical data is NOT needed

# Example

TODO by RAE

# List of devices

* [SCINAP](https://github.com/Sinapse-Energia/IoT-Device-Simulator/wiki/Device:-SCINAP)
* EC-M2M
* CMC

