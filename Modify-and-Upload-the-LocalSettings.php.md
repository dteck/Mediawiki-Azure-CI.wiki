The LocalSetting.php is configuration file that can be opened with any text editor like notepad and modified. <br>
The reason we want to make modifications is that typically the system stores sensitive information like the database user name and password in this file. <br>
We will be providing these to the system as environmental variables for more security, but we do need to tell this file to grab those values from the system environment <br>
<br>
Since this file uses PHP syntax we can use the command `getenv('[Enviromental Variable Name]');` to pull these values in. <br>

## $wgServer 
This is the URL that the system uses to redirect requests. It defaults to Localhost. We want it to use the FQDN environmental Variable we created. So we will look for the following lines. <br>
> `## The protocol and server name to use in fully-qualified URLs` <br>
> `$wgServer = "localhost";` <br>

We will then update them to this <br>
> `## The protocol and server name to use in fully-qualified URLs` <br>
> `$wgServer = getenv('FQDN');` <br>

## $wgLogos
This is file location for our wiki logo. This should be a 135x135pixel PNG that will appear in the upper left corner of every page. <br>
We want this to point to "$wgResourceBasePath/wiki.png" because this is where we have linked our logo image in our configuration file share. <br>
Look for the following lines <br>
> `## The URL paths to the logo.  Make sure you change this from the default,` <br>
> `## or else you'll overwrite your logo when you upgrade!` <br>
> `$wgLogos = [ '1x' => "$wgResourceBasePath/resources/assets/wiki.png" ];` <br>

We will then update them to this <br>
> `## The URL paths to the logo.  Make sure you change this from the default,` <br>
> `## or else you'll overwrite your logo when you upgrade!` <br>
> `$wgLogos = [ '1x' => "$wgResourceBasePath/wiki.png" ];` <br>

## $wgDBserver, $wgDBuser, $wgDBpassword
This is the URL that the system uses to access the database. It will contain the URL you provided during setup. We want it to use the FQDN environmental Variable we created. So we will look for the following lines. <br>
> `## Database settings` <br>
> `$wgDBtype = "mysql";` <br>
> `$wgDBserver = "[Your Databse].mysql.database.azure.com";` <br>
> `$wgDBname = "my_wiki";` <br>
> `$wgDBuser = "DBadminUser";` <br>
> `$wgDBpassword = "yourpassword";` <br>

We will then update them to this <br>
> `## Database settings` <br>
> `$wgDBtype = "mysql";` <br>
> `$wgDBserver = getenv('DBHOST');` <br>
> `$wgDBname = "my_wiki";` <br>
> `$wgDBuser = getenv('DBUSER');` <br>
> `$wgDBpassword = getenv('DBPASS');` <br>

## $wgRateLimits 
This last modification is optional. It changes the number of pages that can be edited in a 60 second period. The system has an antispam default of 9 page edits per minute for users. I intend to run bots on the wiki to do updates for hundreds of pages. So adding this code changes that limit of 9 to 9000. <br>
**Note** $wgRateLimits is not already in the file and will be a completely new addition. <br>
> `$wgRateLimits = [` <br>
> `        // Page edits` <br>
> `        'edit' => [` <br>
> `                'ip' => [ 9000, 60 ],` <br>
> `                'newbie' => [ 9000, 60 ],` <br>
> `                'user' => [ 9000, 60 ],` <br>
> `        ]];` <br>

# Uploading the modified LocalSettings.php and wiki.png
The container will look for the LocalSettings.php and wiki.png files in the Configuration file share. So we will need to go to the Azure portal page for that resource and upload these files. <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/localsetting_upload.png?raw=true" width="856" height="347">

# Next Steps
[[Restarting the Container Instance]]