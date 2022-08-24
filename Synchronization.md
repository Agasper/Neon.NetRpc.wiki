Neon is supporting thread synchronization only through synchronization contexts. You have two methods to apply your context to the configuration:

```.CaptureSynchronizationContext()``` - captures your current context

```.SetSynchronizationContext(SynchronizationContext context)``` - set specified context

<u>Without setting context all the events, callbacks and remoting method executions will work in random thread from the thread pool<u>

```.ContextSynchronizationMode``` - very important thing if you have SynchronizationContext. Post method is the best option because it will not freeze the network thread, but you must be sure your context preserve ordering of posts (Unity3D confirmed preserve). Send option will freeze the network thread what may cause some lags, but keep ordering with any context. (default: Send)