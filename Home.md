# IoT2020
## Index
* [Introduction](https://github.com/dariamaggi/IoT2020/wiki#introduction)
* [Application](https://github.com/dariamaggi/IoT2020/wiki#application)
* [Simulation](https://github.com/dariamaggi/IoT2020/wiki#simulation)
* [Implementation](https://github.com/dariamaggi/IoT2020/wiki#implementation) 
   * [MainApp.java](https://github.com/dariamaggi/IoT2020/wiki#mainappjava)
   * [Node.java](https://github.com/dariamaggi/IoT2020/wiki#nodejava)
   * [HumiditySensor.java](https://github.com/dariamaggi/IoT2020/wiki#humiditysensorjava)
* Sources


## Introduction

This project develops a smart painting preservation system, for the monitoring of humidity values and temperature gaps in a museum room.

Each painting is endowed with:
* a thermostat (temperature sensor) sensing temperature gaps, due e.g. to many tourist crowding in front of the same artwork.
* a humidity sensor registering continually humidity values.
* an actuator switching on and off a local dehumidifier.

We suppose that in each room there are present one or more cooling systems; each cooling system has an actuator registering in an Observer scheme to the thermostats of the paintings which are closer to them. Every actuator can trigger the increase or decrease of the operating temperaure of a cooling system automatically, upon the detection of a temperature gap in one or more of its observees.

Likewise, each humidity sensor is the observee of an actuator (in a one-to-one relationship), which controls the associated dehumidifier.

![Network](https://github.com/dariamaggi/IoT2020/blob/master/img/networks4.jpg)

The main advantages of this solution are
 * a better energy management, as cooling system adjust their operating temperature only in the affected zones and for a certain amount of time.
 *  a punctual and local solution for monitoring painting deterioration.

The humidity actuator controls a local dehumidifier, flipping it ON or OFF. The humidity is expressed as a percentage (0-100%). Over 50%, the humidity rate is considered to be dangerous for the conservation of the painting.

The temperature sensor checks the temperature and analyzing the gap between the current value and the latest one registered in the system. 

Celsius grades are represented as _double_ values of form 00.00. If the gap is higher than 0.25, in a given time interval, then is considered to be dangerous for the conservation of the painting.

All the nodes are managed by a _local border router_.

## Application
## Simulation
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
Both the sensor (_HumiditySensor_, _TemperatureSensor_) and the actuator(_Dehumidifier_, _Cooling_) classes extend class _Node_.

### HumiditySensor.java
_HumiditySensor_ extends class _Node_.

Its core responsability is to keep track of the latest _N_ values of humidity registered. Humidity is supposed to vary between a _lower, higher_ thresold. For the sake of the simulation, it has been supposed that humidity should vary between 40 and 50%.

In the simulation it as been supposed N=10. The value list is updated as follows
```
int valuesLimit = 10;
if (list.size() > valuesLimit)
            list.remove(0);
```
### TemperatureSensor.java

Its core responsability is to keep track of the last two values of temperature, in order to compute the gap. The danger threshold, over which the cooling system should be triggered, is defined as _dangerGap_.
```
private ArrayList<String> temperature = new ArrayList<String>(); 
private Double dangerGap;

```
The _temperature_ list is updated as follows:
```
public void addTemperatureValue(String currentTemperature){
            temperature.add(currentTemperature);
            Integer limit = 10;
            if (temperature.size() > limit)
                temperature.remove(0);
        }
```
### TemperatureSensor.java

## Sources
* Maksimovic, Mirjana & Cosovic, Marijana. (2019). [Preservation of Cultural Heritage Sites using IoT.](https://www.researchgate.net/publication/333229245_Preservation_of_Cultural_Heritage_Sites_using_IoT) 1-4. 10.1109/INFOTEH.2019.8717658. 
* Piccialli, Francesco & Chianese, Angelo. (2014). [Designing a Smart Museum: When Cultural Heritage Joins IoT.](https://www.researchgate.net/publication/333229245_Preservation_of_Cultural_Heritage_Sites_using_IoT) 10.1109/NGMAST.2014.21. 
