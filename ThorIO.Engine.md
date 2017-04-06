## ThorIO.Engine

TBD


## .Engine : ThorIO.Engine


Create a new Engine that enables you to connect using the WebSockets or 1-n many endpoints using custom protocols (ITransports) ot the built-in transports`ThorIO.WebSocketTransport`,`ThorIO.SimpleTransport`

  ###ThorIO.Engine(array:ThorIO.Controller) : ThorIO.Engine;

**Example**

    var thorIO = new ThorIO.Engine([FooController,BarController]);

Provide an array of ThorIO.Controller's ( see ThorIO.Controller).

    [ThorIO.Controller,...]


## .addWebSocket(websocket,request): void

using `express-ws` where the ThorIO.Engine instance is name `thorIO` 

    app.ws("/", function (ws, req) {
    	thorIO.addWebSocket(ws,req); // add the connection to the engine
    });
### .addEndpoint(transport:ITransport,host:string,port:number):net.Server

To enable other types of transports (protocols) than WebSockets, you can add your custom transports (protocols ) to the ThorIO.Engine.  ThorIO includes to standard protocols ; `WebSocketTransport` and `SimpleTransport`.  

    let thorIO = new ThorIO.Engine([
    ChatController
    ]);
    thorIO.addEndpoint(ThorIO.SimpleTransport,"127.0.0.1",1337) 

This example adds an ThorIO.SimpleTransport endpoint to the Engine, and will server it on 127.0.0.1:1337



### server.js (using express & express-ws )

Set up a thorio engine endpoint for websocket connections using express on port 1337.  The example also shows how to create a ThorIO.Controller (see `FooController` in the code example)


    var express = require("express"); app = express();
	var expressWs = require("express-ws")(app);

    var ThorIO = require("thor-io.vnext").ThorIO;

	var fooController = require("yourcontoller.js).FooController;

    var thorIO = new ThorIO.Engine([fooController]);

	app.ws("/", function (ws, req) {
    	thorIO.addWebSocket(ws,req); // add the Connection
	});

    app.listen(process.env.port || 1337);

## Non WebSocket clients

If you want to connect a client that cant use the WebSockets protocol you are able to use custom protocols/ transports(message formats) [ThorIO.ITransport](https://github.com/MagnusThor/thor-io.vnext/wiki/ThorIO.ITransport). ThorIO offers two built-in transports  - `ThorIO.Client.BufferMessage` and `ThorIO.Client.PipeMessage`.  See how to addEnpoint under [ThorIO.Engine](https://github.com/MagnusThor/thor-io.vnext/wiki/ThorIO.Engine)


### nodeJS client

To use custom protocols and transports install the nodejs-client npm package

    npm install thor-io.vnext.nodejs-client 


See NodeJSClient section .


