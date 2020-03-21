This page describes scenarios for [configurations for load-balanced environments](Load-balanced-environments).

## Considerations

When configuring signature verification in multi-instance environments, you need to share the state about registered _Clients_ and used _Nonce_ values.
By default, this data is stored in-memory. There is an `InMemoryClientStore` and an `InMemoryNonceStore`.

When working with multiple distributed instances, this data cannot be stored in memory, and needs to be offloaded.

You have a couple of options:
- You can implement the `IClientStore` and `INonceStore` yourself. 
  - We appreciate any [contributions](https://github.com/firstcontributions/first-contributions): : `SqlClientStore`, `RedisClientStore`, `AzureKeyVaultClientStore`, ...
- You can use one the alternative that we provide out-of-the-box for [MongoDb](https://www.mongodb.com): `MongoDbClientStore` and `MongoDbNonceStore`.

## Installing the MongoDb package

The `MongoDbClientStore` and `MongoDbNonceStore` are included in the _Dalion.HttpMessageSigning.Verification.MongoDb_ package. That's a `netstandard2.0` package. Install into your .NET Core or .NET Framework project:

```bash
dotnet add package Dalion.HttpMessageSigning.Verification.MongoDb
```

or

```ps
PM> Install-Package Dalion.HttpMessageSigning.Verification.MongoDb
```

## Configure MongoDbClientStore

Register it in your IoC container, to use it instead of the default `InMemoryClientStore`:

```cs
public void ConfigureServices(IServiceCollection services) {
    services
        .AddHttpMessageSignatureVerification()
        .AddMongoDbClientStore(provider => new MongoDbClientStoreSettings {
            ConnectionString = "mongodb://localhost:27017/HttpMessageSigningDb",
            CollectionName = "known_clients",
            ClientCacheEntryExpiration = TimeSpan.FromMinutes(3)
        });
}
```

The `ClientCacheEntryExpiration` property specifies the amount of time that `Client`s are cached in memory. During that time, the Mongo collection is not queried when verifying signatures.
You can disable in-memory caching by setting this property to `TimeSpan.Zero`.

There are a number of convenience overloads to the _AddMongoDbClientStore_ method. Use the one that suits your needs.

Notice that you need to use the overload of _AddHttpMessageSignatureVerification_ without arguments (specifying an `IClientStore`). In this scenario, you register your `IClientStore` yourself.

## Configure MongoDbNonceStore

Register it in your IoC container, to use it instead of the default `InMemoryNonceStore`:

```cs
public void ConfigureServices(IServiceCollection services) {
    services
        .AddHttpMessageSignatureVerification()
        .AddMongoDbNonceStore(provider => new MongoDbNonceStoreSettings {
            ConnectionString = "mongodb://localhost:27017/HttpMessageSigningDb",
            CollectionName = "client_nonces"
        });
}
```

A [TTL-index](https://docs.mongodb.com/manual/core/index-ttl/) is used to automatically delete expired nonces from the collection.

There are a number of convenience overloads to the _AddMongoDbNonceStore_ method. Use the one that suits your needs.

Notice that you need to use the overload of _AddHttpMessageSignatureVerification_ without arguments (specifying an `INonceStore`). In this scenario, you register your `INonceStore` yourself.

## Samples

A sample is available in the repository source: [ASP.NET Core web application (.NET Core 3.1)](https://github.com/DavidLievrouw/HttpMessageSigning/tree/master/src/AspNetCoreWebApplication)

