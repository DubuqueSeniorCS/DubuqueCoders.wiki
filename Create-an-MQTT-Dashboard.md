The DubuqueCoders are going unsupervised for this one.  There's no meeting this week so instead we have a mini design challenge for you to complete before our next meeting on October 26, 2016.

This is a web UI challenge in node-red for our jack-o-lantern project. Each student will create a new cloud 9 workspace to build a node-red dashboard that is intended for anyone with a web browser to turn our jack-o-lantern led on and off.  Create your dashboard to meet these needs and wants listed below:  

##Needs:
1. The dashboard shall be personalized with student first and last name for copyright/branding.

2. The dashboard shall have at least 1 switch control for adjusting the LED state.

3. The node-red flow shall send messages on MQTT output node to broker broker.hivemq.com topic "dubuque/coders/pumpkin/led" with message payload of either "on" or "off" to set the LED state.

##Wants:
1. The dashboard should look cool.

2. The dashboard should work for smartphone and desktop computer browsers.

3. The dashboard should describe the project and how to use the controls.

4. The node-red flow should be well commented and easy to understand.

5. The dashboard should be tested. (Demonstrate these tests for the group during next meeting.)


Prizes awarded for all participants that demo a workspace during the October 26 meeting.  Special recognition for most efficient, best coopetition, easiest to use, best in show and craziest.

Student can read the [Node RED Programming Guide – Programming the IoT](http://noderedguide.com/) for help.
The most important tutorials are in [Lecture 3](http://noderedguide.com/index.php/2015/10/28/node-red-lecture-3-basic-nodes-and-flows/) & [Lecture 7](http://noderedguide.com/index.php/2016/05/17/lecture-7-dashboards-and-ui-techniques-for-node-red/).

#Tip to get started from new nodejs workspace

##Install Node-RED-dashboard

1. $ sudo npm install -g node-red

2. $ cd ~/.node-red

3. $ npm install node-red-dashboard

4. $ node-red


Please plan to share with the group all the things that worked and didn't work.  After each student demonstrates their dashboard, we can integrate the node-red flows with a Raspberry Pi during the October 26 meeting.  The end result of the project could look something like this: https://iotbykarthik.wordpress.com/2016/03/16/arduino-node-red-and-ui-to-switch-led/