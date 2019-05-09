# ConfigTool - General

The ConfigTool is GUI to configure the applications for the CAVE. It will reads the `node-config.xml` and gets the values of each properties to show it in a GUI. Also it has Buttons, to start the project or deploy it on the Slave-Computers.

The Tool was programmed in VB.Net and is only useable under Windows.

# Before the beginning

It is very important to have the ConfigTool in the same Folder which includes, `StartProject.bat` and `DeployProject.bat`. These batch files copies the project files to the several slave-computers.

Also the project main-folder have to use the same name as the .exe file which is included (e.g. the folder's name is "Test" and includes `Test.exe` and "Test_Data"-folder).

# Start the Tool

To start the ConfigTool you have to open the .exe-File in the ConfigTool-folder.

The you will find the general configuration overview.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct1.png)

# Import the Configuration-File in ConfigTool

To import the configuration-file you have too choose "File" and "Open". Now you can choose the main-folder of the project. The tool will find the ConfigTool automatically.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct2.png)

# Understanding the Configuration-File

The configuration defines which computer renders which part of the cave.

A detailed view can be found here: https://github.com/vr-thi/CAVE/wiki/The-Configuration-file

# Edit Path on Slave Machine

You can edit the Path on the Slave machines in the Config Tool. The MenuItem "Edit" and "Path to Slave" will open an new Input Box.

The Path will be saved in `config.xml`, which can be found in the Root-Folder of the Exe-File.

Important: You have to change also the Network Folder to the new Slave-path in `ProjektVerteilen.bat`

# Add/remove Computers

Under the Computer List you will see two buttons to add or remove computers to the configuration file.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct3.png)

The "+"-Button is to add further computers to the list. These computers are Slave Machines. 
The "-"-Button is to remove computers in the list. A MessageBox will appear to prevent a misclick here. Also you can only remove the Slave-Machines, because we need always a Master Machine.

# Save the Configuration

After you open the Project you can see on the left side all computers. If you choose one of them, then you can configure it. 

With "Save Configuration"/"Save Configuration As..." you will save the current configuration file with current/new configuration's name.
With "Delete Configuration" you will delete current configuration file.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct4.png)

# Deploy/Update/Start the Project

You can also deploy, update or start the project over this tool. You can use the three buttons at the right top corner. 

* Deploy: Delete all old Projects on Slave Machines and deploys the choosen Project
* Update: This option is to update a project. If you still work on this. It saves many times.
* Start: The project will start.

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct5.png)

If you click on one of these buttons, then a new window appears. If you see green Text, it works all fine, if you see red Text you have an error. 

![](https://github.com/vr-thi/CAVE/blob/master/documentation/images/configtool/ct6.png)
