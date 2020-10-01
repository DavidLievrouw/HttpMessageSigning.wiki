![Logo of Dalion](https://dalion.eu/dalion128.png)

# HttpMessageSigning

A C# implementation of the "Authorization" scheme of the IETF Internet-Draft [Signing HTTP Messages](https://tools.ietf.org/html/draft-ietf-httpbis-message-signatures-00).

# Motivation
When communicating over the Internet using the HTTP protocol, it can be desirable for a server or client to authenticate the sender of a particular message.  It can also be desirable to ensure that the message was not tampered with during transit. The Signing HTTP Messages Internet-Draft describes a way for servers and clients to simultaneously add authentication and message integrity to HTTP messages by using a digital signature.

This repository is a C# implementation of that specification.

# Contents

#### [Signing requests](Signing-requests)
This page describes the configuration required to [signing requests](Signing-requests).

#### [Supported cryptographic algorithms](Supported-algorithms)
This page describes the [supported cryptographic algorithms](Supported-algorithms).

#### [Verifying signatures basics](Verifying-signatures-basics)
This page describes the [verify signatures basics](Verifying-signatures-basics).

#### [Verifying signatures in an ASP.NET Core application](Verifying-signatures-in-an-ASP.NET-Core-application)
This page describes the configuration required to [verify signatures in an ASP.NET Core application](Verifying-signatures-in-an-ASP.NET-Core-application).

#### [Verifying signatures in an OWIN application](Verifying-signatures-in-an-OWIN-application)
This page describes the configuration required to [verify signatures in an OWIN application](Verifying-signatures-in-an-OWIN-application).

#### [Storing known clients](Storing-known-clients)
This page describes scenarios for [storing clients and their secrets](Storing-known-clients).

#### [Load-balanced environments](Load-balanced-environments)
This page describes scenarios for [configurations for load-balanced environments](Load-balanced-environments).

#### [Extensibility](Extensibility)
This page describes the [extensibility points](Extensibility).

# Help wanted

Want to [contribute](https://github.com/firstcontributions/first-contributions)? We need help in the following domains.

- Additional target stacks for verification: [WebApi](https://dotnet.microsoft.com/apps/aspnet/apis), [NancyFx](http://nancyfx.org), ...
- Additional target stacks for storing clients and nonces: [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-2019), [Redis](https://redis.io), [Azure Key Vault](https://azure.microsoft.com/en-us/services/key-vault/), ...
- Improve the documentation.
- Performance testing and optimization.
- Security review and testing.