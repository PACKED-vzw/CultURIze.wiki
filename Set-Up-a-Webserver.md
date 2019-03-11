### (under construction)
### Setting up a webserver to server the URLs in your htaccess files
At the time of writing we support Apache only with Nginx support coming in the future.
There will be more options available in the future. 


#### Circle Ci

Requirements:

* CircleCi account
* SSH Keypair
* CircleCi configuration and deploy script*
* Access to Apache2 Webserver (Ubuntu)

##### CircleCi setup
1. clone the [Culturize-Back-end-CircleCi](https://github.com/PACKED-vzw/CultURIze-Back-end-CircleCI) locally

2. Go to https://circleci.com/ select "Log in with GitHub" 

3. Add projects (in the left pane) and select the [Culturize-Back-end-CircleCi](https://github.com/PACKED-vzw/CultURIze-Back-end-CircleCI) repository. Select "Set Up Project" and select "Start Building" 

4. Choose "Start Building", it will fail, do not worry about that. First...step 5

5. In the "Workflows" screen click the cogwheel [[https://github.com/PACKED-vzw/CultURIze/blob/master/doc/images/cogwheelcircle.png|alt=cogwheel]] next to the name of the repository 

6. Select SSH permissions. Leave the website and open a new terminal window copy paste the following:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `ssh-keygen -m pem -f changethisintosomethingrelevant`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This will create an ssh keypair, a private key called to use in &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; CircleCi"changethisintosomethingrelevant" and a public key "changethisintosomethingrelevant.pub" to place into the server later.

7.

*The configuration files are available in [Culturize-Back-end-CircleCi](https://github.com/PACKED-vzw/CultURIze-Back-end-CircleCI) repository.

#### Docker 

#### Unix + git + crontab

It might not be the most elegant solution in the list, but it is dirt simple and works.



<details><summary>junk</summary>
(coming soon...)
* Using Apache as a CultURIze Web Server
<br/>** Apache 2
<br/>** Ubuntu
* Using Nginx as a CultURIze web Server