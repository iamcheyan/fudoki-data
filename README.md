# Fudoki Data

Public resources and configuration for [Fudoki](https://github.com/iamcheyan/fudoki).

- `config/sync.json` describes the default sync target and file format for the browser extension.
- `sync/fudoki-v1.enc.json` is created by the extension on first sync. It contains encrypted articles and reading preferences, never plaintext personal data or credentials.

To sync, open **GitHub 双向同步** in the extension, select a repository you can write to, enter a fine-grained GitHub token scoped to that repository (Contents: Read and write) and a strong random sync passphrase. Use the same passphrase on every device. Public repositories expose ciphertext, file sizes, and commit history; use a private repository if that metadata is sensitive. Never commit tokens or plaintext personal documents.

This default repository is for its owner; other users should select their own repository, not share a token or a passphrase.
