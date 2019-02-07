## Introduction
Culturize is a tool for museum administrators to gather and share information about
their collection in a sustainable way. With Culturize, museum administrators can identify
each piece of their collection on the web. This way they can share information about
objects with their community. This tool is useful for administrators of small or medium
heritage collections.

## Step by step tutorial
With our desktop application you have control over the entire work-chain. Control does not
mean you have to do everything yourself ! You can decide to outsource any step of the
process if you prefer to delegate. Here is a step by step guide on how to use the ‘culturize’
tool and more infomation about each of the 4 steps component.

### Stap 1: Install the program
Install the program on your computer and open it. You should now see the login screen. 

### Step 2: Login
If you already have a GitHub account, click on _Sign-in_ to login and continue, else, click on
_Create one!_ to create one (this will open a link in your browser). Fill in your credentials.

### Step 3: Upload CSV-files

If you logged in succesfully, you can use the main menu. The purpose of this menu is uploading the CSV-files that will be converted to htaccess-files. 

#### Minimal configurations

Fill out the required fields:

##### 1. CSV file path

This is the path to the CSV-format file (= excel/spreadsheet file) that should be converted.

##### 2. Subdirectory

This is the directory on the GitHub repository to which the htaccess-files will be pushed. A default value for this subdirectory can be configured in the configuration file of the program. We highly recommend configuring a default path, at least to the level of each museum. Also, writing a new htaccess-file to a subdirectory will override an older htaccess- file if present. This means that selecting an appropriate subdirectory is very important.

The subdirectory appears in the persistent URI like this: `http://domainnameofserver/subdirectory/documenttype/PID`

You can also create a sub-subdirectory. It appears in the persistent URI like this: `http://domainnameofserver/subdirectory/subsubdirectory/documenttype/PID`

Notation rules for a subdirectory:
* use normal language
* no spaces are allowed
* use a "/" between your subdirectory and your sub-subdirectory (example: "museum/event")
* do not use "/" at the end

##### 3. Push the changes to

This is the URL of the GitHub repository to which the htaccess-files should be pushed, e.g. `https://github.com/PACKED-vzw/CultURIze`

#### Advanced configurations (optionally)

If you are familiar with GitHub you can use advanced options, e.g. for testing purposes. You can access the advanced options by pushing the `+`-button.

### Step 4: Publish

Once you click `publish`, the upload process will start. A box will appear at the bottom describing what’s happening. When your htaccess file is published, a message will tell you how many records were uploaded. If an error occurs, an error message will be shown in stead. 