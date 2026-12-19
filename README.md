# Hirsel network protocols

[hirsel.ai/tls12](tls12/) implements the TLS 1.2 client handshake, key
schedule and record framing in Hirsel. It depends only on `std@1`.

Use a current Hirsel main build. The published 0.5.x toolchains lack
`std.tls_handshake`, `std.tls_record` and several signature verification
functions required by this package.

## Verification

Run from the workspace root.

```sh
hirsel check --workspace .
hirsel test --workspace . --rerun --test-timeout 180
hirsel pack tls12 -o tls12.hpkg
```

Each workspace member has its own version. The manual
[publish workflow](.github/workflows/publish.yml) releases one member at a time.
