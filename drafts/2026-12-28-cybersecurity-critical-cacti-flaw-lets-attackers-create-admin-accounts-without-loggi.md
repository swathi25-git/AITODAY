---
date: 2026-12-28
category: Cybersecurity
status: draft
source: "https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html"
---

# Critical Cacti Flaw Lets Attackers Create Admin Accounts Without Logging In on Some Nginx Setups

**Category:** Cybersecurity

**Original source:** https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html

---

# Critical Security Flaw in Cacti Allows Unauthorized Admin Account Creation

Network administrators using the Cacti monitoring tool are being urged to review their security configurations following the disclosure of a critical vulnerability. The flaw, which was officially documented on the Cacti project’s GitHub page yesterday, allows unauthenticated attackers to create new administrator accounts on affected systems.

### Understanding the Vulnerability
The security gap stems from a specific interaction between the Cacti software and certain Nginx web server configurations. According to the advisory, the issue arises when Nginx is set up to pass requests to PHP-FPM without first verifying that the requested file actually exists on the server.

By exploiting this misconfiguration, an attacker can bypass standard authentication protocols. Once the bypass is successful, the attacker can create a permanent administrator account, effectively granting them full control over the network monitoring platform without ever needing a legitimate login.

### Who is at Risk?
The vulnerability impacts Cacti versions 1.2.0 through 1.2.31. Because Cacti is widely used for monitoring network performance and infrastructure, the ability for an unauthorized user to gain administrative access poses a significant risk to the integrity of the monitored network.

It is important to note that this is not a universal flaw for all Cacti users. The exploitability of the system is contingent on the specific way the web server handles incoming requests. If your Nginx configuration is set to validate file existence before passing requests to the PHP processor, your environment may not be susceptible to this specific attack vector.

### Recommended Actions
If you are managing a Cacti instance, you should prioritize the following steps:

1.  **Verify your version:** Check if your installation falls within the 1.2.0 to 1.2.31 range.
2.  **Audit your server configuration:** Review your Nginx settings to ensure that the server is configured to check for the existence of files before processing requests via PHP-FPM.
3.  **Monitor the Cacti GitHub:** Keep a close watch on the official Cacti project repository for further guidance, patches, or mitigation instructions provided by the developers.

### Conclusion
This discovery highlights the importance of secure server configuration in addition to keeping software up to date. While the vulnerability is severe, it is limited to specific deployment environments. Administrators should verify their current server setup immediately and apply any recommended security patches as soon as they become available to ensure their monitoring infrastructure remains secure against unauthorized access.

---

## Editor verification

- [ ] Verify facts against the original source.
- [ ] Check names, dates and statistics.
- [ ] Review copyright and image permissions.
- [ ] Approve before publishing.
