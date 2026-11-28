# Anton Cryptographic Primitive Notes

- **Cipher / AEAD:** `crypto_aead_xchacha20poly1305_ietf`
- **Signatures:** `crypto_sign_ed25519`
- **Policy:** Constant-time primitives only. Zero custom rolled crypto. Especially zero Java `JCE` wrappers.
