<img align="right" src="https://github.com/MykelMatar/Dogbot/blob/Discord.js14/src/dependencies/images/Dogbot.png">

# Welcome to the Dogbot wiki! 
[Click to add Dogbot to your server](https://discord.com/api/oauth2/authorize?client_id=848283770041532425&permissions=8&scope=bot%20applications.commands)

Here, you will find all the information about every command Dogbot has to offer. Dogbot does not have a ton of features, but the few features it does have are comprehensive, so reading about each command that interests you will help you get the most out of it. Navigate to the commands that interest you the most by clicking on the names on the right hand side.  

### 📷 **[IMAGE GALLERY](https://github.com/MykelMatar/Dogbot#image-gallery)** 📷
  
  
  
  
# Command Information
🔸  *indicates that the command requires Administrator permission to use*

## 🟩 Minecraft Server Tracking Commands 🟩 
**⚠ NO COMMANDS CURRENTLY SUPPORT BEDROCK EDITION SERVERS EXCEPT FOR ```/mc-single-server-status``` ⚠** 
  
### ```/mc-status```  
**retrieves server status of the server selected by the /mc-select-server command, or checks the server you input via the parameters. If there is only 1 server registered in Dogbot, it will automatically use that server**       
|    Params   |    optional?    |             description             |
|:-----------:|:---------------:|-------------------------------------|
|  **IP**     |       yes        | the IP of the server to check       |
|  **port**   |       yes       | the port of the server. Default is 25565|
|  **search user**   |       yes       | check if a user is online. probably won't work on large servers|
|  **hide**   |       yes       | Whether to display the response or not|   

### ```/mc-select-server```
**changes the server being tracked by /mc-status. Cannot be used if there is only 1 registered server**  

### ```/mc-add-server```🔸 
**adds a new server to Dogbot's server list. To verify that the IP is correct and the server exists, it must be online in order to be added. A Maximum of 10 servers can be added**  
|    Params   |    optional?    |             description             |
|:-----------:|:---------------:|-------------------------------------|
|  **IP**     |       no        | The IP of the server you want to add|
|  **port**   |       yes       | the port of the server. Default is 25565|
|  **name**   |       no        | The name of the server you are adding. Does not have to match the actual server name, and it can be changed using [/mc-change-name](#mc-change-name)|

### ```/mc-delete-server```🔸
**removes a server from Dogbot's server list**  

### ```/mc-list-servers```
**lists all servers in Dogbot's server list. You can use the buttons on the response to remove, change, or get the status of the servers.**  
|    Params   |    optional?    |             description             |
|:-----------:|:---------------:|-------------------------------------|
|  **hide**   |       yes       | Whether to display the response or not|  

### ```/mc-change-name```🔸
**changes the name of an existing server in Dogbot's server list**    
|    Params   |    optional?    |             description             |
|:-----------:|:---------------:|-------------------------------------|
|**newname**  |       no        | the new name you want to give the server|

### ```/mc-change-ip```🔸
**changes the ip of an existing server in Dogbot's server list. Once again, the new server must be online otherwise it will deny the change**  
|    Params   |    optional?    |                 description                |
|:-----------:|:---------------:|--------------------------------------------|
|**new-ip**   |       no        | the new ip you want to change the server to|



## 🎮 Fetch Commands 🎮

### ```/fetch-gamers```
**creates an interaction to see if your friends want to game**   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|**description**  |       yes       | description of the event you are enlisting for|

### ```/fetch-stats```
**Shows how many times a user has said yes, no, or maybe + some other stats**  
|   Params  | optional? |                   description                       |
|:---------:|:---------:| --------------------------------------------------- |
| **user**  |    yes    | user you want to get stats for. Default is yourself |
| **hide**  |    yes    | Whether to display the response or not              |
  
### ```/fetch-leaderboard```
**Displays top 3 and bottom 3 gamers**  
|    Params   |    optional?    |              description              |
|:-----------:|:---------------:|---------------------------------------|
|  **hide**   |       yes       | Whether to display the response or not|       
  
### ```/fetch-role```🔸
**Shows, changes, or clears the role that is mentioned when Dogbot fetches gamers. If no parameter is provided, it will tell you which role is currently being used. If the role parameter is used, it will set the role. If the clear-role parameter is set to True, it will clear the role.**   
|      Params     |    optional?    |                       description                     |
|:---------------:|:---------------:|-------------------------------------------------------|
|    **role**     |       yes        |       the role Dogbot mentions in /fetch-gamers      |
|    **clear-role**     |       yes        |       set to true to clear the role used       |
  

## 🔮 Prediction Commands🔮

### ```/prediction```
**creates an interaction to see if your friends want to game**   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|**prediction**  |       no       | what you want to predict |

### ```/prediction-stats```
**Shows total points and correct and incorrect number of guesses.**  
|   Params  | optional? |                   description                       |
|:---------:|:---------:| --------------------------------------------------- |
| **user**  |    yes    | user you want to get stats for. Default is yourself |
| **hide**  |    yes    | Whether to display the response or not              |
  
### ```/prediction-leaderboard```
**Displays top 10 users with the most points**  
|    Params   |    optional?    |              description              |
|:-----------:|:---------------:|---------------------------------------|
|  **hide**   |       yes       | Whether to display the response or not|   

## 📈 Game Stats Commands 📈

### ```/get-stats-valorant```
**Retrieves valorant stats from tracker.gg. Use /set-profile-valorant to use command without parameters.** 
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **username**   |       no        |       player's username, case sensitive       |
|     **tag**     |       no        |       player's tag (characters after the #)   |
|    **hide**     |      yes        |      Whether to display the response or not   | 
  
### ```/get-stats-warzone```
**Retrieves Warzone stats. Use /set-profile-warzone to use command without parameters. Does not work right now, api endpoints are not available**
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **username**   |      yes        |       player's username, case sensitive       |
|  **platform**   |      yes        |       platform: Activision, Xbox, or PSN      |
|    **hide**     |      yes        |      Whether to display the response or not   | 

### ```/set-profile-valorant```  
**Sets your Valorant profile. Removes need to use parameters when retrieving stats.** 
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **username**   |       no        |       player's username, case sensitive       |
|     **tag**     |       no        |       player's tag (characters after the #)   |
|    **hide**     |      yes        |      Whether to display the response or not   | 
  
### ```/set-profile-warzone```  
**Sets your warzone profile. Removes need to use parameters when retrieving stats.** 
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **username**   |      yes        |       player's username, case sensitive       |
|  **platform**   |      yes        |       platform: Activision, Xbox, or PSN      |
|    **hide**     |      yes        |      Whether to display the response or not   | 


## 🎲 Game Commands 🎲

### ```/tictactoe```
**Play tic tac toe against another user**   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **opponent**   |       no        |       user you want to play against           |


### ```/magic8```
**Dogbot Makes a prediction via a magic 8 ball (also happens to be the ball he plays fetch with)**   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **prompt**     |       no        |     the prompt you desire a prediction for    |
  
  
## 🐕 Other Commands 🐕 

### ```/server-stats```
**displays some stats about the server you are in**     
  
### ```/poll```🔸 
**Create an anonymous poll for a set amount of time.**   
|      Params     |    optional?    |                  description                  |
|:---------------:|:---------------:|-----------------------------------------------|
|  **prompt**    |       no        |         what you are polling        |
|  **time**    |       no        |         how long you want the poll to be up        |
|  **choice1**    |       no        |         1st option        |
|  **choice2**    |       no        |         2nd option        |
|  **choice3**    |       yes        |         3rd option        |
|  **choice4**    |       yes        |         4th option        |
|  **choice5**    |       yes        |         5th option        |


### ```/help```
**links to this wiki**   


