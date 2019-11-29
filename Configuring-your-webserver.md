For now we support nginx and apache webservers through automated solutions like docker and a crontab configuration.

## Docker ([Culturize-Back-End-Docker](https://github.com/PACKED-vzw/CultURIze-Back-End-Docker))

### Pros & Cons

#### Pros

* The docker configuration can be installed alongside an already running webserver and is easy to remove
* Nginx and Apache webservers supported
* From the second you push newly created or updated PIDs to your code repository, they will be live

#### Cons

* Dependant of Docker and Docker Compose
* Only works with Apache .htaccess-files

### Requirements

* [Docker](https://docs.docker.com/install/)
* [Docker-Compose](https://docs.docker.com/compose/install/)

### Configuration

Go to the README of the [CultURIze-Back-End-Docker repository](https://github.com/username/CultURIze-Back-End-Docker) for installation and configuration instructions.

## Unix + git + crontab

_(Documentation under construction and prone to change)_

### Pros & Cons

#### Pros

* Only uses standard unix tools that should be available on every webserver
* Easy setup
* Can be used with Nginx configuration files and Apache .htaccess files

#### Cons

* Quick and dirty, dirty being the fact the crontab keeps sending requests to GitHub even when nothing has changed in the repository
* No live update of the PIDs

### Requirements

* A [GitHub account](https://github.com/join)
* [Git](https://git-scm.com/downloads)
* Apache or Nginx web server

### Configuration

1. Clone the git repository (where you will upload your PIDs) to the home folder on the webserver with the following command: `clone -b  https:github.com/username/htaccess`
2. Go into your local repository folder with `cd ~/$repofolder`
3. Make a connection with the remote (online) repository by typing `git fetch --force origin`
4. Create a working tree so that your files on GitHub automatically be placed in the `www`-folder of your webserver. Type `git --work-tree=/var/www/html checkout -f`
5. Set up a crontab rule. This will at a specified interval pull the changes on GitHub into your local folder and place it on the folder of your webserver. You'll do this by creating crontab rules that will periodically be executed by the server.
    * create a crontab rule by typing `sudo crontab -e` in the terminal
    * next, add this line to hourly pull the GitHub repository where your PIDs are stored: `0 */1 * * * cd $repofolder/$repofolder.git/ && /usr/bin/git fetch --force origin master:master && /usr/bin/git --work-tree=/var/www/html checkout -f && /usr/bin/git --work-tree=/var/www/html clean -fd` This will pull possible changes every hour from the remote repository and put the files in `/var/www/`.  (to do: meer uitleg over de crontab en uitleg wat dat commando nu precies betekent, maw HOE zie je dat bovenstaande ieder uur uitgevoerd wordt? (en waarom werd niet voor het eenvoudigere @hourly, @daily, @weekly, etc. gekozen?)
