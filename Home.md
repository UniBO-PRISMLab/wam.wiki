# WAM tutorial
Install the WAM package as described in the README.md; after that, you are ready to create your first WoT application! This tutorial will follow the same step presented [here](https://docs.google.com/presentation/d/1svxKEwCVoI_b1uyw_1zDOinkcCazz5Xzb5I4g2dpRUQ/edit#slide=id.g71736477d6_2_11) by [@egekorkan](https://github.com/egekorkan). 

## Application
We are going to build an application composed of one Thing and a consumer. The Thing will represent a thermostat that can be programmed and display the current temperature. The cunsumer will try to read the temperature and do stuff. But first we need to create your first wam project. 

## Initialize the project
```
cd yourWorkspace
wam init ./wotTutorialThermostat
```
After that command, WAM will ask you some questions to better configure your development environment.
---- insert image here ---- 


