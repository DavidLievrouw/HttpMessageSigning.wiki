This page describes how to [add registered Clients](Verifying-signatures-registering-clients).

# What is a Client

A _Client_ represents a known application (by the server). It also contains the information that is necessary for signature verification.
See [storing clients and their secrets](Server-side-storage) for more information.

| Property | Description | Example value | 
| ------ | ------ | ------ |
| ```KeyId``` | An opaque string that is used by the server to identify the known client. | ```new KeyId("e0e8dcd638334c409e1b88daf821d135")```
| ```Name``` | A descriptive name of the client. | ```"My client application"```
| ```SignatureAlgorithm``` | The signature algorithm that is used by the client to sign requests. See [Supported algorithms](Supported-algorithms). | ```new HMACSignatureAlgorithm("s3cr3t", HashAlgorithmName.SHA256)```
| ```Options``` | Additional options of the client. | ```ClientOptions.Default```

The additional `ClientOptions`:

| Property | Description | Example value |
| ------ | ------ | ------ |
| ```NonceLifetime``` | The time span during which a nonce value is considered to be blocked. | ```TimeSpan.FromMinutes(5)```
| ```ClockSkew``` | The clock skew tolerance between client and server. | ```TimeSpan.FromMinutes(1)```
| ```RequestTargetEscaping``` | The method of escaping the value of the (request-target) pseudo-header. Possible methods are `RFC3986` (default), `RFC2396`, `Unescaped` or `OriginalString`. | ```RequestTargetEscaping.RFC3986```
| ```Claims``` | A list with additional claims that will be added to the _ClaimsPrincipal_, upon successful signature verification | ```new[] {new Claim("target-audience", "customers"), new Claim("role", "documents.read")}```

There are several convenience overloads of the `Client.Create` factory method. Use the one that suits your needs best.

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
