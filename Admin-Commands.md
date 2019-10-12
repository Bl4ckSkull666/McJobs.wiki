# Admin Commands
The [] are only placeholders in the command example's 


## /jadm reload
* Reloads the Plugin


## /jadm defaults
* Reset the config.yml file.


## /jadm addlevel [Playername] [Jobname] [Level Amount]
* Add x Level to given job on Player


## /jadm setlevel [Playername] [Jobname] [Level Amount]
* Set given job to Level x of Player


## /jadm removelevel [Playername] [Jobname] [Level Amount]
* Removes x level from Players job if player have the job.


## /jadm addexp [Playername] [Jobname] [Exp Amount]
* Add x Experience to given job on Player


## /jadm setexp [Playername] [Jobname] [Exp Amount]
* Set given job to x Experience points


## /jadm removeexp [Playername] [Jobname] [Exp Amount]
* Removes x experience from Players job if player have the job.


## /jadm add [Playername] [Jobname]
* Add the Job to the Player


## /jadm remove [Playername] [Jobname]
* Let's player leave the job.


## /jadm info [Playername] [Jobname]
* View  you the information of the job status from player.


## /jadm list [Playername]
* List all Jobs of Player


## /jadm sign [jobname] [type]
* Look on the sign to register it as action sign. SignType's: join,leave,info,npc or region ( npc and region are types to display the message. Currently in work and only in job file configurable. More info see Job File. 




## Coming soon

### /jadm region [jobname]
* Define a region where comes a chat message by player enter this region. Need WorldEdit selection.


### /jadm (rmsg/nmsg) view
* View you the messages in chat.


## ONLY for Spigot Messages
* rmsg = Region Message | nmsg = NPC Message

## /jadm (rmsg/nmsg) begin [jobname]
* Start the Message Builder for Jobname.


### /jadm (rmsg/nmsg) add [Text]
* Create a new message without new line


### /jadm (rmsg/nmsg) hover [Type] [Text]
* Add a Hover Text to the last **add** message. Types are ACHIVEMENT/ENTITY/ITEM/TEXT. Default is Text.


### /jadm (rmsg/nmsg) click [Type] [Action]
* Add a clickable option to the last **add* message. Types are CHANGE_PAGE/OPEN_FILE/OPEN_URL/RUN_COMMAND/SUGGEST_COMMAND. Default is RUN_COMMAND.


### /jadm (rmsg/nmsg) break
* Set a break and start a new line.


### /jadm (rmsg/nmsg) clear
* Clear the Builder and let you start from begin.


### /jadm (rmsg/nmsg) remove [jobname]
* Delete the message from jobname


### /jadm (rmsg/nmsg) save
* Saves the open Message Builder to the on begin given job. 


## ONLY for Non-Spigot servers

### /jadm (rmsg/nmsg) addtext [Jobname] [Text]
* Add a Text to Jobname for Region or NPC Talk


### /jadm (rmsg/nmsg) newline [Jobname]
* Create a new Line on Message


### /jadm (rmsg/nmsg) removeline [Jobname]
* Remove the Line from message
