# Public Sign Check Action

[![Action CI](https://github.com/pubsign/check-action/actions/workflows/ci.yml/badge.svg)](https://github.com/pubsign/check-action/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

The official GitHub Action to verify `_pubsign` DNS TXT anchors, `/.well-known/pubsign` Ed25519 JWKS, and RFC 9421 + RFC 9530 signed responses in CI.

## Requirements

- GitHub Actions runner (`ubuntu-latest`, `macos-latest`, or `windows-latest`)

## Usage

Add this step to any workflow to verify your domain's `_pubsign` deployment on every push or schedule:

```yaml
- name: Verify _pubsign domain record
  uses: pubsign/check-action@v1
  with:
    domain: example.com
```

## Documentation & Support

- Specification & guides: https://pubsign.org
- Protocol repository: https://github.com/pubsign/pubsign
- Security disclosures: [Security Policy](https://github.com/pubsign/.github/blob/main/SECURITY.md)

## License

Apache License 2.0. See [LICENSE](LICENSE).
