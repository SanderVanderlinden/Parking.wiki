# SETUP
## IBM cloud
First let's create an account on cloud.ibm.com .

When you go to Catalog -> Starter kits -> Internet of Things Platform Starter, you can fill in your app name and select the lite pricing plan. Now click create. 

[[images/images]]

## IBM Watson
When your app is created click the top left drop down menu and select resource list.
Under the tab Cloud Foundry Services you will find <yourname>-iotf-service. Click on the name and you will find a screen where you can launch your IBM Watson IoT Platform. You will find a screen like this: 

[[images/twee]]

Go to the tab Device Types -> Add Device Type -> Select the Device type and enter a name for your application (for example arduino). Hit next and you can fill in some extra information, for model write: "arduino" and for Manufacturer "IBM". Hit done and go back to the tab Browse.
Now you can add a device by clicking "+ Add Device".
For Device type select arduino, device ID fill in something like Arduino01.

[[images/drie]]
 
Hit next and here you can add some more extra information about the device. Click next and now you may fill in an Authentication token. 
If you prefer to let Watson generate one make sure you save this key after the process because there is no possibility to ask for the key in case you forgot it. In this tutorial we will fill in 'secrettoken'. Click next and done.
Now you should see something like this:

[[images/vier]]

## Node-RED
Now lets go back to cloud.ibm.com -> resource list -> Cloud Foundry Apps -> <yourprojectname>. At the top of this page you will find a link "Visit App URL". Click this link and a new window will open.

[[images/vijf]]

-> click next -> secure your editor with a username and password -> Next -> Finish. 
If you click on "Go to your Node-RED flow editor" and fill in username and password you are on your Node-RED editor. 

[[images/zes]]

In this editor we will try to communicate between our different devices and services we want to provide (for example a website).
On the top right corner click the "+" to start a new flow, an empty workspace will appear. Drag the node ibmiot (you'll find this at the left side of your screen) on your flow, double click it and a screen will pop up. Edit the settings as follows: 

[[images/zeven]]

Click done -> under the function tab you can drag in a function node -> connect the IBM IoT input node with our function node -> double click the function node and replace the text with following text: "return{payload : msg.payload.d["distanceS1 (cm)"]};".


Now drag in a switch node under function -> connect this one with your function node -> double click the switch -> give it a name -> open the drop down menu where the symbol == stands -> click the "<" sign -> choose number -> fill in the distance when your parking spot has to change to occupied (in this case we took 7) -> click the "+ add" to add a new condition -> open the drop down menu and select "otherwise" then done. 

[[images/acht]]


Now we want to add code for every condition: drag in two "template" nodes -> connect the top dot on the switch to one of the template nodes and the lower dot to the other node.
Double click the top node -> change name to occupied -> change the code to " {"d":{"taken1": "1"}} " -> hit done -> double click the bottom node -> change name to free -> change the code to " {"d":{"taken1": "0"}} " -> hit done. 

[[images/negen]]

Now we can drag a join node in our workspace -> connect both template nodes to this one -> double click the join -> select mode manual, on the to create line select an array -> click done 

[[images/tien]]

We want to send our data back to our arduino device, to do so we have to drag in IBM IoT output node in. Connect it to the join node.
double click the output node and fill in the settings as follows: 

[[images/elf]]

**Now try to add a second sensor to your workspace because you will need it for the next part.**

Click the deploy button on top and your node red editor is ready to go!

[Next part: Connecting a sensor](https://github.com/SanderVanderlinden/Parking/wiki/Connect-with-Watson-IBM)