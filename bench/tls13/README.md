# TLS 1.3 on loopback

This standalone Hirsel client measures the shipping `tls.connect_profiled`
and established `std.net` send and receive paths. Every connection must
authenticate localhost with the fixture CA, use TLS 1.3 and X25519, select
the requested cipher, and complete without resumption or early data.
It does not depend on the workspace's TLS 1.2 library.

## Standalone run

From this directory, prepare a short-lived local CA and server with OpenSSL 3.
Use a new scratch directory for each fixture. The client grant pins the exact
CA file, so rebuilding is necessary after rotating the CA.

```sh
src=$PWD
work=$(mktemp -d)
cd "$work"
umask 077
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -noenc \
  -days 2 -subj /CN=LoopbackCA -keyout ca.key -out ca.pem \
  -addext basicConstraints=critical,CA:TRUE -addext keyUsage=critical,keyCertSign,cRLSign
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -noenc \
  -subj /CN=localhost -out leaf.csr -keyout leaf.key
printf 'subjectAltName=DNS:localhost\nbasicConstraints=critical,CA:FALSE\nkeyUsage=critical,digitalSignature\nextendedKeyUsage=serverAuth\n' >leaf.ext
openssl x509 -req -in leaf.csr -CA ca.pem -CAkey ca.key -CAcreateserial \
  -days 1 -extfile leaf.ext -out leaf.pem
pin=$(sha256sum ca.pem | cut -d' ' -f1)
"${HIRSEL:-hirsel}" build --release "$src" --grant Stdin --grant Stdout \
  --grant Clock --grant ReadOnlyDir=. \
  --grant "Net=Connect 127.0.0.1/32 1024-65535;Tls localhost 1024-65535 Roots=sha256:$pin" -o stream
pwd
openssl s_server -accept 127.0.0.1:28424 -tls1_3 -groups X25519 \
  -ciphersuites TLS_AES_128_GCM_SHA256 -cert leaf.pem -key leaf.key \
  -num_tickets 0 -rev -naccept 32
```

Once OpenSSL prints `ACCEPT`, run the client in a second terminal in the
printed scratch directory.

```sh
./stream probe 1 1200 128 28424 32
```

Arguments after `probe` are suite, line size including newline (3 to 16384),
timed round trips per connection, port and fresh connection count. Match the
suite to the server's single `-ciphersuites` value and the connection count
to `-naccept`.

| Suite | OpenSSL name |
|---|---|
| 1 | `TLS_AES_128_GCM_SHA256` |
| 2 | `TLS_AES_256_GCM_SHA384` |
| 3 | `TLS_CHACHA20_POLY1305_SHA256` |

JSON is emitted only after byte-for-byte verification of every reversed
line. Each connection gets one untimed exchange. Divide `handshakes` by
`handshake_ns / 1e9` for full handshakes/s, excluding TCP connect. Divide
`bytes_each_way` by `roundtrip_ns / 1e9` for one direction's bytes/s,
including the turnaround, server reversal and client comparison. The
180-second deadline covers the entire invocation. Delete the scratch
fixture when done.

## Matching clients

The same binary implements the live `pair` executable's `objstore` protocol.
Put the prebuilt executable alongside `stream` and the fixture, with the
standalone server stopped. On Linux, select two idle physical cores with
access to user-mode perf counters.

```sh
./pair --only objstore --cores 6,7 --samples 9 >tls.csv
```

The harness starts its own OpenSSL server on an ephemeral loopback port
and alternates this client (`direct`) and an OpenSSL client. The
`handshake` case stops after TLS connect and carries no application data.
The `get` and `put` cases each verify an untimed exchange and every timed
exchange on the same connection. Client and server independently construct
the expected HTTP bytes. Both check headers and the full synthetic body.
Compute object bytes/s from `bytes * iters * 1e9 / wall_ns`. Sizes of 1200,
16384 and 8388608 bytes are payload sizes. TLS may split the HTTP bytes
across records. These measurements include transport and verification.
