# First owner on Thoth — historical OAuth-mode procedure

**Not for the existing owner.** On 2 December the active gateway was configured for local-bearer mode. Use [the RC.2 handoff](LOCAL-BEARER.md) to preserve that owner access. Only use this recipe for an explicitly approved fresh OAuth install.

Use a short-lived bearer access token with a Streamable HTTP MCP client. The installed Cypher 0.1.0-rc.1 gateway calls an authenticated HTTPS token-introspection endpoint on every owner request. A bearer-capable client needs no browser callback. This recipe creates one fresh Keycloak realm with two separate confidential clients and binds the gateway to one verified subject. Thoth already has the owner identity, encrypted identity keys, SQLite database and private backend. [RFC 7662](https://www.rfc-editor.org/rfc/rfc7662) · [Keycloak endpoints](https://www.keycloak.org/securing-apps/oidc-layers)

## Provision these three things

1. **A private administrative login to a new, production HTTPS Keycloak installation or managed tenant** where you may create the realm `cypher-personal`. Have the HTTPS base accessible from both Colossus and Thoth with a trusted certificate. This is an explicit new dependency for this concrete recipe. A managed tenant may charge for hosting. Use its private admin console. The helper generates the realm, client registrations, random secrets, audience mappings and scopes. [Keycloak server configuration](https://www.keycloak.org/server/configuration-production)
2. **A trusted full-chain PEM and its matching private key for `mcp.ryanprentiss.com`**, available to your owner account as protected local files. Obtain them from your chosen CA. ACME DNS-01 can issue the hostname certificate before cutover by validating a TXT value at `_acme-challenge.mcp.ryanprentiss.com`. Plan renewal into the two named gateway credentials and a restart of Cypher's gateway. [DNS-01](https://letsencrypt.org/docs/challenge-types/)
3. **Owner-controlled storage on Colossus and a token-capable MCP client.** Use a private, preferably encrypted owner home for the registration files. The existing pinned `thoth` SSH alias is used only to provision Cypher. For recovery, designate an off-host backup directory on owner-controlled storage and a separate password manager or offline recovery medium. Store a fresh Fernet key (32 random bytes, URL-safe base64) and an independent strong passphrase there. The packaged recovery guide names the two secrets and gives the checkpoint/restore commands. Verify a restore from the off-host copy before inviting a real contact. [Installation and recovery handoff](README.md)

## One copy-ready procedure

Run this on Colossus as the owner, using Bash and Python 3. The script prompts in your terminal for the new issuer URL and the two local PEM paths. It requires working SSH access to the installed host and its existing private backend. It performs a first installation only.

```sh
cd /home/romeo/_Projects/ryanprentiss-me && ./first-owner
```

When prompted, open **Create realm** in your private Keycloak admin console and import the locally generated `cypher-personal-realm.json` into a **new** realm. Enter the resulting HTTPS issuer ending in `/realms/cypher-personal`. The import contains client secrets. Keep it on owner-controlled storage and remove the import copy after verifying the installation and securing the credentials. [Keycloak realm administration](https://www.keycloak.org/docs/latest/server_admin/)

The first invocation requests only `identity.read`. It obtains a five-minute token via client credentials, checks discovery and introspection, checks the canonical audience and verifies rejection of an unknown token. It binds the returned owner service-account subject in `gateway.json`. Only the gateway config, its dedicated introspection credential, and its TLS chain/key are installed on Thoth. The script starts the private gateway and verifies a real authenticated identity request with canonical Host/SNI before enabling it. It leaves DNS and shared Caddy alone. An authenticated probe failure rolls back the newly installed gateway files. Keep the existing identity/database when retrying.

**Connect the owner client after routing is verified.** Use `https://mcp.ryanprentiss.com/mcp` as the Streamable HTTP URL and load `access.token` from the private workstation directory into the client's bearer-header setting. For Codex, one-time registration is `codex mcp add cypher --url https://mcp.ryanprentiss.com/mcp --bearer-token-env-var CYPHER_OWNER_TOKEN`. Set that variable only in the local client process, for example `CYPHER_OWNER_TOKEN="$(cat "$store/access.token")" codex`, where `store="${XDG_DATA_HOME:-$HOME/.local/share}/me-cypher-owner"`. Keep shell tracing off. Refresh with `./owner-setup token "$store" "$issuer" identity.read`, using the same HTTPS realm issuer. Set the fresh token for the next connection. Add `contacts.manage` for invitations, `contacts.read` for listing and `messages.read messages.write` for correspondence only when needed. Keep scope grants explicit. The `cypher-owner.secret` credential can mint new tokens and belongs exclusively with the owner. Rotate it if lost, invalidate outstanding grants at the issuer and verify refusal; its replacement does not change the existing SQLite identity.

**Browser-only clients later.** Register a separate public OAuth client with an exact callback, authorization code with PKCE S256 and the canonical resource audience. Use an MCP-compatible authorization-server adapter if the provider needs RFC 8707 resource handling or discovery translation. Bind only the authorized human subject. The initial service-account subject and a human login generally differ. Switch the gateway’s single subject deliberately after verifying the new binding, then retire the old grant. [MCP authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)

## One bounded Caddy decision

**Approve exact-host TCP pass-through on port 443 for `mcp.ryanprentiss.com` during a shared Caddy maintenance window, subject to preflight and rollback below.** Thoth’s running Caddy 2.6.2 lacks the Layer 4 listener wrapper. The RC obtains an enrolled peer’s certificate from the original TLS connection, verifies key possession and checks the exact certificate against SQLite. An ordinary HTTP proxy creates a new connection. Owner OAuth success through that proxy would leave the peer protocol broken.

Merge the following into the existing TCP 443 server’s listener wrappers, ahead of its TLS handler. Preserve existing wrappers and all unmatched sites. This fragment is for the module-enabled build; it has not been applied or validated against Thoth’s full live Caddy configuration.

```caddyfile
servers :443 {
    listener_wrappers {
        layer4 {
            @personal tls sni mcp.ryanprentiss.com
            route @personal {
                proxy 127.0.0.1:8443
            }
        }
        tls
    }
}
```

Pin compatible Caddy/module versions, compare the module inventory, save the current binary/config and authoritative DNS records, and validate the merged configuration offline. During cutover, a binary replacement/restart can briefly interrupt HTTPS for other sites. Check an existing site and verify canonical TLS, scoped owner discovery and enrolled peer delivery using address overrides before changing DNS. Complete the off-host restore check. Then change only the canonical MCP record to Thoth and repeat the public checks. On failure restore the saved binary/config, restart Caddy and verify existing sites; if DNS changed, restore its prior record set. Keep SQLite and the encrypted checkpoint. No new proxy service or IP is required; maintenance time and custom-build updates are the ongoing impact. [Caddy listener wrappers](https://github.com/mholt/caddy-l4/blob/master/docs/servers.md)

**Verification.** On Colossus, a fresh Keycloak 26.8.2 realm from the helper and the pinned gateway passed real HTTPS token issuance, introspection, MCP initialization and scoped tool discovery. The identity call returned 200, an ungranted invitation 403, an invalid token 401, and a freshly scoped invitation 200. Tests used a disposable SQLite owner. The production realm, PEMs, off-host custody and public route are owner-provisioned. The existing Thoth synthetic interoperability and restore results remain in the installation handoff.
