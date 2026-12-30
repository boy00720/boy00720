Independent developer and security researcher.

Main areas of focus:
- Application security and open-source code auditing
- Backend systems, web security, and developer tooling
- Coordinated vulnerability disclosure

### Published CVEs

Verified public CVE records credited under my name on cve.org (click any CVE ID to inspect the official record and finder credit):

| CVE | Project | Issue | CVSS | Advisory / Fix |
|---|---|---|---|---|
| [CVE-2026-157031](https://www.cve.org/CVERecord?id=CVE-2026-157031) | `joeferner/redis-commander` | Missing authentication via SSO-only configuration (`CWE-306`) | 9.8 Critical | [GHSA-ffqj-cp2f-gx9w](https://github.com/joeferner/redis-commander/security/advisories/GHSA-ffqj-cp2f-gx9w) · [v1.0.2](https://github.com/joeferner/redis-commander/releases/tag/v1.0.2) |
| [CVE-2026-161355](https://www.cve.org/CVERecord?id=CVE-2026-161355) | `chrisbenincasa/tunarr` | Credential exposure via media source URI rebinding (`CWE-522`) | 9.2 Critical (v4.0) | [commit 5abe0e6](https://github.com/chrisbenincasa/tunarr/commit/5abe0e6c9b56e894330b494988e5f613b402a378) · [v2026.12.1](https://github.com/chrisbenincasa/tunarr/releases/tag/v2026.12.1) |
| [CVE-2026-158959](https://www.cve.org/CVERecord?id=CVE-2026-158959) | `zhenorzz/goploy` | Incorrect authorization in namespace user management handlers (`CWE-863`) | 8.8 High | [commit 9713283](https://github.com/zhenorzz/goploy/commit/9713283f6f5d804a7dc3edaf6f787888f9b0e80b) · [v1.20.1](https://github.com/zhenorzz/goploy/releases/tag/v1.20.1) |
| [CVE-2026-159139](https://www.cve.org/CVERecord?id=CVE-2026-159139) | `dagucloud/dagu` | OS command injection via params and preconditions eval (`CWE-78`) | 8.8 High | [PR #4694](https://github.com/dagucloud/dagu/pull/4694) · [v2.29.1](https://github.com/dagucloud/dagu/releases/tag/v2.29.1) |
| [CVE-2026-160206](https://www.cve.org/CVERecord?id=CVE-2026-160206) | `rajnandan1/kener` | Privilege escalation via `manualUpdate` action (`CWE-863`) | 8.8 High | [GHSA-jwm2-xq95-h22p](https://github.com/rajnandan1/kener/security/advisories/GHSA-jwm2-xq95-h22p) · [v4.3.2](https://github.com/rajnandan1/kener/releases/tag/v4.3.2) |
| [CVE-2026-162061](https://www.cve.org/CVERecord?id=CVE-2026-162061) | `gaul/s3proxy` | Denial of service via unbounded `aws-chunked` trailers (`CWE-770`) | 8.7 High (v4.0) | [GHSA-mvq7-7c6p-qh34](https://github.com/gaul/s3proxy/security/advisories/GHSA-mvq7-7c6p-qh34) · [s3proxy-4.4.0](https://github.com/gaul/s3proxy/releases/tag/s3proxy-4.4.0) |
| [CVE-2026-162250](https://www.cve.org/CVERecord?id=CVE-2026-162250) | `websockets/ws` | DoS via unaborted decompression after payload limit exceeded (`CWE-409`) | 7.5 High | [GHSA-8862-65x6-997w](https://github.com/websockets/ws/security/advisories/GHSA-8862-65x6-997w) · [8.23.4](https://github.com/websockets/ws/releases/tag/8.23.4) |
| [CVE-2026-162301](https://www.cve.org/CVERecord?id=CVE-2026-162301) | `biolend83/tubehaus` | Authorization bypass via `public_blocked()` path matching (`CWE-863`) | 7.3 High | [GHSA-6x2j-c7cm-2mqv](https://github.com/biolend83/tubehaus/security/advisories/GHSA-6x2j-c7cm-2mqv) · [v3.1.0](https://github.com/biolend83/tubehaus/releases/tag/v3.1.0) |
| [CVE-2026-158806](https://www.cve.org/CVERecord?id=CVE-2026-158806) | `windmill-labs/windmill` | Missing authorization in approval endpoints (`CWE-862`) | 7.1 High | [PR #12874](https://github.com/windmill-labs/windmill/pull/12874) · [v1.899.0](https://github.com/windmill-labs/windmill/releases/tag/v1.899.0) |
| [CVE-2026-158804](https://www.cve.org/CVERecord?id=CVE-2026-158804) | `chatwoot/chatwoot` | Cross-account Help Center access via Host header (`CWE-639`) | 7.0 High (v4.0) | [PR #16923](https://github.com/chatwoot/chatwoot/pull/16923) · [v4.21.0](https://github.com/chatwoot/chatwoot/releases/tag/v4.21.0) |
| [CVE-2026-159260](https://www.cve.org/CVERecord?id=CVE-2026-159260) | `Lookyloo/lookyloo` | CNAME chain resolution infinite loop DoS (`CWE-835`, `CWE-400`) | 6.9 Medium (v4.0) | [GHSA-xpv3-44ff-62rw](https://github.com/Lookyloo/lookyloo/security/advisories/GHSA-xpv3-44ff-62rw) · [GCVE-1-2026-20199](https://vulnerability.circl.lu/vuln/GCVE-1-2026-20199) · [v1.44.0](https://github.com/Lookyloo/lookyloo/releases/tag/v1.44.0) |
| [CVE-2026-158805](https://www.cve.org/CVERecord?id=CVE-2026-158805) | `windmill-labs/windmill` | Token path scope bypass in folder write handlers (`CWE-863`) | 5.4 Medium | [PR #12947](https://github.com/windmill-labs/windmill/pull/12947) · [v1.902.4](https://github.com/windmill-labs/windmill/releases/tag/v1.902.4) |
| [CVE-2026-160953](https://www.cve.org/CVERecord?id=CVE-2026-160953) | `audiobookshelf/audiobookshelf` | Incorrect authorization via playlist batch add (`CWE-863`) | 5.3 Medium (v4.0) | [commit 69fa8d0](https://github.com/audiobookshelf/audiobookshelf/commit/69fa8d08d402f74ede43e1df5a48667a715b1371) · [v2.39.0](https://github.com/audiobookshelf/audiobookshelf/releases/tag/v2.39.0) |
| [CVE-2026-161936](https://www.cve.org/CVERecord?id=CVE-2026-161936) | `audiobookshelf/audiobookshelf` | Missing authorization via e-reader device registration (`CWE-862`) | 5.3 Medium (v4.0) | [commit 8cbc020](https://github.com/audiobookshelf/audiobookshelf/commit/8cbc020260670961df7e8d7f6e07ca1c80d1ba98) · [v2.39.0](https://github.com/audiobookshelf/audiobookshelf/releases/tag/v2.39.0) |
