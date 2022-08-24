# Common

**LogManager** - log manager for network logs (default: Logging.LogManager.Dummy)

**MemoryManager** - a manager who provide us streams and arrays for a temporary use (default: Neon.Util.Pooling.MemoryManager.Shared)

**ConnectionSimulation** - allows you to simulate bad network behaviour (default: null)

**SendBufferSize** - Set socket send buffer size (default: 65535)

**ReceiveBufferSize** - Set socket receive buffer size (default: 1048676)

**ReuseAddress** - Set SocketOptionName.ReuseAddress (default: true)

**ConnectionTimeout** - if no packets received within this timeout, connection considered dead (default: 10000)

**NetworkReceiveThreads** - the amount of threads from grabs packets from the socket (default: Math.Max(1, Environment.ProcessorCount - 1))

**LimitMtu** - do not expand MTU greater than this value (default: int.MaxValue)

**KeepAliveInterval** - interval for pings (default: 1000)

**ConnectionLingerTimeout** - connection will be destroyed after linger timeout (default: 60000)

**TooLargeUnreliableMessageBehaviour** - if you try to send too large unreliable message (that couldn't be fragmented) what we should do: drop it ot throw an exception (default: RaiseException)

**ContextSynchronizationMode** - very important thing if you have SynchronizationContext. Post method is the best option because it will not freeze the network thread, but you must be sure your context preserve ordering of posts (Unity3D confirmed preserve). Send option will freeze the network thread what may cause some lags, but keep ordering with any context. (default: Send)

**AutoMtuExpand** - (applied only to client) should we try to expand MTU after a connection established (default: true)