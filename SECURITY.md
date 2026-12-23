# Working with CargoChain locally

CargoChain is a university project for a disposable Ganache network. We have not audited it for production use or real funds.

- Use a separate browser profile and test wallet. Anyone can reproduce the deterministic Ganache accounts. Keep the RPC on loopback and keep the terminal output private.
- Use fictional cargo, addresses and remarks. Request data, display names, proof references and payment events are readable on the chain. The demo proof is a public SVG.
- New proof photos are encrypted before upload. Public IPFS gateways can serve the ciphertext to anyone with its CID. Express checks wallet participation before providing a decryption key. The server and its master key are part of this trust model.
- Supabase stores chat text. Row-level security restricts access to participants. Chat has no end-to-end encryption.
- Use a dedicated Supabase development project. The API holds a service-role key and signs wallet sessions with the project's legacy JWT secret. Keep both, the Pinata JWT and the proof master key server-side. Treat every `VITE_*` value as public.
- Keep `.env`, local chain data, uploads, terminal captures and compiled bundles out of Git. Vite output can include public configuration, source maps and machine-specific paths.

If a credential is disclosed, have its owner revoke or rotate it with the provider. Removing the file from Git does not invalidate the credential. Preserve access to the old proof master key securely when migrating existing encrypted proofs.

For a security report, use GitHub's private vulnerability reporting feature if enabled. Avoid posting credentials, personal data, proof files or exploit details in public issues.
