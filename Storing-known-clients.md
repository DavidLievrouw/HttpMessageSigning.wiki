This page describes scenarios for [storing clients and their secrets](Storing-known-clients).

## Basics

When validating signatures, the server will calculate the expected signature, and compare it to the one that was sent by the client.
To do this, the server needs to be aware of the signing settings and configuration of that client. We need a _store_, which contains a list of known _clients_, with their signing configuration: A _ClientStore_.

A signature contains a _KeyId_ value, that can be used to uniquely identify the client that sends the request. The server will use that value to look up the registered _Client_.

We currently provide a couple of implementations of a _ClientStore_:
  - `InMemoryClientStore`: Store in an in-memory cache.
  - `MongoDbClientStore`: Store in MongoDB.
  - `SqlServerClientStore`: Store in Sql Server.

More implementations could be added in the future, and you can to roll your own.

## Configure InMemoryClientStore

When doing IoC registrations for verification, the default `InMemoryClientStore` is registered automatically.

The `InMemoryClientStore` is included in the `Dalion.HttpMessageSigning.Verification` package. You do not need to install anything else.

Specify the `IClientStore` in your IoC container. Register clients by using the `.UseClient()` method.

```cs
public static void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpMessageSignatureVerification()
        .UseClient(
            Client.Create(
                new KeyId("e0e8dcd638334c409e1b88daf821d135"),
                "Sample client",
                SignatureAlgorithm.CreateForVerification(hmacSecret: "yumACY64r%hm"))
        );
}
```

There are a number of convenience overloads to the `Client.Create` method. Use the one that suits your needs best.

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
        
        var newClient = Client.Create(
            keyId,
            name,
            SignatureAlgorithm.CreateForVerification(hmacSecret: "yumACY64r%hm"),
            options => options.Claims = new[] {new Claim(SignedHttpRequestClaimTypes.Role, "user.read")});

        return _clientStore.Register(newClient);
    }
}
```

Obviously, we do not recommend storing sensitive keys and secrets in your source code, as some samples do.

## Configure MongoDbClientStore

The `MongoDbClientStore` is included in the _Dalion.HttpMessageSigning.Verification.MongoDb_ package. Install into your .NET Core or .NET Framework project:

See [Load-balanced environments](Load-balanced-environments) for further instructions.

## Configure SqlServerClientStore

The `SqlServerClientStore` is included in the _Dalion.HttpMessageSigning.Verification.SqlServer_ package. Install into your .NET Core or .NET Framework project:

See [Load-balanced environments](Load-balanced-environments) for further instructions.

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
	    .UseClientStore(new MyCustomClientStore());
}
```

Several overloads of the `.UseClientStore()` are available. Use the one that suits your needs best.

## Samples

A sample is available in the repository source: [ASP.NET Core web application (.NET 5)](https://github.com/DavidLievrouw/HttpMessageSigning/tree/master/src/AspNetCoreWebApplication)

