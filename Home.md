# Background
These pages will walk though how to set up a Wikipedia style (Media Wiki) page on Azure for small to medium user bases.

Media wiki the organization that maintains the underlying code for Wikipedia offers the source code to anyone who wants to use it. They also package their code into docker images so people can spin up containers with minimal set up. This project takes those images and modifies them so that they can be run stateless on Azure Container Instances instead of being run on dedicated VMs.

# Installation Types
There are two ways to set up the wiki. 
* The first uses a Container Registry inside of Azure. This will hold the modified container image and when the Container instance is created it will pull the image from your repository. This method is recommended as it allows you to maintain control of the image and does not rely on a secondary service.
* The second is to pull the image from DockerHub. Using this method means you will not need to set up a container registry or build the modified docker image yourself. 

## Installation Instructions
**[[Deploying From a Container Registry in Azure]]** <br>
**[[Deploying From an Image on DockerHub]]**