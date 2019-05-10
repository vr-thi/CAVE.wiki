# ConfigTool - General

The ConfigTool is GUI to configure the applications for the CAVE. It will reads the `node-config-<...>.xml` and gets the values of each properties to show it in a GUI. Also it has Buttons, to start the project or deploy it on the slave-computers.
The tool was programmed in VB.Net and is only useable under Windows.



# Before the beginning

It is very important to have the ConfigTool in the same folder which includes, `StartProject.bat` and `DeployProject.bat`. These batch files copies the project files to the several slave-computers.
Also the project main-folder have to use the same name as the .exe file which is included (e.g. the folder's name is **TestPrj** and includes **TestPrj.exe** and **TestPrj_Data**-folder).



# Start the tool

To start the ConfigTool you have to open the .exe-file in the ConfigTool-folder.
The you will find the general configuration overview.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct1.png)



# Import the configuration files in ConfigTool

To import the configuration file you have too choose "File" and "Open". Now you can choose the main folder of the project. The tool will find the configuration files automatically.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct2.png)

You can see all configurations files in the combo list.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct7.png)

A good practic is to have minimum two configuration-files: `node-config-cave.xml` for work with CAVE and `node-config-local.xml` for tests on the master-computer. While pushing the button **Deploy**/**Update** will be saved the current configuration file as `node-config.xml` and copied to the slave-maschines.



# Understanding the configuration file

The configuration defines which computer renders which part of the cave.
A detailed view can be found here: https://github.com/vr-thi/CAVE/wiki/The-Configuration-file



# Add/remove computer

Under the **Computers** list you will see two buttons to add or remove computers to the configuration file.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct3.png)

The **`+`**-button is to add further computers to the list. These computers are slave machines.
The **`-`**-button is to remove computers in the list. A message box will appear to prevent a misclick here. Also you can only remove the slave-machines, because we need always a master-machine.



# Save/Delete the configuration

After you open the project you can see on the left side all computers. If you choose one of them, then you can configure it.
With "Save Configuration"/"Save Configuration As..." you will save the current configuration file with current/new name.
With "Delete Configuration" you will delete current configuration file. A message box will appear to prevent a misclick here.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct4.png)



# Deploy/Update/Start the project

You can also deploy, update or start the project over this tool. You can use the three buttons at the right top corner.

* Deploy: Delete all old projects on slave-machines and deploys the choosen project.
* Update: This option is to update a project. If you still work on this. It saves many times.
* Start: The project will start.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct5.png)

If you click on one of these buttons, then a new window appears. You can see the output of your executed batch file (`DeployProject.bat`/`StartProject.bat`).

![Deploy/Update window](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct6.png)



# Settings

In this menu you have two options:

![Menu Settings](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct8.png)


## Path to VRPN-Server
If you use **VRPN-Server** you can set here the path to this server (default path is `..\VRPN_Server\vrpn_server.exe`).
Depending on whether path is selected or not and whether the server is running or not, you can see corresponding state:
* ![VRPN-Server stopped and bad path](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct8_1.png)
* ![VRPN-Server stopped and correct path](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct8_2.png)
* ![VRPN-Server is running](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct8_3.png)

## Autostart on the master computer
With this option you can decide whether you will start the Unity project on master computer automaticlly or not.
Sometimes you need test your project and you need Unity-debag-window. In this case you should start Unity editor on the master with you project and then start the project with Unity-play-button. In ConfigTool you should deactivate this option and start all slave-machines with Start-button.

If this option is activated you can see coresponding state in the state bar: ![Autostart state](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct8_4.png)


# User's scripts
This option is active if in the ConfigTool-folder the `user_scripts`-folder exist and some scripts inside this folder are available.
In this folder you can define your own scripts to extend functionality of this tool. Every script will be start with two arguments inclusive quotation marks:
1. full path of project directory - **`%1`**
2. name of project - **`%2`**

![Menu User's Scripts](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct9.png)

Default is availble `KillUnityOnClients.bat` script:
```batch
@echo off
setlocal
set PRJ_PATH=%1
set PRJ_NAME=%2
set USER=user_name
set PSWD=password

if [%PRJ_PATH%] NEQ [] (
	for /l %%x in (1, 1, 8) do taskkill /S \\ic-%%x /U %USER% /P %PSWD% /IM %PRJ_NAME%.exe /T /F
)
endlocal
```
