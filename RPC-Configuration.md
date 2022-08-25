```.DefaultExecutionTimeout``` - timeout in milliseconds after which you will get TimeoutException on any Execute method. That doesn't mean method was not executed, that just means we can't wait more (default: -1|infinite)

```.OrderedExecution``` - if true all method executions gonna be queued, if false all method executions can do simultaneously (default: false)

```.OrderedExecutionMaxQueue``` - applied only if ```.OrderedExecution == true```, max queue size. Exceeding the size can cause RemotingException(QueueExceeded) (default: 32)

```.RpcSerializer``` - serizalizer for primitives and Protobuf messages, see more in [RPC Serialization](https://github.com/Agasper/Neon.NetRpc/wiki/RPC-Serialization) (default: empty serializer)

```.LogManager``` - Logs manager for RPC info, [see more](https://github.com/Agasper/Neon.NetRpc/wiki/Logging) (default: Logging.LogManager.Dummy)

```.SessionFactory``` - Your session factory (default: null)

```.RemotingInvocationRules``` - allows you to restrict calls to some methods (default: AllowAsync = true, AllowLambdaExpressions = true, AllowNonVoid = true, AllowNonPublicMethods = true). AllowLambdaExpressions should be false if code is running with Unity3D

```.CompressionThreshold``` - threshold in bytes to compress your data (default: 1024)

## Synchronization

See more: [Neon synchronization](https://github.com/Agasper/Neon.NetRpc/wiki/Synchronization)

## Encryption

Neon is supporting encryption with Aes128, Aes256 ciphers. Key is set after connection established with a Diffie–Hellman key exchange protocol.

To add encryption to your configuration just use **SetCipher** method with a needed algorithm

Examples:
```C#
.SetCipher<Aes128>();
or
.SetCipher<Aes256>();
```

## Authentication

Neon is supporting server custom authentication, see more [RPC Authentication](https://github.com/Agasper/Neon.NetRpc/wiki/RPC-Authentication)

## Network parameters

RPC configuration classes have a lot of network parameters listed here 

[TCP Networking configuration](https://github.com/Agasper/Neon.NetRpc/wiki/Networking-configuration-TCP)

[UDP Networking configuration](https://github.com/Agasper/Neon.NetRpc/wiki/Networking-configuration-UDP)