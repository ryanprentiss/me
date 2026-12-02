# Personal launch — RC.2 dependency and preservation gates

The personal project consumes the standalone public Cypher archive. It does not depend on Cypher's promotional site, café art, Brindle, or DSD. No real contacts or messages are needed for release verification.

## Pin

- Version: `0.1.0-rc.2` (controlled pre-release, not a newly built binary)
- Source commit: `9fc9f2d01cb2fa2c7fd46b1448a2e1a050de08df`
- [Archive](https://github.com/rockdogstudios/mcp-cypher/raw/9fc9f2d01cb2fa2c7fd46b1448a2e1a050de08df/release/cypher-0.1.0-rc.2/cypher-0.1.0-rc.2-linux-amd64.tar.gz)
- Archive SHA-256: `c75a3ab75218669cd2217b67909c1a0be47427e6d8a1da6cd2f9db50d39fb168`
- Packaged gateway SHA-256: `9a605ee1f5a24f9ddea706a220d2c62d8d2e5fd2be6f20bf49563b7bbc689137`
- Exact archive checked 2 December: 21 Python conformance tests including official TypeScript MCP SDK and independent Go peer; all three Go transport tests passed.

## 2 December readback (no secrets read)

| Item | Observed |
| --- | --- |
| `cypher-backend`, `cypher-gateway`, `caddy` | All active |
| `/opt/cypher/VERSION` | `0.1.0-rc.1` |
| `/opt/cypher/bin/cypher-gateway` digest | `8d12a96f15f82cf03355cddb920b8d9393824afdd50c69e2ebf50846b28450dd` (not the published RC.2) |
| Nonsecret current gateway mode/resource/listener | `local-bearer`, `https://mcp.ryanprentiss.com/mcp`, `127.0.0.1:8443` |
| Existing owner DB, grant credential and TLS pair | Present; contents not read |
| Canonical Host/SNI through loopback `GET /mcp/install/v1` | HTTPS 200 (local route only) |
| Public canonical `GET /mcp/install/v1` | HTTP 302 to previous domain forwarding, not a Cypher installation |
| Caddy Layer 4 module | Not present in module listing |
| Exact RC.2 staged separately | `/opt/cypher-releases/cypher-0.1.0-rc.2`; verified archive SHA, VERSION and gateway SHA; all three original services still active |

The live gateway may be an intermediate local build. The current local grant is already provisioned, so **no fresh OAuth realm, new owner, or credential rotation is needed** merely to stage RC.2. Do not infer that the bearer is usable or that remote peer mTLS works from local discovery. No credential or owner data is included in this project.

## Bounded rollout

1. Stage the pinned archive in a **new** release directory using `prepare-cypher` and verify VERSION and binary digest. Do not overwrite `/opt/cypher` while it serves the current owner. Keep installed unit files, owner env, credential drop-ins, identity keys, sqlite DB and existing grant unchanged.
2. Before switching the active executable, confirm a recent verified owner-controlled encrypted backup and off-host restore. Verify the current owner client and its existing bearer (not by displaying or copying it). Record status codes and scope result only; do not echo tokens, database rows, identity-key bytes or decrypted grants. Keep the current running release available for immediate rollback. Do not inject a temporary owner grant into the live install just to test it.
3. Compare the staged and running backend/schema and unit commands. Confirm schema compatibility and exact runtime paths. If data migration is needed, obtain a separate migration plan. Coordinate a short Cypher-only maintenance window; stop the gateway first, preserve the durable backend state, point only the Cypher unit commands to the staged release, start backend then gateway. Verify local TLS, exact `/install/v1` contract bytes, owner access with the same existing bearer, ungranted calls denied, and independent synthetic peer workflow. If verification fails, revert the Cypher-only unit commands and restart the original release; preserve database and credentials. Do not change Caddy in this step.
4. Public route remains a separate gate. The gateway must receive original TLS for peer certificate proof. Current shared Caddy does not have the Layer 4 listener wrapper; current DNS/forwarding is not a Cypher route. Use an independently verified dedicated address/listener or an approved exact-SNI TCP pass-through with all unmatched hosts preserved, offline validation, maintenance approval and rollback evidence. An ordinary HTTP reverse proxy or a redirect is not a working peer route. Do not replace the shared listener or edit unrelated ingress/DNS as part of this launch handoff. Verify exact hostname TLS, endpoint discovery, scoped owner access and two synthetic peer exchanges over intended public ingress before changing only the target hostname's DNS. Verify existing unrelated services remain healthy and retain their previous DNS/proxy settings.

**Gate:** public launch is not complete until the canonical HTTPS MCP and `/install/v1` return the installed contract, owner access is preserved, and enrolled peer TLS works. Staging and existing local private service remain independent of public address cutover. Stop before production changes if recovery, owner access, or compatible dedicated routing cannot be verified.
