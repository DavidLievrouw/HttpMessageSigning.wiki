# HttpMessageSigning - Signing requests
This page describes the configuration required to [signing requests](SigningRequests.md).

## Basics
When signing a request message, an _Authorization_ header is added to a http request. Using this header, the server can verify that it is sent by the known client, and that the content has not been tampered with.

```
Authorization="SignedHttpRequest keyId=\"e0e8dcd638334c409e1b88daf821d135\",algorithm=\"hmac-sha256\",created=1584002579,expires=1584002639,headers=\"(request-target) dalion-app-id date digest\",signature=\"Aicb7f9SKhD8aQAiA6ywM/+cu1g69hgjXZi5XVtwzog=\""
```

Samples are available in the repository source.

## Configuration

Add the following to your DI configuration:

```cs
public static void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpMessageSigning(
            new KeyId("e0e8dcd638334c409e1b88daf821d135"),
            provider => new SigningSettings {
                SignatureAlgorithm = SignatureAlgorithm.CreateForSigning("yumACY64r%hm"),
                DigestHashAlgorithm = HashAlgorithmName.SHA256,
                Expires = TimeSpan.FromMinutes(1),
                Headers = new [] {
                    (HeaderName)"Dalion-App-Id"
                }
            });
}
```

The _KeyId_ is an opaque string that is used by the server to identify the known client. It should be unique for every client application.
The _SigningSettings_ provide the ability to configure the way that messages are signed.

