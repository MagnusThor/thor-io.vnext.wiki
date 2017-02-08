Enables non web sockets clients, clients that doesn't support the WebSockets protocol to connect to the engine. typical clients considered as primitive (simple) run-time's such as micro-controllers and environments able to run a node process. It contains two custom protocols (message formats ) 

## Installation

Install the nodejs-client using npm package

    npm install thor-io.vnext.nodejs-client

## Transports (Message formats)


## NodeJSClient(ITransportMessage):NodeJSClient 


    let client = new ThorIO.Client.NodeJSClient(ThorIO.Client.BufferMessage);


###Events

#### onOpen():Function


#### onClose():Function


#### onError():Function


###Methods

####open(host: string, port: number, controller: string): void

####close(): void;

####on(topic: string, fn: Function): void;

####off(topic: string): void;

####once(topic: string, fn: Function): void;

####subscribe(topic: string, controller: string, fn: Function): void;

####unsubscribe(topic: string, controller: string): void

####invoke(topic: string, data: any, controller: string): void;

     