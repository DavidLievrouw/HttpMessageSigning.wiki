# HttpMessageSigning

![Logo of Dalion](https://dalion.eu/dalion128.png)

A C# implementation of the "Authorization" scheme of the IETF Internet-Draft [Signing HTTP Messages](https://tools.ietf.org/html/draft-cavage-http-signatures-12).

# Contents

### [Signing requests](SigningRequests.md)
This page describes the configuration required to [signing requests](SigningRequests.md).

### [Verifying signatures](VerifyingSignatures.md)
This page describes the configuration required to [verify request signatures](VerifyingSignatures.md) manually, without middleware.

### [ASP.NET Core authentication middleware](AspNetCoreAuthenticationMiddleware.md)
This page describes the configuration required to [verify request signatures using custom ASP.NET Core authentication middleware](AspNetCoreAuthenticationMiddleware.md).

### [OWIN authentication middleware](OwinAuthenticationMiddleware.md)
This page describes the configuration required to [verify request signatures using custom ASP.NET OWIN authentication middleware](OwinAuthenticationMiddleware.md).

### [Storing known clients](StoringKnownClients.md)
This page describes scenarios for [storing clients and their secrets](StoringKnownClients.md).
