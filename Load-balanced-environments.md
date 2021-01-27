This page contains information about [usage in load-balanced environments](Load-balanced-environments).

## Multi-instance environments

When configuring signature verification in multi-instance environments, you need to share the state about registered _Clients_ and used _Nonce_ values.
By default, this data is stored in-memory. There is an `InMemoryClientStore` and an `InMemoryNonceStore`.

When working with multiple distributed instances, this data cannot be stored in memory, and needs to be offloaded.

You have a couple of options:
- You can implement the `IClientStore` and `INonceStore` yourself.
- You can use any of the [alternatives](Server-side-storage) that we provide out-of-the-box.

See [Server-side storage](Server-side-storage) for more information.