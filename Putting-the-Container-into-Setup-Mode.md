# Putting the Container into Setup Mode
Now that all of the infrastructure has been created it is time to set up the wiki itself. If you go to the URL for the Container Instance you will get an error message that the server was not able to connect to the database. This is because it is looking for tables that have not yet been created. To create these tables we can put the container into Setup Mode. To do this we need to connect to the containers terminal. This is done by going to the Azure portal and navigating to the resource page for the container instance. Then 'Settings -> Containers -> Connect'. The image provided below shows how to navigate to this. 
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/First_run_01.png?raw=true" width="916" height="705">
<br>
<br>
Looking at the directory we can see that there is a file called LocalSettings.php. We will need to delete this file by using the command
`rm LocalSettings.php`
The image below shows this process. <br>
<br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/First_run_02.png?raw=true" width="913" height="304">
<br>
<br>
Now when we go to the URL for our container we should see the MediaWiki setup page. Where we will want to follow the link at the bottom to start configuring our wiki.
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/First_run_03.png?raw=true" width="917" height="642">

# Next Steps
[[Configure the Wiki]]