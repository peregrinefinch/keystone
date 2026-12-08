# Changelog

## 1.0.0

- Hash and check passwords with PBKDF2-SHA256, with rehash detection and an equal-time check for missing accounts.
- Sign and check expiring tokens bound to a purpose and a stamp, with secret rotation.
- Make random secrets, fingerprint them for storage, and compare them in constant time.
