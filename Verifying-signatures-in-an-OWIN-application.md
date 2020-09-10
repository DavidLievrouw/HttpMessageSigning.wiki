This page describes the configuration required to [verify signatures in an OWIN application](Verifying-signatures-in-an-OWIN-application).

## Installation

```bash
dotnet add package Dalion.HttpMessageSigning.Verification.Owin
```

or

```ps
PM> Install-Package Dalion.HttpMessageSigning.Verification.Owin
```

## Configuration

Create a class that builds an IoC container, using the [Microsoft.Extensions.DependencyInjection](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection/) package.
An example:

```cs
public static class IocStartup {
    public static IServiceProvider BuildServiceProvider() {
        var services = new ServiceCollection();

        services
            .AddLogging(builder => {
                builder
                    .SetMinimumLevel(LogLevel.Trace)
                    .AddConsole();
            })
            .AddHttpMessageSignatureVerification(
                Client.Create(
                    id: "e0e8dcd638334c409e1b88daf821d135",
                    name: "Sample console app",
                    hmacSecret: "yumACY64r%hm",
                    hashAlgorithm: HashAlgorithmName.SHA256,
                    options => {
                        options.Claims = new[] {
                            new Claim(SignedHttpRequestClaimTypes.Role, "users.read")
                        };
                    }
                )
            );

        return services.BuildServiceProvider();
    }
}
```

This method registers an _IClientStore_ instance. This store contains a list of all known clients, and their signature settings.

Multiple overloads of _AddHttpMessageSignatureVerification_ are available. Use the one that suits you best.

There are several implementations of the _IClientStore_. The _InMemoryClientStore_ in included in the _Verification_ core package. 
You can also roll your own, by implementing the interface. [Contributions are appreciated](https://github.com/firstcontributions/first-contributions).

A _Client_ represents a known application (by the server). It also contains the information that is necessary for signature verification.
See [storing clients and their secrets](Storing-known-clients) for more information.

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

The following example registers the authentication middleware in the OWIN pipeline, and adds some callbacks for logging:

```cs
public void Configuration(IAppBuilder app) {
    var iocContainer = IocStartup.BuildServiceProvider();
    
    app
        .UseHttpRequestSignatureAuthentication(new SignedHttpRequestAuthenticationOptions {
            Realm = "Sample OWIN application",
            RequestSignatureVerifier = iocContainer.GetRequiredService<IRequestSignatureVerifier>(),
            OnIdentityVerified = successResult => {
                var identity = (ClaimsIdentity) successResult.Principal.Identity;
                Console.WriteLine("Identity '{0}' was authenticated by the request signature.", identity.Name ?? "[NULL]");
                return Task.CompletedTask;
            },
            OnIdentityVerificationFailed = failure => {
                Console.WriteLine("The request signature could not be verified. Authentication failed: {0}", failure.SignatureVerificationException.Message);
                return Task.CompletedTask;
            }
        })
		...
}
```

The `Realm` and `RequestSignatureVerifier` properties are required. The registered callbacks are optional.

## Usage

The above configuration enables custom authentication middleware in the OWIN pipeline.

In this example, we use [ASP.NET WebApi](https://dotnet.microsoft.com/apps/aspnet/apis) to define our endpoints.
Because of the `Authorize` attribute, access is only granted for requests that have a valid signature.

```cs
[Authorize(Roles = "user.read")]
public class UserInfoController : ApiController {
    public IHttpActionResult Get() {
        var authenticatedUser = User as ClaimsPrincipal;
        if (authenticatedUser == null) return Unauthorized();
		
        return Ok(
            authenticatedUser.Claims
                .Select(c => new {
                    c.Type, c.Value
                })
                .ToList());
    }
}
```

When the signature verification succeeds, an _AuthenticationTicket_ with an authenticated _ClaimsPrincipal_ is produced.

When the signature verification fails, a 401 - Unauthorized response code is returned, including a `WWW-Authenticate` header.

## Samples

A sample is available in the repository source: [OWIN web application (.NET Framework 4.7.2)](https://github.com/DavidLievrouw/HttpMessageSigning/tree/master/src/OwinApplication)
