# File Encryption Decryption Tool

A browser-based tool to encrypt and decrypt files. Files are never uploaded.

**Live demo:** https://madhusudansharma-hub.github.io/File-Encryption-Tool/

## Features
- AES-256-GCM encryption
- PBKDF2-SHA-256 key derivation (600,000 iterations) with random salt and IV
- Tampered files fail to decrypt
- Drag and drop, password strength bar, 500 MB limit

## How to use
1. Choose a file, enter a password (min 8 characters) and click Encrypt.
2. Download the .vlt file.
3. To recover it, open the Decrypt tab and use the same password.

## Limitations
- The original file name is stored unencrypted in the .vlt file.
- A forgotten password cannot be recovered.
- Student project, not security audited.
