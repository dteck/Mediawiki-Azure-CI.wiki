# System Diagram
This image shows a diagram of the Azure resources needed to run a wiki page where the container image is pulled from a container registry inside of Azure. As well as some of the additional steps required to complete the setup.
<br>
<center>
<a href='https://github.com/dteck/Mediawiki-Azure-CI/blob/main/Wiki_Container_Registry.png?raw=true'>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/Wiki_Container_Registry.png?raw=true" width="400" height="500"></a>
</center>
<br>

# Creating a Container Registry
To store our image we will need to create a Container Registry in Azure. this can be down though the Azure Portal or by using a Deployment Template. Deployment templates are made available in this repository to help anyone who is less familiar with Azure set up the required resources.
<br>
[Container Registry ARM Template](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/ARM%20Deployment%20Scripts/Container_Registry.json)
<br>