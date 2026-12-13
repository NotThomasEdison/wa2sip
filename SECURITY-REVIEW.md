# Security Review

**Reviewed:** 2026-12-13  
**Revision:** `9cba4ab0fca576f73f656dff2afca10210b26990`  
**Scope:** Read-only review of the public default-branch source. Runtime traffic and transitive dependencies were not audited.

## Findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | HIGH | `wa2sip/sip/ua.py`, `wa2sip/engine.py` | 711-728, 757-782; 181-195 | Inbound SIP calls are not authenticated, and caller identity is taken from spoofable `P-Asserted-Identity` or `From` headers. A network-reachable attacker who knows an extension may spoof an allowed caller and initiate WhatsApp calls. The SIP listener defaults to all interfaces. | 9/10 |
| 2 | HIGH | `wa2sip/web/app.py`, `wa2sip/settings.py` | 252-264; 63-66, 75 | On an unconfigured instance, the public `/api/setup` endpoint lets the first requester set the administrator password. Since the web server defaults to all interfaces, a reachable attacker could claim the admin account first. | 9/10 |
| 3 | MEDIUM | `wa2sip/web/app.py`, `wa2sip/settings.py`, `README.md` | 223-240; 63-66, 78-79; 78 | The documented HTTP login path sends credentials and session cookies without transport encryption. Cookies are not marked `Secure` on HTTP, allowing interception by a network attacker able to observe traffic. | 9/10 |

## Analytics, outbound connections, and system changes

No evidence of covert analytics or destructive host changes was identified in the reviewed application code. Visible outbound network behavior includes the intended WhatsApp Web client and Piper voice catalog/model downloads from Hugging Face (`agent/index.js:316-333`; `wa2sip/media/piper.py:27-29, 97-106, 137-143`).

## Recommended mitigations

- Authenticate inbound SIP requests or restrict SIP/RTP access to trusted PBX hosts at the network boundary. Do not authorize calls using unverified caller identity headers.
- Protect first-run setup with an out-of-band bootstrap secret or restrict it to loopback/private access until setup is complete.
- Require HTTPS for administrative login/API traffic when used outside a trusted local network.

## Limitations

This review did not execute the software, capture runtime network traffic, or audit transitive dependencies. Findings describe risks in the reviewed source snapshot and may depend on deployment exposure and configuration.
