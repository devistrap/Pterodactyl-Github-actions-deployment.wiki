# Welcome to the setup guide

Here i'll shortly explain how you can setup this pipeline.

## Step 1
In your git repo make a .github folder with a workflows folder inside of it. In the workflows folder put the `SSH-deployment.yml` file.

## Step 2
In your git repo navigate to Settings -> Security -> Secrets and variables -> Actions. 
For the following 4 variables make a repository secret:
* SERVER_HOST _The ip of the server where the pterodactyl instance is located_
* SERVER_USERNAME _The username used to logged in to server using ssh_
* SERVER_SSH_KEY _The private key used to logged in to the server using ssh_
* SERVER_PORT _The port of where ssh is running on, default is 22_

## Step 3
Since github runners are remote make sure the ssh server is accesible from anywhere. They've said they're self that they change from time to time. After adding the repository secrets commit the changes you've made and push to the remote. Then go to your github repo on github.com and navigate to actions and check if it works! You should see a new action being created with as name the commit name, after some time it should show a checkmark resulting in a succes :)

If things don't work you can make an issue and i will try to help you! If you have suggestions also make an issue or MR and i will review it as quickly as possible. 
