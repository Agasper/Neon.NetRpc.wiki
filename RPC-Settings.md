**DefaultExecutionTimeout** - timeout in milliseconds after which you will get TimeoutException on any Execute method. That doesn't mean method was not executed, that just means we can't wait more (default: -1|infinite)

**OrderedExecution** - if true all method executions gonna be queued, if false all method executions can do simultaneously (default: false)

**OrderedExecutionMaxQueue** - applied only if **OrderedExecution** true, max queue size. Exceeding the size can cause RemotingException(QueueExceeded) (default: 32)

**RpcSerializer** - serizalizer for primitives and Protobuf messages, see more [RPC Serialization](https://github.com/Agasper/Neon.NetRpc/wiki/RPC-Serialization) (default: empty serializer)

**LogManager** - Logs manager for RPC info (default: Logging.LogManager.Dummy)

**SessionFactory** - Your session factory (default: null)

**RemotingInvocationRules** - allows you to restrict calls to some methods (default: AllowAsync = true, AllowLambdaExpressions = true, AllowNonVoid = true, AllowNonPublicMethods = true). AllowLambdaExpressions should be false if code is running with Unity3D

**CompressionThreshold** - threshold in bytes to compress your data (default: 1024)

**ContextSynchronizationMode** - very important thing if you have SynchronizationContext. Post method is the best option because it will not freeze the network thread, but you must be sure your context preserve ordering of posts (Unity3D confirmed preserve). Send option will freeze the network thread what may cause some lags, but keep ordering with any context. (default: Send)

## Synchronization

Neon is supporting thread synchronization only through synchronization contexts. You have two methods to apply your context to the configuration:

**CaptureSynchronizationContext()** - captures your current context

**SetSynchronizationContext(SynchronizationContext context)** - set specified context

<u>Without setting context all the events, callbacks and remoting method executions will work in random thread from thread pool<u>

## Encryption

Neon is supporting encryption with Aes128, Aes256 ciphers. Key is set after connection established with a Diffie–Hellman key exchange protocol.

To add encryption to your configuration just use **SetCipher** method with a needed algorithm

Examples:
```C#
.SetCipher<Aes128>();
or
.SetCipher<Aes256>();
```

## Network parameters

RPC configuration classes have a lot of network parameters listed here 

[TCP Networking configuration](https://github.com/Agasper/Neon.NetRpc/wiki/TCP-Networking-configuration)

[UDP Networking configuration](https://github.com/Agasper/Neon.NetRpc/wiki/UDP-Networking-configuration)