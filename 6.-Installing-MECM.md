## 1. Downloading & Installing MECM.

Finally, we got all the prerequisites out the way, and it's time to install MECM. We need to download and extract the MECM setup file on the MECMPS server. This is needed to install the primary site server.

You need to login to your MECMPS server and download the setup from this [LINK](https://www.microsoft.com/en-us/evalcenter/download-microsoft-endpoint-configuration-manager). When done downloading, create a folder to extract the contents in the .exe file.

## 2. Installing the Primary Site.

Now we'll install the primary site server on MECMPS. 

Open the folder that you created to extract the .exe file on the MECMPS server. Then you need to open the `splash` HTML application. Hit `install` and click next. Select `Install a Configuration Manager Site`. You need to then select `Install the evaluation edition of this product` if you don't have a license key. 

Create a folder on your desktop for the manager to download the prerequisite files and copy the folder path in the box

![](https://cdn.discordapp.com/attachments/1062828435103285318/1063540702061002883/image.png)

Now you need to type a site code. For every server, you need a unique 3 character code of your choice. Mine will be `PS1`. Then you can type a site name of your choice and hit enter.

Select `Install the primary site as a stand-alone site` since we don't have an existing central administration site to join. 

Enter the SQL Server name, which in our case should be `MECMPS.itcompanyy.com`. Leave the instance name blank.

Leave the SMS Provider (FQDN) to the default of `MECMPS.itcompanyy.com`. Now you need to chose `configure the communication method on each site system` because HTTPS requires us to have a Certificate Authority, which we don't have at the moment.

Make sure `Install a management point` and `Install a distribution point` are checked. Then you need to let the `prerequisite check` run to see if you still need to download anything for MECM to operate properly.

You can ignore the warning messages and hit `begin install`. The installation can take anywhere from 30 minutes to a couple hours depending on you internet speed.

When it's finished installing, you should have a message that says `core setup has completed`. 

![](https://cdn.discordapp.com/attachments/1062828435103285318/1064009110498070628/image.png)

## 3. Core setup complete.

If everything was successful, you should now be able to search for `Configuration Manager Console` in the windows search bar, in which you can then start using SCCM/MECM to administer the entire network. 

Having MECM fully installed now gives us the ability to install the Secondary Site server, which is what we'll be focusing on next. 



