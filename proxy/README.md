# HAProxy PROXY protocol v1 and v2

[Core types and auto-detect](proxy.hirsel) · [Version 1 codec](v1.hirsel) · [Version 2 codec](v2.hirsel) · [TLV codecs](tlv.hirsel) · [Conformance laws](laws.hirsel)

`hirsel.ai/proxy@1` implements pure, bounded, zero-authority HAProxy PROXY
protocol v1 (human-readable text) and v2 (binary) header codecs per the
HAProxy PROXY protocol specification. It depends only on `std@1` with zero
granted authority.

- **Type-safe version-split headers:** `Header = V1(V1Endpoint) | V2(V2Header)`
  makes invalid version, command, family, protocol, and address-shape
  combinations unrepresentable by construction (17/17 valid structural states).
  `Ip4Addr`/`Ip4Pair`, `Ip6Addr`/`Ip6Pair`, and `UnixPair` bind each endpoint
  variant to its exact address family (with `ip4_to_addr`, `addr_to_ip4`,
  `ip6_to_addr`, and `addr_to_ip6` conversions to/from `std.net.Addr`).
- **Auto-detect and dispatch:** `parse_header`, `parse_header_with_limits`,
  `encode_header`, `default_limits`, `v2_signature`, `v2_local`,
  `header_local`, `header_v1_unknown`.
- **PROXY v1 (text):** `parse_v1`, `parse_v1_with_limits`, and total/infallible
  `encode_v1(V1Endpoint) -> Bytes` for `V1Tcp4`, `V1Tcp6`, and `V1Unknown` with
  strict CRLF termination, 107-byte maximum line length, exact single-space
  separation, strict IPv4/IPv6 family enforcement, and no leading zeroes on
  IPv4 octets or decimal ports.
- **PROXY v2 (binary):** `parse_v2`, `parse_v2_with_limits`, `encode_v2`, and
  `compute_v2_crc32c` for `Local` and `Proxy` commands and all 7 defined
  `V2Endpoint` transports (`V2Unspec`, `V2Tcp4`, `V2Udp4`, `V2Tcp6`, `V2Udp6`,
  `V2UnixStream`, `V2UnixDgram`). `V2Header.crc32c: bool` lifts `PP2_TYPE_CRC32C`
  out of `List[Tlv]` so checksum verification on decode and computation on
  encode cannot duplicate or contradict TLVs. A `Local` header whose address
  block or TLVs do not parse is skipped and decodes as `v2_local()`; its limits
  and any CRC32C are still enforced.
- **TLVs and typed SSL flags:** `Alpn`, `Authority`, `Noop`, `UniqueId`
  (bounded to 128 bytes), `Ssl` (`SslInfo` with typed
  `SslFlags { tls, cert_in_conn, cert_in_sess }`, `verify`, and nested
  `SslVersion`, `SslCn`, `SslCipher`, `SslSigAlg`, `SslKeyAlg`, `SslGroup`,
  `SslSigScheme`, `SslClientCert`, and `SslUnknown`), `NetNs`, and
  `UnknownTlv` (with validated `unknown_tlv`/`ssl_unknown_sub_tlv` constructors
  and `is_registered_tlv_type`/`is_registered_ssl_sub_tlv_type` guards) under
  bounded `Limits` (`max_header_len`, `max_tlvs`, `max_tlv_value_len`).
- **Lookup and SSL helpers:** `tlv_type`, `ssl_sub_tlv_type`,
  `ssl_flags_to_byte`, `ssl_flags_from_byte`, `ssl_has_tls`,
  `ssl_has_cert_conn`, `ssl_has_cert_sess`, `ssl_verified` (requiring TLS, a
  presented certificate, and `verify == 0`), `find_alpn`, `find_authority`,
  `find_unique_id`, `find_netns`, `find_ssl`, `find_unknown_tlv`,
  `find_ssl_version`, `find_ssl_cn`, `find_ssl_cipher`, `find_ssl_sig_alg`,
  `find_ssl_key_alg`, `find_ssl_group`, `find_ssl_sig_scheme`,
  `find_ssl_client_cert`.
