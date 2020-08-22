# IoT2020

## Implementation
## IoT2020

### MainApp.java 

It contains the command line interface.

First of all, the server (a _ServerResource_ instance) is run.

Then, it shows the available commands to the user: 

* **show resources** - get resources present in the system
* **show humidity sensors** - show humidity sensors present in the system
* **show temperature sensors** - show temperature sensors present in the system
* **show dehumidifiers** - show dehumidifiers present in the system
* **show cooling** - show cooling actuators present in the system
* **start dehumidifiers** - start a dehumidifier (if not already active)
* **stop dehumidifiers** - stop a dehumidifier (if not already idle)
* **start cooling** - start a cooling system (if not already active)
* **stop cooling system** - stop a cooling system (if not already idle)
* **help** - shows the command list
* **exit** - exit the application

In order to start an actuator, the user is asked to select the desired device to be activated. Then, method _changeDehumidifierStatus_ is invoked, specifying both "active" and _true_ parameters.

```
case "start dehumidifier":
   listDehumidifiers();
   index = new Scanner(System.in).nextInt();  //GET VALUE FROM USER
   if (index >= 0 && index <= dehumidifiers.size()){
      Boolean status = dehumidifiers.get(index).checkActive();
      if(!status){
         Boolean result = changeDehumidifierStatus(dehumidifiers.get(index),"active",true);
         System.out.println(result ? "Cooling system activated" : "Attention! Cooling system not activated");
         }
      else
         System.out.println("Sensor is already active!");
   }
   break;
```
Likewise, in order to stop an actuator, the _changeDehumidifierStatus_ is invoked, specifying both "non active" and _false_ parameters.

```
case "stop dehumidifier": 
   listDehumidifiers();
   index = new Scanner(System.in).nextInt();
   if (index >= 0 && inde x<= dehumidifiers.size()){
      Boolean status=dehumidifiers.get(index).checkActive();
      if(!status){
         Boolean result=changeDehumidifierStatus(dehumidifiers.get(index),"non active",false);
         System.out.println(result?"Cooling system disactivated":"Attention! Cooling system not disactivated");
         }
         else
            System.out.println("Sensor is already non active!");
   }
   break;
```
Method _changeDehumidifierStatus_ is responsible for forwarding a POST request to set the operating status of the actuator to a _status_ status.
```
CoapResponse response = client.post("state=" + state, MediaTypeRegistry.TEXT_PLAIN);
String code = response.getCode().toString();
... //CHECK IF REPLY WAS POSITIVE; IF NOT, RETURN FALSE
sensor.setActive(status);
return true;
```
### Node.java
Node.java class contains the representation of a device. 

Its attributes are the path of the node (_nodePath_) and its address (_nodeAddress_).
```
   private String nodePath;
   private String nodeAddress      
```
Its core method is the _getNodeURI_, returning the node URI, which is composed as follows:
```
coap://[NODE ADDRESS]:5683/NODEPATH
```
Both the sensor (HumiditySensor, TemperatureSensor) and the actuator(Dehumidifier, Cooling) classes extend Node.java.

### HumiditySensor.java
