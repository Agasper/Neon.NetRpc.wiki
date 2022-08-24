Neon is supporting thread synchronization only through synchronization contexts. You have two methods to apply your context to the configuration:

**CaptureSynchronizationContext()** - captures your current context

**SetSynchronizationContext(SynchronizationContext context)** - set specified context

<u>Without setting context all the events, callbacks and remoting method executions will work in random thread from thread pool<u>