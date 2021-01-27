This page describes the use of the [In-Memory Storage](In-memory-storage) strategy.

## Prerequisites

This strategy is registered an pre-configured when referencing the `Dalion.HttpMessageSigning.Verification` package. You do not need to add anything else.

```bash
dotnet add package Dalion.HttpMessageSigning.Verification
```

or

```ps
PM> Install-Package Dalion.HttpMessageSigning.Verification
```

## Client store configuration

Register verification in your IoC container. This implies the use of the `InMemory` strategy. No additional configuration is needed. E.g.

```cs
public static void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpMessageSignatureVerification();
}
```

When doing IoC registrations for verification, the default `InMemoryClientStore` is registered automatically.

## Nonce store configuration

Register verification in your IoC container. This implies the use of the `InMemory` strategy. No additional configuration is needed. E.g.

```cs
public static void ConfigureServices(IServiceCollection services) {
    services
        ...
        .AddHttpMessageSignatureVerification();
}
```

When doing IoC registrations for verification, the default `InMemoryNonceStore` is registered automatically.

## Samples

A sample is available in the repository source: [ASP.NET Core web application (.NET 5)](https://github.com/DavidLievrouw/HttpMessageSigning/tree/master/src/AspNetCoreWebApplication)
