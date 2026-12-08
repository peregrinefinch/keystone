# Keystone

[![Package Version](https://img.shields.io/hexpm/v/keystone?style=for-the-badge&color=75618E)](https://hex.pm/packages/keystone)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fkeystone.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://keystone.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/peregrinefinch/keystone/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/peregrinefinch/keystone/actions/workflows/test.yml)

Password hashing and signed, expiring tokens for Pooka: PBKDF2-SHA256
password storage, single-purpose links for password resets and email
confirmation, and random keys stored by fingerprint.

## Installation

```sh
pooka add keystone
```

## Usage

```pooka
module main

import keystone/password
import keystone/token

main() {
  let assert Ok(stored) = password.hash("correct horse battery staple")
  assert password.verify("correct horse battery staple", stored)

  // A reset link that dies after an hour, or when the password changes.
  let link = token.sign("server secret", "password-reset", "42", stored, 3600)
  assert token.verify(["server secret"], "password-reset", link, stored) == Ok("42")
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
