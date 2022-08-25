Neon is using custom logging system, easy to override for your needs.

## LogManager

It's a parent of loggers, it can have his own logging severity and meta information.

```C#
LogManager logManager = new LogManager(LogSeverity.DEBUG);
logManager.Handlers.Add(new LoggingHandlerConsole(new LoggingFormatterDefault()));

ILogger logger = logManager.GetLogger("TestLogger");
logger.Debug("test"); //[2022-08-25 15:56:23.348] [TestLogger] [DEBUG] test
```



You can get/set a default (static) log manager: 
```C#
LogManager.SetDefault(myLogManager);
ILogger logger = LogManager.Default.GetLogger(nameof(MyClass));
```