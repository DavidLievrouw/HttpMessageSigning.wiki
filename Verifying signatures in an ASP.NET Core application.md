This page describes the configuration required to [verify signatures in an ASP.NET Core application](Verify-signatures-in-an-ASP.NET-Core-application).

## Basics
The receiving party (the server) needs to verify the signature of the received request. It does this by inspecting the _Authorization_ header of the incoming request.

```
Authorization="SignedHttpRequest keyId=\"e0e8dcd638334c409e1b88daf821d135\",algorithm=\"hmac-sha256\",created=1584002579,expires=1584002639,headers=\"(request-target) dalion-app-id date digest\",signature=\"Aicb7f9SKhD8aQAiA6ywM/+cu1g69hgjXZi5XVtwzog=\""
```

The authorization header contains a _KeyId_, which the server can use to identity the client that is sending the request. In its configuration, it can query the configuration of the client, so that signature verification can occur.

Verification occurs by recalculating the signature, based on the incoming request and the signing settings of the client. When the calculated signature matches the one that is in the incoming request, the signature is considered to be verified.

Upon successful verification, a response is returned that contains a _ClaimsPrincipal_. It contains claims that can be used in authorization code on the server.
Upon failed verification, a response is returned that contains the cause of the failure. This is useful for logging purposes.

Samples are available in the repository source.

## Installation

_Dalion.HttpMessageSigning.Verification.AspNetCore_ is a `netcoreapp3.1` package. Install into your ASP.NET Core project:

```bash
dotnet add package Dalion.HttpMessageSigning.Verification.AspNetCore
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
                new Claim(SignedHttpRequestClaimTypes.Role, "users.read")));
            return clientStore;
        });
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
        var verificationResult = await _requestSignatureVerifier.VerifySignature(request);

        var httpContext = _httpContextAccessor.HttpContext;
        if (verificationResult is RequestSignatureVerificationResultFailure failure) {
            _logger.LogWarning(failure.SignatureVerificationException, "Request signature verification failed. See exception for details.");
            httpContext.Response.StatusCode = (int) HttpStatusCode.Unauthorized;
        }
        else if (verificationResult is RequestSignatureVerificationResultSuccess success) {
            _logger.LogInformation("Successfully verified signature for identity {0}.", success.Principal.Identity.Name);
            httpContext.User = success.Principal;
        }
    }
}
```

The _ClaimsPrincipal_ will contain a number of claims:
  - `appId`: The _KeyId_ of the client for which the signature was verified.
  - `name`: The descriptive name of the client, as configured in the _Client_ settings.
  - `version`: The version number of the signature verification library that performed the verification.
  - Any additional claims that you configured in the _Client_ settings.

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

The _ClaimsPrincipal_ will contain a number of claims:
  - `appId`: The _KeyId_ of the client for which the signature was verified.
  - `name`: The descriptive name of the client, as configured in the _Client_ settings.
  - `version`: The version number of the signature verification library that performed the verification.
  - Any additional claims that you configured in the _Client_ settings.

When the signature verification fails, a 401 - Unauthorized response code is returned, including a `WWW-Authenticate` header.

## Digest header

This library has the ability to verify that the request body has not been tampered with. It uses a _Digest_ header for this. 

```
Digest="SHA-256=RA1E8y/pYWwNhV2Emk+DxFNr9m9P4N/SlMsEOBfgsGc="
```

When the client sends a _Digest_ header with the request, and it is part of the verified _Headers_ (according to the _Authorization_ header value), this value will also be verified.

