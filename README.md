# nas-registry

The signed catalogue NAS (Nova App Store) polls for updates.
`registry.json` is Ed25519-signed; NAS verifies the signature against its
pinned public key before trusting a single byte. `registry-pubkey.txt`
records the public key (the private key never lives in any repo).
