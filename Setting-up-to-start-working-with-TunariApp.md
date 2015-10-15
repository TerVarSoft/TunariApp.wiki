This document is intended to make a brief explanation of how should we start app TunariApp as a developers (it is not written for client people).  This should help any developer who needs to start working with it.


## Needed Tools to start TunariApp

* Node.js
* Mongodb
* git

## Recomended tools to work with TunariApp

* Brackets as a text editor
* SourceTree as a control version tool

## To Install

**Configure IP**
Configure IP in the next files:

* TunariApp\client\Gruntfile (hostname: '10.0.0.5')
* TunariApp\client\app\scripts\services\serverdata  (this.urlImages = "http://10.0.0.5:8000/images/")
* TunariApp\server\\app (res.setHeader ('Access-Control-Allow-Origin', 'http://10.0.0.5:9000')
* TunariApp\client\app\scripts\app (res.setHeader('Access-Control-Allow-Origin', 'http://10.0.0.5:9000')


Configure IP in the next files:

* TunariApp\client\Gruntfile
* TunariApp\client\app\scripts\services\serverdata
* TunariApp\server\\app
* TunariApp\client\app\scripts\app

**For the server**

* Start mongodb with mongod
* run npm install in TunariApp/server
* if u don't have installed command gulp run npm install gulp

You could see this image if you don't have gulp:

![ImageUrl](https://cloud.githubusercontent.com/assets/15057984/10502689/94d86a76-72bc-11e5-9607-0d8d1b32cefb.jpg)
* run gulp in TuariApp/server

Note1: If gulp is not installed run npm install -g gulp

Note2: It is posible to see this message:  ![captura de pantalla 2015-10-11 07 57 12](https://cloud.githubusercontent.com/assets/12484932/10416694/c90863fe-6fed-11e5-892a-9c23019c4c8a.png)

To fix this go to this file: TunariApp\server\node_modules\monk\node_modules\mongodb\node_modules\bson\ext\index.js, and change all the lines: bson = require('../build/Release/bson');  for bson = require('../browser_build/bson'); fix the problem. 

**For the client**

* run npm install in TunariApp/client
* run bower install in TunariApp/client

Note1: If bower is not installed run npm install -g bower

Note2: Currently it is necessary to run bower install angular-animate in TunariApp/client after this steps. @alejandrocc will be fixing this.