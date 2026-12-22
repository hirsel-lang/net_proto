# HAProxy PROXY protocol v1 and v2

[Core types and auto-detect](proxy.hirsel) · [Version 1 codec](v1.hirsel) · [Version 2 codec](v2.hirsel) · [TLV codecs](tlv.hirsel) · [Conformance laws](laws.hirsel)

`hirsel.ai/proxy@1` implements pure, bounded, zero-authority HAProxy PROXY
protocol v1 (human-readable text) and v2 (binary) header codecs per the
HAProxy PROXY protocol specification. It depends only on `std@1` with zero
granted authority.

- **Auto-detect and dispatch:** `parse_header`, `parse_header_with_limits`,
  `encode_header`, `default_limits`, `v2_signature`, `header_local`,
  `header_v1_unknown`.
- **PROXY v1 (text):** `parse_v1`, `parse_v1_with_limits`, `encode_v1` for
  `TCP4`, `TCP6`, and `UNKNOWN` with strict CRLF termination, 107-byte maximum
  line length, exact single-space separation, strict IPv4/IPv6 family
  enforcement, and no leading zeroes on IPv4 octets or decimal ports.
- **PROXY v2 (binary):** `parse_v2`, `parse_v2_with_limits`, `encode_v2`,
  `encode_v2_with_crc32c`, `compute_v2_crc32c` for `LOCAL` and `PROXY`
  commands, `UNSPEC` / `INET` / `INET6` / `UNIX` (108-byte paths, POSIX and
  Linux abstract sockets) address families, and `STREAM` / `DGRAM` protocols.
  A `LOCAL` header whose address block or TLVs do not parse is skipped and
  decodes as `header_local()`. Its limits and any CRC32C are still enforced.
- **TLVs and nested SSL sub-TLVs:** `ALPN`, `AUTHORITY`, `CRC32C` (verified on
  decode and automatically computed on encode), `NOOP`, `UNIQUE_ID` (bounded to
  128 bytes), `SSL` (client flags, verify status, and nested `VERSION`, `CN`,
  `CIPHER`, `SIG_ALG`, `KEY_ALG`, `GROUP`, `SIG_SCHEME`, `CLIENT_CERT`, and
  unknown sub-TLVs), `NETNS`, and unknown TLV preservation under bounded
  `Limits` (`max_header_len`, `max_tlvs`, `max_tlv_value_len`).
- **Lookup helpers:** `tlv_type`, `ssl_sub_tlv_type`, `ssl_has_tls`,
  `ssl_has_cert_conn`, `ssl_has_cert_sess`, `ssl_verified`, `find_alpn`,
  `find_authority`, `find_unique_id`, `find_netns`, `find_ssl`, `find_crc32c`,
  `find_unknown_tlv`, `find_ssl_version`, `find_ssl_cn`, `find_ssl_cipher`,
  `find_ssl_sig_alg`, `find_ssl_key_alg`, `find_ssl_group`,
  `find_ssl_sig_scheme`, `find_ssl_client_cert`.
