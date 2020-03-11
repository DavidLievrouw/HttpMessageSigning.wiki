# HttpMessageSigning

![Logo of Dalion](https://dalion.eu/dalion128.png)

A C# implementation of the "Authorization" scheme of the IETF Internet-Draft [Signing HTTP Messages](https://tools.ietf.org/html/draft-cavage-http-signatures-12).

# Contents

### [Signing requests](Signing-requests.md)
This page describes the configuration required to [signing requests](Signing-requests.md).

### [Verifying signatures](Verify-signatures.md)
This page describes the configuration required to [verify request signatures](Verify-signatures.md) manually, without middleware.

### [ASP.NET Core authentication middleware](ASP.NET-Core-authentication-middleware.md)
This page describes the configuration required to [verify request signatures using custom ASP.NET Core authentication middleware](ASP.NET-Core-authentication-middleware.md).

### [OWIN authentication middleware](OWIN-authentication-middleware.md)
This page describes the configuration required to [verify request signatures using custom OWIN authentication middleware](OWIN-authentication-middleware.md).

### [Storing known clients](Storing-known-clients.md)
This page describes scenarios for [storing clients and their secrets](Storing-known-clients.md).
