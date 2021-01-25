This page describes the [extensibility points](Extensibility).

# Help wanted

Want to [contribute](https://github.com/firstcontributions/first-contributions)? We need help in the following domains.

- Additional target stacks for verification: [WebApi](https://dotnet.microsoft.com/apps/aspnet/apis), [NancyFx](http://nancyfx.org), ...
- Additional target stacks for storing clients and nonces: [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-2019), [Redis](https://redis.io), [Azure Key Vault](https://azure.microsoft.com/en-us/services/key-vault/), ...
- Improve the documentation.
- Performance testing and optimization.
- Security review and testing.

# Extensibility: Additional target stacks for verification
Currently, we have support for [ASP.NET Core](Verifying-signatures-in-an-ASP.NET-Core-application) and [Owin](Verifying-signatures-in-an-OWIN-application) applications.

## To create a custom verification stack

Add a reference to the `Verification` NuGet package in your project:

```bash
dotnet add package Dalion.HttpMessageSigning.Verification
```

or

```ps
PM> Install-Package Dalion.HttpMessageSigning.Verification
```

We recommend that you wrap the `IRequestSignatureVerificationOrchestrator` interface in your service:
```cs
    /// <summary>
    ///     Represents a service that orchestrates tasks for verifying a request signature.
    /// </summary>
    public interface IRequestSignatureVerificationOrchestrator : IDisposable {
        /// <summary>
        ///     Verify the signature of the specified request.
        /// </summary>
        /// <param name="request">The request and its signature to verify.</param>
        /// <returns>The result of the verification, success or failure.</returns>
        Task<RequestSignatureVerificationResult> VerifySignature(HttpRequestForVerification request);
    }
```

Parse your input to an instance of `HttpRequestForVerification`, and pass it to the `IRequestSignatureVerificationOrchestrator`. It will return a generic verification result. That will contain the validated principal upon success, or information about the verification failure.

As an example, see the [ASP.NET Core wrapper](https://github.com/DavidLievrouw/HttpMessageSigning/blob/master/src/HttpMessageSigning.Verification.AspNetCore/RequestSignatureVerifier.cs).

# Extensibility: Additional target stacks for storing clients and nonces

Currently, we support [in-memory](Storing-known-clients), [Sql Server](Storing-known-clients) and [MongoDb](Storing-known-clients) storage.

You can implement a custom target, by performing the following steps:

## Clients

Add a reference to the `Verification` NuGet package in your project:

```bash
dotnet add package Dalion.HttpMessageSigning.Verification
```

or

```ps
PM> Install-Package Dalion.HttpMessageSigning.Verification
```

Implement the `IClientStore` interfaces:
```cs
    /// <summary>
    /// Represents a store that the server can query to obtain client-specific settings for request signature verification.
    /// </summary>
    public interface IClientStore : IDisposable {
        /// <summary>
        /// Registers a <see cref="Client"/>, and its settings to perform <see cref="Signature"/> verification.
        /// </summary>
        /// <param name="client">The entry that represents a known client.</param>
        Task Register(Client client);
        
        /// <summary>
        /// Gets the registered <see cref="Client"/> that corresponds to the specified identifier.
        /// </summary>
        /// <param name="clientId">The identifier of the registered client to get.</param>
        /// <returns>The registered client that corresponds to the specified identifier.</returns>
        Task<Client> Get(KeyId clientId);
    }
```

We recommend that you write some optional syntactical sugar.
Write an extension method to register it as the `IClientStore` in your IoC container, e.g.
```cs
    public static IHttpMessageSigningVerificationBuilder UseRedisClientStore(this IHttpMessageSigningVerificationBuilder builder) {
        return builder.UseClientStore(new RedisClientStore());
    }
```

Several overloads of the `.UseClientStore()` method are available. Use the one that suits your needs best.

## Nonces

Add a reference to the `Verification` NuGet package in your project:

```bash
dotnet add package Dalion.HttpMessageSigning.Verification
```

or

```ps
PM> Install-Package Dalion.HttpMessageSigning.Verification
```

Implement the `INonceStore` interface:
```cs
    /// <summary>
    /// Represents a store that the server can use to check nonce validity, avoiding replay attacks.
    /// </summary>
    public interface INonceStore : IDisposable {
        /// <summary>
        /// Registers usage of the specified <see cref="Nonce"/> value.
        /// </summary>
        /// <param name="nonce">The <see cref="Nonce"/> that is received from a client.</param>
        Task Register(Nonce nonce);
        
        /// <summary>
        /// Gets the <see cref="Nonce"/> value with a matching string, that was previously sent by the <see cref="Client"/>, identified by the specified <see cref="KeyId"/>. 
        /// </summary>
        /// <param name="clientId">The identifier of the client to get the value for.</param>
        /// <param name="nonceValue">The nonce string value that was sent.</param>
        /// <returns></returns>
        Task<Nonce> Get(KeyId clientId, string nonceValue);
    }
```

We recommend that you write some optional syntactical sugar.
Write an extension method to register it as an `INonceStore` in your IoC container, e.g.

```cs
    public static IHttpMessageSigningVerificationBuilder UseRedisNonceStore(this IHttpMessageSigningVerificationBuilder builder) {
        builder.Services.AddSingleton<INonceStore, RedisNonceStore>();
        return builder;
    }
```

# Extensibility: Overriding creation of `ClaimPrincipal` instances

PR [#23](https://github.com/DavidLievrouw/HttpMessageSigning/pull/23) by [zacuke](https://github.com/zacuke) added the ability to override the default implementation of the `IClaimsPrincipalFactory` interface.

You can roll your own implementation. E.g.

```cs
internal class MyCustomClaimsPrincipalFactory : IClaimsPrincipalFactory {
    public ClaimsPrincipal CreateForClient(Client client) {
        if (client == null) throw new ArgumentNullException(nameof(client));
        
        var additionalClaims = new[] {new Claim("my-claim", "user.read")};

        return new ClaimsPrincipal(
            new ClaimsIdentity(
                new[] {
                    new Claim(SignedHttpRequestClaimTypes.AppId, client.Id),
                    new Claim(SignedHttpRequestClaimTypes.Name, client.Name ?? client.Id),
                    new Claim(SignedHttpRequestClaimTypes.Version, "1.0")
                }.Concat(additionalClaims),
                "my-custom-auth-scheme",
                SignedHttpRequestClaimTypes.Name,
                SignedHttpRequestClaimTypes.Role));
    }
}
```

And register it in your IoC container. E.g.

```cs
public static void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpMessageSignatureVerification()
        ...
        .UseClaimsPrincipalFactory(new MyCustomClaimsPrincipalFactory());
}
```

There are several overloads to the `.UseClaimsPrincipalFactory()` method. Use the one that suits your needs best.

> Note: The `.UseClaimsPrincipalFactory()` method is available starting from v6.1. For v6.0 and earlier, use the `services.AddSingleton<IClaimsPrincipalFactory, CustomClaimsPrincipalFactory>()` method instead. And make sure that you add your custom implementation _after_ the `.AddHttpMessageSignatureVerification()` call.
