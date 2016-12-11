# project objective  and what you expect to see.
MQTT protocol is a real-time communication protocol and a kind of sensing element, supporting all the platforms, it is an important part of the Internet. We can use it to publish/subscribe message pattern to provide one-to-many message distribution，a messing transport that is agnostic to the content of the payload，and provide Internet access， also can help minimize network traffic.
# list of components/software needed 
 Windows computer

 Raspberry Pi

 USB

 Speaker or earphone

 Codes
# setup and test procedures

 First, implement the sensor client, which is simulating a thermometer using raspberry Pi

 Sensor should send a current value every second to the MQTT broker

 Next, create an instance of the MqttClient class

 On a terminal, type public class Publisher

o Broker URL = tcp://broker.mqttdashboard.com:1883

o Client ID = MAC Address of computer being used

o Add “-pub” to the MAC Address so it will work when starting both clients on

same machine

 Next, implement business logic to retrieve values and send every second

o Using an infinite loop and methods publishTemperature and publishBrightness

o Each creates an MqttTopic object and a random value to be published

o On terminal: public static final String TOPIC_TEMPERATURE=

“home/temperature”;

o Final MqttTopic temperatureTopic = client.getTopic(TOPIC_TEMPERATURE);

o temperatureTopic.publish(new MqttMessage(temperature.getBytes( ) ) );

 Next, implement subscribing client, which reads values from home/temperature

o Same steps as above for MqttClient class, except use –sub for the client id

 Implement MqttCallback interface to receive the messages sent by the sensor simulator

o Can result in three methods: connectionLost, messageArrived, and

deliveryComplete

o messageArrived method is best for our use

o On terminal: public class SubscribeCallback implements MqttCallback

o Public void messageArrived(MqttTopic topic, MqttMessage message)

 After implementing callback, we have to make it known to the MqttClient before

connecting.

 Next, subscribe to all three topics to be sent to client. (Everything starting with home)

o On Terminal: mqttClient.setCallback(new SubscribeCallback( ) );

o mqttClient.connect( );

o mqttClient.subscribe(“home/#”);

 Now that the sensor client and the Control center are implemented, it is time to run

both applications.

 Start Control center first then sensor client

 Once the sensor client starts, messages will arrive at the Control Center

 IoT application is now built using MQTT
# summary
The instructions given will give you the basic information to correctly assemble the MQTT and what MQTT protocol is used for and how a device can communicate using MQTT. If all the instructions were followed correctly your Pi now has the capability to have information inputted on it.

