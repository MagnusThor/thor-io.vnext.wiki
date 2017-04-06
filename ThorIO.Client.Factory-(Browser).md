##ThorIO.Client.Factory

You will need a `ThorIO.Client.Factory` when connecting to a ThorIO.Engine (server) and the ThorIO.Controllers you have provided/registered.   The factory is simple in itself. It just opens the connection to the endpoints and controllers and provides a `ThorIO.Client.Proxy` for each `ThorIO.Controller` . Proxy's are the things to have a closer look at, see [ThorIO.Client.Proxy](https://github.com/MagnusThor/thor-io.vnext/wiki/ThorIO.Client.Proxy)


### Installation

    npm install thor-io.vnext 
 

##.Factory(url:string,controllers:Array[string]): ThorIO.Factory

To connect to a ThorIO.Engine you need to create a client using the `.Factory` 

    let factory = ThorIO.Client.Factory("ws://localhost:1337", ["foo"]);

The array of controllers corresponds to the alias defined by using the `@ControllerProperties(..)` decorator on the Thor.IO.Controllers registered at the server side ( see Engine & Controller ).  Each controller (alias) must correspond to the alias of the Controller.


##Events

###.OnOpen(a:ThorIO.Proxy,b:ThorIO.Proxy...) 

When the connection to the endpoint specified (using `.Factory`) is established, the `OnOpen` event will fire and pass 1-n `ThorIO.Client.Proxy` based on the Controllers specified.  
 

> A ThorIO.Proxy instance must not be mixed up with a Controller (server). 

  
     factory = new ThorIO.Client.Factory("ws://localhost:1337", ["foo","bar"]);
        factory.onopen =>(foo:ThorIO.Client.Proxy,bar:ThorIO.Client.Proxy) {   

          foo.Connect(); 
          bar.Connect()..

	}


The `ThorIO.Client.Proxy`  are a key feature that you need to study. 

### .OnClose(event:Event) 

This fires when the connection to the endpoint disconnects.

    factory.OnClose = (evt:Event) => {
  		 // do-op
    };
### .OnError(err:any)

This fires when an error occurs on the ThorIO.Engine ( server side)

       factory.OnError = (err:any) => {
  		 // do-op
	    };

##Methods

###.GetProxy(alias:string) : ThorIO.Proxy

To get a registered on a factory

### .RemoveProxy(alias:string):void

This removes the registered proxy.

###. Close() : void

This closes the client connection to the endpoint. Will close all `ThorIO.Client.Proxy` instances created. 

### .Reconnect()

TBD

## Properties


### IsConnected: boolean

Indicates if the factory is has an established connection.