# Background
These pages will walk though how to set up a Wikipedia style (Media Wiki) page on Azure for small to medium user bases.

Media wiki the organization that maintains the underlying code for Wikipedia offers the source code to anyone who wants to use it. They also package their code into docker images so people can spin up containers with minimal set up. This project takes those images and modifies them so that they can be run stateless on Azure Container Instances instead of being run on dedicated VMs.

# Installation Types
There are two ways to set up the wiki. 
* The first uses a Container Registry inside of Azure. This will hold the modified container image and when the Container instance is created it will pull the image from your repository. This method is recommended as it allows you to maintain control of the image and does not rely on a secondary service.
* The second is to pull the image from DockerHub. Using this method means you will not need to set up a container registry or build the modified docker image yourself. 

Both share many of the same steps and the main difference is that both will have slightly different requirements for creating the container instance. The image blow shows a flowchart of the installation process. <br>

<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/SetupProcess.png?raw=true" width="261" height="601">

## Deploying From a Container Registry in Azure
System Diagram: [Container Registry Based Deployment](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/Wiki_Container_Registry.png?raw=true) <br>
* [[Creating a Container Registry]] <br>
* [[Installing Docker Desktop, Building and Uploading the Custom Image]] <br>
* [[Creating the File Shares]] <br>
* [[Creating the MySQL Server]] <br>
* [[Creating the Container Instance with an Azure Container Registry Image]] <br>
* [[Putting the Container into Setup Mode]] <br>
* [[Configure the Wiki]] <br>
* [[Modify and Upload the LocalSettings.php]] <br>
* [[Restarting the Container Instance]] <br>

## Deploying From an Image on DockerHub
System Diagram: [Dockerhub Based Deployment](https://raw.githubusercontent.com/dteck/Mediawiki-Azure-CI/main/wiki_Docker_hub.png) <br>
* [[Creating the File Shares]] <br>
* [[Creating the MySQL Server]] <br>
* [[Creating the Container Instance with an Image on DockerHub]] <br>
* [[Putting the Container into Setup Mode]] <br>
* [[Configure the Wiki]] <br>
* [[Modify and Upload the LocalSettings.php]] <br>
* [[Restarting the Container Instance]] <br>