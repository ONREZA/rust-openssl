# DANE bindings on OpenSSL 0.10.82

This branch starts at upstream `openssl-v0.10.82`
(`321ba6c2877ecdd475e4a43043ea8f8f0500e37a`) and carries the existing DANE bindings from
KumoCorp commit `6c36e1c3f61d9393736dafdc51fda8f01f209555`.
The production patch exposes OpenSSL DANE APIs and retains the original
`connector_dane` regression test. It does not change the native OpenSSL library.

The DANE APIs are required by the embedded Kumo SMTP transport and are not
available in the upstream Rust bindings at this release. Remove this patch
when an upstream release exposes the same DANE contract and the consumer's
TLS/DANE qualification passes.

Run `cargo test -p openssl --lib` for the bindings, including `connector_dane`.
The consuming Violet DNS, TLS and SMTP checks remain separate.
