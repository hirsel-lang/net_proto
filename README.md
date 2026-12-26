# Hirsel network protocols

This workspace contains two pure, zero-authority network protocol libraries that
depend only on `std@1`:

- [hirsel.ai/proxy](proxy/) — HAProxy PROXY protocol v1 (text) and v2 (binary)
  codecs with auto-detection, strict address/port/CRLF validation, UNIX socket
  paths, Castagnoli CRC-32C verification/computation, and typed TLV + nested
  SSL sub-TLV support. Builds and tests on `hirsel 0.5.1-pre` and current main.
- [hirsel.ai/tls12](tls12/) — TLS 1.2 client handshake, key schedule and record
  framing. Needs Hirsel 0.6.0 or later, for `std.tls_handshake` and
  `std.tls_record`.

The [TLS 1.3 benchmark](bench/tls13/) is a local executable member of the
workspace. It exercises the installed toolchain's live TLS stack on loopback
independently of the TLS 1.2 codec.

## Verification

Run from the workspace root.

```sh
hirsel fmt --check proxy tls12 bench/tls13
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

The manual [publish workflow](.github/workflows/publish.yml) releases
`proxy` and `tls12` independently. The benchmark stays local.
