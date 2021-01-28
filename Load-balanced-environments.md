This page contains information about [usage in load-balanced environments](Load-balanced-environments).

## Multi-instance environments

When configuring signature verification in multi-instance environments, you need to share the state about registered _Clients_ and used _Nonce_ values.
By default, this data is stored in-memory. There is an `InMemoryClientStore` and an `InMemoryNonceStore`.

When working with multiple distributed instances, this data cannot be stored in memory, as this is limited to one instance.

It needs to be offloaded. You can use the alternatives as a [Distributed Cache](https://en.wikipedia.org/wiki/Distributed_cache#:~:text=In%20computing%2C%20a%20distributed%20cache,database%20and%20web%20session%20data.).

You have a couple of options:
- You can [implement the `IClientStore` and `INonceStore` yourself](Server-side-storage#roll-your-own-client-store).
- You can use any of the [alternatives](Server-side-storage#First-party-options) that we support.

See [Server-side storage](Server-side-storage) for more information.