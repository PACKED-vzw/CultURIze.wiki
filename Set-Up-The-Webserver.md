At the time of writing, we only support Apache, with Nginx support coming in the future. There will be more options available in the future, for now the CircleCI option and Unix + Crontab method are tested and working. All of the below options have one requirement in common: you will need to enable mod_rewrite on your apache server. You can find more information [here](https://www.digitalocean.com/community/tutorials/how-to-rewrite-urls-with-mod_rewrite-for-apache-on-ubuntu-16-04).

## CircleCi

### Requirements
* Unix (Mac & Ubuntu tested)
* A CircleCI account
* Access to a [LAMP server](https://howtoubuntu.org/how-to-install-lamp-on-ubuntu) (MySQL and PHP are not mandatory for this setup)


### Setup
1. First fork and then clone the [Culturize-Back-end-CircleCi](https://github.com/PACKED-vzw/CultURIze-Back-end-CircleCI) locally: `git clone https://github.com/yourusername/CultURIze-Back-end-CircleCI`.  

![fork](https://raw.githubusercontent.com/PACKED-vzw/CultURIze/master/doc/images/forklogo.png)

2. Go to https://circleci.com/ select _Log in with GitHub_.

3. Add projects to your CircleCI account (in the left pane) and select the [Culturize-Back-end-CircleCi](https://github.com/PACKED-vzw/CultURIze-Back-end-CircleCI) repository. repository. Select Set Up Project and select _Start Building_

4. Choose _Start Building_. It will fail. Do not worry about that.

5. In the _Workflows_ screen, click the little cogwheel next to the name of the repository we just added to the workflows.

[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/cogwheelcircle.png|alt=cogwheel]]

6. We now need to create some [SSH keys](https://en.wikipedia.org/wiki/Public-key_cryptography) so  CircleCI can deploy your .htaccess-files on your webserver. Open a terminal window and copy paste the following command: `ssh-keygen -m pem -f changethisname` (change `changethisname` to a name of your choice). Do not enter a passpharse and save the files in your `.ssh` directory. On Mac and Linux this is `~/.ssh/`, on windows this should be `C:\Users\yourusername\.ssh\`. This command will create an ssh key-pair: a public and a private key. Your private key is called `changethisname`, The public key `changethisname.pub`. We will use the private key in CircleCI and the public key on the webserver. [More information about SSH Keys pairs.](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)

7. Back to CircleCI. Open the _SSH-Permissions_ tab in the left pane and click _Add SSH-key_.

[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/SSH-Permissions.png|ssh-permissions]]

Paste the content of the private key we just created (`changethisname`) in the _Private Key_ field.

[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/addsshkey.png|sshkey]]

A simple way to do this, is to open the `changethisname` file with a text editor and copy paste the complete content of the file in the _Private Key_ field. Enter the host name of the webserver in the _Hostname_ field. Finally, click _Add SSH-Key_. 

8. Scroll up in the left menu pane and select _Environment Variables_ under _Build Settings_.

[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/environmentvariables.png|envirinment variables]]

We are going to add two variables. Click _Add Variable_ and enter `SSH_HOST` under _name_. Under _value_, enter the IP-address (e.g. `172.16.254.1`) or host (e.g. `www.example.org`) of the web server.

[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/SSH_host.png|Ssh-host]]

After selecting _Add Variable_ again, the variable should be added. Next, enter the second variable with name `SSH_USER` and the name of the user that has access to the web server.

[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/environmentvariablesSSH_USER.png|SSH_USER]]

After selecting _Add variable_, both items should be added to the list. 

9. Now clone the repository in the home folder of your webserver (`cd ~ && git clone https://github.com/yourusername/CultURIze-Back-end-CircleCI`), and copy or move the `deploy.sh` script to your home folder on the server (`cd CultURIze-Back-end-CircleCI && mv .circleci/deploy.sh ~`).

10. Add the content of the `changethisname.pub` key file to the `authorized_keys` file on the web server. The simple way to do this is to open the `changethisname.pub` key with a text editor and copy paste everything in the `authorized_keys` file. On the server, use `vim` or `nano` to open the `authorized_keys` file. If you already have a key there, paste the new key after a new line (enter). 

11. You can now push the `.htaccess` files through the Culturize app to the forked Culturize-CircleCi-Backend repository on your account. The `.htaccess`-files will automatically be moved to the /var/www/ folder on the web server and so your PID's are live immediately. 
Keep in mind that you have to be the owner of the repository you are pushing to.


