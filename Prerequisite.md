# These are the things you need to get started!



## 1. A computer to host the virtualized environment
* You need a decent enough computer/server with a good amount of storage for this SCCM/MECM network.
* Below I have listed the minimum specifications to successfully run the network.

| Resource | Specifications |
| --------------- | --------------- |
| CPU | Quad Core Processor |
| RAM | 16GB |
| HDD Space | 300GB |
* Now alternatively, if you don't have a computer that's powerful enough, you can setup the Virtual Machines in Azure. You do get a 30 day free trial but after the 30 days, you'll need to start paying. 
* This specific guide doesn't utilize any of Azures resources, but there are many tutorials out there to get you setup. 

## 2. Determination
* I have had to restart the setup of this network 3 times due to mistakes that I have made along the way. Without determination, I would've given up and called quits, but I didn't. If you have this trait, you will be 100% successful in building this network. 

# Here's a quick overview of the network.
* We are going to setup 4 different virtual machines consisting of the Domain Controller, Primary Site server, Secondary Site server and a Windows 10 client machine that'll act as an end user on the network (like a helpdesk technician). We'll get into the specifics later on in the guide, this is just a quick overview.

![](https://cdn.discordapp.com/attachments/1062828435103285318/1066818733873569902/MECM_SCCM_Diagram.PNG)