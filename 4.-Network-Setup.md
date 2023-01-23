## 1. Setting up the Domain Controller

We now need to setup the Domain Controller on "DC01". The Domain Controller is used for authentication, accessing network resources, trying to log into your client computer, etc. We will also install DNS on the Domain controller, which will be used for internal communication.

  Open `Server Manager` on `DC01` and install the ``Active Directory Domain Services`` role, making sure to add the features. Keep `Before you Begin`, `Installation Type`, and `Server Selection` to their default values. Hit next for the rest of the fields leaving to their defaults and hit install on the confirmation page.

![](https://cdn.discordapp.com/attachments/1062828435103285318/1062829522715672746/image.png)

After the installation is done, you need to promote the server to domain controller by clicking the yellow exclamation at the top right. Select `Add New Forest` and give the domain a name. In my case the name will be `ITCompanyy.com`. Create a password in the `domain controller options` and hit next.

![](https://cdn.discordapp.com/attachments/1062828435103285318/1062831420369809418/image.png)

Ignore the DNS warning message b/c we will install DNS later. Hit next and leave the default option for the Netbios domain name. Leave the paths to their defaults and hit next. Let the prerequisites check to run and ignore the warning messages. Hit `install` and let the installation to finish.

![](https://cdn.discordapp.com/attachments/1062828435103285318/1062832618556620831/image.png)

## 2. Joining all the machines to the domain.

Simply put, we need to make all the virtual machines have a DNS address of the domain controllers (DC01) IP address, as this is the way to add the machines to the same domain/network. 

To get the IP address of the domain controller, open `CMD` and type `ipconfig /all`. In my case the ip address is `192.168.42.181`. We need to make that address the DNS address on our other virtual machines.

![](https://cdn.discordapp.com/attachments/1066860984087617667/1066882672812634132/image.png)

Now open `"Network Connections"` on MECMPS server and click your Ethernet adapter and double click on `IPv4`. Select `Use the following DNS server addresses` and put the IP address of the domain controller in the field. Now do the same thing, but on the Windows client. 

Go to your advanced system settings on MECMPS and change the `member of` status to `Domain` and type in the domain of the network we created in DC01. In my case, it was `itcompanyy.com`. Now type the username and password of the default administrator on the domain and click `ok`.

![](https://cdn.discordapp.com/attachments/1066860984087617667/1066885283062231120/image.png)

Now restart the machine and do the same process for the Windows 10 Client. 

## 3. Creating the user accounts.

Now we'll create the user accounts for each of the servers in the domain controller.

![](https://cdn.discordapp.com/attachments/1066860984087617667/1066886270510440478/Capture.PNG)

Open `Active Directory Users and Computers` on DC01. Create an OU titled "MECM Lab" and create each user shown in the user accounts screenshot. When your done, your OU should look like mine.

![](https://cdn.discordapp.com/attachments/1066860984087617667/1066887689498005665/image.png)

Add mecmadmin account to `domain admins ` group since this account will be used to help administer the network. The account will have admin rights to all the domain joined computers.

You need to login to the accounts we just created, lets start with the MECMPS server. Click on `other user` and type `itcompany\mecmadmin` and type the password created for the account. 

![](https://cdn.discordapp.com/attachments/1066860984087617667/1066889293924143224/image.png)

Hit enter and do the same process on Windows 10 client machine but with the `peter` account.