### Troubleshooting 
* If you run into problems where your URI's are not being served. It may be a permission issue, check this source and scroll down to [To set file permissions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-LAMP.html#To_Set_File_Permissions) for more information.
* Getting feedback about the CircleCi build status: even though CircleCi is not being used to test build software, it is still possible to use the CircleCi dashboard to get feedback when something does not work in the workflow, specifically copying files to the webserver. 
    * Click on the latest job status. 
    * At the bottom of the job detail page you will find an output of the processes that failed.

[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/circlecijob.png|alt=circlecijobstatus]]

[[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/circlecijobdetails.png|alt=circlecijobstatus]]

## Docker ([Culturize-Back-End-Docker](https://github.com/PACKED-vzw/CultURIze-Back-End-Docker)) 
## Requirements 

### Github account
https://github.com/join

### Git 
Get [git](https://git-scm.com/downloads)

### Clone this [repository](https://github.com/PACKED-vzw/CultURIze-Back-End-Docker) to your webserver


### Docker installed. 
Choose the right version for your system https://docs.docker.com/install/ 

### Docker-Compose installed 
https://docs.docker.com/compose/install/ 

### Configuration
Before starting:
Either add your user to the docker group on the system or run every next docker command in the README as sudo. To add your user to the docker group run `sudo usermod -aG docker $USER`. 

1. Fork this repository to your account.

1. Clone the repository `git clone https://github.com/username/CultURIze-Back-End-Docker` on your web-server. And enter the "Culturize-Back-End-Docker" directory.

### Nginx or Apache ?
Depending on what webserver you are running, choose the right configuration.

### Nginx

1. Remove or rename the default configuration file for Nginx `(/etc/nginx/sites-enables/default.conf)` if doing this set-up for the first time.


- `sudo rm /etc/nginx/sites-enabled/default.conf`
or

- `sudo mv /etc/nginx/sites-enabled/default.conf /etc/nginx/sites-enabled/default.conf.bak`


2. place the configuration file found in this repository (/CultURIze-Back-End-Docker/docs/nginx-conf/)  in `/etc/nginx/sites-available/` directory on your webserver. 

- `sudo mv /home/user/CultURIze-Back-End-Docker/tree/master/docs/nginx-conf/culturize.conf /etc/nginx/sites-available/`

3. Create symbolic link from /etc/nginx/sites-available to /etc/nginx/sites-enabled/ like so:

- `cd /etc/nginx/sites-enabled`
- `sudo ln -s ../sites-available/culturize.conf .`
    
4. Run the `docker-compose build` command from inside the cloned repository to create the docker containers. 

5. Start the docker containers with `docker-compose up -d`

 <!-- (configure your Apache/Nginx to redirect a webhook url to the localhost:8000 and configure all traffic which is not /github/ towards our new redirection file uploaded from github.)
-->

### Apache

1. Remove or rename the default configuration file for Apache2 `(/etc/apache2/sites-enables/000-default.conf)` 

- `sudo rm /apache2/sites-enabled/000-default.conf`
or

- `sudo mv /etc/apache2/sites-enabled/000-default.conf /etc/nginx/sites-enabled/000-default.conf.bak`

2. Place the configuration file found in this repository (/CultURIze-Back-End-Docker/docs/apache2-conf/)  in `/etc/apache2/sites-available/` directory on your webserver. 
- `sudo mv /home/user/CultURIze-Back-End-Docker/tree/master/docs/apache-conf/culturize.conf /etc/apache2/sites-available/`

3. Create symbolic link from /etc/apache2/sites-available to /etc/apache2/sites-enabled/ 

- `cd /etc/apache2/sites-enabled`
- `sudo ln -s ../sites-available/culturize.conf .`
 
4. Run the `docker-compose build` command from inside the cloned repository to create the docker containers. 

5. Start the docker containers with `docker-compose up -d`


### For Apache, enable http_proxy mod:
By running `a2enmod proxy` abd `a2enmod proxy_http` in your terminal
[More information](https://www.digitalocean.com/community/tutorials/how-to-rewrite-urls-with-mod_rewrite-for-apache-on-ubuntu-16-04)

- `sudo cp /home/user/CultURIze-Back-End-Docker/tree/master/docs/nginx-conf/culturize.conf /etc/nginx/sites-available/`

3. Create symbolic link from /etc/nginx/sites-available to /etc/nginx/sites-enabled/ like so:

- `cd /etc/nginx/sites-enabled`
- `sudo ln -s ../sites-available/culturize.conf .`
    
4. Run the `docker-compose build` command from inside the cloned repository to create the docker containers. 

5. Start the docker containers with `docker-compose up -d`

 <!-- (configure your Apache/Nginx to redirect a webhook url to the localhost:8000 and configure all traffic which is not /github/ towards our new redirection file uploaded from github.)
-->

### Apache

1. Remove or rename the default configuration file for Apache2 `(/etc/apache2/sites-enables/000-default.conf)` 

- `sudo rm /apache2/nginx/sites-enabled/000-default.conf`
or

- `sudo mv /etc/apache2/sites-enabled/000-default.conf /etc/nginx/sites-enabled/000-default.conf.bak`

2. Place the configuration file found in this repository (/CultURIze-Back-End-Docker/docs/apache2-conf/)  in `/etc/nginx/sites-available/` directory on your webserver. 
- `sudo cp /home/user/CultURIze-Back-End-Docker/tree/master/docs/nginx-conf/culturize.conf /etc/nginx/sites-available/`

3. Create symbolic link from /etc/apache2/sites-available to /etc/apache2/sites-enabled/ 

- `cd /etc/apache2/sites-enabled`
- `sudo ln -s ../sites-available/culturize.conf .`
 
4. Run the `docker-compose build` command from inside the cloned repository to create the docker containers. 

5. Start the docker containers with `docker-compose up -d`

### Note, for Apache, enable http_proxy mod:
By running `a2enmod proxy` abd `a2enmod proxy_http` in your terminal

### Configuring the Webhook

Our next step is to add our newly created webhook `http://SERVER_IP/github/` to github. 
To achieve this, go to your github project, in the project menu navigate to settings.
Then in the your settings menu, situated on the left of the screen, select webhooks
then 'add a webhook'. On this page you can fill in:
 * **payload url :** with your newly created webhook url `http://SERVER_IP/github/`
 * **content-type :** can be set to `application/json`
 * **secret :** may be left empty
 * **Which events would you like to trigger this webhook? :** set this to 'just push events'
 * Finaly make sur that the active checkbox is checked.
Once this is saved each time you will push to your repository a POST method will be
issued to your webhook with informations regarding the push event.

To check if it works you can push a change to your repository and you should notice
on the server in your repository the folder apache-htaccess getting filled with information.
<!--
8. Our last step is to configure all traffic which is not /github/ towards our new redirection file uploaded
 from github. 
 

For nginx:
You can do this by adding the following lines to the file `/etc/nginx/conf.d/culturize.conf`. This rule forwards all traffic which is not /github/ towards
port 801 of our local machine, where our apache culturize redirection rules resides.

```
server {
    listen 80;
    listen [::]:80;

    location /github/ {
            proxy_pass http://127.0.0.1:8000/;
    }

    location / {
           proxy_pass http://127.0.0.1:801/;
    }
}
```


For Apache2:
```
<VirtualHost *:80>
    ProxyPreserveHost On
    ProxyRequests Off

    ProxyPass /github/ http://127.0.0.1:8000/
    ProxyPassReverse /github/ http://127.0.0.1:8000/

    ProxyPass / http://127.0.0.1:801/
    ProxyPassReverse / http://127.0.0.1:801/
</VirtualHost>
```
-->

****
## Removing the configuration
1. Run the command `docker-compose stop` inside the repository folder of the culturize docker
2. Run the command `docker-compose rm` inside the repository folder
3. Run the command `docker-compose rmi` inside the repository folder

## Unix + git + crontab
### (Documentation under construction and prone to change)
### Requirements
It might not be the most elegant solution in the list, but it is dirt simple and it works. 

* Unix (Mac & Ubuntu tested)
* GitHub account
* Access to a [LAMP server](https://howtoubuntu.org/how-to-install-lamp-on-ubuntu) (MySQL and PHP are not mandatory for this setup)
* Access to a terminal window

1. First setup an empty repository on your GitHub account and name it htaccess. 
2. Clone it to your home folder on the web-server, but use the `-b` (bare), `clone -b  https:github.com/username/htaccess` we will set a working directory later. This is so the new files will automatically end up in the `/var/www/` directory.
3. change to your htaccess directory `cd /$HOME/htaccess.git/`
4. Followed by `git fetch --force origin`
5. `git --work-tree=/var/www/html checkout -f` 
6. Now we will set up a crontab rule to, simply put, pull changes at a specific interval. On your webserver enter `sudo crontab -e` copy and paste this command on a new line `0 */1 * * * cd htaccess/htaccess.git/ && /usr/bin/git fetch --force origin master:master && /usr/bin/git --work-tree=/var/www/html checkout -f && /usr/bin/git --work-tree=/var/www/html clean -fd` This will pull possible changes every hour from the remote repository and put the files in /var/www/. Change the timing based on your needs. Now you can set this repository as your location inside the CultURIze app, depending on the timing your URI's should be live no more than an hour later. 



