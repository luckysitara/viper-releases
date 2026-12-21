# Security Policy & Release Verification

## Authorized Use Only
Viper is a professional security testing platform intended strictly for authorized penetration testing, defensive security auditing, bug bounty engagements, and research. Never test systems without explicit permission from the system owner.

## Verifying Signed Releases (GPG + SHA-256)
Every official release binary and `SHA256SUMS.txt` is signed with Viper's Ed25519 release signing key:

- **Key Name:** `Viper Release Signing (Official Viper Hardened Releases) <releases@viper.security>`
- **Fingerprint:** `CBC8630D4192872878B962D8B1F966215FD272B4`
- **Public Key:** [`VIPER-RELEASE-SIGNING-KEY.asc`](VIPER-RELEASE-SIGNING-KEY.asc)

Verify downloaded release files before installing:

```bash
# 1. Import official public signing key
gpg --import VIPER-RELEASE-SIGNING-KEY.asc

# 2. Verify cryptographic signature on checksums (or any individual artifact .asc)
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt

# 3. Verify SHA-256 hashes of downloaded files
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## Reporting Vulnerabilities
If you discover a security issue in Viper itself, please open a private security advisory on GitHub rather than filing a public issue.
