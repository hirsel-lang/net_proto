# Third-party notices

The Hirsel source in this repository is covered by the [MIT license](LICENSE).

## Reference specifications and test vectors (`hirsel.ai/proxy`)

The `hirsel.ai/proxy` implementation is an original pure-Hirsel codec written
from the HAProxy PROXY protocol specification. Selected wire test vectors and
malformed-input edge cases in [`proxy/laws.hirsel`](proxy/laws.hirsel) were
cross-checked against the following upstream specifications and reference test
suites (no third-party source code is vendored):

| Reference | Upstream | Pin / Revision | License |
| --- | --- | --- | --- |
| HAProxy PROXY protocol v1 & v2 specification | [`haproxy/haproxy` (`doc/proxy-protocol.txt`)](https://github.com/haproxy/haproxy/blob/master/doc/proxy-protocol.txt) | Spec revision `2026/04/27` | GPL-2.0 / LGPL-2.1 (specification text & wire format reference) |
| Go `proxyproto` reference test vectors (v1/v2 malformed cases, HAProxy SSL captures, AWS NLB VPCE CRC32C captures) | [`pires/go-proxyproto`](https://github.com/pires/go-proxyproto) | `484aaff156e978a7cc2e6d6f83bffffbe2875719` | Apache-2.0 |
| AWS Network Load Balancer VPCE PROXY v2 capture (via `go-proxyproto/tlvparse/aws_test.go`) | [`aws/elastic-load-balancing-tools`](https://github.com/aws/elastic-load-balancing-tools) | `c8eee30ab991ab4c57dc37d1c58f09f67bd534aa` | Apache-2.0 |
| Rust `ppp` crate reference edge cases | [`misalcedo/ppp`](https://github.com/misalcedo/ppp) | `4564452474b1f080adb71c813f7c81aae81976d9` | Apache-2.0 |

RFC 5246 §§7.3 and 7.4, full non-resuming ECDHE server flight. Cases are indexed by receive stage and handshake type octet, plus ChangeCipherSpec on its own record channel. Protocol facts only.

## Recorded OpenSSL handshakes (`hirsel.ai/tls12`)

[`tls12/openssl_laws.hirsel`](tls12/openssl_laws.hirsel) replays handshakes from
[Go `src/crypto/tls/testdata`](https://github.com/golang/go/tree/go1.22.12/src/crypto/tls/testdata),
recorded against an OpenSSL server. Files and SHA-256 digests:

| Release | File | SHA-256 |
| --- | --- | --- |
| go1.20.14 | `Client-TLSv12-ECDHE-ECDSA-AES-GCM` | `ba46dc7bcb4a46f4bffcce7c8bff93d0b86f9479342f99eba3ba4d6dd0e009ad` |
| go1.20.14 | `Client-TLSv12-ECDHE-ECDSA-AES256-GCM-SHA384` | `2e9273a3905de7d4e6c08b501e600429f5c42486221ade3a7c14b38863939c6f` |
| go1.20.14 | `Client-TLSv12-ECDHE-RSA-CHACHA20-POLY1305` | `5993a4f4eca0e23bb3c5aee71c4621ecf80bb4c48c1f51f99b125f81c366ace6` |
| go1.22.12 | `Client-TLSv12-ECDHE-ECDSA-AES-GCM` | `0ed5e8f49300a3a0701df90125246e867a9926cc5e6e8415ba452ff8fe037543` |
| go1.22.12 | `Client-TLSv12-ECDHE-ECDSA-AES256-GCM-SHA384` | `ef429a2ec2d39cdeae469e80baee8284bfd13663936791639abe5f64f499dd8b` |
| go1.22.12 | `Client-TLSv12-ECDHE-RSA-CHACHA20-POLY1305` | `fddc6ca21c077aea79a846164f24491e32e72928a92d29d2d9d404baa478ef0b` |
| go1.22.12 | `Client-TLSv12-ALPN` | `fcd825b48b0acf3b85da3967fddfc13350d87a2e4324616fedce75a3ce0c160f` |

Copyright 2009 The Go Authors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * Neither the name of Google LLC nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
