# Personal launch — RC.2 dependency and preservation gates

The personal project consumes the standalone public Cypher archive. It does not depend on Cypher's promotional site, café art, Brindle, or DSD. No real contacts or messages are needed for release verification.

## Pin

- Version: `0.1.0-rc.2` (controlled pre-release, not a newly built binary)
- Source commit: `9fc9f2d01cb2fa2c7fd46b1448a2e1a050de08df`
- [Archive](https://github.com/rockdogstudios/mcp-cypher/raw/9fc9f2d01cb2fa2c7fd46b1448a2e1a050de08df/release/cypher-0.1.0-rc.2/cypher-0.1.0-rc.2-linux-amd64.tar.gz)
- Archive SHA-256: `c75a3ab75218669cd2217b67909c1a0be47427e6d8a1da6cd2f9db50d39fb168`
- Packaged gateway SHA-256: `9a605ee1f5a24f9ddea706a220d2c62d8d2e5fd2be6f20bf49563b7bbc689137`
- Exact archive checked 2 December: 21 Python conformance tests including official TypeScript MCP SDK and independent Go peer; all three Go transport tests passed.

## 2 December initial staging readback (historical; no secrets read)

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

## 2 December subsequent readback — active RC.2 confirmed

A new read-only check after initial staging found that the active gateway had already moved to `/opt/cypher-0.1.0-rc.2/bin/cypher-gateway`. Its **running executable** SHA-256 `9a605ee1f5a24f9ddea706a220d2c62d8d2e5fd2be6f20bf49563b7bbc689137` matches the published and staged archive. The active release VERSION is `0.1.0-rc.2`. No rollout action was taken by the readback.

- All three existing services remain active. The backend selects `/opt/cypher/runtime/local_backend.py`; all seven runtime Python files and all three SQL schemas in that installed directory and the active RC.2 release are byte-identical to the separately staged RC.2. No backend migration or restart is indicated merely to adopt RC.2.
- Local canonical-SNI discovery returns the exact published contract SHA-256 `f943eef78ffcea029d2abd5e1e3d5513c0983e8a6ced8f0ee94f7cba9e18fbc1`; an unauthenticated owner identity request returns 401. Neither check reads any owner data or proves the existing bearer remains usable.
- The public canonical URL still returns HTTP 302 to the prior domain forwarding. The gateway listens only on loopback `:8443`, Caddy owns wildcard `:443`, and its Layer 4 module remains absent. No isolated compatible public listener is demonstrated.
- The exact public archive and tag were also reverified. Do not redo the gateway switch or replace the existing grant. No new provider purchase, paid hosting, new install or ingress change is authorized by this readiness check.

**Current gate:** preserve the active RC.2 gateway and the compatible existing backend. Verify owner access and recovery custody, then resolve only the canonical public ingress path. Steps 1 and 3 below are retained for future remediation if the active binary ceases to match; they are not required now.

## Bounded rollout and recovery reference

1. Stage the pinned archive in a **new** release directory using `prepare-cypher` and verify VERSION and binary digest. Do not overwrite `/opt/cypher` while it serves the current owner. Keep installed unit files, owner env, credential drop-ins, identity keys, sqlite DB and existing grant unchanged.
2. Before switching the active executable, confirm a recent verified owner-controlled encrypted backup and off-host restore. Verify the current owner client and its existing bearer (not by displaying or copying it). Record status codes and scope result only; do not echo tokens, database rows, identity-key bytes or decrypted grants. Keep the current running release available for immediate rollback. Do not inject a temporary owner grant into the live install just to test it.
3. Compare the staged and running backend/schema and unit commands. Confirm schema compatibility and exact runtime paths. If data migration is needed, obtain a separate migration plan. Coordinate a short Cypher-only maintenance window; stop the gateway first, preserve the durable backend state, point only the Cypher unit commands to the staged release, start backend then gateway. Verify local TLS, exact `/install/v1` contract bytes, owner access with the same existing bearer, ungranted calls denied, and independent synthetic peer workflow. If verification fails, revert the Cypher-only unit commands and restart the original release; preserve database and credentials. Do not change Caddy in this step.
4. Public route remains a separate gate. The gateway must receive original TLS for peer certificate proof. Current shared Caddy does not have the Layer 4 listener wrapper; current DNS/forwarding is not a Cypher route. Use an independently verified dedicated address/listener or an approved exact-SNI TCP pass-through with all unmatched hosts preserved, offline validation, maintenance approval and rollback evidence. An ordinary HTTP reverse proxy or a redirect is not a working peer route. Do not replace the shared listener or edit unrelated ingress/DNS as part of this launch handoff. Verify exact hostname TLS, endpoint discovery, scoped owner access and two synthetic peer exchanges over intended public ingress before changing only the target hostname's DNS. Verify existing unrelated services remain healthy and retain their previous DNS/proxy settings.

**Gate:** public launch is not complete until the canonical HTTPS MCP and `/install/v1` return the installed contract, owner access is preserved, and enrolled peer TLS works. Staging and existing local private service remain independent of public address cutover. Stop before production changes if recovery, owner access, or compatible dedicated routing cannot be verified.
