# Install

How to use ```wotcity.io``` as the application server SDK.

## Step 1: Create a new Node.js project

```
$ mkdir mywot
$ cd mywot
$ npm init
$ npm i wotcity.io --save
```

## Step 2: Create a simple WebSocket broker application

Create a new file named ```app.js``` for example and copy the following sample code:

```
var Server = require('wotcity.io').Server;
Server.WebsocketBroker.start();
```

# APIs

* [Server.WebsocketBroker](#class-serverwebsocketbroker)
* [Server.CoapBroker](#class-servercoapbroker)
* [Server.WebsocketToCoapProxy](#class-serverwebsockettocoapproxy)
* [Server.CoapToWebsocketProxy](#class-servercoaptowebsocketproxy)

## Class: Server.WebsocketBroker

To start a Websocket broker server:

```
var Server = require('wotcity.io').Server;
Server.WebsocketBroker.start();
```

### Server.WebsocketBroker.start(callback)

* ```options``` <i>&lt;Object&gt;</i> Options containing response events.
  * ```ondata``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```onstart``` <i>&lt;function&gt;</i> Callback function that notifies the success of creating the Websocket connection.

## Class: Server.CoapBroker

To start a CoAP broker server:

```
var Server = require('wotcity.io').Server;
Server.CoapBroker.start();
```

### Server.CoapBroker.start(callback)

* ```options``` <i>&lt;Object&gt;</i> Options containing response events.
  * ```ondata``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```onstart``` <i>&lt;function&gt;</i> Callback function that notifies the success of creating the Websocket connection.

## Class: Server.WebsocketToCoapProxy

To start a Websocket-to-CoAP protocol translation server:

```
var Server = require('wotcity.io').Server;
Server.WebsocketToCoapProxy.start();
```

### Server.WebsocketToCoapProxy.start(callback)

* ```options``` <i>&lt;Object&gt;</i> Options containing response events.
  * ```ondata``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```onstart``` <i>&lt;function&gt;</i> Callback function that notifies the success of creating the Websocket connection.

## Class: Server.CoapToWebsocketProxy

To start a CoAP-to-Websocket protocol translation server:

```
var Server = require('wotcity.io').Server;
Server.CoapToWebsocketProxy.start();
```

### Server.CoapToWebsocketProxy.start(callback)

* ```options``` <i>&lt;Object&gt;</i> Options containing response events.
  * ```ondata``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```onstart``` <i>&lt;function&gt;</i> Callback function that notifies the success of creating the Websocket connection.
