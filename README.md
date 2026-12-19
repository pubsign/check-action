# Public Sign (`_pubsign`) GitHub Action

Check your domain's `_pubsign` DNSSEC TXT anchor, RFC 9530 `Content-Digest`, and RFC 9421 Ed25519 signature automatically on every deploy or schedule.

## Usage

```yaml
- name: Check _pubsign authorship
  uses: pubsign/check-action@v1
  with:
    domain: pubsign.org
    require_dnssec: "true"
```

## Security

- Strict `env:` input binding (zero `${{ inputs.* }}` shell interpolation).
- Zero runtime dependencies (uses Node.js built-in `fetch`).
- Apache-2.0 licensed (`NOTICE` included).
