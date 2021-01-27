This page describes how to [add registered Clients](Verifying-signatures-registering-clients).

## During composition

The easiest way to add registered clients, is to add them using the `.UseClient()` method. E.g.

```cs
public static void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpMessageSignatureVerification()
        ...
        .UseClient(
            Client.Create(
                new KeyId("e0e8dcd638334c409e1b88daf821d135"),
                "Sample client",
                SignatureAlgorithm.CreateForVerification(hmacSecret: "yumACY64r%hm"))
        );
}
```

There are a number of convenience overloads to the `Client.Create` method. Use the one that suits your needs best.

## At run-time

The Clients are not always known at composition time, of course. You might expose endpoints that allow you to dynamically register clients while the application is running. Below is an example.

You can inject `IClientStore` into a helper service that would perform client registrations.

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

You could use this in an MVC controller, and expose endpoints to register clients at run-time.

> **Note** 
> 
> Obviously, we do not recommend storing sensitive keys and secrets in your source code, as some samples do.
