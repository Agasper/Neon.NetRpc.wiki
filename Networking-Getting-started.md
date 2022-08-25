## Server

First of all we need to create our custom server/client/connection. It's necessary to take control over a connection.

```C#
public class MyTcpServer : TcpServer
{
    public MyTcpServer(TcpConfigurationServer configuration) : base(configuration)
    {
    }

    protected override TcpConnection CreateConnection()
    {
        return new MyTcpConnection(this);
    }
}
```
```C#
public class MyTcpConnection : TcpConnection
{
    public MyTcpConnection(TcpPeer peer) : base(peer)
    {
    }
}
```