# Installing Docker Desktop, Building and Uploading the Custom Image
For instructions on installing Docker Desktop please see the [Docker Documentation](https://docs.docker.com/desktop/windows/install/) <br>
## Creating the custom Image
To create the modified docker image you can download the [Dockerfile](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/Dockerfile) and [Image-mods.sh](https://github.com/dteck/Mediawiki-Azure-CI/blob/main/Image-mods.sh) from this repository. <br>
With these two files in the same directory you can use the Docker engine to build the image by entering the following command. <br>
`docker build -t [Container Registry Login server]/[Name for your Repository inside of the Container Registry]:[Image tag]` <br>
* The Container Registry login server will be the name of the container registry you created appended with '.azurecr.io'
* The Repository name will be a folder inside of your container registry that is created when you upload your image
* The Image tag will allow you to manage versions of your image by keeping them in the same repository but separated by tag.

An example of this using the container registry above would be <br>
`docker build -t mediawikizavxnl4itgn2k.azurecr.io/stateless:1.37` <br>
This will cause the docker engine to create a new image called mediawikizavxnl4itgn2k.azurecr.io/stateless with an image tag of 1.37 <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/Docker_desktop_image_creation.png?raw=true" width="900" height="238">
## Uploading the custom Image
To upload the image to your Container Registry you need to log into your Registry with Docker. To do this you can use the command <br>
`docker login  [Container Registry Login server].azurecr.io` <br>
and follow the prompts for your password. <br>
The password is available in the Azure portal from your 'Container Registry -> Access Keys' settings page. <br>
<br>
Once you are logged in you can push your image up to your container registry with the following command <br>
`docker push [Container Registry Login server]/[Name for your Repository inside of the Container Registry]:[Image tag]` <br>
This will create a repository with the name you specified when building your image, and it will create a tag inside of that repository with the image you upload. <br>
<img src="https://github.com/dteck/Mediawiki-Azure-CI/blob/main/github_wiki_images/CR_Repo.png?raw=true">

# Next Steps
[[Creating the File Shares]]