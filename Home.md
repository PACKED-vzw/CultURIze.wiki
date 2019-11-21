![CulturizeLogo](https://github.com/PACKED-vzw/CultURIze/blob/master/static/assets/logo-culturize-klein.png)

## What is cultURIze

A way to help collection administrators [persistently identify collection items on the web](About-CultURIze.md).

## Who needs CultURIze

[Registrars, curators and managers](CultURIze-Audience.md) of small or medium cultural heritage collections.

## How does it work

CultURIze is a [four-step process](CultURIze-Idea.md) to create a persistent URI for a collection item:

1. record the persistent URI and the corresponding webresource in a spreadsheet,
2. turn the spreadsheet into a server configuration file with the help of the cultURIze app,
3. upload the file to a code sharing repository (for example your own Github repository),
4. connect your webserver to the GitHub repository to periodically activate the persistent URL's.

Depending on the IT-resources available, collection administrators may choose to execute the full process themselves or hire an external expert to cover one or more steps.

## Where do I start?

After [downloading and installing CultURIze](App-Installation-Instructions.md), setting up and running a workflow takes six steps:

1. Define the domain and numbering [scheme](Define-a-Persistent-URI-Scheme.md) for your persistent URIs.
2. Record the persistent URIs in a [spreadsheet](Create-a-Spreadsheet.md).
3. Set up a [code repository](Set-Up-a-Code-Repository.md).
4. Use CultURIze to turn your spreadsheet into a [server configuration file](Tutorial-for-using-CultURIze.md) and push it to your code repository.
5. Configure a [webserver](Configuring-your-webserver.md) so that it will automatically create and update the URLs on the webserver.

Repeat steps 2 and 4 every time you add a persistent URI or change the URL of a webresource.
