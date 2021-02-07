# How To Change Messages  
##### Rankup Messages are stored in the `/plugins/rankup/locale` directory file [indicated in your config.yml](https://github.com/okx-code/Rankup3/blob/master/src/main/resources/config.yml#L4-L8)
## Before Editing Locale Files, you should [review the multi-line FAQ](https://github.com/okx-code/Rankup3/wiki/FAQ#how-do-i-write-multi-line-messages)
# Major Sections
### These are **2 Major Sections** in the locale file.  
## 1. `rankup:`  
This is the part of your locale responsible for the messages sent when using `/ranks` and `/rankup`.    
Since it holds **all** of the subsections and messages used by rankups (the type, not the whole plugin).  
[This section, its messages and its subsections may also used in rankups.yml by each individual rankup](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#3-rankup).
## 2. `prestige:`  
This is the part of your locale responsible for the messages sent when using `/ranks` and `/rankup`.    
Since it holds **all** of the subsections and messages used by prestiges.  
[This section, its messages and its subsections may also used in prestiges.yml by each individual prestige](https://github.com/okx-code/Rankup3/wiki/How-to-rankups.yml-and-prestiges.yml#message-me).
***
#### The remaining sections of the locale are error messages. You can define them since they might appear during expected use of commands by a player.
#### 3. `not-high-enough:`
`"&cYou cannot prestige at your rank!"`
#### 4. `not-in-ladder:`
`"&cSorry, but we could not find any rankups for the group(s) you are in. Use /ranks to list the rankups."`
#### 5. `invalid-rankup:`
`"&cInvalid rankup defined in config, please check console."`  
###### Note about [5. `invalid-rankup:`](#5-invalid-rankup)
`NicBOMB > when does invalid-rankup: get sent?`  
`Okx > it doesn't`  
`Okx > it used to be used`  
###### Editor's Note (NicBOMB): I cannot translate this page to any other language. Something about the irony of a locale description not being available in multiple languages belongs here.