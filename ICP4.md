Wiki ICP 4

### Introduction
Creating an in-class project to post tweet of weather with the help of openwathermaps API using node-red flow. 

### Objectives
The objective of this in class project is to post tweet of weather with the help of openwathermaps API using node-red flow. 

### Approach/Method
The approach and/or method we used to complete this task was to create the node-red flow as shown in the ICP instructions. Before creating the flow, we need to create account in openweathermaps and Twitter developer account and get the API keys. We need to use this API keys in the flow. In the extractTweetMsg function we need to write JavaScript code to modify the result of openweathermaps. Once the flow is ready, we need to deploy the flow in node-red workspace. 

### Source Code
[Source Code](https://github.com/chkrish9/CS5590-IOT/tree/master/ICP4)

### Video Link
[Demo](https://youtu.be/77nwve3gRNE)

### Workflow
Before adding the nodes in the node-red flow, we need to install node-red openweathermaps nodes in the node-red. To do that we have to use **"npm install node-red-node-openweathermap"** to install openweathermaps nodes. After that we need to add the nodes in the node-red flow as per the instructions given in the ICP. In the **"extractTweetMsg"** we modify the openweathermap api result to whatever result we need to display in Tweet. Then deploy the node-red application in the work space.

### Node-Red flow Diagram
![](https://github.com/chkrish9/CS5590-IOT/blob/master/ICP4/ICP4.PNG)

### Parameter
In our in class project coding we had to include the parameter for openweathermaps api keys and Twitter developer keys to get the weather details and to post the tweet in the twitter.

### Conclusion
Conclusion for in class project 4. I created a node-red flow to access a webserivce and send data using webservice.

