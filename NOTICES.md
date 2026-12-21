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
