You need to create two classes: session factory & session.

Every time we will get a new connection we ask your factory for a new session. Factory is useful to pass some arguments to the session.
```C#
public class SessionFactory : ISessionFactory
{       
    public RpcSession CreateSession(RpcSessionContext sessionContext)
    {
        return new Session(sessionContext, context);
    }
}
```
Session is like a network connection, but with feature to call the methods on the other side. It's gonna be active while your connection is active

Here the session have only one RPC method **ReverseString** and it will return a reversed string.
```C#
public class Session : RpcSessionImpl
{
     public Session(RpcSessionContext sessionContext) : base(sessionContext)
     {
     }

    [RemotingMethod]
    string ReverseString(string message)
    {
        char[] charArray = message.ToCharArray();
        Array.Reverse( charArray );
        return new string( charArray );
    }
}
```

Next we need to create a server (you can use RpcUdpServer as well, but it's configuration a bit differs)

```C#
RpcTcpConfigurationServer configurationServer = new RpcTcpConfigurationServer();

configurationServer.LogManager = new LogManager(LogSeverity.INFO, new LoggingHandlerConsole(new LoggingFormatterDefault()));
configurationServer.LogManagerNetwork = new LogManager(LogSeverity.INFO, new LoggingHandlerConsole(new LoggingFormatterDefault()));
configurationServer.SessionFactory = new SessionFactory();

RpcTcpServer server = new RpcTcpServer(configurationServer);
server.Start();
server.Listen(10000); //Listen is a non blocking method
```
And we need a client to connect. In this example we will have same ```SessionFactory```, and so ```Session```, but you may have diffirent factories and sessions on different sides
```C#
RpcTcpConfigurationClient configurationClient = new RpcTcpConfigurationClient();
configurationClient.LogManager = new LogManager(LogSeverity.INFO, new LoggingHandlerConsole(new LoggingFormatterDefault()));
configurationClient.LogManagerNetwork = new LogManager(LogSeverity.INFO, new LoggingHandlerConsole(new LoggingFormatterDefault()));
configurationClient.SessionFactory = new SessionFactory();

RpcTcpClient client = new RpcTcpClient(configurationClient);
client.Start();
//this is gonna open a connection, and establish encryption channel (if set)
await client.OpenConnectionAsync("127.0.0.1", 10000);
//this will create a new RpcSession without authentication
await client.StartSessionNoAuth();
//next we call a ReverseString and get it's results
string reversedString = await client.Session.ExecuteAsync<string, string>("ReverseString", "test");
Trace.Assert(reversedString == "tset");
```

## Session

```client.Session``` is a your RPC session, and it has two main ways to execute remoting method:
* Execute - executes remoting method and awaiting for the result (even it's a void method)
* Send - executes remoting method but no waiting for the result, just waiting until send I/O operation completed

by the server side you can you Execute/Send as well doing ```this.Send``` whenever you want

## Exceptions

## Related pages

* [RPC Configuration](https://github.com/Agasper/Neon.NetRpc/wiki/RPC-Configuration)
* [RPC Authentication](https://github.com/Agasper/Neon.NetRpc/wiki/RPC-Authentication)
* [RPC Serialization](https://github.com/Agasper/Neon.NetRpc/wiki/RPC-Serialization)