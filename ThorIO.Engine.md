## ThorIO.Engine

TBD


## .Engine : ThorIO.Engine


Create a new Engine that enables you to connect using the WebSocket client - https://github.com/MagnusThor/thorio/wiki/Client-(WebSocket)    

     ThorIO.Engine(Array<ThorIO.Controller>) : ThorIO.Engine;

**Example**

    var thorIO = new ThorIO.Engine([FooController,BarController]);

Provide an array of ThorIO.Controller's ( see ThorIO.Controller).

    [ThorIO.Controller,...]


## .addConnection(WebSocket): void

using `express-ws` where the ThorIO.Engine instance is name `thorIO` 

    app.ws("/", function (ws, req) {
    	thorIO.addConnection(ws); // add the connection to the engine
    });

### server.js (using express & express-ws )

Set up a thorio engine endpoint for websocket connections using express on port 1337.  The example also shows how to create a ThorIO.Controller (see `FooController` in the code example)


    var express = require("express"); app = express();
	var expressWs = require("express-ws")(app);

    var ThorIO = require("thor-io.vnext").ThorIO;

	var fooController = require("yourcontoller.js).FooController;

    var thorIO = new ThorIO.Engine([fooController]);

	app.ws("/", function (ws, req) {
    	thorIO.addConnection(ws); // add the Connection
	});

    app.listen(process.env.port || 1337);

## Non WebSocket clients

TBD