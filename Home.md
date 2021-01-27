![Logo of Dalion](https://dalion.eu/dalion128.png)

# HttpMessageSigning

A C# implementation of the "Authorization" scheme of the IETF Internet-Draft [Signing HTTP Messages](https://tools.ietf.org/html/draft-ietf-httpbis-message-signatures-00).

# Motivation
When communicating over the Internet using the HTTP protocol, it can be desirable for a server or client to authenticate the sender of a particular message.  It can also be desirable to ensure that the message was not tampered with during transit. The Signing HTTP Messages Internet-Draft describes a way for servers and clients to simultaneously add authentication and message integrity to HTTP messages by using a digital signature.

This repository is a C# implementation of that specification.

# Quick start

#### [Super-Duper-Happy-Paths](Super-Duper-Happy-Paths)
This page contains some [Super-Duper-Happy-Paths](Super-Duper-Happy-Paths).

#### [NuGet packages](NuGet-packages)
This page contains an index of the supported [NuGet packages](NuGet-packages).

# Signing

#### [Signing requests](Signing-requests)
This page describes the configuration required to [signing requests](Signing-requests).

# Verifying

#### [Verifying signatures basics](Verifying-signatures-basics)
This page describes the [verify signatures basics](Verifying-signatures-basics).

#### [Registering clients](Verifying-signatures-registering-clients)
This page describes how to [add registered Clients](Verifying-signatures-registering-clients).

#### [Verifying signatures in an ASP.NET Core application](Verifying-signatures-in-an-ASP.NET-Core-application)
This page describes the configuration required to [verify signatures in an ASP.NET Core application](Verifying-signatures-in-an-ASP.NET-Core-application).

#### [Verifying signatures in an OWIN application](Verifying-signatures-in-an-OWIN-application)
This page describes the configuration required to [verify signatures in an OWIN application](Verifying-signatures-in-an-OWIN-application).

## Storage

#### [Server-side storage](Server-side-storage)
This page describes scenarios for [server-side storage](Server-side-storage).

# Deep dive

#### [Supported cryptographic algorithms](Supported-algorithms)
This page describes the [supported cryptographic algorithms](Supported-algorithms).

#### [Load-balanced environments](Load-balanced-environments)
This page describes scenarios for [configurations for load-balanced environments](Load-balanced-environments).

# Contribute

#### [Extensibility](Extensibility)
This page describes the [extensibility points](Extensibility).
