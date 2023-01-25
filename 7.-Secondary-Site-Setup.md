## 1. Secondary Site Installation Prerequisites.

Before we actually install the Secondary Site, we have to basically setup a whole new virtual machine and configure it similar to MECMPS just for the secondary site. Below, I will list the prerequisite steps:

* `Create a new Windows Server and join it to the domain.`
* `Install all the roles and features as we did for the MECMPS.`
* `The MECMPS server will need admin rights on the secondary site server.`
* `SCCM secondary site needs admin rights on the SQL Database.`
* `The secondary site needs full control on the systems management container in Active Directory Users & Computers.`

After you finish those steps, you can move on to step #2.

## 2. Secondary Site Installation.

Now we need to install the secondary site server in the MECM console in the `MECMPS` server. Open the MECM console then go to `Administration` --> `Site Configuration` --> at the top click `Create Secondary Site.` Type in the site code of your choice and the secondary server name. When done click on next. Make sure ports `1433` and `4022` are enabled and click on next. 

![](https://cdn.discordapp.com/attachments/1062828435103285318/1066138828613627944/image.png)




