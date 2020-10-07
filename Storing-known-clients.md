This page describes scenarios for [storing clients and their secrets](Storing-known-clients).

## Basics

When validating signatures, the server will calculate the expected signature, and compare it to the one that was sent by the client.
To do this, the server needs to be aware of the signing settings and configuration of that client. We need a _store_, which contains a list of known _clients_, with their signing configuration: A _ClientStore_.

A signature contains a _KeyId_ value, that can be used to uniquely identify the client that sends the request. The server will use that value to look up the registered _Client_.

We currently provide two implementations of a _ClientStore_:
  - `InMemoryClientStore`
  - `MongoDbClientStore`

More implementations could be added in the future, and you can to roll your own.

## Configure InMemoryClientStore

The `InMemoryClientStore` is included in the `Dalion.HttpMessageSigning.Verification` package. You do not need to install anything else.

Specify the `IClientStore` in your IoC container.

```cs
public static void ConfigureServices(IServiceCollection services) {
    var cert = new X509Certificate2(File.ReadAllBytes("./dalion.local.pfx"), "CertP@ss123", X509KeyStorageFlags.Exportable);
    
    services
        ...
        .AddHttpMessageSignatureVerification(
            Client.Create(
                id: "e0e8dcd638334c409e1b88daf821d135",
                name: "Sample console app",
                SignatureAlgorithm.CreateForVerification(cert)
            )
        );
}
```

There are a number of convenience overloads to the _AddHttpMessageSignatureVerification_ and `Client.Create` methods. Use the ones that suits your needs best.

In this example, for simplicity, we register the clients inline, during composition.
As an alternative, you can inject `IClientStore` into a helper service that would perform client registrations. An example:

```cs
public class ClientCreator {
    private readonly IClientStore _clientStore;
    
    public ClientCreator(IClientStore clientStore) {
        _clientStore = clientStore ?? throw new ArgumentNullException(nameof(clientStore));
    }

    public Task Create(KeyId keyId, string name, string secret) {
        if (string.IsNullOrEmpty(secret)) throw new ArgumentException("Value cannot be null or empty.", nameof(secret));
        if (string.IsNullOrEmpty(name)) throw new ArgumentException("Value cannot be null or empty.", nameof(name));
        
        var newClient = new Client(
            id: keyId,
            name: name,
            signatureAlgorithm: SignatureAlgorithm.CreateForVerification(secret, HashAlgorithmName.SHA512),
            nonceLifetime: TimeSpan.FromMinutes(5),
            clockSkew: TimeSpan.FromSeconds(30),
            requestTargetEscaping: RequestTargetEscaping.RFC3986,
            claims: new Claim(SignedHttpRequestClaimTypes.Role, "user.read"));

        return _clientStore.Register(newClient);
    }
}
```

Obviously, we do not recommend storing sensitive keys and secrets in your source code, as some samples do.

## Configure MongoDbClientStore

The `MongoDbClientStore` is included in the _Dalion.HttpMessageSigning.Verification.MongoDb_ package. Install into your .NET Core or .NET Framework project:

```bash
dotnet add package Dalion.HttpMessageSigning.Verification.MongoDb
```

or

```ps
PM> Install-Package Dalion.HttpMessageSigning.Verification.MongoDb
```

And register it in your IoC container:

```cs
public void ConfigureServices(IServiceCollection services) {
    services
        .AddHttpMessageSignatureVerification()
        .AddMongoDbClientStore(provider => new MongoDbClientStoreSettings {
            ConnectionString = "mongodb://localhost:27017/HttpMessageSigningDb",
            CollectionName = "known_clients",
            ClientCacheEntryExpiration = TimeSpan.FromMinutes(3),
            SharedSecretEncryptionKey = "The_Big_S3cr37"
        });
}
```

The `ClientCacheEntryExpiration` property specifies the amount of time that `Client`s are cached in memory. During that time, the Mongo collection is not queried when verifying signatures.
You can disable in-memory caching by setting this property to `TimeSpan.Zero`.

The `SharedSecretEncryptionKey` property specifies the symmetric key to use when encrypting the HMAC key for storage in MongoDB.
To disable HMAC key encryption, omit this setter, or specify `SharedSecretEncryptionKey.Empty`.
This setting has no effect on storing Clients using `RSA` or `ECDsa` signature algorithms.

There are a number of convenience overloads to the _AddMongoDbClientStore_ method. Use the one that suits your needs.

## Client registration

The `IClientStore` has a method to register clients: 

```cs
public Task Register(Client client) {
    ...
}
```

You have the option to call this method to add new clients, at application startup, or expose it through an API for dynamic client registration.

Obviously, we do not recommend storing sensitive keys and secrets in your source code, as some samples do.

## Roll your own

You can create your own store by implementing the `Dalion.HttpMessageSigning.Verification.IClientStore` interface.

```cs
public class MyCustomClientStore : IClientStore {
    public Task Register(Client client) {
        ...
    }

    public Task<Client> Get(KeyId id) {
        ...
    }
	
    public void Dispose() {
        ...
    }
}
```

Register it in your IoC container:

```cs
public void ConfigureServices(IServiceCollection services) {
    services
	    .AddHttpMessageSignatureVerification()
	    .AddSingleton<IClientStore, MyCustomClientStore>();
}
```

## Samples

A sample is available in the repository source: [ASP.NET Core web application (.NET Core 3.1)](https://github.com/DavidLievrouw/HttpMessageSigning/tree/master/src/AspNetCoreWebApplication)

