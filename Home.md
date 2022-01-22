<div align="center">

# RECON
### Protocol and Remote Connection management

Latest version release: [1.0.0](https://github.com/ItzStonlex/Recon/releases/tag/1.0.0)

[![MIT License](https://img.shields.io/github/license/pl3xgaming/Purpur?&logo=github)](LICENSE)

---
</div>

## What is this?

**Recon** - most simple and simplified
library for implementing _protocol applications_,
_remote data transfer_ and _remote connections with
servers, sites_, etc.

This is a single **API** association and **many auxiliary
modules** for both simplifying the code and for new
functionality.

---

## Use & Installation

Download the necessary libraries from [this folder](https://github.com/ItzStonlex/Recon/tree/main/target-compiled)
and install them into your project through *artifacts*,
*local repositories*, or any other methods convenient for you.

---

## Tests

If something of what was said below was
not clear to you, then you can refer to the tests,
which were the source of information and code: [Click to redirect](https://github.com/ItzStonlex/Recon/tree/main/src/test/java/org/itzstonlex/recon)

---

## How to create remote connection?

#### Server Examples:
```java
import org.itzstonlex.recon.side.Server;
import org.itzstonlex.recon.RemoteChannel;

public class ServerConnection {

    public static final int BIND_PORT = 1010;

    public void launchApplication() {
        Server server = new Server();
        
        RemoteChannel serverChannel = server.bindLocal(BIND_PORT);
    }

    // That method running from manifest classpath.
    public static void main(String[] args) {
        ServerConnection serverConnection = new ServerConnection();
        serverConnection.launchApplication();
    }
}
```

#### Client Examples:
```java
import org.itzstonlex.recon.side.Client;
import org.itzstonlex.recon.RemoteChannel;

public class ClientConnection {

    public static final int CONNECT_PORT = 1010;

    public void launchApplication() {
        Client client = new Client();
        
        RemoteChannel clientChannel = client.connectLocal(CONNECT_PORT);
    }

    // That method running from manifest classpath.
    public static void main(String[] args) {
        ClientConnection clientConnection = new ClientConnection();
        clientConnection.launchApplication();
    }
}
```

---

## Events Listening

Listening for events makes it possible to notice
changes in time and perform the necessary processes
related to channels and processing bytes

#### Server Examples:

```java
import org.itzstonlex.recon.ContextHandler;
import org.itzstonlex.recon.RemoteChannel;
import org.itzstonlex.recon.adapter.ChannelListenerAdapter;

import java.net.InetSocketAddress;

public class ServerChannelListener extends ChannelListenerAdapter {

    @Override
    public void onBind(RemoteChannel channel, ContextHandler contextHandler) {
        InetSocketAddress address = contextHandler.channel().address();
      
        ReconLog log = contextHandler.channel().logger();
        
        if (contextHandler.isSuccess()) {
            log.info("[Server] Connection was success bind on " + address);
            
        } else {
            
            log.info("[Server] Could not bind on " + address);
        }
    }
  
    @Override
    public void onClosed(RemoteChannel channel, ContextHandler contextHandler) {
        contextHandler.channel().logger().info("[Server] Connection is closed!");
    }
  
    @Override
    public void onExceptionCaught(RemoteChannel remoteChannel, Throwable throwable) {
        throwable.printStackTrace();
    }
}
```
---

Listeners are registered via `ChannelPipeline` as follows:

```java
Server server = new Server();
server.bindLocal(BIND_PORT, config -> {
    
    config.pipeline().putLast("channel-handler", new ServerChannelListener(server));
    ...
});
```

---

Some of the available events work on specific
sides of the connection:

- Client:
    - `onConnected(RemoteChannel, ContextHandler)`
    - `onConnectTimeout(RemoteChannel, ContextHandler)`

- Server:
    - `onBind(RemoteChannel, ContextHandler)`
    - `onClientConnected(RemoteChannel, ContextHandler)`
    - `onClientClosed(RemoteChannel, ContextHandler)`

- For all:
    - `onThreadActive(RemoteChannel, ContextHandler)`
    - `onClosed(RemoteChannel, ContextHandler)`
    - `onRead(RemoteChannel, ContextHandler, ByteStream.Input)`
    - `onWrite(RemoteChannel, ContextHandler, ByteStream.Output)`
    - `onExceptionCaught(RemoteChannel, Throwable)`
---

## Bytes Write

Create a bytes-buffer:

```java
ByteStream.Output output = BufferFactory.createPooledOutput();
```

Put a data as bytes:

```java
output.writeString("ItzStonlex");
output.writeBoolean(true);
```

And write to connection channel:

```java
server.channel().write(output);
```

Method `RemoteChannel#write(ByteStream.Output)` write a bytes to all connected channels


Sending bytes can be intercepted using `OutgoingByteHandler#onWrite()`

For example:

```java
import org.itzstonlex.recon.ByteStream;
import org.itzstonlex.recon.ContextHandler;
import org.itzstonlex.recon.RemoteChannel;
import org.itzstonlex.recon.handler.OutgoingByteHandler;

import java.util.Arrays;

public class WriteHandler extends OutgoingByteHandler {

    @Override
    public void onWrite(RemoteChannel remoteChannel, ContextHandler contextHandler,
                        ByteStream.Output buffer) {

        byte[] bytes = buffer.array();

        // ...handle bytes write
        remoteChannel.logger().info("onWrite: [bytes]:" + Arrays.toString(bytes));
    }
}
```

---

## Bytes Read

Reading bytes is handled through `IncomingByteHandler#onRead()`

For example:

```java
import org.itzstonlex.recon.ByteStream;
import org.itzstonlex.recon.ContextHandler;
import org.itzstonlex.recon.RemoteChannel;
import org.itzstonlex.recon.factory.BufferFactory;
import org.itzstonlex.recon.handler.IncomingByteHandler;

import java.util.Arrays;

public class ReadHandler extends IncomingByteHandler {

    @Override
    public void onRead(RemoteChannel remoteChannel, ContextHandler contextHandler,
                       ByteStream.Input buffer) {
        
        byte[] bytes = buffer.array();
        
        // ...read or handle bytes
        remoteChannel.logger().info("onRead: [bytes]:" + Arrays.toString(bytes));
    }
}
```

---

`ReadHandler` and `WriteHandler` are registered exactly the same way
through the `ChannelPipeline`, like all other event handlers
for channels, because they inherit the `ChannelListener` interface

---

## Client Reconnection

The Recon library has functionality for
reconnecting clients to a crashed server

To do this, it is enough to use one method, which adds a special
listener to check the data it needs and start the reconnection task.

**IMPORTANT!** This method works exclusively for clients.

```java
Client client = new Client();

RemoteChannel clientChannel = client.connectLocal(CONNECT_PORT, config -> {

    // add reconnect listener.
    ClientReconnectionUtils.setDebug(true);
    ClientReconnectionUtils.addReconnector(config.pipeline(), 5, TimeUnit.SECONDS);
});
```
---
## Fast Recon

Sometimes we use large and functional libraries for simple
algorithms, which is why we have to write many lines of code

Therefore, Recon Library offers the `FastRecon` utility for use,
which in a couple of lines can **connect via http**,
**bind a free port**, **connect to an existing one**, or **create a byte buffer**

#### FastRecon Connection-Builder Examples:
```java
Client client = FastRecon.newLocalConnection( CONNECT_PORT )
    .client_setTimeout(5000)

    .pipeline_addLast("read-handler", new ReadHandler())
    .pipeline_addLast("connection-handler", new ConnectionListener())

    .asClient();
```

#### FastRecon.Buffer Examples:
```java
byte[] bytes = FastRecon.Buffer.initBytes(buffer -> {

    buffer.writeBoolean(true);
    buffer.writeInt(512_000);
    buffer.writeString("github.com");
});
```

#### FastRecon.HTTP Examples:
```java
String url = "https://some-url/";
...

FastRecon.HTTP.fastHttpConnect(url, (callback, error) -> {

    if (error != null) {
        error.printStackTrace();
        return;
    }
    
    System.out.println(callback);
});
```

#### FastRecon.Machine Examples:
```java
Server server = FastRecon.Machine.fastBind("127.0.0.1", BIND_PORT, null);
Client client = FastRecon.Machine.fastConnect("127.0.0.1", CONNECT_PORT, null);
```
