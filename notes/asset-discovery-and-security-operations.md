# Asset Discovery and Security Operations — Study Notes

Source: Full Sail cybersecurity coursework, summarized for personal study. Supplemental technical explanations are identified below.

## Asset discovery
Inventory data, authorized hardware, installed software, users and physical infrastructure. Identify IT, OT and IoT assets. Record hardware specifications, software and user details to support detection, prevention and incident response. Identify sensitive customer, employee, financial and proprietary data before selecting protections.

## Lab startup
1. Start ORLfirewall and wait for Linux login.
2. Start ORLserver1 and wait for Windows login.
3. Start remaining systems.
Supplemental explanation: firewall readiness supports routing and network security; server readiness supports dependent services such as DNS, DHCP or directory services if configured. Confirm actual roles in the lab.

## Tools
Jira is replaced by an Excel ticket tracker due to licensing changes; Wazuh is unavailable due to update compatibility issues. Nessus performs vulnerability scans; Splunk supports log analysis. Supplemental: Nmap is a network discovery and port scanning tool used in reconnaissance; Advanced IP Scanner identifies connected devices and IP addresses. Exact quiz wording is unconfirmed.

## Licensing and governance
Entra ID (formerly Azure AD): Free provides basic identity capabilities, P1 adds advanced access capabilities, P2 adds advanced risk and privileged access capabilities. Defender for Cloud protects cloud and hybrid workloads; Intune manages devices; Purview supports compliance and governance. One ecosystem does not imply one license covers every feature.
Four risks: cost, feature restrictions, shelfware, contractual noncompliance. Example: 10,000 users × $5/month = $600,000/year. Technical access does not equal legal permission. Licensing belongs in governance, risk, compliance, architecture, procurement and supply-chain management.

## Nessus
Web port 8834. Course expects 20 licensed hosts; verify Settings > About. If five hosts or activation requested, obtain the educational license and allow updates to complete. Green New Scan button indicates readiness. If absent, follow course service-update procedure and contact support if unresolved.

Credentials and private lab access details intentionally omitted.
