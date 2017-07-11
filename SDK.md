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

### WebsocketBroker.start(options)

* ```options``` <i>&lt;Object&gt;</i> Options containing response events.
  * ```ondata``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```onstart``` <i>&lt;function&gt;</i> Callback function that notifies the success of creating the Websocket connection.

Example:

```
var Server = require('wotcity.io').Server;

var ondata = function(payload) {
	var obj = JSON.parse(payload.data);
	var paths = payload.pathname.split('/');
	var deviceId = paths[2];

	console.log('[', deviceId, ']', payload.data);
};

var onstart = function(payload) {
}

Server.WebsocketBroker.start({
	onstart: onstart,
	ondata: ondata
});
```

## Class: Server.CoapBroker

To start a CoAP broker server:

```
var Server = require('wotcity.io').Server;
Server.CoapBroker.start();
```

### CoapBroker.start(options)

* ```options``` <i>&lt;Object&gt;</i> Options containing response events.
  * ```ondata``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```onstart``` <i>&lt;function&gt;</i> Callback function that notifies the success of creating the Websocket connection.

Example:

```
var Server = require('wotcity.io').Server;

var ondata = function(payload) {
	var obj = JSON.parse(payload.data);
	var paths = payload.pathname.split('/');
	var deviceId = paths[2];

	console.log('[', deviceId, ']', payload.data);
};

var onstart = function(payload) {
}

Server.CoapBroker.start({
	onstart: onstart,
	ondata: ondata
});
```

## Class: Server.WebsocketToCoapProxy

To start a Websocket-to-CoAP protocol translation server:

```
var Server = require('wotcity.io').Server;
Server.WebsocketToCoapProxy.start();
```

### WebsocketToCoapProxy.start(options)

* ```options``` <i>&lt;Object&gt;</i> Options containing response events.
  * ```ondata``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```onstart``` <i>&lt;function&gt;</i> Callback function that notifies the success of creating the Websocket connection.

Example:

```
var Server = require('wotcity.io').Server;

var ondata = function(payload) {
	var obj = JSON.parse(payload.data);
	var paths = payload.pathname.split('/');
	var deviceId = paths[2];

	console.log('[', deviceId, ']', payload.data);
};

var onstart = function(payload) {
}

Server.WebsocketToCoapProxy.start({
	onstart: onstart,
	ondata: ondata
});
```

## Class: Server.CoapToWebsocketProxy

To start a CoAP-to-Websocket protocol translation server:

```
var Server = require('wotcity.io').Server;
Server.CoapToWebsocketProxy.start();
```

### CoapToWebsocketProxy.start(options)

* ```options``` <i>&lt;Object&gt;</i> Options containing response events.
  * ```ondata``` <i>&lt;Function&gt;</i> Callback function that receives client data
  * ```onstart``` <i>&lt;function&gt;</i> Callback function that notifies the success of creating the Websocket connection.

Example:

```
var Server = require('wotcity.io').Server;

var ondata = function(payload) {
	var obj = JSON.parse(payload.data);
	var paths = payload.pathname.split('/');
	var deviceId = paths[2];

	console.log('[', deviceId, ']', payload.data);
};

var onstart = function(payload) {
}

Server.CoapToWebsocketProxy.start({
	onstart: onstart,
	ondata: ondata
});
```

## REST APIs

How to use the server REST APIs:

* [WebSocketBroker](https://github.com/wotcity/wotcity-wot-framework/blob/master/docs/WebSocketBroker.md#usage)
* [CoapBroker](https://github.com/wotcity/wotcity-wot-framework/blob/master/docs/CoapBroker.md#usage)
* [WebsocketToCoapProxy](https://github.com/wotcity/wotcity-wot-framework/blob/master/docs/WebsocketToCoapProxy.md#usage)
* [CoapToWebsocketProxy](https://github.com/wotcity/wotcity-wot-framework/blob/master/docs/CoapToWebsocketProxy.md#usage)
