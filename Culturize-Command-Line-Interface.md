# CultURIze Command line interface

## Requirements: 
* [Python3](https://realpython.com/installing-python/)

### Prerequisits
* Clone the [Culturize repo](https://github.com/PACKED-vzw/CultURIze) 


### Usage

```
usage: culturize.py [-h] -t {apache,nginx} [-d DEST] csv

Convert csv uri files to webserver redirect rules

positional arguments:
  csv                   Path to CSV file to parse

optional arguments:
  -h, --help            show this help message and exit
  -t {apache,nginx}, --target {apache,nginx}
                        target web server
  -d DEST, --dest DEST  destination directory + filename and extension
```
#### Examples

Converting a CultURIze-demo.csv file to an nginx redirect configuration file called "nginx_redirect.conf".

`python culturize.py -t nginx -d /home/lode/Desktop/pythoncript/demo.conf /home/lode/Documents/ize/cultURIze-Demo.csv` 

Converting a CultURIze-demo.csv file to an apache redirect configuration file called "demo.htaccess".

`python culturize.py -t apache -d /home/lode/Desktop/pythoncript/apache /home/lode/Documents/Culturize/cultURIze-Demo.csv`

Supplying no destination will write a redirect file to the current folder according to the webserver type selected.

`python culturize.py -t nginx /home/lode/Documents/Culturize/cultURIze-Demo.csv` 