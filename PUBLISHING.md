# Publishing `server.json` to the official MCP Registry

Operator notes for (re)publishing `link.obfus/utility-grid`. The private key is
generated locally and **never committed** (see `.gitignore`).

## One-time: prove domain ownership (DNS namespace)

obfus.link publishes under a **DNS/domain namespace** (`link.obfus`, the
reverse-DNS of `obfus.link`), so no GitHub auth is needed — we prove control of
the domain with a TXT record.

```sh
# 1. Generate an ed25519 keypair (keep key.pem secret; it's gitignored)
openssl genpkey -algorithm ed25519 -out key.pem

# 2. Build the TXT record value
echo "v=MCPv1; k=ed25519; p=$(openssl pkey -in key.pem -pubout -outform DER | tail -c 32 | base64)"
```

Add that as a **TXT record on `obfus.link`** at the DNS host (GoDaddy/Vercel),
then wait for propagation.

## Publish

```sh
# Install the CLI (see https://modelcontextprotocol.io/registry/quickstart)
# mcp-publisher: curl / Homebrew / Windows installer

# Refresh $schema to the current version if it has rolled:
mcp-publisher init    # inspect the $schema it emits; reconcile server.json if newer

# Authenticate with the DNS key, then publish:
mcp-publisher login dns --domain obfus.link --private-key key.pem   # confirm flags via --help
mcp-publisher publish                                               # validates + publishes (no review queue)
```

## Notes

- The `remotes[].url` host **must** be on the namespace domain — `obfus.link/mcp` ✓.
- `$schema` versions roll; if `mcp-publisher init` emits a newer schema URL than the
  one in `server.json`, update it before publishing.
- Bump `version` on each meaningful change and re-run `publish`.
- Pre-flight: confirm a real MCP client connects to `https://obfus.link/mcp` (via
  `mcp-remote`) before publishing — a listing that can't connect is worse than none.
- Downstream directories (GitHub MCP Registry, PulseMCP, Glama) ingest from the
  official registry automatically; claim the Glama/PulseMCP listings afterward.
  See the internal `docs/REGISTRY-SUBMISSION.md` in the main repo for the full plan.
