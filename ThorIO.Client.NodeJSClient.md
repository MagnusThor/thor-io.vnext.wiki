Enables non web sockets clients, clients that doesn't support the WebSockets protocol to connect to the engine. typical clients considered as primitive (simple) run-time's such as micro-controllers and environments able to run a node process. It contains two custom protocols (message formats ) 

## Installation

Install the nodejs-client using npm package

    npm install thor-io.vnext.nodejs-client

## Transports (Message formats)

There is two built-in custom protocols (message formats). `ThorIO.Client.BufferMessage` and `ThorIO.Client.PipeMessage`.  To create your own protocol you need to implement the `ITransportMessage` interface.

## NodeJSClient(ITransportMessage):NodeJSClient 

    let client = new ThorIO.Client.NodeJSClient(ThorIO.Client.BufferMessage);


###Events

#### onOpen():Function

Fires when a client successfully connected to the endpoint and specified controller. 

#### onClose():Function

Fires when the connection is closed.

#### onError():Function

Fires when an error occurs

###Methods

####open(host: string, port: number, controller: string): void

Connects the client to the specified host, port and controller .

    client.open("127.0.0.1", 4503, "mycontroller");

####close(): void;

Closes a connection.

####on(topic: string, fn: Function): void;

Adds a listener for the specific topic. (RPC)

####off(topic: string): void;

Removes a listener for a specific topic. (RPC)

####subscribe(topic: string, controller: string, fn: Function): void;

Adds a listener for the specific topic and creates the subscription on the controller.

####unsubscribe(topic: string, controller: string): void

Removes a listener for a specific topic and removes the subscription on the controller.

####invoke(topic: string, data: any, controller: string): void;

Calls a method on the controller by call invoke. See for [ThorIO.Controller](https://github.com/MagnusThor/thor-io.vnext/wiki/ThorIO.Controller) for more information.

###Example client 

The example below connects to a controller named "microservice" hosted on an Engine at 127.0.0.1 and port 4503. It listens to the onOpen event and invokes a method called temperatureUpdate each second.

    import { ThorIO  } from 'thor-io.node-client'


    let client = new ThorIO.Client.NodeJSClient(ThorIO.Client.BufferMessage);

    client.onOpen = () => {

     console.log("Connected to microservice (controller)..")
    
     setInterval(() => {
         let t  = 1 + (Math.random() * 10);
        client.invoke("temperatureUpdate",{
            temp:t
        },"microservice");
       
     },1000);    
    }

    client.on("temperatureChange", (message: any) => {
       console.log("temperatureChange ->", message);
    });

    let url = "127.0.0.1";
    console.log("Connecting to " + url)

    client.open(url, 4503, "microservice");







  

