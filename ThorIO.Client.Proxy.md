#ThorIO.Client.Proxy

The concept of `ThorIO.Client.Proxys` can briefly be described as follows.  A proxy can be considered as a client instance of the `ThorIO.Controller.` When a client connects to the Engine and the specified controller, the server will create an instance of the controller and establish a proxy to the client.

##Introduction

Let's say that you have a ThorIO.Controller named "foo" hosted on localhost:1337. Then we would create the Client (see client) using the 
`.Factory`

    var factory = ThorIOC.lient.Factory("ws://localhost:1337", ["foo","bar"]);

The `.Factory` will then fire the `.OnOpen` event and provide you with 1-n many proxies. Depending on the number of controllers aliases specified, in this case `["foo","bar"]`, The Factory will then give us proxies to "`foo`" and one for "`bar`"

     factory.OnOpen = (foo:ThorIO.Client.Proxy,bar:ThorIO.Client.Proxy) => {
        foo.Connect();
        // do other ops...
     };

### Communication patterns

ThorIO supports two different communication patterns - RPC and Publish & Subscribe. See sections below.

##Events

### .OnOpen(Event) 

When the Engine is successfully created the `Thor.IO Proxy` will send back an object the includes `ConnectionInfo`

Where foo is the Channel (see above)

      foo.OnOpen = (clietInfo:any) => {
                // do op's
      };

Note that `.Connect` will need to be called first (see below )

### .OnClose(Event)

This fires when the `ThorIO.Controllers` call `.Close` or the client calls `.Close`

### .OnError(Error)

TBD

##Methods

### 

### .Connect()

When the ThorIO.Client.Proxy is created, you need to call `.Connect`() to be able to use it. When `.Connect` is called the `OnOpen` event will fire.

### .Close()

This closes the channel and removes the `ThorIO.Controller` instance on the server. `Close()` will fire the `OnClose` event.

### SetProperty(propName: string, propValue: any, controller?: string): ThorIO.Client.Proxy;

TBD

## RPC

One of the communication patterns of ThorIO is the RPC pattern.  If you choose to adopt the RPC pattern you use `invoke`, `invokeToAll` and `invokeTo` methods to invoke/call methods on your ThorIO.Controller.  ( note this relates to the Controller )

 To add and remove listeners on the client use `On` and `Off` . As you can pass an expression or filter on a state declared by each client connected, you are able to target specific clients based on state, so the implementation of RPC in ThorIO can be considered as an extension of RPC.


### .Invoke(topic: string, data: any, controller?: string): ThorIO.Client.Proxy;

 To invoke / call a method on ThorIO.Controller use `.invoke`, where `topic` is the name of the method and data is the arguments/parameters.

Let's say that the `ThorIO.Controller` (server) has a method named "`say`". Then we would do the following on our `ThorIO.Client.Proxy`

     foo.Invoke("say", { message: this.value, created: new Date() });

###  .InvokeBinary(buffer: ArrayBuffer): ThorIO.Client.Proxy;
   
### .On(topic: string, fn: any): Listener;

To add a listener for a topic on the ThorIO.Client.Proxy

      foo.On("say",(message:any) => {
          // do stuff with the message recieved 
		  // from the server controller 
     });

###  .Off(topic: string): void;

To remove a listener (stop receiving messages)

    foo.Off("say");  // will not deal with the topic anymore...


##Publish & Subscribe

In addition to the RPC pattern mentioned above you can use a publish & subscribe pattern.  The publish & subscribe pattern of ThorIO is similar to the RPC implementation, but the main difference is that the ThorIO controller always ensures that the specific client connected has a valid subscription before sending the information. 

### . Subscribe(topic: string, callback: Function): Listener;

To establish / register a subscription on the channel, call subscribe. This will notify the server (controller) that the client subscribes to the specified topic.

    foo.Subscribe("news", (data:any) => {
		// do ops with the data when the server publishes....
    });

### Unsubscribe(topic: string): void;

To remove / unsubscribe an subscription, call unsubscribe. This will remove the subscription from the `ThorIO.Controller` and the `ThorIO.Client.Proxy`


###Publish(topic: string, data: any, controller?: string): ThorIO.Client.Proxy

TBD

###PublishBinary(buffer: ArrayBuffer): ThorIO.Client.Proxy;

TBD


##Properties
...

### IsConnected: boolean


### alias: string