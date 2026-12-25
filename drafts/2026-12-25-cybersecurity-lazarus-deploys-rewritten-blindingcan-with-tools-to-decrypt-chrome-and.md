---
date: 2026-12-25
category: Cybersecurity
status: draft
source: "https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html"
---

# Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords

**Category:** Cybersecurity

**Original source:** https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html

---

# Lazarus Group Upgrades BLINDINGCAN Backdoor with Advanced Credential-Stealing Capabilities

The North Korea-linked threat actor known as the Lazarus Group—also referred to as Hidden Cobra—has returned to the spotlight with a sophisticated update to its malware arsenal. Cybersecurity researchers have confirmed the deployment of a modernized version of the BLINDINGCAN backdoor, which was recently identified targeting a system in Japan in November 2026.

### A Complete Overhaul
While the new iteration of BLINDINGCAN maintains the familiar command structures and response formats seen in previous versions, the underlying architecture has been entirely rewritten. This is not merely a minor patch; the malware has been rebuilt from the ground up, suggesting a concerted effort by the Lazarus Group to improve operational security and evade detection by modern security software.

The technical upgrades are significant. The new build incorporates X25519 for key agreement, ChaCha20 for encryption, and LZMA for data compression. These additions provide the attackers with more robust, modern cryptographic standards to secure their communications and obfuscate their activities.

### Targeting Browser Credentials
Perhaps the most concerning aspect of this development is the malware’s expanded functionality. The rewritten backdoor now includes specific tools designed to decrypt and harvest passwords stored within the Google Chrome and Microsoft Edge web browsers. 

By targeting these browsers, the Lazarus Group is aiming to gain immediate access to a victim’s digital identity. Once these credentials are compromised, attackers can potentially move laterally through a network, access sensitive corporate accounts, or exfiltrate private data with ease.

### Why This Matters
This development underscores the persistent threat posed by state-sponsored actors. The Lazarus Group continues to evolve its tactics, techniques, and procedures (TTPs) to keep pace with security advancements. By rewriting their tools from scratch, they demonstrate a high level of technical maturity and a commitment to maintaining long-term access to targeted systems.

For organizations, this serves as a critical reminder that even "known" malware families can be transformed into potent new threats. 

### Verification Needed
While the technical details regarding the encryption protocols and the targeting of browser data have been identified by researchers, readers should monitor security bulletins for further analysis on the specific delivery vectors used in this campaign. It remains to be seen whether this updated BLINDINGCAN variant is being deployed globally or if the activity remains localized to specific regions.

### Conclusion
The emergence of a rewritten BLINDINGCAN backdoor highlights the Lazarus Group's ongoing efforts to modernize its cyber-espionage capabilities. With the added ability to decrypt browser passwords, this malware represents a heightened risk to both individual users and enterprise environments. Organizations are encouraged to review their endpoint security posture and remain vigilant against unauthorized credential access.

---

## Editor verification

- [ ] Verify facts against the original source.
- [ ] Check names, dates and statistics.
- [ ] Review copyright and image permissions.
- [ ] Approve before publishing.
