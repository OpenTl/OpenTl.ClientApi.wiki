### How to disable connect with IPv6?
To disable connect to Telegram server with IPv6, you need set the property UseIPv6 to False.
[Link](https://github.com/OpenTl/OpenTl.ClientApi/blob/5136d929d032a4f9f3cc4177ec98d9111eaf2c7f/src/OpenTl.ClientApi/FactorySettings.cs#L27)

### How to add socks5 proxy?
To connect a proxy, it is necessary in the client settings to fill in the field Socks5Proxy 
[Link](https://github.com/OpenTl/OpenTl.ClientApi/blob/cfa6ce3f7cae8bf168a495021b74aafd1c88fdbb/src/OpenTl.ClientApi/FactorySettings.cs#L68)

### The library consumes a lot of RAM?
You must configure the Dotnetty library
[Link](https://github.com/Azure/DotNetty/issues/344#issuecomment-360341353)
