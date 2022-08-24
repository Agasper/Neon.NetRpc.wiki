Neon is supporting any kind of custom authentication of clients.

You need to define a factory and auth session same as you defined it for calls:

```C#
public class AuthSessionFactory : IAuthSessionFactory
{
    public AuthSessionServerBase CreateSession(AuthSessionContext sessionContext)
    {
        return new AuthSession(sessionContext);
    }
}
```
```C#
public class AuthSession : AuthSessionServer
{
    public AuthSession(AuthSessionContext sessionContext) : base(sessionContext)
    {

    }

    protected override object Auth(object arg)
    {
        if (arg.ToString() != "cool password")
            throw new RemotingException("Wrong credentials", RemotingException.StatusCodeEnum.AccessDenied);
        
        return "session_key";
    }
}
```
There's another version of session ```AuthSessionServerAsync``` if you need asynchronous auth operation

Add ```configurationServer.AuthSessionFactory = new AuthSessionFactory()```

And now you need to call ```client.StartSessionWithAuth(object arg)``` instead of ```client.StartSessionNoAuth()```

