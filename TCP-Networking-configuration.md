# Common

**ConnectionSimulation** - allows you to simulate bad network behaviour. Packet loss applied only to UDP (default: null)

**LingerOption** - [MSDN](https://docs.microsoft.com/en-us/dotnet/api/system.net.sockets.lingeroption?view=netstandard-2.0) (default: LingerOption(true, 15))

**NoDelay** - Gets or sets a value that specifies whether the stream is using the Nagle algorithm. [MSDN](https://docs.microsoft.com/en-us/dotnet/api/system.net.sockets.socket.nodelay?view=netstandard-2.0) (default: true)

**ReuseAddress** - Set SocketOptionName.ReuseAddress (default: true)

**SendBufferSize** - Set socket send buffer size (default: 16384)

**ReceiveBufferSize** - Set socket receive buffer size (default: 16384)

**MemoryManager** - a manager who provide us streams and arrays for a temporary use (default: Neon.Util.Pooling.MemoryManager.Shared)

**LogManager** - log manager for network logs (default: Logging.LogManager.Dummy)

**KeepAliveEnabled** - if enabled we will send ping packets to the other peer every **KeepAliveInterval** (default: true)

**KeepAliveInterval** - interval for pings (default: 1000)

**KeepAliveTimeout** - if we haven't got response for ping within timeout, we drop the connection (default: 10000)

**ContextSynchronizationMode** - very important thing if you have SynchronizationContext. Post method is the best option because it will not freeze the network thread, but you must be sure your context preserve ordering of posts (Unity3D confirmed preserve). Send option will freeze the network thread what may cause some lags, but keep ordering with any context. (default: Send)

# Server

**MaximumConnections** - if we reach maximum connections threshold, new connections won't be accepted (default: int.MaxValue)

**ListenBacklog** - the maximum length of the pending connections queue (default: 100)

**AcceptThreads** - the amount of threads who accepting connections (default: 1)

# Client

**ConnectTimeout** - timeout for **ConnectAsync** method