<img align="right" src="https://github.com/MykelMatar/Dogbot/blob/main/src/dependencies/images/Dogbot.png">

# Welcome to the Dogbot wiki! 

Here, you will find all the information about every command Dogbot has to offer. Dogbot does not have a ton of features, but the few features it does have are comprehensive, so reading about each command that interests you would help you get the most out of it. Click on any link below to go to page of the commands you are most interested in. 

* Minecraft Server Tracking Commands
* Enlist Users Commands
* Game Stats Commands
* Interactive Game Commands
* Misc. Commands


# Command Information

### /mc-server-status  
*retrieves server status of the server selected by the /mc-change-server command. If there is only 1 server registered in Dogbot, it will automatically use that server*   
**Params**: none 

### /mc-change-server
*changes the server being tracked by /mc-server-status. Cannot be used if there is only 1 registered server*  
**Params**: none

### /mc-add-server
*adds a new server to Dogbot's server list. To verify that the IP is correct and the server exists, it must be online in order to be added. A Maximum of 10 servers can be added*  
**Params**:  
&nbsp;&nbsp; ***IP*** - *The IP of the server you want to add*  
&nbsp;&nbsp; ***name*** - *The name of the server you are adding. Does not have to match the actual server name, and it can be changed using /mc-change-server-name* 

### /mc-delete-server
*removes a server from Dogbot's server list*  
**Params**: none

### /mc-list-servers
*lists all servers in Dogbot's server list. You can use the buttons on the response to add, remove, or change the server.*  
**Params**: none

### /mc-change-server-name
*changes the name of an existing server in Dogbot's server list*    
**Params**:   
&nbsp;&nbsp; ***newname*** - *the new name you want to give the server*

### /mc-change-server-ip
*changes the ip of an existing server in Dogbot's server list. Once again, the new server must be online otherwise it will deny the change*  
**Params**:   
&nbsp;&nbsp; ***new-ip*** - *the new ip you want to give the server*
