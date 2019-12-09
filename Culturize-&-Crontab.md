BAM

<!--

# Automate Culturize with Crontab

## Apache or Nginx Webserver

## Apache webserver

### Requirements

* [GitHub account](https://github.com/join)
* [Git](https://git-scm.com/downloads)
* Access to an apache webserver
* An .htaccess file from the Culturize application (option apache)

1. Clone the git repository (where you will upload your PIDs) to the home folder on the webserver with the following command: `clone -b  https:github.com/username/htaccess`
2. Go into your local repository folder with `cd ~/$repofolder`
4. Make a connection with the remote (online) repository by typing `git fetch --force origin`
5. Create a working tree so that your files on GitHub automatically be placed in the `www`-folder of your webserver. Type `git --work-tree=/var/www/html checkout -f`
6. Create a crontab rule.
    * Open the crontab editor by executing `sudo crontab -e` in the terminal
    * Next, add this line to hourly pull the GitHub repository where your PIDs are stored: `0 */1 * * * cd $repofolder/$repofolder.git/ && /usr/bin/git fetch --force origin master:master && /usr/bin/git --work-tree=/var/www/html checkout -f && /usr/bin/git --work-tree=/var/www/html clean -fd` 
    This will pull possible changes every hour from the remote repository and put the files in `/var/www/`.
    * `Git fetch` will get download the changes from the server, `git checkout` will a apply the changes to the .htaccess files. `git clean` is optional, it's here to remove the unchecked changes


#### Pros and cons

* Only uses standard unix tool that should be available on every webserver.

* Quick and dirty, dirty being the fact the crontab keeps sending requests to github even when nothing has changed in the repo.


## Nginx webserver

### Requirements

* [GitHub account](https://github.com/join)
* [Git](https://git-scm.com/downloads)
* Access to an Nginx webserver.
* A nginx.conf file from the Culturize application. (option nginx)

1. Clone the git repository (where you will upload your PIDs) to the home folder on the webserver with the following command: `clone -b  https:github.com/username/htaccess`
2. Go into your local repository folder with `cd ~/$repofolder`
4. Make a connection with the remote (online) repository by typing `git fetch --force origin`.
5. Create a working tree so that your files on GitHub automatically be placed in the folder of your choosing. In this case the folder needs to be in `/etc/nginx`.
Type the following command `git --work-tree=/etc/nginx/culturize/ checkout -f`.

6. We need to add this location to the exsisting nginx configuration. Open the configuration of the website you want the redirect to happen from `/etc/nginx/sites-enabled/domain.conf` and add this line to in server block `include /etc/nginx/culturize/one_nginx.conf;`.

```
server {
    listen 80;
    
    server_name example.com;
    
    root /var/www/example.com;
    index index.html;
    
    include /etc/nginx/culturize/one_nginx.conf;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```

7. Create a crontab rule.
    * open the crontab editor executing `sudo crontab -e` in the terminal.
    * next, add this line to hourly pull the GitHub repository where your PIDs are stored: `0 */1 * * * cd $repofolder/$repofolder.git/ && /usr/bin/git fetch --force origin master:master && /usr/bin/git --work-tree=/etc/nginx/culturize checkout -f && /usr/bin/git --work-tree=/etc/nginx/culturize clean -fd && nginx -s reload`
     This will pull possible changes every hour from the remote repository and put the files in `/etc/nginx/culturize/`.
    * `Git fetch` will get download the changes from the server, `git checkout` will a apply the changes to the .htaccess files. `git clean` is optional, it's here to remove the unchecked changes. `&& nginx -s reload` will reload the nginx webserver, without interrupting already running services.

#### Pros and cons

* Only uses standard unix tool that should be available on every webserver.

* Quick and dirty, dirty being the fact the crontab keeps sending requests to github even when nothing has changed in the repo.

-->     