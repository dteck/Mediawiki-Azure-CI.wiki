# Creating the Container Instance with an Azure Container Registry Image
We now have our custom image in our registry, we have our files hares set up, and we have our database ready to use. Its now time to set up the container instance that will run our frontend user interface and connect to all of the services we created. <br>
An ARM deployment template is made available to simplify the process [Container Instance ARM Template - Azure Registry](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/ARM%20Deployment%20Scripts/Container-Instance-Registry.json) <br>
For a walkthrough on how to use deployment template see this page: [[Using Deployment Templates]] <br><br>

The template will ask you to fill in the following information. Most of which has been created in the prior steps.

* **Container-Registry** <br>
This is the name of your Container Registry: It should be in the form of "[Your Registry].azurecr.io"

* **CR-Repository** <br>
This the name of your Container Registry repository or 'image' name.

* **Image-tag** <br>
This should be the tag name you used for your custom image.

* **Container-Registry-Username** <br>
This is the Username used to access the container registry. See the 'container registry Settings -> Access Keys' menu in the portal

* **Container-Registry-password** <br>
This is the Azure generated Password used to access the container registry. See the 'container registry Settings -> Access Keys' menu in the portal

* **Instance-name** <br>
This should be the name you use to identify the container instance. It has to be unique in your resource group.

* **DBHOST** : _stored as Environmental Variable_ <br>
This shoudl be the URL for accessing the database: It should be in the form of "[DB Resource Name].mysql.database.azure.com"

* **DBUSER** : _stored as Secure Environmental Variable_ <br>
This is the User account for logging into the database.

* **DBPASS** : _stored as Secure Environmental Variable_ <br>
This is the Password for accessing the database.

* **CPUs** <br>
This sets how many CPUs you want attached to the container. The template defaults to 1.

* **RAM-GB** <br> 
This sets how much ram is allocated to your container in gigabytes. The template defaults to 1.5GB

* **storageAccount** <br>
this should be the name of your storage account where you have the file shares set up.

* **storageAccountKey** <br>
This should be the Storage Account Key for accessing your fileshares. See the 'storage account -> Security + networking -> Access keys' in the portal

* **Configuration-Fileshare-Name** <br>
This is the name of the Fileshare inside of your storage account created to hold your configuration files

* **Images-Fileshare-Name** <br>
This is the name of the Fileshare inside of your storage account created to save your images

* **NOTE:** The template will set certain features that are not exposed as parameters.<br>
"restartPolicy" will be set to restart on failure <br>
"port" The port the container expects traffic on is set to 80 <br>
"osType" This is set to linux <br>
"sku" This is set to Standard <br>

## Use of Environmental Variables
There are four values that are stored as environmental Variables in the Container Instance. <br>
**FQDN**: This is the URL that points to the container. It is used by mediawiki to handle redirects and is typically part of the LocalSettings.php file. <br>
**BDHOST**: This is the URL that points to the database that will store the wiki pages. It is also typically part of the LocalSettings.php file. <br>
**DBUSER**: This is the username that mediawiki will use to access the Database. It is typically part of the LocalSettings.php file. <br>
**DBPASS**: This is the password that mediawiki will use to access the database. It is typically part of the LocalSettings.php file. <br> 
<br>
By adding these values as environmental variables we can have the system know the values without storing them in the image or the configuration file. This allows us to reuse the image and configurations for multiple wikis. While also sanitizing the image and configuration files so that if they leak then no secrets are lost. Additionally the DBUSER and DBPASS are stored as "SecureValues" meaning they will not be displayed in the azure portal information pages about the Container Instance. The Azure administrator will have to go to the database resource to access those details.

# Next Steps
[[Setting up the Wiki]]