The CultURIze workflow has usually 4 different components:

1. A CSV-file in which links between the PIDs and the URLs are defined.
2. The CultURIze desktop tool converts the CSV-file into a server configuration file (`.htaccess`) and interacts with
GitHub.
3. A GitHub repository that stores the configuration files
4. An Apache server that gets the configuration files periodically from the GitHub repository and executes the redirections.

The control of each of these components is independent from the configuration files. This makes it possible to outsource any component to different organizations.

## 1. CSV-file
In the CSV-file users maintain the link between PID’s and URL’s, this creates the possibility of linking data to a persistent URI that will be activated by the tool. The columns of the CSV file should look like this:

* PID
* Document type (optional)
* URL
* Enabled (optional)

More columns can be added but will be ignored by the culturize application. The CSV-file will mostly beedited by personnel of the museum itself, they can use a trusted excel-environment to modify the CSV-file and this way keep the links to which the persistent URI’s redirect up to date.

## 2. Culturize tool

The culturize tool is a desktop application that will be used to convert the previously mentioned CSV
files to htaccess files. (This type of file is used to give instruction to an apache server to execute
redirections.) The tool also handles communication with the GitHub API, making the UI/UX nice and intuitive. The tool will probably be used by museum personnel but could also be used by only one
maintainer an organization, it’s up to the users to choose their workflow. A more detailed and technical
explanation of the tool can be found in the flow.pdf file.

## 3. GitHub repository

The GitHub repository is used to store the .htaccess files used for the redirections. The repository should be maintained by a person with knowledge of git and the git workflow. His/her task would mainly be revising and accepting pull requests of new/updated htaccess files into the repository. This component will probably be outsourced by museums who don’t have people with these skills in their ranks. It is easyto centralize this part for multiple museums. It is however also possible for a museum to maintain their own repository if they wish to.

## 4. Redirection server

The server will handle redirection of the persistent URI’s to their respective URL’s. Culturize uses
.htaccess files. This means an apache server is required. The server watches a GitHub repository using a
continuous integration service (for example CircleCI https://circleci.com/docs/2.0/). This way the server detects incoming changes to repository, pulls and immediately deploys the changes. Provision and
maintenance of a server will mostly be outsourced by museums who don’t have the required
equipment/people. Again, it is also possible for a museum to host the server themselves.