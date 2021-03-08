This page describes the [extensibility points](Extensibility).

On this page:
- [Additional target stacks for verification](#Additional-target-stacks-for-verification)
- [Additional target stacks for storing clients and nonces](#Additional-target-stacks-for-storing-clients-and-nonces)
- [Overriding creation of `ClaimsPrincipal` instances](#Overriding-creation-of-ClaimsPrincipal-instances)
- [Reading signatures from a different header](#Reading-signatures-from-a-different-header)
- [Customizing the server-side header parsing](#Customizing-the-server-side-header-parsing)

# Additional target stacks for verification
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

# Additional target stacks for storing clients and nonces

See [Server-side storage](Server-side-storage#roll-your-own-client-store) for more information to roll-your-own.

# Overriding creation of `ClaimsPrincipal` instances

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

# Reading signatures from a different header
[TBA]

# Customizing the server-side header parsing
[TBA]