| Property | Required | Description | Example value | 
| ------ | ------ | ------ | ------ |
| ```SignatureAlgorithm``` | yes | The signature algorithm that is used to perform the signing. See [Supported algorithms](#supported-algorithms). | ```new HMACSignatureAlgorithm("s3cr3t", HashAlgorithmName.SHA256)```
| ```Expires``` | false | The timespan after which the signature is considered expired by the server. | ```TimeSpan.FromMinutes(5)```
| ```DigestHashAlgorithm``` | no | The hash algorithm that is used to calculate the digest header value. See [Digest header](#digest-header). | ```HashAlgorithmName.SHA384```
| ```Headers``` | no | The additional headers that should also be included in the signature calculation. | ```new []{(HeaderName)"dalion-app-id" }```
| ```Events``` | no | Adds the ability to configure callbacks when requests are signed. | ``` (message, settings) => {settings.Expires = TimeSpan.FromHours(3); return Task.CompletedTask;} ```

## Usage

When configured, a _RequestSignerFactory_ is registered in your composition root. Example usage:

```cs
public class SignRequestService {
    private readonly IHttpClient<SignRequestService> _httpClient;
    private readonly IRequestSignerFactory _requestSignerFactory;

    public SignRequestService(IRequestSignerFactory requestSignerFactory, IHttpClient<SignRequestService> httpClient) {
        _requestSignerFactory = requestSignerFactory ?? throw new ArgumentNullException(nameof(requestSignerFactory));
        _httpClient = httpClient ?? throw new ArgumentNullException(nameof(httpClient));
    }

    public async Task<HttpResponseMessage> SendSignedRequest(HttpRequestMessage request, CancellationToken cancellationToken) {
        var requestSigner = _requestSignerFactory.CreateFor(keyId: "f1ed1eff7ca4429abe1abbbe9ae6419a");
        await requestSigner.Sign(request);
        return await _httpClient.SendAsync(request, cancellationToken);
    }
}
```

We recommend that you use a delegating handler for your _HttpClient_, instead of manually signing.

## Using a custom [delegating handler](https://www.stevejgordon.co.uk/httpclientfactory-aspnetcore-outgoing-request-middleware-pipeline-delegatinghandlers)

We recommend using a custom delegating handler in your _HttpClient_ pipeline.

```cs
public class SignApiRequestHandler : DelegatingHandler {
    private readonly IRequestSignerFactory _requestSignerFactory;
        
    public SignApiRequestHandler(IRequestSignerFactory requestSignerFactory) {
        _requestSignerFactory = requestSignerFactory ?? throw new ArgumentNullException(nameof(requestSignerFactory));
    }

    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken) {
        var requestSigner = _requestSignerFactory.CreateFor(keyId: "f1ed1eff7ca4429abe1abbbe9ae6419a");
        await requestSigner.Sign(request);
        return await base.SendAsync(request, cancellationToken);
    }
}
```

And wire it up in your composition root:

```cs
public static void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpClient<ApiClient>()
        .AddHttpMessageHandler<SignApiRequestHandler>()
        .Services.AddTransient<SignApiRequestHandler>();
}
```

For more information about delegating handlers, read this [article](https://www.stevejgordon.co.uk/httpclientfactory-aspnetcore-outgoing-request-middleware-pipeline-delegatinghandlers).

## Digest header

This library has the ability to verify that the request body has not been tampered with. It uses a _Digest_ header for this. This _Digest_ header is added to the request and is then taken into account when calculating the request signature.

```
Digest="SHA-256=RA1E8y/pYWwNhV2Emk+DxFNr9m9P4N/SlMsEOBfgsGc="
```

The _SigningSettings_ contain a _DigestHashAlgorithm_ property. When this is set to ```default```, this feature is disabled.
When set to a valid _HashAlgorithmName_ (e.g. ```HashAlgorithmName.SHA256```), the digest header value will be calculated using the specified algorithm. 

When verifying, the server will perform the same calculation, to verify that the body of the request has not been changed by a third party.

This functionality is disabled by default, enable it by setting the _DigestHashAlgorithm_ property of the _SigningSettings_ to a non-default value.

## Supported algorithms

There are multiple possibilities to configure the signing algorithm to use. We support both a symmetric key algorithm (HMAC), and an asymmetric key algorithm (RSA). 

You configure it by assigning a _SignatureAlgorithm_ instance in the _SigningSettings_.

### Symmetric key
We support [HMAC](https://en.wikipedia.org/wiki/HMAC) as symmetric cryptographic algorithm. Client and server share the secret of the client. This is the easiest set-up, but it comes with a greater security risk, because multiple parties know about the secret.

```cs
public static void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpMessageSigning(
            new KeyId("e0e8dcd638334c409e1b88daf821d135"),
            provider => new SigningSettings {
                SignatureAlgorithm = SignatureAlgorithm.CreateForSigning("yumACY64r%hm"),
                ...
            });
}
```

Several overloads of the _CreateForSigning_ method are available. Use the one that suits you best.

You can also just "new up" a SignatureAlgorithm, if you prefer:

```cs
var signatureAlgorithm = new HMACSignatureAlgorithm("yumACY64r%hm", HashAlgorithmName.SHA512);
```

### Asymmetric key
If you do not want to share your private symmetric key between client and server, you can use the [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) asymmetric cryptographic algorithm. Most usages use an X.509 certificate.

The advantage of this approach is that the server only needs to know the public key of the client. The client is the only party that knows about the private key, so that's inherently more secure.

```cs
public static void ConfigureServices(IServiceCollection services) {
    var cert = new X509Certificate2(File.ReadAllBytes("./dalion.local.pfx"), "CertP@ss123", X509KeyStorageFlags.Exportable);
    
    services
	    ...
        .AddHttpMessageSigning(
            new KeyId("4d8f14b6c4184dc1b677c88a2b60bfd2"),
            provider => new SigningSettings {
                SignatureAlgorithm = SignatureAlgorithm.CreateForSigning(cert)
            });
}
```

Several overloads of the _CreateForSigning_ method are available. Use the one that suits you best.

You can also just "new up" a SignatureAlgorithm, if you prefer:

```cs
var cert = new X509Certificate2(File.ReadAllBytes("./dalion.local.pfx"), "CertP@ss123", X509KeyStorageFlags.Exportable);
var publicKeyParams = cert.GetRSAPublicKey().ExportParameters(false);
var privateKeyParams = cert.GetRSAPrivateKey().ExportParameters(true);
var signatureAlgorithm = new RSASignatureAlgorithm(HashAlgorithmName.SHA256, publicKeyParams, privateKeyParams);
```

This enables another use-case: When the client sends its public key with the request, the sever doesn't have to know the client beforehand. The server can just verify the signature using the key that the client sent.
This way, clients can register themselves with the server, without the server needing to know the clients beforehand. Want it? [Contribute](https://github.com/firstcontributions/first-contributions)!
