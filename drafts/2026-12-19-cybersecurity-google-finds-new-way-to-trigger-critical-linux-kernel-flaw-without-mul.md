---
date: 2026-12-19
category: Cybersecurity
status: draft
source: "https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html"
---

# Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath TCP

**Category:** Cybersecurity

**Original source:** https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html

---

# Critical Linux Kernel Vulnerability Found Reachable Without Multipath TCP

A recent discovery by Google Project Zero researcher Jann Horn has revealed that a significant security flaw in the Linux kernel is more accessible than previously understood. While the vulnerability was initially associated with Multipath TCP (MPTCP), new testing confirms that it can be triggered over a standard, single TCP connection.

### Why This Matters
For system administrators and cybersecurity professionals, this development changes the risk assessment for Linux-based servers. Previously, it was believed that disabling Multipath TCP—a feature that allows a device to use multiple network paths simultaneously—served as an effective mitigation against this specific kernel flaw. 

Horn’s findings demonstrate that the vulnerability is not confined to MPTCP configurations. By proving that an ordinary TCP connection is sufficient to trigger the flaw, the research highlights a broader attack surface. This means that servers previously considered "out of reach" due to their network settings may still be vulnerable to exploitation if they have not been properly patched.

### The Current Status
The Linux kernel community released a fix for this vulnerability in October. However, the effectiveness of that fix relies on system administrators actively updating their kernels. 

It is important to note that Horn’s recent experiment was conducted on a modified kernel designed to widen the scope of the test. While this confirms the underlying logic of the flaw, readers should verify their specific distribution’s patch notes to ensure they are fully protected. 

### What You Should Verify
Because the technical details of how this flaw manifests can vary depending on the specific kernel version and distribution, IT teams should take the following steps:
*   **Verify Patch Levels:** Check your current Linux kernel version against the security advisories released by your distribution vendor since October.
*   **Review Configuration:** Do not rely on disabling Multipath TCP as a primary security measure. Ensure that the official kernel patch is applied across all production environments.
*   **Monitor Advisories:** Keep an eye on official Linux kernel security mailing lists for any further guidance regarding this specific vulnerability.

### Conclusion
The discovery that this critical flaw can be triggered via standard TCP connections serves as a vital reminder that security configurations are rarely "set and forget." While the fix has been available for months, the ease with which this vulnerability can now be triggered underscores the necessity of maintaining rigorous patch management cycles. If your systems have not been updated since October, prioritizing this kernel update is essential to maintaining network integrity.

---

## Editor verification

- [ ] Verify facts against the original source.
- [ ] Check names, dates and statistics.
- [ ] Review copyright and image permissions.
- [ ] Approve before publishing.
