# This page will walk though how to use deployment templates in Azure
## 01 - Creating a Resource
To use a deployment template you need to go to "Create Resource"

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_01_Create_Resource.png?raw=true)

## 02 - Search for 'Template Deployment'
On the resources creation page there is a search bar to find the resource you want to create. Enter the terms 'Template Deployment' and the first result should be the template deployment with custom templates resource.

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_02_Search_template_deployment.png?raw=true)

## 03 - Pin to Dashboard and Create new Template
On the Template resource page you will see a small pin icon. Selecting this will pin the custom deployment template resource page to your Azure Dashboard. This means you will not need to search for this page in the Create Resource section and can simply go to your dashboard to select it. 
From this page you will want to select 'Create'

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_03_Pin_Create.png?raw=true)

## 04 - Build Template
On this page you will be given the option to select some common deployment templates or to create your own. You will want to select "Build your own Template in the Editor"

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_04_Build_Template.png?raw=true)

## 05 - Load File
The editor will give you the option to upload a file. This is where the Deployment templates provided in this repository will be useful.

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_05_Upload_File.png?raw=true)

## 06 - Select a Template File from your Computer
Go to the [ARM Deployment Templates](https://github.com/dteck/Mediawiki-Azure-CI/tree/main/ARM%20Deployment%20Scripts) folder in this repository and download the template that you want to use. Then select that file to upload in the editor

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_06_Select_File.png?raw=true)

## 07 - Save the Template
You will now be able to see the template in the editor. You will see that all of the information that needs to be provided by you when setting up your resource has been turned into a parameter that you will be asked to fill in during the following steps. You can also see a list of the resources that this template will create. When you are satisfied with this you can press the 'Save' button to move on to the next step.

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_07_Save_Template.png?raw=true)

## 08 - Fill in Parameter Details
On this page you will be asked to select a Resource group to deploy to. If you have not already created a resource group specifically for the wiki please hit "Create New' and follow those steps. Having a Resource Group that only holds the wiki infrastructure will be helpful in administering and monitoring your resources. 
You will also be asked to fill in details for any of the items that were parameterized in the template. In this case there is a request to select a Region. For all of the provided templates the region will autofill with the region of the Resource Group selected and so you will not need to change this. However in this example the Container Registry Name and SKU must be filled in. Default value are often provided in the templates but there may often be requirements on resource names that they be Unique. If they are not then the deployment will fail. Once you fill in the required details select 'Review+Create' and this will send your template to be validated one last time before deployment.

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_08_Set_Parameters.png?raw=true)

## 09 - Validation
Once you have filled in your parameters Azure will check to make sure nothing you entered violated any of its rules. It checks things like name length, name specifications (ex, no upper case, only alphanumeric, etc), as well as making sure all require fields have information provided. If it does not detect any problems it will tell you that the validation has Passed and allow you to attempt to 'Create' your resource. If there is an issue it will tell you it failed validation and show you a small error message with the issue it ran into.

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_09_Validate.png?raw=true)

## 10 - Deployment
When you hit create Azure will take your template and the parameters you provided and attempt to deploy your resource. This can take several minutes and will not provide any feedback during its attempt. You will only be notified if the Deployment completed successfully or if it failed. When it fails it will again show you a small error message indicating the error it ran into. And when it completes successfully you will be told that your deployment is complete and be given a link to the resource in the Azure Portal.

![](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Templates_10_Deployment_Complete.png?raw=true)

## 11 - Deploying more Resources
Simply follow these steps again and select a different template to upload to the editor. Also remember that if you pinned the deployment resource page to your dashboard you can go to your dashboard and skip searching for the resource in the creation page.