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



# Add/remove Computers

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

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct6.png)
