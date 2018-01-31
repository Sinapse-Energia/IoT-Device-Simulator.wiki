# API Documentation

The different APIs to be imported are defined following the Swagger standard, concretely, the standard for Asynchronous API, like MQTT. This standard is in development right now and at first we are using the version 1.0.0  https://github.com/asyncapi/asyncapi/tree/master but with some conventions in order to ease the use of the resulting JSON

## Conventions over the API-JSON resulting from AsyncAPI

* The AsyncAPI topics don't allow several messages per topic but our API has several messages per topic. The number at the end of each topic that is the ID of the message is in fact not part of the topic. This ID is in the message. For example:

CLIENTID/IOT/ACT/{ID}/321 is in fact CLIENTID/IOT/ACT/{ID} 
CLIENTID/IOT/ACT/{ID}/322 is in fact CLIENTID/IOT/ACT/{ID}
And through the topic CLIENTID/IOT/ACT/ID will be received the messages 321 and 322

* {} is representing a variable, the content inside can vary depending the device. These variables sometimes are set by the user and sometimes are calculated by the simulator. Example:

A device with ID = 000001 received a message 321; and response with the message 721; How are the topics and messages involved?
The device is subscribed to `CLIENTID/IOT/ACT/000001` and receives the message 
321;{SPI};{PAYLOAD_SPI};{FORMAT};{LOCATE}; === `321;1;TEST;ASCII;1;`
The device answers through the topic CLIENTID/IOT/MEASUREMENTS with the message 
721;{ID};{SPI};{PAYLOAD_SPI_R};{FORMAT};{LAT};{LONG};{TIMESTAMP}; === `721;000001;1;TEST_RESPONSE;ASCII;0.112;3.122;11112222333444;`

* ${}: Represents an instance of a variable



  