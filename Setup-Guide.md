This page briefly explains how to setup and start annotating.

# Prerequisites
1. [NodeJS](https://nodejs.org/en/)
1. [AngularJS](https://angular.io/guide/quickstart)
1. [Python 3.5](https://www.python.org/)

# Web App
Two apps, namely the web app and the web service need to be running. After cloning this repository to your local drive, change your directory to "app" folder containing angular 5 site and issue the following commands which will download the required dependencies and build the angular app in a sub folder called "dist"

`npm install`
`ng build`

To serve files through the "dist" folder you can use any web server, if you are on *nix a box then apache or nginx or if you're on windows then [mongoose](https://github.com/cesanta/mongoose) or any other of your choice. Web app is ready for action!

# Web service
Install the following packages and issue the command **python3 imanno.py** to run the service. Before running, you have to configure the location of database in **imanno.yaml** configuration file. The sqlite database file can be found inside the **"repository root/db"** folder.

Set **"rawimgs"** and **"refimgs"** to point to the folder containing files that have to be annotated, set **"createIfAbsent"** to True to let the script insert new entries for files that are absent in the database.

```
basicauthdecorator:
  flask
  functools
ed:
  argparse
  cryptography.fernet
  io
  logging
  traceback
imanno:
  PIL.Image
  base64
  ed
  flask
  flask_compress
  flask_cors
  io
  json
  logging
  logging.handlers
  netifaces
  os
  paho.mqtt.client
  pprint
  psutil
  random
  skimage.io
  socket
  sqlite3
  sys
  threading
  time
  traceback
  yaml
```