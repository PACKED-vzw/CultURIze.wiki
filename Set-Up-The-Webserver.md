### Setting up a webserver to serve the URLs in your .htaccess files
At the time of writing we support Apache only with Nginx support coming in the future.
There will be more options available in the future, for now the CircleCi option and Unix + Crontab method is tested and working. 


#### Circle Ci

Requirements:
* Unix (Mac & Ubuntu tested)
* CircleCi account
* SSH Keypair
* CircleCi configuration and deploy script, [which are available here.](https://github.com/PACKED-vzw/CultURIze-Back-end-CircleCI)
* Access to a [LAMP server](https://howtoubuntu.org/how-to-install-lamp-on-ubuntu) (mysql and php are not mandatory for this setup) 

#### CircleCi setup
1. Fork [[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/Selectie_014.png]] and clone the [Culturize-Back-end-CircleCi](https://github.com/PACKED-vzw/CultURIze-Back-end-CircleCI) locally. `git clone https://github.com/PACKED-vzw/CultURIze-Back-end-CircleCI`

2. Go to https://circleci.com/ select "Log in with GitHub" 

3. Add projects (in the left pane) and select the [Culturize-Back-end-CircleCi](https://github.com/PACKED-vzw/CultURIze-Back-end-CircleCI) repository. Select "Set Up Project" and select "Start Building" 

4. Choose "Start Building", it will fail, do not worry about that.

5. In the "Workflows" screen click the little cogwheel [[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/cogwheelcircle.png|alt=cogwheel]] next to the name of the repository we just added to the workflows.

6. Select "SSH permissions" in the left pane. On your computer, open a new terminal window and copy paste the following command:
`ssh-keygen -m pem -f changethisname` 
This will create an ssh key-pair, a private key called "changethisname" to use in  CircleCi and a public key "changethisname.pub" to place on the web-server later. Save them in the .ssh directory in your user folder. On mac and linux this is `/home/yourusername/.ssh/` on windows this should be `C:\Users\yourusername\.ssh\` [More information about SSH Keys pairs.](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)

7. Back to CircleCi, with the "SSH-Permission" open, click "Add SSH-key". And paste the content of the "changethisname" key we just created, in the "Private Key" field. Enter the host name of the web-server in the "Hostname" field. Finally, click "Add SSH-Key". 

8. Scroll up in the left menu pane, find and select "Environment Variables" under "Build Settings". We are going to add two variables to the build project. 
Click "Add Variable" and under "name" enter `$SSH_HOST` under "Value" enter the IP address of the web-server. 
Select "Add Variable" again and it should be added. We need to add a second "Environment variable", click "Add Variable" and under name put `$SSH_USER` and under value enter the username that has access to the web-server. Select "Add variable" for the last time, now both should be added to the list. 

9. Now clone the repository on the web-server, and copy or move the deploy.sh script to your home folder on the server. 

10. Add the content of the "changethisname.pub" key file to the authorized_keys file on the web-server. 
The simple way to do this is to open the "changethisname.pub" key with text-editor copy everything and paste it in the authorized_keys file open in vim or nano on the server, if you already have a key there, paste the new key after a new line (enter). 

11. You can now push the htaccess files through the Culturize app to the forked Culturize-CircleCi-Backend repository on your account and the URI's will automatically be moved to the /var/www/ folder on the web-server and be live immediately.


#### Troubleshooting 
* If you run into problems where your uri's are not being served. It may be a permissions issue, check this source and scroll down to [To set file permissions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html#To_Set_File_Permissions) for more information.
* Getting feedback about the CircleCi build status:
Even though CircleCi is not being used to test build software, it is still possible to use the CircleCi dashboard to get feedback when something does not work in the workflow, specifically copying files to the webserver. 

 Click on the latest job status.


[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/circlecijob.png|alt=circlecijobstatus]]

 At the bottom of the job detail page you will find an output of the processes that failed.




[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/circlecijobdetails.png|alt=circlecijobstatus]]



#### Docker ([under construction](https://github.com/PACKED-vzw/CultURIze-Back-End-Docker)) 

#### Unix + git + crontab

It might not be the most elegant solution in the list, but it is dirt simple and works.



<details><summary>junk</summary>
(coming soon...)
* Using Apache as a CultURIze Web Server
<br/>** Apache 2
<br/>** Ubuntu
* Using Nginx as a CultURIze web Server