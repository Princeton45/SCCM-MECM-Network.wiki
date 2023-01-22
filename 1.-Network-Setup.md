## 1. Downloading VMware.

* VMware is the software we'll be using to create the virtualized setup. I'm particularly using VMware Workstation, but the free version will suffice. 

## 2. Domain Controller VM Setup.

* Firstly, you need to download Windows Server 2019 iso, which will be the installation file for the virtual machine. You can download the ISO [HERE](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2019). Make sure you download the 64 bit version.

* Now you need to open the VMware software and create a new virtual machine called `DC01`. Make sure to select the `Typical ` configuration and use Windows Server 2019 ISO you downloaded as the `installer disk image file`. The machine will need at least `2GB ` of RAM and `60GB ` of hard drive space. I would create a new folder specifically for this network so that you can manage all the machines within that folder. When done, your machine should look similar to the image below.

![](https://cdn.discordapp.com/attachments/1066860984087617667/1066861023379865679/image.png)

* Now you need to power on the machine and select the `I don't have a product key` and the windows version `Windows Server 2019 Datacenter (Desktop Experience)` to install as the OS. Make sure to give the Machine a good password and when your done, you should be greeted with Server Manager.

## 3. Primary Site Server VM Setup.

* You will now need to repeat the same steps as step [two](https://github.com/Princeton45/SCCM-MECM-Network/wiki/Network-Setup#2-domain-controller-vm-setup), with a few changes. 
* Create a new virtual machine called `MECMPS `(MECM is the microsoft configuration manager and PS is Primary Site). This will be the machine that we'll install SCCM/MECM, SQL Database, Microsoft ADK & WinPE. We'll be installing a lot of packages. You will use the same iso as step [two](https://github.com/Princeton45/SCCM-MECM-Network/wiki/Network-Setup#2-domain-controller-vm-setup) and will need to give this machine at least 100gb of space and 10GB of memory. You will need to install the same  `Windows Server 2019 Datacenter (Desktop Experience)` version of Windows and should give the machine a good password. 

