###ThorIO.ITransport

TBD

###Custom transports 

To create a custom transport (protocol) implement this interface. 

    interface ITransport {
        id: string 
        send(data: any)
        close(reason: number, message: any)
        addEventListener(topic: string, fn: Function)
        socket: any;
        readyState: number;
        ping()
        onMessage: (message: TransportMessage) => void
    }
###Built-in Transports (Protocols)

ThorIO contains to built-in transports.  One that is used when connecting WebSocket clients to the engine using the engine.addWebSocket method and one very simple transport that you can use for instance with telnet or putty.  The simple transport is called SimpleTransort and can be considered to be used with non-websocket "speaking" clients.

 