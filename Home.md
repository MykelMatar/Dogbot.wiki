<img align="right" src="https://github.com/MykelMatar/Dogbot/blob/main/src/dependencies/images/Dogbot.png">

# Welcome to the Dogbot wiki! 

Here, you will find all the information about every command Dogbot has to offer. Dogbot does not have a ton of features, but the few features it does have are comprehensive, so reading about each command that interests you helps you get the most out of it. Navigate to the commands that interest you the most by clicking on the names on the right hand side. 
  
  
  
  
# Command Information


## Minecraft Server Tracking Commands

### ```/mc-server-status```  
***retrieves server status of the server selected by the /mc-change-server command. If there is only 1 server registered in Dogbot, it will automatically use that server***  
**Params**: none 

### ```/mc-change-server```
***changes the server being tracked by /mc-server-status. Cannot be used if there is only 1 registered server***  
**Params**: none

### ```/mc-add-server```
***adds a new server to Dogbot's server list. To verify that the IP is correct and the server exists, it must be online in order to be added. A Maximum of 10 servers can be added***  
|    Params   |    optional?    |             description             |
|:-----------:|:---------------:|-------------------------------------|
|  **IP**     |       no        | The IP of the server you want to add|
|  **name**   |       no        | The name of the server you are adding. Does not have to match the actual server name, and it can be changed using [/mc-change-server-name](#mc-change-server-name)|

### ```/mc-delete-server```
***removes a server from Dogbot's server list***  
**Params**: none

### ```/mc-list-servers```
***lists all servers in Dogbot's server list. You can use the buttons on the response to add, remove, or change the server.***  
**Params**: none

### ```/mc-change-server-name```
***changes the name of an existing server in Dogbot's server list***    
|    Params   |    optional?    |             description             |
|:-----------:|:---------------:|-------------------------------------|
|**newname**  |       no        | the new name you want to give the server|

### ```/mc-change-server-ip```
***changes the ip of an existing server in Dogbot's server list. Once again, the new server must be online otherwise it will deny the change***  
|    Params   |    optional?    |                 description                |
|:-----------:|:---------------:|--------------------------------------------|
|**new-ip**   |       no        | the new ip you want to change the server to|



## User Enlist Commands

### ```/enlist-users```
***creates an interaction prompt to enlist other users for an event or group***   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|**description**  |       yes       | description of the event you are enlisting for|

### ```/enlist-stats```
***Shows how many times a user enlisted and rejected the enlist prompt + some other stats***   
**Params**: none

### ```/setrole-autoenlist```
***Changes the role used to for automated enlisting***   
|      Params     |    optional?    |                       description                     |
|:---------------:|:---------------:|-------------------------------------------------------|
|    **role**     |       no        |       the role Dogbot checks for autoenlisting        |

### ```/clearrole-autoenlist```
***Clears the role used to automate /enlist-users***   


## Stats Commands

### ```/get-stats-valorant```
***Retrieves valorant stats from tracker.gg***   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **username**   |       no        |       player's username, case sensitive       |
|     **tag**     |       no        |       player's tag (characters after the #)   |

### ```/server-stats```
***displays some stats about the server you are in***   
**Params**: none

## Game Commands

### ```/tictactoe```
***Play tic tac toe against another user***   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **opponent**   |       no        |       user you want to play against           |


### ```/typing-race```
***Start a typing race against other users***   
**Params**: none

### ```/magic8```
***Dogbot Makes a prediction via a magic 8 ball (also happens to be the ball he plays fetch with)***   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **prompt**     |       no        |     the prompt you desire a prediction for    |


## Other Commands

### ```/speak```
***send a message through Dogbot (Dogbot is not held accountable for hurt feelings, he is just listening like a good boy)***   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **message**    |       no        |         message you want Dogbot to say        |


### ```/elp```
***lists all commands and relevant information (like this wiki but worse)***   
**Params**: none


