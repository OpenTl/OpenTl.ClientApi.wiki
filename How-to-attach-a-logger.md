The OpenTl.ClientApi library supports the log4net log to track its work

To attach a logger, you need to add this code to the application:

```C#
var repo = LogManager.GetRepository(typeof(INettyBootstrapper).GetTypeInfo().Assembly);
XmlConfigurator.Configure(repo, new FileInfo("log4net.config"));
```
you also need to create a new log4net.config file
```xml
<?xml version="1.0" encoding="utf-8"?>
<log4net>
    <appender name="Console" type="log4net.Appender.ConsoleAppender">
        <layout type="log4net.Layout.PatternLayout">
            <conversionPattern value="%date %-5level: %message%newline" />
        </layout>
    </appender>
    <appender name="Rolling" type="log4net.Appender.RollingFileAppender">
        <file value="Logs\" />
        <datePattern value="yyyy-MM-dd'-FULL.log'" />
        <staticLogFileName value="false" />
        <appendToFile value="true" />
        <rollingStyle value="Composite" />
        <maxSizeRollBackups value="100" />
        <maximumFileSize value="5MB" />
        <layout type="log4net.Layout.PatternLayout">
            <conversionPattern value="%date [%thread] %-5level %logger.%method - %message%newline" />
        </layout>
    </appender>

    <root>
        <level value="INFO, DEBUG" />
        <appender-ref ref="Console" />
        <appender-ref ref="Rolling" />
    </root>
</log4net>
```

exapmle log:
> 2018-01-30 14:59:29,111 [11] DEBUG TelegramClient.Core.Network.Confirm.ConfirmationSendService.MoveNext - Sending confirmation for messages 6516750314165141505
2018-01-30 14:59:29,115 [5] DEBUG TelegramClient.Core.Network.Recieve.RecievingService.ProcessReceivedMessage - Handler found - TelegramClient.Core.Network.RecieveHandlers.MsgsAckRecieveHandler
2018-01-30 14:59:29,131 [5] DEBUG TelegramClient.Core.Network.RecieveHandlers.MsgsAckRecieveHandler.HandleResponce - Handle a messages ack
2018-01-30 14:59:29,141 [5] DEBUG TelegramClient.Core.Network.RecieveHandlers.MsgsAckRecieveHandler.HandleResponce - Receiving confirmation of the messages: [6516750315960664068]
2018-01-30 14:59:29,157 [4] DEBUG TelegramClient.Core.Network.Tcp.TcpTransport.MoveNext - Recieve message with seq_no 1
2018-01-30 14:59:29,168 [20] DEBUG TelegramClient.Core.Network.Recieve.RecievingService.MoveNext - Receive message with remote id: 6516750314194273281

