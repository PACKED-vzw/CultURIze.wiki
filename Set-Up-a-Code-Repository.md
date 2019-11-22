(coming soon)
## Using Github as a CultURIze code repository

Although using other code repositories like BitBucket is possible we will use GitHub in our examples.

You will need to create an account at Github.com. You can do so [here](https://github.com/join)

Now you can follow the instructions:
1. Create a new GitHub repo where users will be able to make Pull Requests
   This is simple as the repo does not require any boilerplate. Just create a new GitHub repo. If you want your repo to be the default one for the users of your fork, you can go in the `culturize.conf.ts` file and locate the `repo` variable in `PublishFormDefaults`. Copy-paste the link to your repo between the quotes and now your repo should be the default one that the users will see when opening the app.

2. Setup continuous integration between your repo and a server
   You'll probably want to have the changes live as soon as possible once the server is updated. For that, you can setup CI solution such as [CircleCI](https://circleci.com/docs/2.0/) or Unix and `crontab`. **Also:** Don't forget [to allow mod_rewrite on your Apache server!](https://www.digitalocean.com/community/tutorials/how-to-rewrite-urls-with-mod_rewrite-for-apache-on-ubuntu-16-04). Follow the instructions as in [Set Up a Webserver](./Set-Up-The-Webserver.md)

## Using Circle CI to automate updating a .htaccess file

![settings organisation GitHub page](images/org_settings.png)
