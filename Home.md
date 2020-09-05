# IoT2020
## Index
* [Introduction](https://github.com/dariamaggi/IoT2020/wiki#introduction)
* [Command Line Interface](https://github.com/dariamaggi/IoT2020/wiki#commandlineinterface)
* [Simulation](https://github.com/dariamaggi/IoT2020/wiki#simulation)
* [Implementation](https://github.com/dariamaggi/IoT2020/wiki#implementation) 
   * [MainApp.java](https://github.com/dariamaggi/IoT2020/wiki#mainappjava)
   * [Sensor.java](https://github.com/dariamaggi/IoT2020/wiki#sensorjava)
   * [Thermostat.java](https://github.com/dariamaggi/IoT2020/wiki#thermostatjava)
   * [Cooling.java](https://github.com/dariamaggi/IoT2020/wiki#coolingjava)
   

* Sources


## Introduction

This project develops a smart temperature monitoring system for a datacenter.
Each rack of the datacenter is endowed with a thermostat (temperature sensor) sensing both current temperature and temperature gaps-
Each thermostat is paired with a cooling actuator in order to switch a cooling system ON/OFF.

![Network](https://github.com/dariamaggi/IoT2020/blob/master/img/networks4.jpg)

The main advantages of this solution are
 * a better energy management, as cooling system adjust their operating temperature only in the affected zones and for a certain amount of time.
 *  a punctual and local solution for monitoring temperature gaps.

The temperature sensor checks the temperature and analyzing the gap between the current value and the latest one registered in the system. 

Celsius grades are represented as _double_ values of form 00.00. If the gap is higher than an hard-coded thresold, in a given time interval, then is considered to be dangerous for the conservation of the rack.

All the nodes are managed by a _local border router_.

## Command Line Interface
## Simulation
![Console](https://github.com/dariamaggi/IoT2020/blob/master/img/simulation.jpg)
## Implementation
## app

### MainApp.java 

It contains the command line interface.

First of all, the server (a _ServerResource_ instance) is run.

Then, it shows the available commands to the user: 

* **show resources** - get resources present in the system
* **show temperature sensors** - show temperature sensors present in the system
* **show cooling** - show cooling actuators present in the system
* **start cooling** - start a cooling system (if not already active)
* **stop cooling system** - stop a cooling system (if not already idle)
* **help** - shows the command list
* **exit** - exit the application

In order to start an actuator, the user is asked to select the desired device to be activated. 

Method _changeCoolerStatus_ is responsible for forwarding a POST request to set the operating status of the actuator to a _status_ status.
```
CoapResponse response = client.post("state=" + state, MediaTypeRegistry.TEXT_PLAIN);
String code = response.getCode().toString();
... //CHECK IF REPLY WAS POSITIVE; IF NOT, RETURN FALSE
sensor.setActive(status);
return true;
```
An auxiliary inner class _CommandLineTable_ is used for printing out the resource list in a table output.
```
public printResource(ArrayList<String> list){
   CommandLineTable st = new CommandLineTable();            
   st.setShowVerticalLines(true);
   st.setHeaders("Resource", "Address", "Path", "Status");//
   for(int i = 0; i < list.size(); i++){
      String elem = list.get(i);
      st.addRow(elem.getAddress() , elem.getPath(), elem.checkActive()? "active":"idle");
      }
            st.print();
   }
```
### Sensor.java
Sensor.java class contains the representation of a device. 

Its attributes are the path of the node (_nodePath_) and its address (_nodeAddress_).
```
   private String nodePath;
   private String nodeAddress      
```
Its core method is the _getURI_, returning the node URI, which is composed as follows:
```
coap://[NODE ADDRESS]:5683/NODEPATH
```
Both the sensor (_TemperatureSensor_) and the actuator(_Cooling_) classes extend class _Sensor_.


### Thermostat.java
Class _Thermostat_ extendes class _Sensor_, adding to it the responsability of keeping track of temperature values.
```
private ArrayList<String> temperatureValues = new ArrayList<String>();
```
Capacity of _temperatureValues_ is capped at MAX_CAPACITY (hard-coded threshold). However, since the values of interest are the last sensed temperature and the latest to be added to the list, _getter_ and _setter_ methods are provided not only for the list as a whole, but also for the last registered value:
```
public String getLastValue();
public void setLastValues(String value);
```
## Cooling.java

Class _Cooling_ extends class _Sensor_, adding to it the responsability of tracking whether the cooling system is _active_ or _idle_. By default, the system is supposed to be idle, and thus _status_ is set to _false_. Setter and getter methods are exposed.
```
private Boolean status = false;
```



 