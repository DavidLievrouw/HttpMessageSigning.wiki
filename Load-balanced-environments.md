This page describes scenarios for [configurations for load-balanced environments](Load-balanced-environments).

## Scenario

When configuring signature verification in multi-instance environments, you need to share the state about registered _Clients_ and used _Nonce_ values.
By default, this data is stored in-memory. There is an `InMemoryClientStore` and an `InMemoryNonceStore`.

When working with multiple distributed instances, this data cannot be stored in memory, and needs to be offloaded.

You have a couple of options:
- You can implement the `IClientStore` and `INonceStore` yourself.
- You can use the alternative that we provide out-of-the-box for [MongoDb](https://www.mongodb.com): `MongoDbClientStore` and `MongoDbNonceStore`.

## Installing the MongoDb package

The `MongoDbClientStore` and `MongoDbNonceStore` are included in the _Dalion.HttpMessageSigning.Verification.MongoDb_ package. Install into your .NET Core or .NET Framework project:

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
        .UseMongoDbClientStore(provider => new MongoDbClientStoreSettings {
            ConnectionString = "mongodb://localhost:27017/HttpMessageSigningDb",
            CollectionName = "known_clients",
            ClientCacheEntryExpiration = TimeSpan.FromMinutes(3),
            SharedSecretEncryptionKey = "The_Big_S3cr37"
        })
        .UseMongoDbNonceStore(provider => new MongoDbNonceStoreSettings {
            ConnectionString = "mongodb://localhost:27017/HttpMessageSigningDb",
            CollectionName = "client_nonces"
        });
}
```

The `ClientCacheEntryExpiration` property specifies the amount of time that `Client`s are cached in memory. During that time, the Mongo collection is not queried when verifying signatures.
You can disable in-memory caching by setting this property to `TimeSpan.Zero`.

The `SharedSecretEncryptionKey` property specifies the symmetric key to use when encrypting the HMAC key for storage in MongoDB.
To disable HMAC key encryption, omit this setter, or specify `SharedSecretEncryptionKey.Empty`.
This setting has no effect on storing Clients using `RSA` or `ECDsa` signature algorithms. Only the public key is stored server-side, and is... you know... _public_.

There are a number of convenience overloads to the `UseMongoDbClientStore` method. Use the one that suits your needs.

## Configure MongoDbNonceStore

Register it in your IoC container, to use it instead of the default `InMemoryNonceStore`:

```cs
public void ConfigureServices(IServiceCollection services) {
    services
        .AddHttpMessageSignatureVerification()
        .UseMongoDbNonceStore(provider => new MongoDbNonceStoreSettings {
            ConnectionString = "mongodb://localhost:27017/HttpMessageSigningDb",
            CollectionName = "client_nonces"
        });
}
```

A [TTL-index](https://docs.mongodb.com/manual/core/index-ttl/) is used to automatically delete expired nonces from the collection.

There are a number of convenience overloads to the `UseMongoDbNonceStore` method. Use the one that suits your needs.

## Samples

A sample is available in the repository source: [ASP.NET Core web application (.NET 5)](https://github.com/DavidLievrouw/HttpMessageSigning/tree/master/src/AspNetCoreWebApplication)

