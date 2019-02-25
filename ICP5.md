# ICP 5   
 
## Introduction 
1.Perform all examples that are taught during the lecture.

2.Create a node-red flow of your choice which should combine all the flows that are done during lecture-4 and lecture-5. The use case designed should be usable and must make sense at the end of deployments. Include all theflows e.g RBE, HTTP, Weather, Change etc  

## Objectives   
1.To perform all examples that are taught during the lecture.

2.To create a node-red flow of your choice which should combine all the flows that are done during lecture-4 and lecture-5. The use case designed should be usable and must make sense at the end of deployments. Include all theflows e.g RBE, HTTP, Weather, Change etc

## Source
https://github.com/chkrish9/CS5590-IOT/tree/master/ICP5

## Demo
https://youtu.be/KR9K4zW6cEc

## Approach/Method   
First we need to design the flow. Here I designed an whether information system which will push from an MQTT server which will trigger the openweathermaps api and get the weather details from it. One we got the image we will customize the input and display the result to debug and twitter.    

## Flow Diagram  
![](https://github.com/chkrish9/CS5590-IOT/blob/master/ICP5/flow.PNG)  
## Outputs    
File Web site  
![](https://github.com/chkrish9/CS5590-IOT/blob/master/ICP5/website.PNG)   
Twitter  
![](https://github.com/chkrish9/CS5590-IOT/blob/master/ICP5/twitter.PNG)
## Workflow    
1.Publish a message from MQTT server.

2.It will call openweathermaps api which will get information about weather.

3.Extract the result and use RBE to control the message. It will display or post to twitter only when the weather changed.

4.I used switched node to check weather and according to that I will send the message based on temperature.

5.I'm using websocket to display the message.

6.I used http file to display the logo of the weather station website.
  
## Parameters   
For this in class project I used Node-Red, Switch node, Change node, Range node, Http Request node, MQTT node, WebSocket node, Twitter node, Weather API node, RBE node and different helper functions.       
## Conclusion   
Successfully competed ICP# 5 by learning new features of Node Red and discovered new nodes and how they can be connected with each other.For future works will go over new feather of node red and will try to discover new nodes.
