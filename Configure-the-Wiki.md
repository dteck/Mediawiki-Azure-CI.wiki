Following the setup link should take you to the interactive wiki setup pages. <br>
## Select a language
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/setup_2.png?raw=true" width="1171" height="510">

## Environmental Checks
The wiki will check to make sure that it has the proper environment to run. <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/setup_3.png?raw=true" width="1155" height="758">

## Database Connection
The wiki will attempt to connect to the database so you will need to provide the URL to the database. Previously we references this as DBHOST. <br>
It will also ask what you would like the database to be called on the server. I used a default value of my_wiki. <br>
It will also ask if you would like to use a Prefix on your tables. This would allow you to host multiple wikis in the same database but keep them separate by prefixing the table names. <br>
Finally it will ask for a username (DBUSER) and password (DBPASS) that it can use to log in and build the tables. <br>
It is possible to use a separate account for this creation step than for the day to day read and write access.<br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/setup_4.png?raw=true" width="796" height="863">

## Database User/Pass
As mentioned in the previous step it is possible to use a separate account for this creation step than for the day to day read and write access.<br>
Here you can select to use the same username and password or to use a separate username and password. <br>
I selected to use the same for both as the daily read/write username and password will be provided to the system by the environmental variables we already created<br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/setup_5.png?raw=true" width="912" height="464">

## Wiki Name and Administrator
Here you will enter a name for your wiki as well as create the wiki system administrator account.<br>
Email addresses are optional. I did not want notifications so I left them blank <br>
I did want to set more of the options so I selected that radio button before continuing but you can also allow the system to just finalize setup with default values. <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/setup_6.png?raw=true" width="813" height="900">

## Wiki Name and Administrator
Here you will be given some look and feel options that set things like the theme and enables common extensions. <br>
I wanted this wiki to require a login for viewing as well as editing so I set the pages to Private. <br>
I did not set a license <br>
I did not set up outbound email servers <br>
I prefer the look of the Monobook theme so I set that as my default <br>
I also wanted most of the special pages, editors, parsers, media handlers, spam preventions, and other extensions <br>
**Note:** The visual Editor will generate errors on the pages if enabled. There are forums discussing fixes to the visual editor code but I did not mind keeping it disabled.
I also enabled the File upload optioon and did not alter the default locations <br>
Finally I let PHP handle the caching <br> 
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/setup_7.png?raw=true" width="1183" height="2869">

## Confirm Settings
You will be asked if you are ready to install the database tables and generate the configuration file with the options you have selected. <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/setup_8.png?raw=true" width="868" height="457">

## Installation
Here the setup will go one by one though your settings indicating if it was successful and finally it will connect to the DB and build the required tables. <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/setup_9.png?raw=true" width="875" height="537">

## Save the Configuration File
All of the settings you just entered will be written to a file called LocalSettings.php This file needs to be uploaded to the configuration file share so that the container can read when it starts up. Save this file to somewhere you will be able to find it on your local machine. We will use it in the next steps. <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/setup_10.png?raw=true" width="847" height="639">

# Next Steps
[[Modify and Upload the LocalSettings.php]]