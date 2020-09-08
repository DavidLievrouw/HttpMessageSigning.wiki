This page describes the configuration required to [verify signatures in an ASP.NET Core application](Verifying-signatures-in-an-ASP.NET-Core-application).

## Installation

```bash
dotnet add package Dalion.HttpMessageSigning.Verification.AspNetCore
```

or

```ps
PM> Install-Package Dalion.HttpMessageSigning.Verification.AspNetCore
```

## Configuration without authentication middleware

Add the following to your DI configuration:

```cs
public static void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpMessageSignatureVerification(provider => {
            var clientStore = new InMemoryClientStore();
            clientStore.Register(new Client(
                new KeyId("e0e8dcd638334c409e1b88daf821d135"),
                "HttpMessageSigningSampleHMAC",
                SignatureAlgorithm.CreateForVerification("yumACY64r%hm"),
                TimeSpan.FromMinutes(3),
                TimeSpan.FromSeconds(30),
                RequestTargetEscaping.RFC3986,
                new Claim(SignedHttpRequestClaimTypes.Role, "users.read")));
            return clientStore;
        });
}
```

This method registers an in-memory _IClientStore_ instance. This store contains a list of all known clients, and their signature settings.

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
| ```NonceLifetime``` | The time span during which a nonce value is considered to be blocked. | ```TimeSpan.FromMinutes(5)```
| ```ClockSkew``` | The clock skew tolerance between client and server. | ```TimeSpan.FromMinutes(1)```
| ```RequestTargetEscaping``` | The method of escaping the value of the (request-target) pseudo-header. Possible methods are `RFC3986` (default), `RFC2396`, `Unescaped` or `OriginalString`. | ```RequestTargetEscaping.RFC3986```
| ```Claims``` | A list with additional claims that will be added to the _ClaimsPrincipal_, upon successful signature verification | ```new[] {new Claim("target-audience", "customers"), new Claim("role", "documents.read")}```

## Usage without authentication middleware

When configured, an _IRequestSignatureVerifier_ is registered in your composition root. Example usage in a web application:

```cs
public class HttpRequestSignatureParser {
    private readonly IRequestSignatureVerifier _requestSignatureVerifier;
    private readonly IHttpContextAccessor _httpContextAccessor;
    private readonly ILogger<HttpRequestSignatureParser> _logger;

    public HttpRequestSignatureParser(
        IRequestSignatureVerifier requestSignatureVerifier,
        IHttpContextAccessor httpContextAccessor,
        ILogger<HttpRequestSignatureParser> logger) {
        _requestSignatureVerifier = requestSignatureVerifier ?? throw new ArgumentNullException(nameof(requestSignatureVerifier));
        _httpContextAccessor = httpContextAccessor ?? throw new ArgumentNullException(nameof(httpContextAccessor));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public async Task Verify(HttpRequest request) {
        var options = new SignedRequestAuthenticationOptions {
            Realm = "Sample application",
            OnSignatureParsed = (httpRequest, signature) => {
                _logger.LogDebug("Parsed signature for client with key '{0}'.", signature.KeyId);
                return Task.CompletedTask;
            }
        };
        var verificationResult = await _requestSignatureVerifier.VerifySignature(request, options);

        var httpContext = _httpContextAccessor.HttpContext;
        if (verificationResult is RequestSignatureVerificationResultFailure verificationFailure) {
            _logger.LogWarning(verificationFailure.Failure.Exception, "Request signature verification failed. See exception for details.");
            httpContext.Response.StatusCode = (int) HttpStatusCode.Unauthorized;
        }
        else if (verificationResult is RequestSignatureVerificationResultSuccess success) {
            _logger.LogInformation("Successfully verified signature for identity {0}.", success.Principal.Identity.Name);
            httpContext.User = success.Principal;
        }
    }
}
```

This manual verification can be used in any kind of application. But most of the time, this will be used in [OWIN](http://owin.org) or [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core).
For your convenience, we provide middleware for each of those.

## Configuration with authentication middleware

Add the following to your DI configuration. Notice the additional lines to add registrations for the authentication middleware:

```cs
public void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpMessageSignatureVerification(provider => {
            var clientStore = new InMemoryClientStore();
            clientStore.Register(new Client(
                new KeyId("e0e8dcd638334c409e1b88daf821d135"),
                "HttpMessageSigningSampleHMAC",
                SignatureAlgorithm.CreateForVerification("yumACY64r%hm"),
                TimeSpan.FromMinutes(3),
                TimeSpan.FromSeconds(30),
                RequestTargetEscaping.RFC3986,
                new Claim(SignedHttpRequestClaimTypes.Role, "users.read")));
            return clientStore;
        })
	// Add registrations for authentication middleware
        .AddAuthentication(SignedHttpRequestDefaults.AuthenticationScheme)
        .AddSignedRequests(options => {
            options.Realm = "Sample web application";
        });
}
```

The _AddHttpMessageSignatureVerification_ is the same as without authentication middleware.

Add the following middleware in your application:

```cs
public void Configure(IApplicationBuilder app, IWebHostEnvironment env) {
    app
        ...
        .UseAuthentication()
        .UseAuthorization();
}
```

## Usage with authentication middleware

The above configuration enables custom authentication middleware in the ASP.NET Core pipeline. You can then use the features of ASP.NET Core authentication, e.g. using the `[Authorize]` attribute on controllers:

```cs
[ApiController]
[Route("userinfo")]
[Authorize]
public class UserInfoController : Controller {
    [HttpGet("")]
    [Produces(MediaTypeNames.Application.Json)]
    public IActionResult GetUserClaims() {
        return Ok(User.Claims.Select(c => new {
            c.Type, c.Value
        }));
    }
}
```

When the signature verification succeeds, an _AuthenticationTicket_ with an authenticated _ClaimsPrincipal_ is produced. 

When the signature verification fails, a 401 - Unauthorized response code is returned, including a `WWW-Authenticate` header.

## Samples

A sample is available in the repository source: [ASP.NET Core web application (.NET Core 3.1)](https://github.com/DavidLievrouw/HttpMessageSigning/tree/master/src/AspNetCoreWebApplication)
