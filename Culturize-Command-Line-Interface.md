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
  csv                   CSV file to parse

optional arguments:
  -h, --help            show this help message and exit
  -t {apache,nginx}, --target {apache,nginx}
                        target web server
  -d DEST, --dest DEST  destination directory + filename and extension
```