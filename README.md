# Hirsel network protocols

This workspace contains pure, zero-authority network protocol packages that
depend only on `std@1`:

- [hirsel.ai/proxy](proxy/) — HAProxy PROXY protocol v1 (text) and v2 (binary)
  codecs with auto-detection, strict address/port/CRLF validation, UNIX socket
  paths, Castagnoli CRC-32C verification/computation, and typed TLV + nested
  SSL sub-TLV support. Builds and tests on `hirsel 0.5.1-pre` and current main.
- [hirsel.ai/tls12](tls12/) — TLS 1.2 client handshake, key schedule and record
  framing. Requires a current Hirsel main build (the published 0.5.x toolchains
  lack `std.tls_handshake`, `std.tls_record` and several signature verification
  functions).

## Verification

Run from the workspace root.

```sh
hirsel fmt --check proxy tls12
hirsel check --workspace .
hirsel test --workspace . --all --rerun --test-timeout 180
hirsel pack proxy -o proxy.hpkg
hirsel pack tls12 -o tls12.hpkg
hirsel audit --frozen
```

On `0.5.x` toolchains, verify `proxy` directly:

```sh
hirsel check proxy
hirsel test proxy --all --rerun --test-timeout 180
hirsel pack proxy -o proxy.hpkg
hirsel audit --frozen
```

Each workspace member has its own version. The manual
[publish workflow](.github/workflows/publish.yml) releases one member at a time.
