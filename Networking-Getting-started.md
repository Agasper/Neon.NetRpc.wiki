## Server

First of all we need to create our custom server/client/connection. It's necessary to take control over a connection.

Let's make a simple chat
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

    protected override void OnMessageReceived(MessageEventArgs args)
    {
        using (args)
        {
            string nickname = args.Message.ReadString();
            string message = args.Message.ReadString();
            Console.WriteLine($"{nickname}: {message}");
            if (!IsClientConnection)
            {
                RawMessage newMsg = Parent.CreateMessage();
                newMsg.Write("Server");
                newMsg.Write("Message accepted");
                this.SendMessageAsync(newMsg).ContinueWith((t, msg) => { ((RawMessage) msg!).Dispose(); }, newMsg);
            }
        }
        base.OnMessageReceived(args);
    }
}
```

You may ask the question "Why is sending a message is asynchronous operation, but receiving is not". The answer is performance. When we receiving a message we are striving to make the network thread ASAP, to get the next message, but sending is a blocking operation, we don't want anything to block the receiving thread. Sending a message may take some (especially if connection simulation is enabled), so it's asynchronous.

Let's create client/server and make a test
```C#
```