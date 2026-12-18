# Security Risk Analysis — Parts B–D: GitLab Inc. Risk Management Implementation Plan, Recommendations & Appendix

> Full deliverable (converted from the final class paper). See [README](README.md) for the executive summary.

## Security Risk Management Implementation Plan of Gitlab Incorporated

**ORGANIZATION DETAILS**

**Organization Name:** GitLab Inc.

**Organization Work:** Headquartered in San Francisco, California (*268 Bush Street \#350, San Francisco, CA 94104-3503*)[^1] and operates as a remote first software company with a global customer base. GitLab’s primary product is a DevSecOps platform used to plan, build, test, secure, and deploy software in one system, which makes the company highly dependent on secure software supply chain operations and tightly governed administrative access to production environments. From an access-risk and cybersecurity perspective, GitLab’s public documentation reflects an identity-centric approach. GitLab documents the use of Okta for single sign-on for access to internal tools and workflows, supporting consistent authentication and auditability. For remote work, GitLab documents the use of **NordLayer** as its VPN solution and recommends using the VPN on untrusted networks such as public Wi-Fi to protect traffic from employee devices.

### I. List Of Cybersecurity Implementation Controls

**I.I Access Control Security Risk Management Implementation Controls and Policies**

> **Access Control Management**

**A.** **Identification Credentials**

- **Employee User IDs:** Each employee is assigned a unique Active Directory or Okta username used for single sign on, logging, and traceability across corporate systems.

- **Email Identifiers:** The corporate email address serves as the primary login principal and audit handle. Aliases are mapped to the principal address but are not used for authentication.

- **Smart Cards and Badges:** Physical badges can encode employee identity for facility access and can be linked to HR records and access lifecycle controls.

- **RFID and Asset Tags:** Radio-frequency tags can be applied to equipment and, where appropriate, zones within labs and production areas to support asset custody and location tracking.

- **Digital Certificates:** Client certificates support VPN and 802.1X network access. Code-signing certificates authenticate firmware and software releases. Device certificates support mutual TLS between trusted components.

- **SSH and API Keys:** Individual SSH key pairs are issued for server and embedded host access. Scoped API keys are issued for service integrations with defined expiry and storage in approved secrets managers.

- **Service and Robot Accounts:** Non-human identities are created for build pipelines, test systems, and automated equipment. These accounts are single-purpose, non-interactive, and governed by time-bound or rotating credentials.

**B. Personal Authentication**

- **Passwords:** Passwords follow a minimum length policy and are checked against known breach corpora. Resets are performed based on risk signals rather than fixed calendar intervals. Password managers are approved to support complexity and uniqueness.

- **PINs:** Short numeric PINs are used in combination with badges for secure rooms and shared operator stations. Local lockouts and short auto-lock timers are enforced.

- **Multi-Factor Authentication:** A second factor is required for remote access, administrative activity, sensitive SaaS applications, and code-release workflows.

- **Token-Based Authentication:** Hardware tokens and application-based tokens generate one-time proofs. Recovery procedures require strong identity proofing and are designed to resist social engineering.

- **Authenticator Applications:** Time-based codes and push approvals are supported. Device enrollment is verified and stale devices are removed from the factor list.

- **FIDO2 and WebAuthn:** Security keys are required for privileged roles. Registration is bound to the user and attestation is validated. Step-up review is required for fallback methods.

**C. Authorization**

- **Role-Based Access Control:** Permissions are grouped by job function and assigned through documented requests with manager approval. Roles are reviewed when employees change positions.

- **Attribute-Based Access Control:** Contextual checks such as site, device posture, or environment are not enforced uniformly at authorization time.

- **Least Privilege:** Access is provisioned to the minimum necessary scope. Unused entitlements are identified and removed as part of routine hygiene.

- **Segregation of Duties:** Build, approve, and deploy responsibilities are separated. Financial and procurement authorities are separated to prevent unilateral high-risk actions.

- **Just-in-Time and Just-Enough Access:** Privileged elevation is not consistently time-bounded via a privileged access management platform with automatic expiry and session recording.

- **Entitlement Reviews:** Privileged groups and high-risk applications undergo quarterly certification. Removals are executed immediately and evidence is retained for audit.

**D. Logical Access Control Methods**

- **Single Sign-On:** Authentication is centralized using SAML, OIDC, or Kerberos. Policies for passwords, multi-factor authentication, and sessions are enforced consistently across applications.

- **Conditional Access:** Risk signals such as geography, device health, or impossible travel are not enforced as policy gates for interactive sign-ins.

- **Network Access Control:** Wired and wireless networks require 802.1X and device compliance. Non-compliant endpoints are placed in a quarantine network with limited reachability.

- **Zero-Trust Segmentation:** East-west traffic is not consistently governed by default-deny policies with explicit allow lists and micro-segments.

- **Protocol and Cryptographic Hardening:** TLS version 1.2 or higher is required. Mutual TLS protects service-to-service traffic. SSH certificate authentication is not in use and static SSH keys remain standard.

- **Data Access Controls:** Systematic row-level or column-level masking, tokenization of sensitive fields, and tenant isolation are not applied consistently across platforms.

- **Monitoring and Response:** Authentication and authorization logs are centralized. User and entity behavior analytics detect anomalies. SIEM rules raise alerts for mass grants, failed multi-factor events, and off-hours administrative activity.

**E. Physical Access Control Methods**

- **Badge Readers and Turnstiles:** Entry points validate badges, enforce anti-passback, and generate tailgating alerts. Lost badges are revoked immediately in the access control system.

- **Badge plus PIN for Secure Areas:** Sensitive labs, cages, and equipment rooms require two factors at the door. All attempts and overrides are logged.

- **Zoning and Escorts:** Facilities are organized into public, office, lab, and secure cage zones. Visitors and contractors receive time-bound passes and require escorts in controlled areas**.**

- **CCTV and Door Alarms:** Cameras cover controlled doors and high-value aisles. Forced and held-open door states generate alarms that are investigated and documented.

- **RFID Asset and Media Control:** Equipment and removable media are tagged, checked in and out, and stored in locked cabinets. Media is destroyed using approved methods with certificates of destruction.

- **Power and Environmental Protections:** Critical equipment is protected by uninterruptible power systems and environmental monitors. Alerts feed into facilities response procedures.

**F. Biometric Systems**

- **Fingerprint Recognition:** Fingerprint biometrics can be used for identity verification where higher-assurance access is required.

- **Palm Vein Authentication:** Palm vein recognition can be used in high-security environments because it is harder to spoof than ordinary surface biometrics.

- **Biometric Pairing with Badge or Key:** Biometric checks may be paired with a badge or hardware key for stronger multifactor access in limited areas.

- **Biometric Template Encryption with HSM-backed Keys:** Not implemented.

- **Biometric Liveness and Anti-Spoofing:** Provides controls which prevents spoofing of biometric data.

- **Biometric Privacy and Retention Policy:** Provides a policy and controls which deliver privacy and the timelines for retention of the biometric data, including its applicable uses.

- **Non-biometric Alternatives:** Maintains that access is not dependent solely on biometric methods.

**I.II Network Infrastructure Security Risk Management Implementation Controls and Policies**

> **Network Infrastructure Management**

**A. Enclave Protection**

- **Network Segmentation:** Use VLANs/subnets to separate Corporate IT, Engineering/R&D, Production/OT, and Guest networks so incidents are contained within a zone and do not spread across the organization.

- **Zero-Trust Micro-Segmentation:** Apply a default-deny approach for east-west traffic between enclaves, and only permit explicitly approved connections, reducing lateral movement after an initial compromise.

- **Network Access Control (802.1X):** Require device/user authentication before any endpoint can join internal network segments, and assign network access dynamically based on identity, role, and device posture.

- **VPN Encryption:** Ensure remote access sessions use encrypted tunnels such as IPsec/SSL VPN with strong authentication, ideally MFA, so remote connectivity does not expose internal enclaves.

- **Jump Servers:** Restrict administrative access to sensitive enclaves through monitored bastion or jump hosts with session control and logging, rather than allowing direct admin access from user endpoints.

- **Intrusion Detection and Prevention (IDS/IPS):** Monitor traffic at enclave boundaries and key junctions to detect malicious patterns, scanning, exploitation attempts, and command-and-control activity, and block known threats where feasible.

- **Data Diodes:** For highly sensitive or industrial/OT-like enclaves, use one-way communication paths or tightly controlled transfer mechanisms to prevent inbound malware paths into protected environments.

- **Endpoint Detection and Response (EDR):** Deploy managed endpoint security agents on devices within enclaves to detect suspicious behavior, isolate compromised hosts, and support rapid containment.

- **Centralized Security Monitoring:** Forward enclave security logs from network devices, access systems, and endpoint tools into a centralized monitoring platform or SIEM for correlation, alerting, and investigation.

- **Patch and Configuration Management:** Maintain regular patching and hardened configuration baselines for systems inside enclaves to reduce exposure to known vulnerabilities and configuration drift.

**B. Firewalls Risk Management**

- **Internal Segmentation Firewalls (ISFW):** Place firewalls between major internal zones to enforce policy-based separation and prevent uncontrolled east-west movement between business-critical environments.

- **Web Application Firewall (WAF):** Protect public-facing portals and APIs by filtering malicious web traffic such as injection attempts and automated abuse, and applying application-layer rules.

- **Next-Generation Firewall (NGFW):** Use application-aware inspection and threat prevention features to detect risky traffic, enforce granular policies, and block known attack behaviors beyond basic port/protocol rules.

- **Firewall Rule Management:** Apply formal change control and periodic rule reviews to remove outdated or unused rules, prevent rule sprawl, and ensure firewall policy stays aligned with business requirements.

- **Geo-IP Filtering:** Reduce exposure by restricting or challenging traffic from high-risk regions and known malicious sources as an additional risk-based layer.

- **SSL/TLS Inspection:** Where appropriate and governed, decrypt and inspect selected encrypted traffic to detect malware or data exfiltration hidden in TLS sessions, while limiting scope to what is necessary.

- **High Availability Configuration:** Implement redundant firewall pairs and resilient routing so protection continues during failures or maintenance without creating downtime or security gaps.

- **Logging and SIEM Integration:** Send firewall events such as allow/deny logs, admin actions, and alerts to centralized monitoring or SIEM so security teams can detect anomalies and investigate incidents efficiently.

**C. Routers Risk Management**

- **Secure Routing Protocols:** Protect routing operations by controlling routing adjacencies and preventing unauthorized route advertisements that could cause hijacking, misrouting, or traffic interception.

- **Access Control Lists (ACLs):** Use router ACLs to restrict inbound and outbound traffic, especially limiting management-plane access and blocking unapproved sources or risky traffic paths.

- **Secure Management Access:** Allow administration only through secure management channels such as SSHv2 or HTTPS with strong authentication, ideally MFA, and restrict management access to approved admin networks while disabling insecure protocols.

- **Configuration Hardening:** Disable unnecessary services and enforce secure baseline configurations such as timeouts and least services exposed to reduce the attack surface and misconfiguration risk.

- **Firmware and OS Integrity:** Ensure only trusted firmware and OS images are installed, upgrades are controlled and approved, and integrity is maintained to reduce tampering and supply-chain style risks.

- **Logging and Syslog:** Send router logs and security events to centralized logging or SIEM for monitoring, auditing, and incident response investigations.

- **Configuration Backups:** Maintain automated, encrypted configuration backups, ideally version-controlled, so recovery is fast and unauthorized configuration changes can be detected.

- **Redundant Routing Paths:** Use redundant links and routing resiliency practices to maintain availability during outages and reduce single points of failure.

- **Physical Security:** Store routers in secured locations such as locked closets or data centers with controlled access, because physical access can bypass logical protections.

- **Router Security Policy:** Maintain a formal router security policy defining minimum configuration standards, monitoring requirements, and response expectations.

**I.III Network Infrastructure Management Security Risk Management Implementation Controls and Policies**

> **Network Management Controls**

**A. Ports, Protocols, and Services (PPS) Control**

- **Host-based and Network Firewalls:** These control inbound and outbound traffic at the device and network level so that unauthorized services, ports, and communications can be blocked before they reach critical systems.

- **Next-Generation Firewalls (NGFW) and IPS:** These provide deeper inspection of traffic, application awareness, and intrusion prevention so suspicious packets and malicious sessions can be identified and stopped in real time.

- **Regular Port Audits:** These are periodic reviews of exposed ports and active services to ensure that only business-required ports remain open and unnecessary attack surface is reduced.

**B. Device Management and Monitoring**

- **Access Control Lists (ACLs) on Routers / Switches:** These restrict which devices, users, or segments can communicate across network infrastructure and help enforce internal traffic boundaries.

- **Critical Patch Deployment within 30 days:** This ensures that high-risk vulnerabilities in systems, appliances, and endpoints are remediated within a defined time window before they can be widely exploited.

- **Endpoint Detection and Response and Extended Detection and Response Solutions:** These monitor endpoints for malicious activity, suspicious behavior, and compromise indicators, while also supporting rapid investigation and containment.

- **Disk Encryption on all endpoints:** This protects data stored on laptops and workstations so that information remains unreadable if a device is lost, stolen, or improperly accessed.

- **SIEM Solutions:** These centralize logs and security events from different systems so analysts can correlate activity, investigate incidents, and identify anomalies faster.

- **Just in Time Protocol:** This limits privileged access by granting elevated permissions only for the time needed to perform a task, reducing the exposure window for misuse or compromise.

**C. Authentication, Authorization, and Accounting (AAA) Security**

- **LDAP / SAML Integration:** These centralize identity and authentication management so that access to systems can be tied to a single authoritative identity source.

- **MFA for VPN, Privileged Accounts, and Cloud Services:** This adds an additional layer of authentication beyond passwords, making account compromise more difficult.

- **Define Roles and Attributes for Access Permissions:** This applies role-based or attribute-based access logic so that users only receive the least access necessary for their duties.

**D. Network Intrusion Detection and Prevention (NIDS / NIPS)**

- **SNORT, ZEEK, or Suricata for Traffic Analysis:** These tools inspect network traffic for suspicious signatures, behaviors, and protocol anomalies that may indicate attacks.

- **Correlate IDS alerts with SIEM:** This improves detection quality by combining intrusion alerts with system, identity, and application logs for broader context.

- **MITRE ATT&CK Mapping:** This aligns detections and investigations to known adversary tactics and techniques so defensive coverage can be measured more systematically.

- **SOAR:** This automates parts of alert triage, enrichment, containment, and response in order to reduce analyst workload and improve speed.

- **Playbooks for Common Threats:** These provide repeatable incident handling procedures for frequent attack scenarios such as malware, credential abuse, or suspicious remote access.

- **Quarterly Pen Tests Using Kali Linux, Metasploit, and Burp Suite:** These test the resilience of systems and controls by simulating realistic attack activity on a scheduled basis.

- **Red Team vs. Blue Team Exercises:** These evaluate both offensive attack simulation and defensive detection and response readiness in a controlled environment.

**E. Switches and VLAN Segmentation**

- **Network Segmentation with VLANs:** This separates network traffic into logical segments so that users, workloads, and systems are not all placed on one flat network.

- **Private VLANs (PVLANs) to Isolate Critical Assets:** These further restrict communication within the same VLAN so that especially sensitive systems cannot be easily reached laterally.

- **Dynamic ARP Inspection:** This helps prevent ARP spoofing and related local network manipulation attacks by validating ARP packets.

- **Disable Unused Ports:** This reduces unnecessary access points and limits unauthorized physical or logical connectivity.

**F. VPN (Virtual Private Network)**

- **IPsec VPN for Secure Tunnels:** This creates encrypted tunnels for secure remote communication across untrusted networks.

- **Software-Defined Perimeter (SDP):** This restricts access to services dynamically based on identity, device trust, and context instead of exposing broad network access.

- **Logging VPN Access in SIEM:** This ensures that remote access sessions are recorded and can be monitored as part of centralized security visibility.

- **Setting up Alerts for Unusual Login Times, New Devices, and Failed MFA Attempts:** This helps identify suspicious remote access behavior early.

- **Role-Based Access Control (RBAC) for VPN Users:** This limits remote users to only the internal resources appropriate to their job role.

- **Split Tunnelling:** This defines whether all traffic or only selected traffic passes through the secure tunnel and therefore affects both performance and security exposure.

**I.IV Database Security Risk Management Implementation Controls and Policies**

> **Database Management Risk Control**

**A. Authentication – User Accounts**

- **Multi-Factor Authentication (MFA):** This adds a second authentication factor so compromised passwords alone do not g rant access.

- **Centralized Identity Provider / SSO:** This centralizes user authentication through a trusted identity source so access to sensitive systems can be governed consistently.

- **Strong Password Policies:** These strengthen account security with authentication based on user behavior and risk levels.

- **Monitor Authentication Logs:** These detect anomalies and enforce automatic account lockouts after multiple failed attempts.

- **Biometric Authentication:** This is used for highly privileged accounts.

**B. Authorization**

- **Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC):** These support dynamic permission assignment.

- **Principle of Least Privilege (PoLP):** This restricts unnecessary access to financial systems.

- **Just-In-Time (JIT):** This grants temporary elevated privileges when required.

- **Automating access reviews:** This supports privilege escalation and de-escalation processes.

- **Session management controls:** These force logouts for inactive sessions.

**C. Confidentiality**

- **End-to-End Encryption (E2EE):** This protects financial transactions and client data.

- **Deploying Data Loss Prevention (DLP) tools:** These detect and prevent unauthorized data transfers.

- **Enforcing strict data classification and labeling policies:** These prevent accidental disclosure.

- **Using confidential computing techniques:** These protect data during processing.

- **Secure Email Gateways (SEG):** These prevent unauthorized data leaks via email.

**D. Data Integrity**

- **Implementing blockchain-based transaction logging:** This helps ensure data immutability.

- **Cryptographic hashing (SHA-256, HMAC):** This verifies the integrity of critical data.

- **Implementing database integrity controls with checksum validation:** This detects unauthorized modifications.

- **Enforcing digital signatures for critical financial documents:** These strengthen authenticity and integrity.

- **Enabling file integrity monitoring (FIM):** This protects sensitive data repositories.

**E. Auditing**

- **SIEM Systems for Centralized Log Aggregation and Anomaly Detection:** These centralize event collection and improve security monitoring.

- **Regular Forensic Analysis of Logs and Automated Compliance Checks:** These improve investigation readiness and support compliance validation.

- **User and Entity Behavior Analytics (UEBA):** These detect unusual activities that may indicate insider threats or misuse.

- **Immutable Logging:** This helps prevent log tampering and preserves evidence integrity.

- **Periodic Internal and External Security Audits:** These validate control effectiveness and identify governance weaknesses.

**F. Replication and Federation**

- **Securing Data Replication Across Geographically Dispersed Data Centers:** This protects replicated data through encrypted transmission.

- **Federated Identity Management:** This streamlines authentication across internal and third-party systems securely**.**

- **Database Mirroring and Failover Mechanisms:** These improve resilience and continuity of database-supported services.

- **Cloud-Based Distributed Storage with Redundancy and Integrity Verification:** This improves availability and helps preserve trusted stored data.

- **Automated Backup Synchronization:** This supports continuity by keeping backup copies current across approved environments.

**G. Clustering**

- **High-Availability (HA) Clustering:** This improves service continuity for critical production applications.

- **Container Orchestration Platforms Like Kubernetes:** These support secure and scalable workload distribution.

- **Automated Cluster Health Monitoring and Failover:** These reduce downtime by detecting and reacting to service degradation.

- **Node Authentication and Secure Cluster Communication Using TLS:** These protect trust relationships between cluster components.

- **Load Balancers**: These distribute traffic and reduce overload risk

**H. Backup and Recovery**

- **Encrypted, Offsite Backups with Automated Daily Snapshots:** These improve recoverability while protecting backup confidentiality.

- **Regular Disaster Recovery (DR) Drills and Test Failover Procedures:** These validate operational recovery readiness.

- **Verifying Automated Backups to Detect Corruption or Inconsistencies:** These improve confidence in restore integrity.

**I. OS Protections**

- **Hardening of Operating Systems with CIS Benchmarks:** These reduce attack surface and insecure default configurations.

- **Endpoint Detection and Response (EDR):** These detect malware and advanced persistent threats affecting supported systems.

- **Secure Boot and Kernel Integrity Protection:** These help prevent OS-level attacks and unauthorized low-level tampering.

- **Restrict Administrative Access and Enforce Least Privilege for OS-Level Tasks:** These reduce exposure from unnecessary high-level system access.

- **Regular Patching and Vulnerability Assessments:** These reduce exposure to known weaknesses

**J. Application Protections**

- **Web Application Firewall (WAF):** This helps filter malicious traffic targeting web-facing application components**.**

- **DevSecOps Practices:** These integrate security checks into the development and deployment lifecycle**.**

- **Runtime Application Self-Protection (RASP):** This helps detect and mitigate application-level threats in real time.

- **Regular Static and Dynamic Application Security Testing (SAST & DAST):** These improve detection of software weaknesses before exploitation.

- **Secure Coding Practices:** These reduce the introduction of vulnerabilities during development.

**K. Network Protections**

- **Segmentation Using VLANs:** This reduces unnecessary lateral movement between systems and services.

- **Intrusion Detection and Prevention Systems (IDPS):** These monitor and help block malicious network traffic.

- **DNS Security Extensions (DNSSEC):** These help reduce DNS hijacking risks.

- **Encrypting Internal and External Network Traffic:** This helps protect sensitive traffic from interception and tampering.

**L. Security Design and Configuration**

- **Zero Trust Architecture (ZTA):** This reduces implicit trust and strengthens access decisions based on identity and context.

- **Least Functionality Principles:** These reduce attack surface by disabling unused services and restricting open ports.

- **Regular Configuration Review and Update:** These improve resilience against emerging threats and configuration drift**.**

- **Strict Firewall Rule Sets:** These reduce unintended exposure and weak traffic paths

**M. Enclave and Computing Environment**

- **Isolated Environments (Sandboxing):** These separate risky or untrusted activity from sensitive systems.

- **Hardware Security Modules (HSMs):** These secure cryptographic operations and sensitive key material.

- **Endpoint Security Controls (ESC):** These strengthen workstation, mobile-device, and virtual-endpoint protection.

- **Dedicated Enclaves:** These isolate highly sensitive processing environments.

- **Endpoint Detection and Response (EDR):** These improve visibility and containment for endpoint-based threats.

**N. Business Continuity**

- **Business Continuity Planning (BCP):** This supports failover strategies and recovery planning for critical operations.

- **Redundant Network Links and Failover Data Centers:** These improve resilience against localized outages.

- **External Disaster Recovery Providers:** These add recovery redundancy beyond internal resources.

- **Critical Asset Inventories:** These help prioritize response and recovery for important systems and datasets.

- **Regular Tabletop Exercises:** These improve incident readiness and response coordination.

**O. Vulnerability and Incident Management**

- **Continuous Vulnerability Scanning and Penetration Testing:** These help identify weaknesses before they are exploited.

- **SOAR:** This supports security orchestration, automation, and response for repeated incident patterns.

- **Dedicated Incident Response Team (IRT):** This provides predefined playbooks for different attack scenarios.

- **Threat Intelligence Feeds:** These support earlier awareness of emerging threats and attack techniques.

- **Compliance Assessments Against NIST, ISO 27001, and PCI-DSS:** These help validate control maturity against recognized standards.

**I.V Applications Development Security Risk Management Implementation Controls and Policies**

**Application Security Risk Management Controls**

**A. Application Data Handling**

- **Data classification and access controls based on sensitivity:** Application and API data is categorized so that access to customer, operational, and platform information can be restricted according to sensitivity.

- **AES-256 encryption for data at rest and data in transit:** Application data is protected during storage and transmission using strong encryption.

- **Strict data retention and secure disposal policies:** Application records, logs, and related data are retained only as long as required and are securely disposed of afterward.

- **Data masking and tokenization for PII:** Sensitive personal data is obfuscated or replaced with tokens to reduce exposure in application views, logs, and exports.

- **Secure API access controls and monitoring:** APIs are governed through authentication, authorization, and monitoring to reduce misuse and unauthorized access.

**B. Authentication**

- **Multi-factor authentication for all users:** A second authentication factor is required so compromised passwords alone do not grant access.

- **Password policies aligned with NIST 800-63B:** Password rules emphasize strength, minimum length, and modern password-hygiene principles rather than forced periodic changes.

- **Single Sign-On and OAuth 2.0 / OpenID Connect:** Authentication is centralized through trusted identity flows to improve access consistency and control.

- **Monitoring and blocking repeated failed login attempts:** Failed authentication patterns are monitored to reduce brute-force and credential-stuffing risk.

**C. Use of Cryptography**

- **Follow industry standards such as FIPS 140-2/3 for cryptographic modules:** Cryptographic protections are expected to align with recognized standards.

- **Strong hashing algorithms for password storage**: Passwords are stored using strong hashing rather than reversible protection.

- **Encrypt sensitive database fields with column-level encryption:** Especially sensitive data fields receive extra protection at the structured-data level.

- **Regular rotation of encryption keys using a centralized Key Management System:** Key governance reduces long-term exposure after disclosure or misuse.

**D. User Accounts**

- **Role-Based Access Control (RBAC):** Permissions are assigned based on role so users receive only the access necessary for their work.

- **Automated user provisioning and deprovisioning through IAM solutions:** Joiner, mover, and leaver access changes are managed systematically.

- **Regular access reviews to prevent privilege creep:** Recurring reviews reduce the risk of stale or excessive permissions.

- **Just-In-Time access for privileged accounts:** High-risk elevation is granted only for limited periods when needed.

**E. Input Validation**

- **Server-side validation to prevent injection attacks:** Input is validated on the server so client-side bypass does not create exposure.

- **Allowlist-based input validation for critical fields:** Sensitive fields accept only known-good formats or values.

- **Prepared statements and parameterized queries:** Database interactions are structured to reduce SQL injection risk.

- **Sanitization and validation of user-generated content:** User input is filtered and validated to reduce cross-site scripting and related application abuse.

**F. Auditing**

- **Security logging with retention for at least one year:** High-value application and security logs are retained for long-window investigations where required.

- **SIEM solutions for real-time monitoring:** Centralized monitoring supports faster detection of abnormal events.

- **Regular log reviews and anomaly detection for insider activity:** Logs are reviewed to identify misuse, escalation, or unusual behavior.

- **Ensuring immutable audit logs:** Audit evidence is protected from tampering.

**G. Configuration Management**

- **Infrastructure as Code for consistent and secure configurations:** Critical environment configuration is managed through version-controlled definitions.

- **Security hardening standards across systems:** Systems are expected to follow documented secure baselines.

- **Automated security configuration management:** Configuration drift is detected and corrected systematically.

- **Regular assessment of cloud security posture using CSPM tools:** Cloud services are reviewed for security misconfiguration and exposure.

**H. Testing**

- **Regular penetration testing on applications and infrastructure:** Manual testing identifies weaknesses before adversaries do.

- **Static and dynamic application security testing tools:** Code and running applications are tested for security weaknesses.

- **Continuous security scanning in CI/CD pipelines:** Security checks are embedded into delivery workflows.

- **Secure code reviews before deployment:** Code changes are reviewed for security impact before production release.

**I. Deployment**

- **Zero-trust principles in cloud and on-premise deployments:** Access between services, users, and systems is restricted by identity and context rather than assumed trust.

- **Automated security updates and patch management:** Critical systems are updated quickly and consistently.

- **Rollback mechanisms for failed security updates:** Failed updates can be reversed safely.

- **Container security best practices:** Containerized workloads use hardened, least-privilege, and controlled deployment approaches.

**I.VI Wireless Security Risk Management Implementation Controls and Policies**

**Wireless Risk Management Controls**

**A. Wireless LAN Risk Management**

- **IEEE 802.11 WLAN standards awareness and lifecycle management:** Wireless standards and lifecycle practices are governed so insecure or outdated deployments do not persist.

- **Enterprise wireless authentication using 802.1x-oriented controls and EAP-based frameworks:** Enterprise wireless access uses controlled identity-based authentication.

- **Stronger WLAN authentication methods such as EAP-TLS, EAP-TTLS, and PEAP:** Stronger authentication methods reduce credential and rogue-access risk.

- **WPA2 / RSN implementation for secure wireless communications:** Authorized wireless communications use modern protected protocols.

- **WPA3 adoption where supported:** Higher-assurance wireless exchange methods are preferred where available.

- **AES-CCMP encryption for WLAN traffic:** Wireless traffic is protected by stronger encryption at the WLAN layer.

- **Approved SSID governance:** Only approved wireless networks should be used, and unnecessary SSID broadcast may be disabled in limited contexts.

- **MAC-address-based device identification and limited MAC filtering:** Device identity information can supplement wireless governance.

- **Separation of wireless and wired environments:** Wireless-connected environments are segmented from internal wired assets using VLANs, DMZ-style separation, gateways, controllers, or firewalls.

- **Wireless access point, wireless controller, gateway, or VPN concentrator architecture:** Wireless entry points are governed through controlled boundary architecture.

- **Wireless IDS visibility and monitoring:** Wireless-related activity is monitored for suspicious behavior.

- **Certificate-based client/server authentication support through enterprise PKI:** Certificate-backed trust is used where higher assurance is needed.

- **Boundary enforcement between WLAN and the internal wired enclave:** Wireless-originating paths are restricted before reaching sensitive internal systems.

- **Avoidance of legacy insecure protocols such as WEP and weak WPA:** Weak legacy protections are avoided.

- **Protection against SSID leakage, rogue association, and legacy client weaknesses:** Controls reduce evil-twin, leakage, and unsafe-client risk.

- **Home wireless hardening through strong credentials, changed defaults, WPA-based protection, and disabled SSID broadcast where required:** Home-network use is hardened where company access depends on it.

**B. Wireless PAN Risk Management**

- **Bluetooth governance under IEEE 802.15.1 / WPAN context:** Bluetooth use is governed as a managed wireless exposure.

- **Device-level authentication and encryption for Bluetooth communications:** Bluetooth communications require protected trust and confidentiality.

- **Secure Simple Pairing with encryption enabled:** Pairing must not occur without encryption.

- **Pairing and bonding governance for trusted device relationships:** Device trust relationships are controlled.

- **Stronger pairing modes such as Numeric Comparison, Passkey Entry, or Out-of-Band:** Higher-assurance pairing is preferred where supported.

- **Restriction of weaker pairing patterns such as “Just Works”:** Low-assurance pairing is restricted for sensitive use.

- **Bluetooth security mode and security level governance:** Bluetooth security settings are standardized.

- **Control over discoverable/connectable device states:** Devices should not remain unnecessarily visible or connectable.

- **Risk management for Bluetooth versions, power classes, and compatibility fallback:** Mixed-version or weaker fallback behavior is governed.

- **Management of link keys, pairing keys, confidentiality, integrity, authorization, and device authentication:** Bluetooth trust material and trust states are managed.

- **Protection against eavesdropping, spoofing, relay/MITM, weak randomness, and fallback to lower security:** Bluetooth-specific attack patterns are accounted for.

- **Special handling for wireless mice and keyboards:** Wireless peripherals receive stricter handling because of interception and receiver-compromise risk.

**C. Wireless WAN Risk Management**

- **Secure use of cellular, broadband wireless, and wireless metropolitan or wide-area communication paths:** Wireless wide-area paths are treated as security-relevant access paths.

- **Recognition that legacy WAN protocols and some messaging services provide weak or limited native security:** Staff should not assume all carrier or messaging paths are sufficiently secure.

- **Cellular-generation awareness from 1G through 5G:** Wireless-generation risk differences are recognized.

- **SIM-based identity and security protections for cellular devices:** SIM-linked device trust is considered in mobile access protection.

- **Encryption and authentication controls for device-to-base-station connectivity where available:** Native wireless-link protections are considered where relevant.

- **Additional VPN or application-layer encryption where carrier-layer protections are insufficient:** Enterprise overlays protect traffic where carrier controls are insufficient.

- **Security review of SMS and MMS because messages may not remain protected over the full transmission path:** Weak messaging paths are treated as limited-trust channels.

- **WWAN/BWA/WiMAX risk awareness and compensating controls:** Wide-area wireless technologies with weaker default protections require compensating safeguards.

**D. Wireless RFID Risk Management**

- **Classification of RFID systems as passive or active:** RFID deployments are governed based on device behavior and exposure.

- **Limitation of sensitive data stored directly on RFID tags:** Sensitive information is minimized on tags.

- **Encryption of sensitive RFID-tag data where stored**: If sensitive tag data exists, it is encrypted.

- **Reader governance and restriction of unauthorized scanning:** Reader use is governed to reduce unlawful scanning.

- **Protection against rogue-reader scanning of tags:** Unauthorized reader behavior is controlled.

- **Monitoring for attempted interception during authorized reads:** Interception attempts are monitored.

- **Protection against exploitation through network-connected RFID readers:** Reader-connected network paths are hardened.

- **Segmentation of RFID reader infrastructure from critical corporate systems:** RFID infrastructure is isolated from higher-value systems.

- **Minimization of attack surface for RFID-enabled workflows:** RFID-enabled processes are limited to necessary exposure.

**E. Wireless PED Risk Management**

- **Security management for handheld personal electronic devices, including smartphones, PDAs, wireless email devices, and related mobile endpoints:** Mobile-device use is governed as part of enterprise security.

- **Password protection for local device data:** Local device access is protected by passcodes or equivalent controls.

- **VPN and SSL/TLS client use for secure connectivity:** Secure transport is required for sensitive access over wireless paths.

- **Enhanced authentication controls such as token, signature, voice, or multi-factor approaches where appropriate:** Stronger authentication is required for higher-risk mobile access.

- **File and data encryption on the device:** Sensitive device-stored information is encrypted.

- **Secure wireless email platform governance:** Mobile email use is governed.

- **Secure cellular phone and secure smartphone use for higher sensitivity workloads:** Higher-sensitivity work should occur only on stronger managed mobile paths.

- **Mobile operating-system and application-security governance:** Mobile OS and application state are controlled.

- **Separation of classified/high-sensitivity use cases from ordinary commercial mobile use where required:** Higher-risk activity is isolated from ordinary mobile usage.

- **Management of SMS, MMS, wireless email, mobile apps, and PDA/phone convergence risk:** Messaging, app, and converged-device risks are governed.

- **Monitoring of PED access paths into enterprise applications and data:** Mobile access to enterprise systems is logged, reviewed, and monitored.

### II. List of Cybersecurity Controls that exist at Gitlab Incorporated.

<table>
<thead>
<tr>
<th><strong>Cybersecurity Control</strong></th>
<th><strong>Control Category Type</strong></th>
<th><strong>Status of Control at Gitlab Inc.</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="3"><strong>Access Management Controls</strong></td>
</tr>
<tr>
<td>User IDs</td>
<td>Identification Credentials</td>
<td>Present</td>
</tr>
<tr>
<td>Email-Based Identifiers</td>
<td>Identification Credentials</td>
<td>Present</td>
</tr>
<tr>
<td>Smart Cards / Access Cards</td>
<td>Identification Credentials</td>
<td>Absent</td>
</tr>
<tr>
<td>RFID Tags</td>
<td>Identification Credentials</td>
<td>Absent</td>
</tr>
<tr>
<td>Digital Certificates (client, device, codesigning)</td>
<td>Identification Credentials</td>
<td>Absent</td>
</tr>
<tr>
<td>SSH Keys</td>
<td>Identification Credentials</td>
<td>Absent</td>
</tr>
<tr>
<td>API Keys</td>
<td>Identification Credentials</td>
<td>Present</td>
</tr>
<tr>
<td>Service / Robot Accounts</td>
<td>Identification Credentials</td>
<td>Absent</td>
</tr>
<tr>
<td>Passwords</td>
<td>Personal Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>PINs</td>
<td>Personal Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>Multi-Factor Authentication (MFA)</td>
<td>Personal Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>Token-Based Authentication</td>
<td>Personal Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>Authenticator Apps</td>
<td>Personal Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>FIDO2 / WebAuthn</td>
<td>Personal Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>Role-Based Access Control (RBAC)</td>
<td>Authorization</td>
<td>Present</td>
</tr>
<tr>
<td>Attribute-Based Access Control (ABAC)</td>
<td>Authorization</td>
<td>Absent</td>
</tr>
<tr>
<td>Segregation of Duties</td>
<td>Authorization</td>
<td>Absent</td>
</tr>
<tr>
<td>Just-in-Time Privileged Access</td>
<td>Authorization</td>
<td>Absent</td>
</tr>
<tr>
<td>Entitlement Reviews</td>
<td>Authorization</td>
<td>Present</td>
</tr>
<tr>
<td>Single Sign-On</td>
<td>Logical Access Control Methods</td>
<td>Present</td>
</tr>
<tr>
<td>Conditional Access / Risk-Based Sign-In</td>
<td>Logical Access Control Methods</td>
<td>Absent</td>
</tr>
<tr>
<td>Network Access Control 802.1X / NAC</td>
<td>Logical Access Control Methods</td>
<td>Absent</td>
</tr>
<tr>
<td>Zero-Trust Micro-Segmentation</td>
<td>Logical Access Control Methods</td>
<td>Absent</td>
</tr>
<tr>
<td>SSH Certificate Authentication</td>
<td>Logical Access Control Methods</td>
<td>Absent</td>
</tr>
<tr>
<td>Data Access Controls (masking, tokenization, tenant isolation)</td>
<td>Logical Access Control Methods</td>
<td>Absent</td>
</tr>
<tr>
<td>Centralized Monitoring / SIEM</td>
<td>Logical Access Control Methods</td>
<td>Present</td>
</tr>
<tr>
<td>Badge Readers / Turnstiles</td>
<td>Physical Access Control Methods</td>
<td>Present</td>
</tr>
<tr>
<td>Badge plus PIN for Secure Areas</td>
<td>Physical Access Control Methods</td>
<td>Absent</td>
</tr>
<tr>
<td>Zoning and Escorts</td>
<td>Physical Access Control Methods</td>
<td>Absent</td>
</tr>
<tr>
<td>CCTV / Door Alarms</td>
<td>Physical Access Control Methods</td>
<td>Present</td>
</tr>
<tr>
<td>RFID Asset and Media Control</td>
<td>Physical Access Control Methods</td>
<td>Absent</td>
</tr>
<tr>
<td>Power / Environmental Protections</td>
<td>Physical Access Control Methods</td>
<td>Absent</td>
</tr>
<tr>
<td>Fingerprint Recognition</td>
<td>Biometric Systems</td>
<td>Absent</td>
</tr>
<tr>
<td>Palm Vein Authentication</td>
<td>Biometric Systems</td>
<td>Absent</td>
</tr>
<tr>
<td>Biometrics Paired with Badge or Key</td>
<td>Biometric Systems</td>
<td>Absent</td>
</tr>
<tr>
<td>Biometric Template Encryption</td>
<td>Biometric Systems</td>
<td>Absent</td>
</tr>
<tr>
<td>Biometric Liveness / Anti-Spoofing</td>
<td>Biometric Systems</td>
<td>Absent</td>
</tr>
<tr>
<td>Biometric Privacy / Retention Policy</td>
<td>Biometric Systems</td>
<td>Absent</td>
</tr>
<tr>
<td>Non-biometric Alternatives</td>
<td>Biometric Systems</td>
<td>Present</td>
</tr>
<tr>
<td colspan="3"><strong>Network Infrastructure Security Risk Management</strong></td>
</tr>
<tr>
<td>Network Segmentation</td>
<td>Enclave Protection</td>
<td>Present</td>
</tr>
<tr>
<td>Zero-Trust Micro-Segmentation</td>
<td>Enclave Protection</td>
<td>Absent</td>
</tr>
<tr>
<td>Network Access Control (802.1X)</td>
<td>Enclave Protection</td>
<td>Absent</td>
</tr>
<tr>
<td>VPN Encryption</td>
<td>Enclave Protection</td>
<td>Present</td>
</tr>
<tr>
<td>Jump Servers</td>
<td>Enclave Protection</td>
<td>Present</td>
</tr>
<tr>
<td>Intrusion Detection and Prevention (IDS/IPS)</td>
<td>Enclave Protection</td>
<td>Absent</td>
</tr>
<tr>
<td>Data Diodes</td>
<td>Enclave Protection</td>
<td>Absent</td>
</tr>
<tr>
<td>Endpoint Detection and Response (EDR)</td>
<td>Enclave Protection</td>
<td>Present</td>
</tr>
<tr>
<td>Centralized Security Monitoring</td>
<td>Enclave Protection</td>
<td>Present</td>
</tr>
<tr>
<td>Patch and Configuration Management</td>
<td>Enclave Protection</td>
<td>Present</td>
</tr>
<tr>
<td>Internal Segmentation Firewalls (ISFW)</td>
<td>Firewall Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Web Application Firewall (WAF)</td>
<td>Firewall Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Next-Generation Firewall (NGFW)</td>
<td>Firewall Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Firewall Rule Management</td>
<td>Firewall Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Geo-IP Filtering</td>
<td>Firewall Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>SSL/TLS Inspection</td>
<td>Firewall Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>High Availability Configuration</td>
<td>Firewall Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Logging and SIEM Integration</td>
<td>Firewall Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Secure Routing Protocols</td>
<td>Routers Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Access Control Lists (ACLs)</td>
<td>Routers Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Secure Management Access</td>
<td>Routers Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Configuration Hardening</td>
<td>Routers Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Firmware and OS Integrity</td>
<td>Routers Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Logging and Syslog</td>
<td>Routers Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Configuration Backups</td>
<td>Routers Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Redundant Routing Paths</td>
<td>Routers Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Physical Security</td>
<td>Routers Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Router Security Policy</td>
<td>Routers Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td colspan="3"><strong>Network Infrastructure Management Risk Management Controls</strong></td>
</tr>
<tr>
<td>Host-based and Network Firewalls</td>
<td>Ports, Protocols, and Services (PPS) Control</td>
<td>Present</td>
</tr>
<tr>
<td>Next-Generation Firewalls (NGFW) and IPS</td>
<td>Ports, Protocols, and Services (PPS) Control</td>
<td>Absent</td>
</tr>
<tr>
<td>Regular Port Audits</td>
<td>Ports, Protocols, and Services (PPS) Control</td>
<td>Absent</td>
</tr>
<tr>
<td>Access Control Lists (ACLs) on Routers / Switches</td>
<td>Device Management and Monitoring</td>
<td>Absent</td>
</tr>
<tr>
<td>Critical Patch Deployment within 30 days</td>
<td>Device Management and Monitoring</td>
<td>Absent</td>
</tr>
<tr>
<td>Endpoint Detection and Response and Extended Detection and Response Solutions</td>
<td>Device Management and Monitoring</td>
<td>Present</td>
</tr>
<tr>
<td>Disk Encryption on all endpoints</td>
<td>Device Management and Monitoring</td>
<td>Present</td>
</tr>
<tr>
<td>SIEM Solutions</td>
<td>Device Management and Monitoring</td>
<td>Present</td>
</tr>
<tr>
<td>Just in Time Protocol</td>
<td>Device Management and Monitoring</td>
<td>Absent</td>
</tr>
<tr>
<td>LDAP / SAML Integration</td>
<td>Authentication, Authorization, and Accounting (AAA) Security</td>
<td>Present</td>
</tr>
<tr>
<td>MFA for VPN, Privileged Accounts, and Cloud Services</td>
<td>Authentication, Authorization, and Accounting (AAA) Security</td>
<td>Present</td>
</tr>
<tr>
<td>Define Roles and Attributes for Access Permissions</td>
<td>Authentication, Authorization, and Accounting (AAA) Security</td>
<td>Present</td>
</tr>
<tr>
<td>SNORT, ZEEK, or Suricata for Traffic Analysis</td>
<td>Network Intrusion Detection and Prevention (NIDS / NIPS)</td>
<td>Absent</td>
</tr>
<tr>
<td>Correlate IDS alerts with SIEM</td>
<td>Network Intrusion Detection and Prevention (NIDS / NIPS)</td>
<td>Present</td>
</tr>
<tr>
<td>MITRE ATT&amp;CK Mapping</td>
<td>Network Intrusion Detection and Prevention (NIDS / NIPS)</td>
<td>Absent</td>
</tr>
<tr>
<td>SOAR</td>
<td>Network Intrusion Detection and Prevention (NIDS / NIPS)</td>
<td>Absent</td>
</tr>
<tr>
<td>Playbooks for Common Threats</td>
<td>Network Intrusion Detection and Prevention (NIDS / NIPS)</td>
<td>Present</td>
</tr>
<tr>
<td>Quarterly Pen Tests Using Kali Linux, Metasploit, and Burp Suite</td>
<td>Network Intrusion Detection and Prevention (NIDS / NIPS)</td>
<td>Absent</td>
</tr>
<tr>
<td>Red Team vs. Blue Team Exercises</td>
<td>Network Intrusion Detection and Prevention (NIDS / NIPS)</td>
<td>Present</td>
</tr>
<tr>
<td>Network Segmentation with VLANs</td>
<td>Network Intrusion Detection and Prevention (NIDS / NIPS)</td>
<td>Absent</td>
</tr>
<tr>
<td>Private VLANs (PVLANs) to Isolate Critical Assets</td>
<td>Switches and VLAN Segmentation</td>
<td>Absent</td>
</tr>
<tr>
<td>Dynamic ARP Inspection</td>
<td>Switches and VLAN Segmentation</td>
<td>Absent</td>
</tr>
<tr>
<td>Disable Unused Ports</td>
<td>Switches and VLAN Segmentation</td>
<td>Absent</td>
</tr>
<tr>
<td>IPsec VPN for Secure Tunnels</td>
<td>VPN (Virtual Private Network)</td>
<td>Absent</td>
</tr>
<tr>
<td>Software-Defined Perimeter (SDP)</td>
<td>VPN (Virtual Private Network)</td>
<td>Absent</td>
</tr>
<tr>
<td>Logging VPN Access in SIEM</td>
<td>VPN (Virtual Private Network)</td>
<td>Absent</td>
</tr>
<tr>
<td>Setting up Alerts for Unusual Login Times, New Devices, and Failed MFA Attempts</td>
<td>VPN (Virtual Private Network)</td>
<td>Absent</td>
</tr>
<tr>
<td>Role-Based Access Control (RBAC) for VPN Users</td>
<td>VPN (Virtual Private Network)</td>
<td>Absent</td>
</tr>
<tr>
<td>Split Tunnelling</td>
<td>VPN (Virtual Private Network)</td>
<td>Absent</td>
</tr>
<tr>
<td colspan="3"><strong>Database Management Risk Controls</strong></td>
</tr>
<tr>
<td>Multi-Factor Authentication (MFA) with mobile app-based authentication or USB Security Keys</td>
<td>Authentication – User Accounts</td>
<td>Present</td>
</tr>
<tr>
<td>Strong password policies with adaptive authentication based on user behavior and risk levels</td>
<td>Authentication – User Accounts</td>
<td>Absent</td>
</tr>
<tr>
<td>Single Sign-On (SSO) with identity providers</td>
<td>Authentication – User Accounts</td>
<td>Present</td>
</tr>
<tr>
<td>Monitor authentication logs for anomalies and enforce automatic account lockouts after multiple failed attempts</td>
<td>Authentication – User Accounts</td>
<td>Absent</td>
</tr>
<tr>
<td>Biometric authentication for highly privileged accounts</td>
<td>Authentication – User Accounts</td>
<td>Absent</td>
</tr>
<tr>
<td>Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC) for dynamic permission</td>
<td>Authorization</td>
<td>Absent</td>
</tr>
<tr>
<td>Principle of Least Privilege (PoLP) to restrict unnecessary access to financial systems</td>
<td>Authorization</td>
<td>Present</td>
</tr>
<tr>
<td>Just-In-Time (JIT) access provisioning to grant temporary elevated privileges when required</td>
<td>Authorization</td>
<td>Absent</td>
</tr>
<tr>
<td>Automating access reviews and privilege escalation / de-escalation processes</td>
<td>Authorization</td>
<td>Absent</td>
</tr>
<tr>
<td>Session management controls with forced logouts for inactive sessions</td>
<td>Authorization</td>
<td>Absent</td>
</tr>
<tr>
<td>End-to-End Encryption (E2EE) for financial transactions and client data</td>
<td>Confidentiality</td>
<td>Absent</td>
</tr>
<tr>
<td>Deploying Data Loss Prevention (DLP) tools to detect and prevent unauthorized data transfers</td>
<td>Confidentiality</td>
<td>Absent</td>
</tr>
<tr>
<td>Enforcing strict data classification and labeling policies to prevent accidental disclosure</td>
<td>Confidentiality</td>
<td>Present</td>
</tr>
<tr>
<td>Using confidential computing techniques to protect data during processing</td>
<td>Confidentiality</td>
<td>Absent</td>
</tr>
<tr>
<td>Secure Email Gateways (SEG) to prevent unauthorized data leaks via email</td>
<td>Confidentiality</td>
<td>Absent</td>
</tr>
<tr>
<td>Implementing blockchain-based transaction logging to ensure data immutability</td>
<td>Data Integrity</td>
<td>Absent</td>
</tr>
<tr>
<td>Cryptographic hashing (SHA-256, HMAC) to verify the integrity of critical data</td>
<td>Data Integrity</td>
<td>Present</td>
</tr>
<tr>
<td>Implementing database integrity controls with checksum validation to detect unauthorized modifications</td>
<td>Data Integrity</td>
<td>Absent</td>
</tr>
<tr>
<td>Enforcing digital signatures for critical financial documents</td>
<td>Data Integrity</td>
<td>Absent</td>
</tr>
<tr>
<td>Enabling file integrity monitoring (FIM) for sensitive data repositories</td>
<td>Data Integrity</td>
<td>Absent</td>
</tr>
<tr>
<td>Security Information and Event Management (SIEM) systems for centralized log aggregation and anomaly detection</td>
<td>Auditing</td>
<td>Absent</td>
</tr>
<tr>
<td>Conducting regular forensic analysis of logs and automated compliance checks</td>
<td>Auditing</td>
<td>Absent</td>
</tr>
<tr>
<td>Implementing User and Entity Behavior Analytics (UEBA)</td>
<td>Auditing</td>
<td>Absent</td>
</tr>
<tr>
<td>Enforcing immutable logging to prevent log tampering</td>
<td>Auditing</td>
<td>Present</td>
</tr>
<tr>
<td>Scheduling periodic internal and external security audits</td>
<td>Auditing</td>
<td>Present</td>
</tr>
<tr>
<td>Securing data replication across multiple geographically dispersed data centers with encrypted transmission</td>
<td>Replication and Federation</td>
<td>Present</td>
</tr>
<tr>
<td>Federated identity management to streamline authentication across internal and third-party systems securely</td>
<td>Replication and Federation</td>
<td>Present</td>
</tr>
<tr>
<td>Implementing database mirroring and failover mechanisms</td>
<td>Replication and Federation</td>
<td>Present</td>
</tr>
<tr>
<td>Using cloud-based distributed storage with redundancy and integrity verification</td>
<td>Replication and Federation</td>
<td>Absent</td>
</tr>
<tr>
<td>Deploying automated backup synchronization</td>
<td>Replication and Federation</td>
<td>Absent</td>
</tr>
<tr>
<td>High-Availability (HA) clustering for critical financial applications</td>
<td>Clustering</td>
<td>Present</td>
</tr>
<tr>
<td>Container orchestration platforms like Kubernetes for secure and scalable workload distribution</td>
<td>Clustering</td>
<td>Absent</td>
</tr>
<tr>
<td>Implementing automated cluster health monitoring and failover procedures to minimize downtime</td>
<td>Clustering</td>
<td>Absent</td>
</tr>
<tr>
<td>Enforcing node authentication and secure cluster communication using TLS</td>
<td>Clustering</td>
<td>Absent</td>
</tr>
<tr>
<td>Utilizing load balancers to distribute traffic and prevent overloads</td>
<td>Clustering</td>
<td>Present</td>
</tr>
<tr>
<td>Encrypted, offsite backups with automated daily snapshots</td>
<td>Backup and Recovery</td>
<td></td>
</tr>
<tr>
<td>Regular disaster recovery (DR) drills and test failover procedures</td>
<td>Backup and Recovery</td>
<td>Present</td>
</tr>
<tr>
<td>Verifying automated backups to detect corruption or inconsistencies</td>
<td>Backup and Recovery</td>
<td>Absent</td>
</tr>
<tr>
<td>Hardening of operating systems with CIS benchmarks</td>
<td>OS Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>Endpoint Detection and Response (EDR) solutions to detect malware and advanced persistent threats (APTs)</td>
<td>OS Protections</td>
<td>Present</td>
</tr>
<tr>
<td>Secure Boot and Kernel Integrity Protection to prevent OS-level attacks</td>
<td>OS Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>Restrict administrative access and enforce least privilege for OS-level tasks</td>
<td>OS Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>Regular patching and vulnerability assessments</td>
<td>OS Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>Web Application Firewall (WAF)</td>
<td>Application Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>DevSecOps practices</td>
<td>Application Protections</td>
<td>Present</td>
</tr>
<tr>
<td>Runtime Application Self-Protection (RASP) to detect and mitigate application-level threats in real time</td>
<td>Application Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>Regular static and dynamic application security testing (SAST &amp; DAST)</td>
<td>Application Protections</td>
<td>Present</td>
</tr>
<tr>
<td>Secure coding practices</td>
<td>Application Protections</td>
<td>Present</td>
</tr>
<tr>
<td>Segmentation using VLANs</td>
<td>Network Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>Intrusion Detection and Prevention Systems (IDPS) to monitor and block malicious network traffic</td>
<td>Network Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>DNS Security Extensions (DNSSEC) to prevent DNS hijacking attacks</td>
<td>Network Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>Encrypting internal and external network traffic</td>
<td>Network Protections</td>
<td>Absent</td>
</tr>
<tr>
<td>Zero Trust Architecture (ZTA)</td>
<td>Security Design and Configuration</td>
<td>Absent</td>
</tr>
<tr>
<td>Enforce least functionality principles by disabling unused services and restricting open ports</td>
<td>Security Design and Configuration</td>
<td>Absent</td>
</tr>
<tr>
<td>Regularly review and update security configurations based on emerging threats</td>
<td>Security Design and Configuration</td>
<td>Absent</td>
</tr>
<tr>
<td>Ensure firewall configurations follow best practices with strict rule sets</td>
<td>Security Design and Configuration</td>
<td>Absent</td>
</tr>
<tr>
<td>Use isolated environments (sandboxing)</td>
<td>Enclave and Computing Environment</td>
<td>Absent</td>
</tr>
<tr>
<td>Hardware Security Modules (HSMs) for secure cryptographic operations</td>
<td>Enclave and Computing Environment</td>
<td>Absent</td>
</tr>
<tr>
<td>Enforce Endpoint Security Controls (ESC) on workstations, mobile devices, and virtual desktops</td>
<td>Enclave and Computing Environment</td>
<td>Present</td>
</tr>
<tr>
<td>Use dedicated enclaves for processing highly sensitive financial transactions</td>
<td>Enclave and Computing Environment</td>
<td>Absent</td>
</tr>
<tr>
<td>Endpoint Detection and Response (EDR)</td>
<td>Enclave and Computing Environment</td>
<td>Present</td>
</tr>
<tr>
<td>Implement Business Continuity Planning (BCP) with failover strategies</td>
<td>Business Continuity</td>
<td>Present</td>
</tr>
<tr>
<td>Redundant network links and failover data centers</td>
<td>Business Continuity</td>
<td>Absent</td>
</tr>
<tr>
<td>Partnering with external disaster recovery service providers for additional redundancy</td>
<td>Business Continuity</td>
<td>Absent</td>
</tr>
<tr>
<td>Maintaining critical asset inventories</td>
<td>Business Continuity</td>
<td>Absent</td>
</tr>
<tr>
<td>Regular tabletop exercises for incident response readiness</td>
<td>Business Continuity</td>
<td>Absent</td>
</tr>
<tr>
<td>Continuous vulnerability scanning and penetration testing</td>
<td>Vulnerability and Incident Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Security Orchestration, Automation, and Response (SOAR) solutions for incident response</td>
<td>Vulnerability and Incident Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Dedicated Incident Response Team (IRT) with predefined playbooks for different attack scenarios</td>
<td>Vulnerability and Incident Management</td>
<td>Present</td>
</tr>
<tr>
<td>Threat intelligence feeds to proactively detect and respond to emerging threats</td>
<td>Vulnerability and Incident Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Compliance with industry standards like NIST, ISO 27001, and PCI-DSS through regular assessments</td>
<td>Vulnerability and Incident Management</td>
<td>Absent</td>
</tr>
<tr>
<td colspan="3"><strong>Application Security Risk Management Controls</strong></td>
</tr>
<tr>
<td>Data classification and access controls based on sensitivity</td>
<td>Application Data Handling</td>
<td>Present</td>
</tr>
<tr>
<td>AES-256 encryption for data at rest and data in transit</td>
<td>Application Data Handling</td>
<td>Present</td>
</tr>
<tr>
<td>Strict data retention and secure disposal policies</td>
<td>Application Data Handling</td>
<td>Present</td>
</tr>
<tr>
<td>Data masking and tokenization for PII</td>
<td>Application Data Handling</td>
<td>Absent</td>
</tr>
<tr>
<td>Secure API access controls and monitoring</td>
<td>Application Data Handling</td>
<td>Present</td>
</tr>
<tr>
<td>Multi-factor authentication for all users</td>
<td>Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>Password policies aligned with NIST 800-63B</td>
<td>Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>Single Sign-On and OAuth 2.0 / OpenID Connect</td>
<td>Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>Monitoring and blocking repeated failed login attempts</td>
<td>Authentication</td>
<td>Present</td>
</tr>
<tr>
<td>Follow industry standards such as FIPS 140-2/3 for cryptographic modules</td>
<td>Use of Cryptography</td>
<td>Present</td>
</tr>
<tr>
<td>Strong hashing algorithms for password storage</td>
<td>Use of Cryptography</td>
<td>Present</td>
</tr>
<tr>
<td>Encrypt sensitive database fields with column-level encryption</td>
<td>Use of Cryptography</td>
<td>Absent</td>
</tr>
<tr>
<td>Regular rotation of encryption keys using centralized KMS</td>
<td>Use of Cryptography</td>
<td>Absent</td>
</tr>
<tr>
<td>Role-Based Access Control (RBAC)</td>
<td>User Accounts</td>
<td>Present</td>
</tr>
<tr>
<td>Automated user provisioning and deprovisioning through IAM solutions</td>
<td>User Accounts</td>
<td>Present</td>
</tr>
<tr>
<td>Regular access reviews to prevent privilege creep</td>
<td>User Accounts</td>
<td>Present</td>
</tr>
<tr>
<td>Just-In-Time access for privileged accounts</td>
<td>User Accounts</td>
<td>Absent</td>
</tr>
<tr>
<td>Server-side validation to prevent injection attacks</td>
<td>Input Validation</td>
<td>Present</td>
</tr>
<tr>
<td>Allowlist-based input validation for critical fields</td>
<td>Input Validation</td>
<td>Present</td>
</tr>
<tr>
<td>Prepared statements and parameterized queries</td>
<td>Input Validation</td>
<td>Present</td>
</tr>
<tr>
<td>Sanitization and validation of user-generated content to reduce XSS risk</td>
<td>Input Validation</td>
<td>Present</td>
</tr>
<tr>
<td>Security logging with retention for at least one year</td>
<td>Auditing</td>
<td>Absent</td>
</tr>
<tr>
<td>SIEM solutions for real-time monitoring</td>
<td>Auditing</td>
<td>Present</td>
</tr>
<tr>
<td>Regular log reviews and anomaly detection for insider activity</td>
<td>Auditing</td>
<td>Present</td>
</tr>
<tr>
<td>Ensuring immutable audit logs</td>
<td>Auditing</td>
<td>Present</td>
</tr>
<tr>
<td>Infrastructure as Code for consistent and secure configurations</td>
<td>Configuration Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Security hardening standards across systems</td>
<td>Configuration Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Automated security configuration management</td>
<td>Configuration Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Regular assessment of cloud security posture using CSPM tools</td>
<td>Configuration Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Regular penetration testing on applications and infrastructure</td>
<td>Testing</td>
<td>Present</td>
</tr>
<tr>
<td>Static and dynamic application security testing tools</td>
<td>Testing</td>
<td>Present</td>
</tr>
<tr>
<td>Continuous security scanning in CI/CD pipelines</td>
<td>Testing</td>
<td>Present</td>
</tr>
<tr>
<td>Secure code reviews before deployment</td>
<td>Testing</td>
<td>Present</td>
</tr>
<tr>
<td>Zero-trust principles in cloud and on-premise deployments</td>
<td>Deployment</td>
<td>Absent</td>
</tr>
<tr>
<td>Automated security updates and patch management</td>
<td>Deployment</td>
<td>Absent</td>
</tr>
<tr>
<td>Rollback mechanisms for failed security updates</td>
<td>Deployment</td>
<td>Present</td>
</tr>
<tr>
<td>Container security best practices</td>
<td>Deployment</td>
<td>Present</td>
</tr>
<tr>
<td colspan="3"><strong>Wireless Risk Management Controls</strong></td>
</tr>
<tr>
<td>Enterprise wireless authentication using 802.1x-oriented controls and EAP-based frameworks</td>
<td>Wireless LAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Separation of wireless and wired environments using screened subnets, VLANs, DMZ placement, gateways, controllers, or firewalls</td>
<td>Wireless LAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Wireless access point, wireless controller, gateway, or VPN concentrator architecture</td>
<td>Wireless LAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Wireless IDS visibility and monitoring</td>
<td>Wireless LAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Certificate-based client/server authentication support through enterprise PKI</td>
<td>Wireless LAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Boundary enforcement between WLAN and the internal wired enclave</td>
<td>Wireless LAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Avoidance of legacy insecure protocols such as WEP and weak legacy WPA configurations</td>
<td>Wireless LAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>IEEE 802.11 WLAN standards awareness and lifecycle management</td>
<td>Wireless LAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Stronger WLAN authentication methods such as EAP-TLS, EAP-TTLS, and PEAP</td>
<td>Wireless LAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>WPA2 / RSN implementation for secure wireless communications</td>
<td>Wireless LAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>WPA3 adoption where supported, including stronger enterprise and personal exchange models</td>
<td>Wireless LAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>AES-CCMP encryption for WLAN traffic</td>
<td>Wireless LAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Approved SSID governance</td>
<td>Wireless LAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>MAC-address-based device identification and limited MAC filtering</td>
<td>Wireless LAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Protection against SSID leakage, rogue association, and legacy client weaknesses</td>
<td>Wireless LAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Home wireless hardening through strong credentials, changed defaults, WPA-based protection, and disabled SSID broadcast where required</td>
<td>Wireless LAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Bluetooth governance under IEEE 802.15.1 / WPAN context</td>
<td>Wireless PAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Device-level authentication and encryption for Bluetooth communications</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Secure Simple Pairing with encryption enabled</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Pairing and bonding governance for trusted device relationships</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Use of stronger pairing modes such as Numeric Comparison, Passkey Entry, or Out-of-Band</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Restriction of weaker pairing patterns such as “Just Works”</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Bluetooth security mode and security level governance</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Control over discoverable/connectable device states</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Risk management for Bluetooth versions, power classes, and compatibility fallback</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Management of link keys, pairing keys, confidentiality, integrity, authorization, and device authentication</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Protection against eavesdropping, spoofing, relay/MITM, weak randomness, and fallback to lower security</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Special handling for wireless mice and keyboards due to interception and receiver-based compromise risk</td>
<td>Wireless PAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Secure use of cellular, broadband wireless, and wireless metropolitan / wide-area communication paths</td>
<td>Wireless WAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Additional VPN or application-layer encryption where carrier-layer protections are insufficient</td>
<td>Wireless WAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Security review of SMS and MMS because messages may not remain protected over the full transmission path</td>
<td>Wireless WAN Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Recognition that legacy WAN protocols and some messaging services provide weak or limited native security</td>
<td>Wireless WAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Cellular-generation awareness from 1G through 5G</td>
<td>Wireless WAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>SIM-based identity and security protections for cellular devices</td>
<td>Wireless WAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Encryption and authentication controls for device-to-base-station connectivity where available</td>
<td>Wireless WAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>WWAN/BWA/WiMAX risk awareness and compensating controls</td>
<td>Wireless WAN Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Monitoring for attempted interception during authorized reads</td>
<td>Wireless RFID Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Classification of RFID systems as passive or active</td>
<td>Wireless RFID Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Limitation of sensitive data stored directly on RFID tags</td>
<td>Wireless RFID Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Encryption of sensitive RFID-tag data where stored</td>
<td>Wireless RFID Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Reader governance and restriction of unauthorized scanning</td>
<td>Wireless RFID Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Protection against rogue-reader scanning of tags</td>
<td>Wireless RFID Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Protection against exploitation through network-connected RFID readers</td>
<td>Wireless RFID Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Segmentation of RFID reader infrastructure from critical corporate systems</td>
<td>Wireless RFID Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Minimization of attack surface for RFID-enabled workflows</td>
<td>Wireless RFID Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Security management for handheld personal electronic devices, including smartphones, PDAs, wireless email devices, and related mobile endpoints</td>
<td>Wireless PED Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Password protection for local device data</td>
<td>Wireless PED Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>VPN and SSL/TLS client use for secure connectivity</td>
<td>Wireless PED Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Enhanced authentication controls such as token, signature, voice, or multi-factor approaches where appropriate</td>
<td>Wireless PED Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>File and data encryption on the device</td>
<td>Wireless PED Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Secure wireless email platform governance</td>
<td>Wireless PED Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Mobile operating-system and application-security governance</td>
<td>Wireless PED Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Management of SMS, MMS, wireless email, mobile apps, and PDA/phone convergence risk</td>
<td>Wireless PED Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Monitoring of PED access paths into enterprise applications and data</td>
<td>Wireless PED Risk Management</td>
<td>Present</td>
</tr>
<tr>
<td>Secure cellular phone and secure smartphone use for higher sensitivity workloads</td>
<td>Wireless PED Risk Management</td>
<td>Absent</td>
</tr>
<tr>
<td>Separation of classified/high-sensitivity use cases from ordinary commercial mobile use where required</td>
<td>Wireless PED Risk Management</td>
<td>Absent</td>
</tr>
</tbody>
</table>

### III. List of Critical Assets in \$ that exist in Gitlab Incorporated

| **Asset Number** | **Asset Name**               | **Value in \$** |
|------------------|------------------------------|-----------------|
| A1               | Cash and Cash equivalents    | \$ 227,649,000  |
| A2               | Short Term Investments       | \$ 764,728,000  |
| A3               | Accounts Receivable (net)    | \$ 264,565,000  |
| A4               | Property and Equipment (net) | \$ 4,013,000    |
| A5               | Goodwill                     | \$ 16,139,000   |
| A6               | Intangible Assets (net)      | \$ 17,834,000   |

### IV. List of Potential Vulnerabilities for Critical Assets Where Cybersecurity Implementation Controls Are Missing

<table>
<thead>
<tr>
<th><strong>Assets</strong></th>
<th><strong>Missing Cybersecurity Control</strong></th>
<th><strong>Associated Vulnerabilities</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="3"><strong>Access Risk Management Control</strong></td>
</tr>
<tr>
<td rowspan="5"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Smart Cards / Access Cards</td>
<td>Weak physical identity binding for sensitive facility access can increase risk of unauthorized entry or badge misuse.</td>
</tr>
<tr>
<td>RFID Tags</td>
<td>Reduced asset-location tracking can delay detection of device movement, loss, or unauthorized removal.</td>
</tr>
<tr>
<td>Digital Certificates (client, device, code-signing)</td>
<td>Lack of stronger certificate-based trust can increase risk of unauthorized device access and weaker non-password identity assurance.</td>
</tr>
<tr>
<td>Service / Robot Accounts governance</td>
<td>Non-human identities may become overprivileged, orphaned, or weakly monitored.</td>
</tr>
<tr>
<td>PIN-based secure room control</td>
<td>Sensitive rooms may rely on fewer layers of door-access assurance.</td>
</tr>
<tr>
<td rowspan="4"><strong>A2 Short Term Investments</strong></td>
<td>ABAC (Attribute Based Access Control)</td>
<td>Access decisions may not consider contextual factors such as device posture, site, or environment.</td>
</tr>
<tr>
<td>Segregation of Duties</td>
<td>One person may perform multiple sensitive actions without independent oversight.</td>
</tr>
<tr>
<td>Just-in-Time Privileged Access</td>
<td>Standing privileged access increases exposure window if an admin account is compromised.</td>
</tr>
<tr>
<td>Conditional Access / Risk-Based Sign-In</td>
<td>Suspicious logins from risky devices or geographies may not trigger stronger controls.</td>
</tr>
<tr>
<td rowspan="7"><strong>A4 Property and Equipment (net)</strong></td>
<td>Power / Environmental Protections</td>
<td>Outages, overheating, smoke, or water exposure can more easily affect critical equipment.</td>
</tr>
<tr>
<td>Fingerprint / Palm Vein / Paired Biometrics</td>
<td>Higher-assurance physical identity verification is limited for sensitive access points.</td>
</tr>
<tr>
<td>SSH Certificate Authentication</td>
<td>Static SSH credentials may persist longer and be harder to centrally revoke.</td>
</tr>
<tr>
<td>Data Access Controls (masking, tokenization, tenant isolation)</td>
<td>Sensitive data may be exposed in broader form than necessary to users, systems, or logs.</td>
</tr>
<tr>
<td>Badge plus PIN for Secure Areas</td>
<td>Secure zones may be easier to enter if badge-only controls are bypassed or misused.</td>
</tr>
<tr>
<td>Zoning and Escorts</td>
<td>Visitors or contractors may move with weaker restrictions in controlled areas.</td>
</tr>
<tr>
<td>RFID Asset and Media Control</td>
<td>Portable equipment or removable media may be harder to track and secure.</td>
</tr>
<tr>
<td rowspan="2"><strong>A5 Goodwill</strong></td>
<td>Entitlement Reviews</td>
<td>Stale access and privilege creep may persist for longer periods.</td>
</tr>
<tr>
<td>Biometric Template Encryption / Liveness / Privacy Policy</td>
<td>If biometrics were later introduced without these safeguards, identity data and spoofing risk would increase.</td>
</tr>
<tr>
<td><strong>A6 Intangible Assets (net)</strong></td>
<td>SSH Keys governance as a formal control</td>
<td>Poorly governed administrative access keys can increase risk of unauthorized server or repository access.</td>
</tr>
<tr>
<td colspan="3"><strong>Network Infrastructure Risk Management Control</strong></td>
</tr>
<tr>
<td rowspan="2"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Zero-Trust Micro-Segmentation</td>
<td>Increases chance of lateral movement after initial compromise, which could reach systems that control payments and treasury workflows, billing and collections platforms, or IP repositories.</td>
</tr>
<tr>
<td>Intrusion Detection and Prevention (IDS/IPS)</td>
<td>Reduces visibility into command-and-control traffic, active exploitation, and anomalous lateral movement, increasing attacker dwell time.</td>
</tr>
<tr>
<td rowspan="3"><strong>A2 Short Term Investments</strong></td>
<td>Network Access Control (802.1X)</td>
<td>Untrusted or unmanaged devices may gain broader network reachability, increasing the chance of unauthorized access to critical internal zones.</td>
</tr>
<tr>
<td>Jump Servers</td>
<td>Direct administrative paths raise risk of credential replay, session hijack, or privileged misuse against sensitive environments.</td>
</tr>
<tr>
<td>Data Diodes</td>
<td>No one-way enforcement between highly sensitive enclaves can allow unsafe return traffic into critical environments.</td>
</tr>
<tr>
<td rowspan="2"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Internal Segmentation Firewalls (ISFW)</td>
<td>Without strong internal firewall boundaries, a compromised application or user tier may reach data stores and backend services more easily.</td>
</tr>
<tr>
<td>Firewall Rule Management</td>
<td>Firewall policy drift and overly permissive rules may create unintended exposure paths and hidden trust relationships.</td>
</tr>
<tr>
<td rowspan="4"><strong>A4 Property and Equipment (net)</strong></td>
<td>Endpoint Detection and Response (EDR)</td>
<td>Endpoint compromise may go undetected longer, increasing privilege theft, malware persistence, and spread across internal systems.</td>
</tr>
<tr>
<td>Next-Generation Firewall (NGFW)</td>
<td>Limited deep application-aware inspection may allow risky traffic, evasive threats, or sophisticated abuse to pass edge controls.</td>
</tr>
<tr>
<td>Geo-IP Filtering</td>
<td>Increased exposure to high-risk external traffic sources and malicious regions.</td>
</tr>
<tr>
<td>SSL/TLS Inspection</td>
<td>Malware or exfiltration hidden within encrypted sessions may be harder to identify where governed inspection is not available.</td>
</tr>
<tr>
<td rowspan="2"><strong>A5 Goodwill</strong></td>
<td>Secure Routing Protocols</td>
<td>Unauthorized route advertisements or routing manipulation can cause traffic interception, blackholing, or misdirection.</td>
</tr>
<tr>
<td>Access Control Lists (ACLs)</td>
<td>Management interfaces and network paths may be exposed more broadly than necessary.</td>
</tr>
<tr>
<td rowspan="4"><strong>A6 Intangible Assets (net)</strong></td>
<td>Configuration Hardening</td>
<td>Unnecessary services, insecure defaults, and configuration weaknesses increase attack surface.</td>
</tr>
<tr>
<td>Firmware and OS Integrity</td>
<td>Tampered or unverified firmware/OS images may introduce hidden persistence or supply-chain risk.</td>
</tr>
<tr>
<td>Logging and Syslog</td>
<td>Limited router-level forensic visibility makes detection and investigation of network manipulation more difficult.</td>
</tr>
<tr>
<td>Configuration Backups</td>
<td>Recovery from device compromise or misconfiguration may be slower and may restore insecure states repeatedly.</td>
</tr>
<tr>
<td colspan="3"><strong>Network Infrastructure Management Risk Management Controls</strong></td>
</tr>
<tr>
<td rowspan="2"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Just in Time Protocol</td>
<td>Standing privileged access and weak remote-access anomaly visibility may increase risk of unauthorized treasury access and fraudulent payment activity.</td>
</tr>
<tr>
<td>Setting up Alerts for Unusual Login Times, New Devices, and Failed MFA Attempts</td>
<td>Lack of clearly evidenced VPN-specific alerting may delay detection of suspicious privileged sessions.</td>
</tr>
<tr>
<td rowspan="2"><strong>A2 Short Term Investments</strong></td>
<td>Role-Based Access Control (RBAC) for VPN Users</td>
<td>Incomplete remote-access governance may expose investment workflows to account misuse, unauthorized approvals, or credential compromise.</td>
</tr>
<tr>
<td>Setting up Alerts for Unusual Login Times, New Devices, and Failed MFA Attempts</td>
<td>Lack of clearly evidenced behavioral alerting for unusual login activity may increase the chance of undetected access to sensitive financial systems.</td>
</tr>
<tr>
<td rowspan="2"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Next-Generation Firewalls (NGFW) and IPS</td>
<td>Lack of clearly evidenced NGFW and IPS coverage may expose billing systems and customer-facing services to malicious traffic and service abuse.</td>
</tr>
<tr>
<td>Regular Port Audits</td>
<td>Absence of regular port audits may leave exposed services or billing interfaces open to exploitation.</td>
</tr>
<tr>
<td rowspan="4"><strong>A4 Property and Equipment (net)</strong></td>
<td>Access Control Lists (ACLs) on Routers / Switches</td>
<td>Missing router or switch ACL evidence may increase risk of unauthorized connectivity across network-supporting infrastructure.</td>
</tr>
<tr>
<td>Dynamic ARP Inspection</td>
<td>Lack of Dynamic ARP Inspection may increase local spoofing and network-manipulation risk.</td>
</tr>
<tr>
<td>Disable Unused Ports</td>
<td>Unused or weakly governed ports may increase the chance of unauthorized physical or logical connectivity.</td>
</tr>
<tr>
<td>Critical Patch Deployment within 30 days</td>
<td>Lack of clearly evidenced 30-day critical patching may leave infrastructure and endpoints exposed to known exploits.</td>
</tr>
<tr>
<td rowspan="3"><strong>A5 Goodwill</strong></td>
<td>SOAR</td>
<td>Limited public evidence of SOAR may delay detection and containment, increasing outage duration and reputational harm.</td>
</tr>
<tr>
<td>MITRE ATT&amp;CK Mapping</td>
<td>Lack of clearly evidenced ATT&amp;CK-aligned monitoring may allow weaknesses to persist longer and increase public incident impact.</td>
</tr>
<tr>
<td>Quarterly Pen Tests Using Kali Linux, Metasploit, and Burp Suite</td>
<td>Lack of clearly evidenced regular penetration testing may allow weaknesses to persist longer and increase public incident impact.</td>
</tr>
<tr>
<td rowspan="4"><strong>A6 Intangible Assets (net)</strong></td>
<td>Network Segmentation with VLANs</td>
<td>Incomplete public evidence of VLAN isolation may increase lateral movement risk toward source code, configurations, and internal documentation.</td>
</tr>
<tr>
<td>Private VLANs (PVLANs) to Isolate Critical Assets</td>
<td>Lack of tighter internal isolation may increase the blast radius of compromise around highly sensitive technical assets.</td>
</tr>
<tr>
<td>SNORT, ZEEK, or Suricata for Traffic Analysis</td>
<td>Limited packet-analysis visibility may increase risk of data exposure and undetected access paths.</td>
</tr>
<tr>
<td>Split Tunnelling</td>
<td>Unclear split-tunnelling governance may increase risk of data exposure and uncontrolled remote access paths.</td>
</tr>
<tr>
<td colspan="3"><strong>Database Management Risk Controls</strong></td>
</tr>
<tr>
<td rowspan="3"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Strong password policies with adaptive authentication based on user behavior and risk levels</td>
<td>Repeated failed login attempts against treasury-related identities may persist longer before containment, increasing the chance of unauthorized access.</td>
</tr>
<tr>
<td>Monitor authentication logs for anomalies and enforce automatic account lockouts after multiple failed attempts</td>
<td>Repeated failed login attempts against treasury-related identities may persist longer before containment, increasing the chance of unauthorized access.</td>
</tr>
<tr>
<td>Automating access reviews and privilege escalation / de-escalation processes</td>
<td>Legacy or excessive access to finance-supporting systems may remain in place, increasing the chance of hidden misuse.</td>
</tr>
<tr>
<td rowspan="4"><strong>A2 Short Term Investments</strong></td>
<td>Deploying Data Loss Prevention (DLP) tools to detect and prevent unauthorized data transfers</td>
<td>Sensitive investment records, custodial details, or approval documents may be exported or copied without timely detection.</td>
</tr>
<tr>
<td>Secure Email Gateways (SEG) to prevent unauthorized data leaks via email</td>
<td>Investment-related email threads and approval messages may be more exposed to phishing, malicious attachments, or business-email-compromise attempts.</td>
</tr>
<tr>
<td>End-to-End Encryption (E2EE) for financial transactions and client data</td>
<td>Sensitive investment-related communications may be exposed beyond endpoints where only transport encryption exists.</td>
</tr>
<tr>
<td>Session management controls with forced logouts for inactive sessions</td>
<td>Inactive sessions tied to privileged financial workflows may remain usable after a user steps away, increasing misuse risk.</td>
</tr>
<tr>
<td rowspan="3"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC) for dynamic permission</td>
<td>Billing and receivables users may retain broader access than necessary to customer invoices, payment statuses, and finance integrations.</td>
</tr>
<tr>
<td>Deploying Data Loss Prevention (DLP) tools to detect and prevent unauthorized data transfers</td>
<td>Customer billing exports, invoice attachments, or receivables reports may leave controlled channels without detection.</td>
</tr>
<tr>
<td>Web Application Firewall (WAF)</td>
<td>Customer-facing billing or account interfaces may be more exposed to application-layer probing, malicious payloads, and abuse.</td>
</tr>
<tr>
<td rowspan="5"><strong>A4 Property and Equipment (net)</strong></td>
<td>Encrypting internal and external network traffic</td>
<td>Receivables-related data moving between internal services or external endpoints may be more exposed to interception or alteration.</td>
</tr>
<tr>
<td>Hardening of operating systems with CIS benchmarks</td>
<td>Endpoints and network-supporting hosts may retain insecure default settings, unnecessary services, or broader attack surface than necessary.</td>
</tr>
<tr>
<td>Secure Boot and Kernel Integrity Protection to prevent OS-level attacks</td>
<td>A compromised endpoint may load unauthorized low-level software or persist through boot-level tampering.</td>
</tr>
<tr>
<td>Regular patching and vulnerability assessments</td>
<td>Laptops, workstations, and supporting infrastructure may remain exposed to known vulnerabilities longer than acceptable.</td>
</tr>
<tr>
<td>Segmentation using VLANs</td>
<td>A compromise on one endpoint or device may spread more easily into adjacent internal assets because isolation is weaker.</td>
</tr>
<tr>
<td rowspan="4"><strong>A5 Goodwill</strong></td>
<td>Continuous vulnerability scanning and penetration testing</td>
<td>Publicly reachable weaknesses may remain exposed longer, increasing the chance of customer-visible incidents and trust damage.</td>
</tr>
<tr>
<td>Security Orchestration, Automation, and Response (SOAR) solutions for incident response</td>
<td>Response and containment may depend more heavily on manual handling, increasing dwell time and customer-facing disruption.</td>
</tr>
<tr>
<td>Threat intelligence feeds to proactively detect and respond to emerging threats</td>
<td>Emerging attacker campaigns or newly active techniques may not be recognized quickly enough to reduce public impact.</td>
</tr>
<tr>
<td>Regular tabletop exercises for incident response readiness</td>
<td>Decision-making and coordination during a major incident may be slower, increasing reputational fallout.</td>
</tr>
<tr>
<td rowspan="4"><strong>A6 Intangible Assets (net)</strong></td>
<td>Enabling file integrity monitoring (FIM) for sensitive data repositories</td>
<td>Source code, security configurations, playbooks, or sensitive internal documentation may be altered without immediate detection.</td>
</tr>
<tr>
<td>Use isolated environments (sandboxing)</td>
<td>Riskier tools, tests, or workflows may interact too closely with sensitive repositories or internal configuration artifacts.</td>
</tr>
<tr>
<td>Hardware Security Modules (HSMs) for secure cryptographic operations</td>
<td>Sensitive signing material, keys, or related cryptographic assets may rely on less isolated protection.</td>
</tr>
<tr>
<td>Deploying Data Loss Prevention (DLP) tools to detect and prevent unauthorized data transfers</td>
<td>Proprietary source code, internal designs, and operational documentation may be exfiltrated through endpoints, email, or collaboration channels without timely detection.</td>
</tr>
<tr>
<td colspan="3"><strong>Application Security Risk Management Controls</strong></td>
</tr>
<tr>
<td rowspan="3"><strong>A1 Cash and cash equivalents</strong></td>
<td>Just-In-Time access for privileged accounts</td>
<td>Standing elevated access around treasury-support systems can remain active longer than necessary and be misused.</td>
</tr>
<tr>
<td>Automated security updates and patch management</td>
<td>Application or administrative components tied to payment workflows may remain exposed to known vulnerabilities longer than acceptable</td>
</tr>
<tr>
<td>Zero-trust principles in cloud and on-premise deployments</td>
<td>Compromise in one service or admin path can move more easily toward cash-handling workflows.</td>
</tr>
<tr>
<td rowspan="3"><strong>A2 Short Term Investments</strong></td>
<td>Data masking and tokenization for PII</td>
<td>Sensitive investor and counterparty information may be exposed in views, logs, analytics outputs, or copied datasets.</td>
</tr>
<tr>
<td>Encrypt sensitive database fields with column-level encryption</td>
<td>Highly sensitive structured records may be more exposed after application or database-layer compromise.</td>
</tr>
<tr>
<td>Regular rotation of encryption keys using centralized KMS</td>
<td>Long-lived encryption material may remain usable after accidental disclosure or misuse.</td>
</tr>
<tr>
<td rowspan="3"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Regular assessment of cloud security posture using CSPM tools</td>
<td>Cloud misconfigurations affecting billing-related storage, APIs, or services may persist undetected.</td>
</tr>
<tr>
<td>Automated security configuration management</td>
<td>Configuration drift can create inconsistent security for receivables-related application services.</td>
</tr>
<tr>
<td>Encrypt sensitive database fields with column-level encryption</td>
<td>Sensitive billing and payment-related records may be exposed after compromise.</td>
</tr>
<tr>
<td rowspan="3"><strong>A4 Property and Equipment (net)</strong></td>
<td>Automated security updates and patch management</td>
<td>Endpoints, runners, and supporting infrastructure may remain vulnerable to exploit.</td>
</tr>
<tr>
<td>Security hardening standards across systems</td>
<td>Uneven baselines across systems can widen the attack surface supporting the application environment.</td>
</tr>
<tr>
<td>Automated security configuration management</td>
<td>Drift in endpoint or infrastructure settings can weaken administrative and deployment security.</td>
</tr>
<tr>
<td rowspan="3"><strong>A5 Goodwill</strong></td>
<td>Security logging with retention for at least one year</td>
<td>Historical evidence may be incomplete during major incident investigations, reducing customer assurance.</td>
</tr>
<tr>
<td>Regular assessment of cloud security posture using CSPM tools</td>
<td>Public-facing cloud misconfigurations may persist and become visible incidents</td>
</tr>
<tr>
<td>Automated security updates and patch management</td>
<td>Preventable weaknesses can become customer-visible breaches or disruptions.</td>
</tr>
<tr>
<td rowspan="4"><strong>A6 Intangible Assets (net)</strong></td>
<td>Encrypt sensitive database fields with column-level encryption</td>
<td>Sensitive internal application data and operational records may be exposed after compromise.</td>
</tr>
<tr>
<td>Regular rotation of encryption keys using centralized KMS</td>
<td>Long-lived keys can increase persistence after compromise.</td>
</tr>
<tr>
<td>Infrastructure as Code for consistent and secure configurations</td>
<td>Insecure application and infrastructure settings may propagate across environments.</td>
</tr>
<tr>
<td>Zero-trust principles in cloud and on-premise deployments</td>
<td>A compromise in one service tier may create a wider blast radius for source code, engineering records, and sensitive operational assets.</td>
</tr>
<tr>
<td colspan="3"><strong>Wireless Risk Management Controls</strong></td>
</tr>
<tr>
<td rowspan="3"><strong>A1 Cash and cash equivalents</strong></td>
<td>Secure cellular phone and secure smartphone use for higher sensitivity workloads</td>
<td>Finance approvers using ordinary commercial mobile devices may expose payment-support activity to weaker wireless protections.</td>
</tr>
<tr>
<td>Separation of classified/high-sensitivity use cases from ordinary commercial mobile use where required</td>
<td>Sensitive finance access may occur on the same mobile platform used for ordinary communications, increasing exposure after device compromise.</td>
</tr>
<tr>
<td>Encryption and authentication controls for device-to-base-station connectivity where available</td>
<td>Mobile sessions tied to finance activity may rely too heavily on carrier-layer assumptions.</td>
</tr>
<tr>
<td rowspan="3"><strong>A2 Short Term Investments</strong></td>
<td>WPA3 adoption where supported</td>
<td>Investment-related activity performed over Wi-Fi may be more exposed to downgrade or weak-exchange risk.</td>
</tr>
<tr>
<td>AES-CCMP encryption for WLAN traffic</td>
<td>Sensitive investment records accessed over Wi-Fi may face weaker confidentiality protection.</td>
</tr>
<tr>
<td>Approved SSID governance</td>
<td>Users may join unsafe or look-alike wireless networks more easily where SSID governance is not clearly defined.</td>
</tr>
<tr>
<td rowspan="3"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Protection against SSID leakage, rogue association, and legacy client weaknesses</td>
<td>Billing and receivables users may connect to rogue or unsafe access points, exposing invoice and customer-payment data.</td>
</tr>
<tr>
<td>Home wireless hardening through strong credentials, changed defaults, WPA-based protection, and disabled SSID broadcast where required</td>
<td>Remote billing work may traverse insecure home wireless environments.</td>
</tr>
<tr>
<td>Recognition that legacy WAN protocols and some messaging services provide weak or limited native security</td>
<td>Receivables-related communications over weak mobile or legacy wireless channels may receive less protection than users assume.</td>
</tr>
<tr>
<td rowspan="3"><strong>A4 Property and Equipment (net)</strong></td>
<td>Control over discoverable/connectable device states</td>
<td>Corporate endpoints may remain unnecessarily discoverable to nearby Bluetooth-capable attackers.</td>
</tr>
<tr>
<td>Risk management for Bluetooth versions, power classes, and compatibility fallback</td>
<td>Mixed Bluetooth versions may fall back to weaker security behavior.</td>
</tr>
<tr>
<td>Special handling for wireless mice and keyboards due to interception and receiver-based compromise risk</td>
<td>Wireless peripherals may allow nearby interception, spoofing, or receiver-based workstation compromise.</td>
</tr>
<tr>
<td rowspan="3"><strong>A5 Goodwill</strong></td>
<td>WWAN/BWA/WiMAX risk awareness and compensating controls</td>
<td>A public incident tied to insecure wide-area wireless usage could damage trust.</td>
</tr>
<tr>
<td>Protection against eavesdropping, spoofing, relay/MITM, weak randomness, and fallback to lower security</td>
<td>A Bluetooth or proximity-wireless incident could become reputationally damaging.</td>
</tr>
<tr>
<td>Reader governance and restriction of unauthorized scanning</td>
<td>Poor governance around wireless-identification or reader practices could create public concern around security maturity.</td>
</tr>
<tr>
<td rowspan="3"><strong>A6 Intangible Assets (net)</strong></td>
<td>Use of stronger pairing modes such as Numeric Comparison, Passkey Entry, or Out-of-Band</td>
<td>Nearby attackers may exploit weak pairing during trust establishment.</td>
</tr>
<tr>
<td>Restriction of weaker pairing patterns such as “Just Works”</td>
<td>Low-assurance pairing can make unauthorized proximity trust establishment easier.</td>
</tr>
<tr>
<td>Management of link keys, pairing keys, confidentiality, integrity, authorization, and device authentication</td>
<td>Weak Bluetooth key and trust governance can expose internal documents, credentials, or synced endpoint data.</td>
</tr>
</tbody>
</table>

### V. List of Potential Threats to Gitlab Inc. That Could Exploit Vulnerabilities of Critical Assets.

<table>
<thead>
<tr>
<th><strong>Assets</strong></th>
<th><strong>Potential Threat</strong></th>
<th><strong>Threats</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="3"><strong>Access Risk Management Control</strong></td>
</tr>
<tr>
<td><strong>A1 Cash and Cash equivalents</strong></td>
<td>Unauthorized Administrative Access / Financial Fraud</td>
<td>Unauthorized admin access, fraudulent payment changes, account takeover of finance workflows, privileged misuse.</td>
</tr>
<tr>
<td><strong>A2 Short Term Investments</strong></td>
<td>Treasury Account Compromise / Insider Misuse</td>
<td>Unauthorized transaction approval, insider misuse, remote login compromise, lateral movement into finance systems.</td>
</tr>
<tr>
<td><strong>A3 Accounts Receivable (net)</strong></td>
<td>Invoice Fraud / Billing System Abuse</td>
<td>Invoice fraud, billing data exposure, unauthorized edits to customer receivables, phishing-led account compromise.</td>
</tr>
<tr>
<td><strong>A4 Property and Equipment (net)</strong></td>
<td>Device Theft / Endpoint Compromise</td>
<td>Theft or tampering of devices, unmanaged endpoint compromise, malware on workforce laptops, unauthorized physical access.</td>
</tr>
<tr>
<td><strong>A5 Goodwill</strong></td>
<td>Reputational Harm Following Breach or Outage</td>
<td>Public breach disclosure, prolonged incident response, customer trust erosion, audit findings and reputational harm.</td>
</tr>
<tr>
<td><strong>A6 Intangible Assets (net)</strong></td>
<td>Intellectual Property Theft / CI/CD Abuse</td>
<td>Source code theft, CI/CD abuse, secrets exposure, IP exfiltration, unauthorized repository access.</td>
</tr>
<tr>
<td colspan="3"><strong>Network Infrastructure Risk Management Control</strong></td>
</tr>
<tr>
<td><strong>A1 Cash and Cash equivalents</strong></td>
<td>Business Email Compromise / Payment Redirection</td>
<td>Business Email Compromise, payment redirection, fraud through compromised finance admin access, ransomware-related cash loss.</td>
</tr>
<tr>
<td><strong>A2 Short Term Investments</strong></td>
<td>Treasury System Compromise / Social Engineering</td>
<td>Compromise of treasury or investment-management accounts, insider misuse, social engineering of custodians or brokers.</td>
</tr>
<tr>
<td><strong>A3 Accounts Receivable (net)</strong></td>
<td>Billing Platform Disruption / Invoice Tampering</td>
<td>Billing platform disruption, invoice tampering, delayed collections, customer payment disputes after breach or outage.</td>
</tr>
<tr>
<td><strong>A4 Property and Equipment (net)</strong></td>
<td>Network Device Compromise / Admin Workstation Abuse</td>
<td>Compromise or misconfiguration of routers, firewalls, corporate endpoints, and admin workstations; physical access to networking gear.</td>
</tr>
<tr>
<td><strong>A5 Goodwill</strong></td>
<td>Public Network Incident / Prolonged Downtime</td>
<td>Public breach disclosure, prolonged downtime, market distrust, customer churn, and reputational damage after network incident.</td>
</tr>
<tr>
<td><strong>A6 Intangible Assets (net)</strong></td>
<td>Route Hijacking / Architecture and Source-Code Exposure</td>
<td>Source code theft, CI/CD exposure, route hijacking, traffic interception, leakage of security design information and proprietary architecture.</td>
</tr>
<tr>
<td colspan="3"><strong>Network Infrastructure Management Risk Management Controls</strong></td>
</tr>
<tr>
<td rowspan="2"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Credential Theft</td>
<td>Attackers may exploit weak remote-access visibility or privileged access persistence to compromise user or administrator accounts.</td>
</tr>
<tr>
<td>Privilege Escalation</td>
<td>An attacker who gains an initial foothold may abuse standing access or weak session governance to obtain broader administrative control.</td>
</tr>
<tr>
<td rowspan="2"><strong>A2 Short Term Investments</strong></td>
<td>Unauthorized Approval Abuse</td>
<td>Incomplete remote-access governance may allow misuse of investment-related approval workflows.</td>
</tr>
<tr>
<td>Credential Compromise</td>
<td>Missing behavioral alerting and remote-access restrictions may increase the chance of undetected compromise of sensitive financial accounts.</td>
</tr>
<tr>
<td rowspan="2"><strong>A3 Accounts Receivable (net)</strong></td>
<td>API Abuse</td>
<td>Exposed services or insufficiently tested interfaces may be targeted for scraping, abuse, or unauthorized transactions.</td>
</tr>
<tr>
<td>DDoS Attack</td>
<td>Public-facing GitLab services may be overwhelmed by malicious traffic, causing outages and operational disruption.</td>
</tr>
<tr>
<td rowspan="2"><strong>A4 Property and Equipment (net)</strong></td>
<td>Man-in-the-Middle Attack</td>
<td>Weak internal path governance, spoofing exposure, or missing ARP controls may expose sensitive data in transit to interception or manipulation.</td>
</tr>
<tr>
<td>Network Reconnaissance and Scanning</td>
<td>Open services, weak port governance, or insufficient traffic analysis may allow attackers to map internal and external attack surfaces.</td>
</tr>
<tr>
<td><strong>A5 Goodwill</strong></td>
<td>Prolonged Incident Duration</td>
<td>Slower manual detection and response may increase outage length and reputational damage.</td>
</tr>
<tr>
<td rowspan="2"><strong>A6 Intangible Assets (net)</strong></td>
<td>Lateral Movement</td>
<td>A compromised service or device may be used to pivot into more sensitive environments because of incomplete isolation.</td>
</tr>
<tr>
<td>Supply Chain Compromise</td>
<td>Weaknesses in access paths or CI-related systems may expose internal assets, secrets, or software delivery workflows.</td>
</tr>
<tr>
<td colspan="3"><strong>Database Management Risk Controls</strong></td>
</tr>
<tr>
<td rowspan="4"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Credential Stuffing / Password Spraying</td>
<td>Missing stronger adaptive password controls and missing anomaly-driven authentication response can increase the chance of finance-linked account compromise.</td>
</tr>
<tr>
<td>Privilege Abuse</td>
<td>Without JIT access and stronger automated privilege review, elevated access may be misused by insiders or attackers who obtain admin credentials.</td>
</tr>
<tr>
<td>Unauthorized Transaction Manipulation</td>
<td>If finance-supporting approval paths are accessed through stale or excessive permissions, attackers may change or abuse sensitive payment-support functions.</td>
</tr>
<tr>
<td>Session Hijacking / Session Misuse</td>
<td>Without forced logout controls for inactive sessions, sensitive finance-linked sessions may remain available to an unauthorized user.</td>
</tr>
<tr>
<td rowspan="4"><strong>A2 Short Term Investments</strong></td>
<td>Phishing / Business Email Compromise</td>
<td>Missing SEG controls can make investment-related communications more vulnerable to approval fraud and malicious message delivery.</td>
</tr>
<tr>
<td>Data Exfiltration</td>
<td>Missing DLP can make it easier for investment records or deal-related data to be copied or exported without detection.</td>
</tr>
<tr>
<td>Insider Misuse</td>
<td>Missing tighter session and information-governance controls can allow authorized users to retain access or misuse sensitive investment information.</td>
</tr>
<tr>
<td>Interception of Sensitive Communications</td>
<td>Missing E2EE for highly sensitive financial exchanges increases the chance that exposed communications may be intercepted beyond endpoints.</td>
</tr>
<tr>
<td rowspan="4"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Web Application Exploitation</td>
<td>Missing WAF protections can leave billing-related web interfaces more vulnerable to malicious requests, probing, or exploit attempts.</td>
</tr>
<tr>
<td>Invoice / Payment Phishing</td>
<td>Missing SEG and DLP controls can make billing staff and receivables workflows more exposed to phishing and invoice-redirection attacks.</td>
</tr>
<tr>
<td>Unauthorized Data Access</td>
<td>Missing dynamic RBAC / ABAC can allow broader-than-necessary access to receivables reports, customer billing data, and related finance records.</td>
</tr>
<tr>
<td>Data Interception / Manipulation</td>
<td>Missing explicit encryption of internal and external network traffic can increase the likelihood of interception or tampering of receivables data flows.</td>
</tr>
<tr>
<td rowspan="4"><strong>A4 Property and Equipment (net)</strong></td>
<td>Malware / Ransomware</td>
<td>Missing stronger OS hardening, secure boot, and timely patching can increase the likelihood of workstation or infrastructure compromise.</td>
</tr>
<tr>
<td>Exploitation of Known Vulnerabilities</td>
<td>Missing regular patching and vulnerability assessments can leave endpoints and support infrastructure exposed to publicly known flaws.</td>
</tr>
<tr>
<td>Lateral Movement</td>
<td>Missing stronger VLAN-based segmentation can allow a compromise on one device to spread into adjacent internal systems more easily.</td>
</tr>
<tr>
<td>Low-Level System Tampering</td>
<td>Missing secure boot and kernel integrity controls can increase the chance of persistent OS-level compromise on important devices.</td>
</tr>
<tr>
<td rowspan="4"><strong>A5 Goodwill</strong></td>
<td>Customer-Visible Breach Event</td>
<td>Missing continuous scanning, intelligence, and stronger incident automation can increase the likelihood that a weakness becomes a public incident.</td>
</tr>
<tr>
<td>Prolonged Incident / Service Disruption</td>
<td>Missing SOAR and limited rehearsal through tabletop exercises can make outages or security incidents last longer and attract more customer attention.</td>
</tr>
<tr>
<td>Emerging Threat Campaigns</td>
<td>Missing threat-intelligence integration can reduce early awareness of new attacker techniques that could harm public trust.</td>
</tr>
<tr>
<td>Regulatory / Contractual Fallout After Incident</td>
<td>Missing regular assurance-style validation can increase the impact of an incident on customer confidence and external scrutiny.</td>
</tr>
<tr>
<td rowspan="4"><strong>A6 Intangible Assets (net)</strong></td>
<td>Source Code Theft / Exfiltration</td>
<td>Missing DLP and insufficient isolation controls can increase the chance of unauthorized export of proprietary code or documentation.</td>
</tr>
<tr>
<td>Malicious Insider Exfiltration</td>
<td>Missing FIM and DLP can make it harder to quickly detect unauthorized copying or tampering involving valuable internal assets.</td>
</tr>
<tr>
<td>Signing-Key / Secret Compromise</td>
<td>Missing HSM-backed protection for sensitive cryptographic operations can increase the impact of key theft or misuse.</td>
</tr>
<tr>
<td>Unauthorized Repository or Configuration Tampering</td>
<td>Missing FIM and stronger isolated handling can increase the chance that important configuration or code changes go unnoticed.</td>
</tr>
<tr>
<td colspan="3"><strong>Application Security Risk Management Controls</strong></td>
</tr>
<tr>
<td rowspan="3"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Privileged Account Abuse / Financial Workflow Manipulation</td>
<td>Standing privileged access can be misused to alter payment-support functions, approval paths, or treasury-linked administrative activity.</td>
</tr>
<tr>
<td>Exploitation of Known Vulnerabilities</td>
<td>Delayed security updates can expose application or administrative paths that support payment workflows and increase risk of successful compromise.</td>
</tr>
<tr>
<td>Lateral Movement After Initial Compromise</td>
<td>Without a fully evidenced zero-trust deployment model, compromise in one application or admin path can spread more easily toward cash-handling workflows.</td>
</tr>
<tr>
<td rowspan="3"><strong>A2 Short Term Investments</strong></td>
<td>Sensitive Data Disclosure</td>
<td>Unmasked investor, custodian, or counterparty information may be disclosed through exports, logs, copied datasets, or support views.</td>
</tr>
<tr>
<td>Database-Driven Data Theft</td>
<td>Lack of deeper field-level protection can increase exposure of highly sensitive records after application or database compromise.</td>
</tr>
<tr>
<td>Key Compromise Misuse</td>
<td>Long-lived encryption keys can remain useful after accidental disclosure or misuse, increasing persistence of unauthorized decryption risk.</td>
</tr>
<tr>
<td rowspan="3"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Cloud Misconfiguration Exploitation</td>
<td>Misconfigured storage, APIs, or access boundaries can expose invoices, billing data, customer payment status, and receivables-related records.</td>
</tr>
<tr>
<td>Application-Configuration Abuse</td>
<td>Configuration drift can create inconsistent protections around receivables services, billing interfaces, or API paths.</td>
</tr>
<tr>
<td>Billing-Data Exfiltration</td>
<td>Sensitive receivables data may be extracted after compromise if especially sensitive billing fields lack deeper protection.</td>
</tr>
<tr>
<td rowspan="3"><strong>A4 Property and Equipment (net)</strong></td>
<td>Endpoint Compromise</td>
<td>Unpatched laptops, runners, and supporting infrastructure may be compromised and then used to pivot into application environments.</td>
</tr>
<tr>
<td>Malware / Ransomware</td>
<td>Weak patch discipline and uneven hardening baselines increase the risk of compromise, encryption, and operational disruption.</td>
</tr>
<tr>
<td>Unauthorized Configuration Changes</td>
<td>Drift in endpoint, runner, or infrastructure settings can weaken access control, deployment integrity, and administrative security.</td>
</tr>
<tr>
<td rowspan="3"><strong>A5 Goodwill</strong></td>
<td>Customer-Visible Breach Event</td>
<td>Weaknesses left exposed can turn into public incidents that damage trust, trigger negative customer perception, and increase scrutiny.</td>
</tr>
<tr>
<td>Delayed Breach Investigation</td>
<td>Shorter or unclear evidence windows can slow root-cause analysis, customer assurance, and post-incident response.</td>
</tr>
<tr>
<td>Public Cloud Exposure Incident</td>
<td>Cloud posture gaps can trigger customer-facing security incidents with reputational fallout and trust erosion.</td>
</tr>
<tr>
<td rowspan="4"><strong>A6 Intangible Assets (net)</strong></td>
<td>Theft of Internal Operational Data</td>
<td>Sensitive internal application data, operational records, and structured internal assets may be exposed if higher-value fields lack deeper protection.</td>
</tr>
<tr>
<td>Long-Term Cryptographic Exposure</td>
<td>Weak key-rotation discipline increases risk after key leakage or misuse and extends attacker persistence.</td>
</tr>
<tr>
<td>CI/CD or Environment Configuration Drift Abuse</td>
<td>Missing IaC-based consistency can allow insecure settings to persist across environments and weaken protection of proprietary assets.</td>
</tr>
<tr>
<td>Service-Tier Compromise Expansion</td>
<td>Incomplete zero-trust deployment maturity can increase blast radius around source code, internal playbooks, product roadmap material, and security design artifacts.</td>
</tr>
<tr>
<td colspan="3"><strong>Wireless Risk Management Controls</strong></td>
</tr>
<tr>
<td rowspan="3"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Mobile-Session Interception or Exposure</td>
<td>Sensitive treasury-related activity performed on ordinary mobile paths may be exposed if stronger wireless-device protections are absent.</td>
</tr>
<tr>
<td>Compromised Mobile Approver Device</td>
<td>A finance approver using a less-segregated mobile device may expose payment-support workflows after device compromise.</td>
</tr>
<tr>
<td>Unauthorized Access Through Weak Mobile Trust Boundaries</td>
<td>Weak separation of high-sensitivity use from ordinary mobile use can increase the chance that stolen or compromised devices are used against finance assets.</td>
</tr>
<tr>
<td rowspan="3"><strong>A2 Short Term Investments</strong></td>
<td>Rogue Access Point / Evil-Twin Attack</td>
<td>Staff accessing investment-related data over Wi-Fi may be lured to unsafe access points where stronger WLAN governance is missing.</td>
</tr>
<tr>
<td>Wireless Interception of Sensitive Investment Activity</td>
<td>Sensitive transaction records may be exposed if users operate on weaker or downgraded wireless protections.</td>
</tr>
<tr>
<td>Credential Theft Through Unsafe SSID Association</td>
<td>Users joining unsafe or spoofed wireless networks may expose credentials tied to investment workflows.</td>
</tr>
<tr>
<td rowspan="3"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Billing-Data Interception Over Unsafe Remote Wi-Fi</td>
<td>Remote AR users on weak home or untrusted wireless networks may expose invoice, payment-status, or customer data.</td>
</tr>
<tr>
<td>Rogue-Network Credential Capture</td>
<td>Receivables staff may disclose credentials or sessions when associating with rogue wireless networks.</td>
</tr>
<tr>
<td>Exposure Through Weak Mobile Messaging Path</td>
<td>Billing-related details may be disclosed if staff assume weak or legacy mobile channels are sufficiently secure.</td>
</tr>
<tr>
<td rowspan="3"><strong>A4 Property and Equipment (net)</strong></td>
<td>Bluetooth-Based Proximity Attack</td>
<td>Nearby attackers may target discoverable laptops, peripherals, or other Bluetooth-capable equipment.</td>
</tr>
<tr>
<td>Wireless Keyboard / Mouse Interception</td>
<td>Keystrokes or workstation input may be captured or spoofed through insecure wireless peripherals.</td>
</tr>
<tr>
<td>Compatibility-Fallback Exploitation</td>
<td>Mixed-version Bluetooth environments can allow attackers to exploit weaker fallback behavior on corporate devices.</td>
</tr>
<tr>
<td rowspan="3"><strong>A5 Goodwill</strong></td>
<td>Customer-Visible Wireless Security Incident</td>
<td>A wireless compromise affecting staff devices, communications, or remote access could become publicly visible and damage trust.</td>
</tr>
<tr>
<td>Reputational Fallout From Insecure Mobile Practice</td>
<td>If a breach is tied to weak mobile or proximity-wireless practices, market confidence may decline.</td>
</tr>
<tr>
<td>Publicized Unauthorized Wireless Scanning Event</td>
<td>Poorly governed wireless-identification or reader practices could create negative external perception of control weakness.</td>
</tr>
<tr>
<td rowspan="3"><strong>A6 Intangible Assets (net)</strong></td>
<td>Unauthorized Bluetooth Pairing to Enterprise Endpoint</td>
<td>Attackers may pair or relay against nearby devices and gain access to sensitive internal materials.</td>
</tr>
<tr>
<td>Theft of Internal Data From Compromised Wireless-Capable Endpoint</td>
<td>Engineering documents, security configs, or playbooks may be exposed from endpoints using weak pairing or trust controls.</td>
</tr>
<tr>
<td>MITM or Spoofing During Device Trust Establishment</td>
<td>Weak pairing modes can allow attackers to interfere with authentication between devices and capture or alter sensitive data flows.</td>
</tr>
</tbody>
</table>

### VI. List of Potential Risks for Critical Assets Where Cybersecurity Implementation Controls Are Missing.

<table>
<thead>
<tr>
<th><strong>Assets</strong></th>
<th><strong>Missing Cybersecurity Control</strong></th>
<th><strong>Potential Risks</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td colspan="3"><strong>Access Risk Management Control</strong></td>
</tr>
<tr>
<td><strong>A1 Cash and Cash equivalents</strong></td>
<td>Just-in-Time Privileged Access / Segregation of Duties / Conditional Access</td>
<td>Fraudulent transfers, unauthorized financial actions, and higher blast radius from standing privileged access.</td>
</tr>
<tr>
<td><strong>A2 Short Term Investments</strong></td>
<td>ABAC / Segregation of Duties / Entitlement Reviews</td>
<td>Excessive financial exposure if approvals are not context-aware and duties are not sufficiently segregated.</td>
</tr>
<tr>
<td><strong>A3 Accounts Receivable (net)</strong></td>
<td>Data Access Controls / Entitlement Reviews</td>
<td>Invoice diversion, billing data leakage, and unauthorized modification of receivables records.</td>
</tr>
<tr>
<td><strong>A4 Property and Equipment (net)</strong></td>
<td>RFID Asset and Media Control / Power and Environmental Protections / Badge plus PIN for Secure Areas</td>
<td>Device theft, endpoint compromise, physical tampering, and operational outage caused by environmental or control failures.</td>
</tr>
<tr>
<td><strong>A5 Goodwill</strong></td>
<td>Biometric Template Encryption / Liveness / Privacy Policy / Entitlement Reviews</td>
<td>Reputational damage, customer distrust, audit scrutiny, and contractual fallout following breach or control failure.</td>
</tr>
<tr>
<td><strong>A6 Intangible Assets (net)</strong></td>
<td>SSH Keys Governance / Service and Robot Accounts Governance / NAC / Zero-Trust Micro-Segmentation / SSH Certificate Authentication</td>
<td>Intellectual property theft, build-pipeline compromise, source code leakage, and long-term competitive harm.</td>
</tr>
<tr>
<td colspan="3"><strong>Network Infrastructure Risk Management Control</strong></td>
</tr>
<tr>
<td><strong>A1 Cash and Cash equivalents</strong></td>
<td>Zero-Trust Micro-Segmentation / IDS-IPS</td>
<td>Fraudulent transfers, incident response cost escalation, and cash burn caused by wider outage blast radius or compromised privileged access.</td>
</tr>
<tr>
<td><strong>A2 Short Term Investments</strong></td>
<td>Network Access Control (802.1X) / Jump Servers / Data Diodes</td>
<td>Greater financial exposure if treasury systems are reached through weak segmentation or poorly restricted admin access.</td>
</tr>
<tr>
<td><strong>A3 Accounts Receivable (net)</strong></td>
<td>Internal Segmentation Firewalls / Firewall Rule Management</td>
<td>Receivables disruption, billing delays, invoice diversion, and customer-payment processing issues after infrastructure compromise.</td>
</tr>
<tr>
<td><strong>A4 Property and Equipment (net)</strong></td>
<td>Next-Generation Firewall / Geo-IP Filtering / SSL-TLS Inspection</td>
<td>Device compromise, router/firewall misconfiguration, operational outages, and hardware abuse resulting from weak infrastructure controls.</td>
</tr>
<tr>
<td><strong>A5 Goodwill</strong></td>
<td>Secure Routing Protocols / Access Control Lists (ACLs)</td>
<td>Reputational damage, customer distrust, contractual fallout, and negative market perception following network outages or public incidents.</td>
</tr>
<tr>
<td><strong>A6 Intangible Assets (net)</strong></td>
<td>Configuration Hardening / Firmware and OS Integrity / Logging and Syslog / Configuration Backups</td>
<td>Intellectual property theft, source code leakage, configuration disclosure, and long-term competitive harm.</td>
</tr>
<tr>
<td colspan="3"><strong>Network Infrastructure Management Risk Management Controls</strong></td>
</tr>
<tr>
<td rowspan="2"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Just in Time Protocol</td>
<td>Increased risk of unauthorized treasury access and fraudulent payment activity through standing elevated access.</td>
</tr>
<tr>
<td>Setting up Alerts for Unusual Login Times, New Devices, and Failed MFA Attempts</td>
<td>Increased risk that suspicious privileged sessions are not detected early enough.</td>
</tr>
<tr>
<td><strong>A2 Short Term Investments</strong></td>
<td>Role-Based Access Control (RBAC) for VPN Users</td>
<td>Increased risk of unauthorized approvals or access to sensitive investment workflows.</td>
</tr>
<tr>
<td rowspan="2"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Next-Generation Firewalls (NGFW) and IPS</td>
<td>Increased risk that malicious traffic reaches billing systems and customer-facing services.</td>
</tr>
<tr>
<td>Regular Port Audits</td>
<td>Increased risk that unnecessary exposed services remain exploitable.</td>
</tr>
<tr>
<td rowspan="3"><strong>A4 Property and Equipment (net)</strong></td>
<td>Access Control Lists (ACLs) on Routers / Switches</td>
<td>Increased risk of unauthorized internal communication across network-supporting infrastructure.</td>
</tr>
<tr>
<td>Critical Patch Deployment within 30 days</td>
<td>Increased risk that known vulnerabilities remain exploitable on devices and network-supporting systems.</td>
</tr>
<tr>
<td>Dynamic ARP Inspection</td>
<td>Increased risk of spoofing and local network manipulation affecting device trust and traffic integrity.</td>
</tr>
<tr>
<td rowspan="2"><strong>A5 Goodwill</strong></td>
<td>SOAR</td>
<td>Increased risk that slower incident handling extends customer-visible disruption and reputational damage.</td>
</tr>
<tr>
<td>MITRE ATT&amp;CK Mapping</td>
<td>Increased risk that detection gaps remain unrecognized and attacker activity persists longer.</td>
</tr>
<tr>
<td rowspan="2"><strong>A6 Intangible Assets (net)</strong></td>
<td>Network Segmentation with VLANs</td>
<td>Increased risk that one compromise spreads more easily into source code, configuration, and internal documentation assets.</td>
</tr>
<tr>
<td>Split Tunnelling</td>
<td>Increased risk of data exposure and uncontrolled remote paths affecting sensitive internal materials.</td>
</tr>
<tr>
<td colspan="3"><strong>Database Management Risk Controls</strong></td>
</tr>
<tr>
<td rowspan="4"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Strong password policies with adaptive authentication based on user behavior and risk levels</td>
<td>Increased risk of unauthorized access to treasury-supporting accounts, leading to fraud, payment abuse, or financial loss.</td>
</tr>
<tr>
<td>Monitor authentication logs for anomalies and enforce automatic account lockouts after multiple failed attempts</td>
<td>Increased risk that brute-force or credential-stuffing activity against sensitive identities is not blocked early enough.</td>
</tr>
<tr>
<td>Just-In-Time (JIT) access provisioning to grant temporary elevated privileges when required</td>
<td>Increased risk that standing elevated access remains available for misuse, increasing blast radius after account compromise.</td>
</tr>
<tr>
<td>Automating access reviews and privilege escalation / de-escalation processes</td>
<td>Increased risk that excessive or stale permissions remain active around payment-related workflows and approvals.</td>
</tr>
<tr>
<td rowspan="4"><strong>A2 Short Term Investments</strong></td>
<td>Deploying Data Loss Prevention (DLP) tools to detect and prevent unauthorized data transfers</td>
<td>Increased risk of unauthorized disclosure or exfiltration of highly sensitive investment and approval data.</td>
</tr>
<tr>
<td>Secure Email Gateways (SEG) to prevent unauthorized data leaks via email</td>
<td>Increased risk of phishing-based compromise, approval fraud, and malicious email delivery affecting investment-related communications.</td>
</tr>
<tr>
<td>End-to-End Encryption (E2EE) for financial transactions and client data</td>
<td>Increased risk that especially sensitive investment-related exchanges are exposed or intercepted outside endpoint trust boundaries.</td>
</tr>
<tr>
<td>Session management controls with forced logouts for inactive sessions</td>
<td>Increased risk that dormant privileged sessions remain active and can be abused by an unauthorized user.</td>
</tr>
<tr>
<td rowspan="4"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC) for dynamic permission</td>
<td>Increased risk that billing users or systems can access more customer and financial data than required, worsening impact if compromised.</td>
</tr>
<tr>
<td>Deploying Data Loss Prevention (DLP) tools to detect and prevent unauthorized data transfers</td>
<td>Increased risk of customer billing exports, invoices, and receivables reports leaving controlled channels without detection.</td>
</tr>
<tr>
<td>Web Application Firewall (WAF)</td>
<td>Increased risk that customer-facing receivables-related web interfaces are exploited, disrupted, or abused.</td>
</tr>
<tr>
<td>Encrypting internal and external network traffic</td>
<td>Increased risk of interception, tampering, or disclosure of receivables-related data during transmission.</td>
</tr>
<tr>
<td rowspan="4"><strong>A4 Property and Equipment (net)</strong></td>
<td>Hardening of operating systems with CIS benchmarks</td>
<td>Increased risk of insecure defaults, unnecessary services, and broader attack surface on devices and supporting infrastructure.</td>
</tr>
<tr>
<td>Secure Boot and Kernel Integrity Protection to prevent OS-level attacks</td>
<td>Increased risk of persistent low-level malware or unauthorized boot-chain modification on important devices.</td>
</tr>
<tr>
<td>Regular patching and vulnerability assessments</td>
<td>Increased risk that known vulnerabilities on laptops, workstations, and infrastructure are exploited before remediation.</td>
</tr>
<tr>
<td>Segmentation using VLANs</td>
<td>Increased risk that one compromised device enables wider lateral movement across internal systems and network-supporting assets.</td>
</tr>
<tr>
<td rowspan="4"><strong>A5 Goodwill</strong></td>
<td>Continuous vulnerability scanning and penetration testing</td>
<td>Increased risk that exploitable weaknesses remain undiscovered until they become customer-visible incidents that damage trust.</td>
</tr>
<tr>
<td>Security Orchestration, Automation, and Response (SOAR) solutions for incident response</td>
<td>Increased risk that delayed containment extends incident duration, increasing customer impact and reputational harm.</td>
</tr>
<tr>
<td>Threat intelligence feeds to proactively detect and respond to emerging threats</td>
<td>Increased risk that new attacker campaigns are not recognized early enough to prevent public disruption or trust erosion.</td>
</tr>
<tr>
<td>Regular tabletop exercises for incident response readiness</td>
<td>Increased risk that crisis decision-making is slower and less coordinated during a major incident, increasing reputational damage.</td>
</tr>
<tr>
<td rowspan="4"><strong>A6 Intangible Assets (net)</strong></td>
<td>Enabling file integrity monitoring (FIM) for sensitive data repositories</td>
<td>Increased risk that unauthorized code, configuration, or documentation changes are not detected quickly enough.</td>
</tr>
<tr>
<td>Use isolated environments (sandboxing)</td>
<td>Increased risk that risky tools, tests, or processes affect sensitive repositories or operational artifacts more directly than intended.</td>
</tr>
<tr>
<td>Hardware Security Modules (HSMs) for secure cryptographic operations</td>
<td>Increased risk that key material or sensitive signing operations are less isolated and therefore more exposed to compromise.</td>
</tr>
<tr>
<td>Deploying Data Loss Prevention (DLP) tools to detect and prevent unauthorized data transfers</td>
<td>Increased risk of exfiltration of source code, internal playbooks, security configurations, and proprietary designs.</td>
</tr>
<tr>
<td colspan="3"><strong>Application Security Risk Management Controls</strong></td>
</tr>
<tr>
<td rowspan="3"><strong>A1 Cash and Cash equivalents</strong></td>
<td>JIT privileged access</td>
<td>Increased risk that standing elevated access is misused during payment or treasury-support activities.</td>
</tr>
<tr>
<td>Automated security updates and patch management</td>
<td>Increased risk that known exploitable weaknesses affect systems tied to cash movement.</td>
</tr>
<tr>
<td>Zero-trust deployment principles</td>
<td>Increased risk that compromise in one service path expands into payment-support workflows.</td>
</tr>
<tr>
<td rowspan="3"><strong>A2 Short Term Investments</strong></td>
<td>Data masking and tokenization for PII</td>
<td>Increased risk of disclosure of sensitive financial counterparty and investor-related data.</td>
</tr>
<tr>
<td>Column-level encryption</td>
<td>Increased risk that especially sensitive records are exposed after application or database compromise.</td>
</tr>
<tr>
<td>Centralized KMS rotation</td>
<td>Increased risk that long-lived key material remains usable after exposure.</td>
</tr>
<tr>
<td rowspan="3"><strong>A3 Accounts Receivable (net)</strong></td>
<td>CSPM-based posture review</td>
<td>Increased risk that cloud misconfigurations expose billing data, invoice artifacts, or payment-related services.</td>
</tr>
<tr>
<td>Automated security configuration management</td>
<td>Increased risk of inconsistent receivables-service security across environments.</td>
</tr>
<tr>
<td>Column-level encryption</td>
<td>Increased risk that highly sensitive billing records are disclosed after compromise.</td>
</tr>
<tr>
<td rowspan="3"><strong>A4 Property and Equipment (net)</strong></td>
<td>Automated patch management</td>
<td>Increased risk of compromise of application-supporting endpoints, runners, and infrastructure.</td>
</tr>
<tr>
<td>Security hardening standards</td>
<td>Increased risk that inconsistent baselines widen the application-support attack surface.</td>
</tr>
<tr>
<td>Automated security configuration management</td>
<td>Increased risk of drift-driven misconfigurations affecting administrative and deployment security.</td>
</tr>
<tr>
<td rowspan="3"><strong>A5 Goodwill</strong></td>
<td>One-year log retention</td>
<td>Increased risk of incomplete investigation records during high-impact incidents, worsening trust and external scrutiny.</td>
</tr>
<tr>
<td>CSPM-based posture review</td>
<td>Increased risk that preventable cloud-exposure incidents become public.</td>
</tr>
<tr>
<td>Automated patch management</td>
<td>Increased risk that avoidable weaknesses turn into customer-visible disruption or breach.</td>
</tr>
<tr>
<td rowspan="4"><strong>A6 Intangible Assets (net)</strong></td>
<td>Column-level encryption</td>
<td>Increased risk that sensitive internal application data and operational records are exposed.</td>
</tr>
<tr>
<td>Centralized KMS rotation</td>
<td>Increased risk that key compromise has longer persistence and wider effect.</td>
</tr>
<tr>
<td>Infrastructure as Code</td>
<td>Increased risk of inconsistent application-security settings across environments.</td>
</tr>
<tr>
<td>Zero-trust deployment principles</td>
<td>Increased risk that compromise in one application tier spreads to high-value engineering assets.</td>
</tr>
<tr>
<td colspan="3"><strong>Wireless Risk Management Controls</strong></td>
</tr>
<tr>
<td rowspan="3"><strong>A1 Cash and Cash equivalents</strong></td>
<td>Secure cellular phone and secure smartphone use for higher sensitivity workloads</td>
<td>Increased risk that treasury-support activity conducted on ordinary mobile devices is exposed to weaker wireless protections than the asset value justifies.</td>
</tr>
<tr>
<td>Separation of classified/high-sensitivity use cases from ordinary commercial mobile use where required</td>
<td>Increased risk that compromise of an everyday mobile device affects sensitive finance workflows.</td>
</tr>
<tr>
<td>Encryption and authentication controls for device-to-base-station connectivity where available</td>
<td>Increased risk that mobile finance access relies too heavily on carrier protections and is more exposed in transit.</td>
</tr>
<tr>
<td rowspan="3"><strong>A2 Short Term Investments</strong></td>
<td>WPA3 adoption where supported, including stronger enterprise and personal exchange models</td>
<td>Increased risk that investment-related activity is exposed to weaker Wi-Fi protection or downgrade behavior.</td>
</tr>
<tr>
<td>AES-CCMP encryption for WLAN traffic</td>
<td>Increased risk that sensitive investment data traversing wireless networks is less protected than required.</td>
</tr>
<tr>
<td>Approved SSID governance, including disabling unnecessary SSID broadcast in non-production or home/lab contexts</td>
<td>Increased risk that users join unsafe or spoofed wireless networks while handling investment information.</td>
</tr>
<tr>
<td rowspan="3"><strong>A3 Accounts Receivable (net)</strong></td>
<td>Protection against SSID leakage, rogue association, and legacy client weaknesses</td>
<td>Increased risk that receivables users disclose credentials or sessions through rogue association.</td>
</tr>
<tr>
<td>Home wireless hardening through strong credentials, changed defaults, WPA-based protection, and disabled SSID broadcast where required</td>
<td>Increased risk that customer billing data is processed over inadequately secured home wireless environments.</td>
</tr>
<tr>
<td>Recognition that legacy WAN protocols and some messaging services provide weak or limited native security</td>
<td>Increased risk that staff overestimate the security of wireless/mobile channels used around billing workflows.</td>
</tr>
<tr>
<td rowspan="3"><strong>A4 Property and Equipment (net)</strong></td>
<td>Control over discoverable/connectable device states</td>
<td>Increased risk of nearby discovery and targeting of company laptops and peripherals.</td>
</tr>
<tr>
<td>Risk management for Bluetooth versions, power classes, and compatibility fallback</td>
<td>Increased risk that older or mixed Bluetooth implementations weaken endpoint security.</td>
</tr>
<tr>
<td>Special handling for wireless mice and keyboards due to interception and receiver-based compromise risk</td>
<td>Increased risk that workstation activity is intercepted or spoofed through insecure wireless peripherals.</td>
</tr>
<tr>
<td rowspan="3"><strong>A5 Goodwill</strong></td>
<td>WWAN/BWA/WiMAX risk awareness and compensating controls for technologies with limited default security</td>
<td>Increased risk that preventable wireless-security weaknesses become public incidents that harm trust.</td>
</tr>
<tr>
<td>Protection against eavesdropping, spoofing, relay/MITM, weak randomness, and fallback to lower security</td>
<td>Increased risk that a Bluetooth or proximity-wireless event produces reputational and customer-confidence damage.</td>
</tr>
<tr>
<td>Reader governance and restriction of unauthorized scanning</td>
<td>Increased risk that weak governance of wireless-identification practices becomes an externally visible security concern.</td>
</tr>
<tr>
<td rowspan="3"><strong>A6 Intangible Assets (net)</strong></td>
<td>Use of stronger pairing modes such as Numeric Comparison, Passkey Entry, or Out-of-Band where supported</td>
<td>Increased risk that sensitive engineering assets are exposed through weak Bluetooth trust establishment.</td>
</tr>
<tr>
<td>Restriction of weaker pairing patterns such as “Just Works” where higher assurance is needed</td>
<td>Increased risk that low-assurance pairing enables unauthorized proximity access to valuable internal data.</td>
</tr>
<tr>
<td>Management of link keys, pairing keys, confidentiality, integrity, authorization, and device authentication</td>
<td>Increased risk that weak Bluetooth trust/key governance increases exposure of internal configurations, playbooks, and source material.</td>
</tr>
</tbody>
</table>

### VII. Risk Prevention Strategy – Recommended Hardening Prevention Controls and Policies.

> **Access Risk Management Controls**

1.  **Attribute-Based Access Control (ABAC)**

    - **Control:** Apply contextual access checks based on device posture, location, and risk context.

    - **Policy:** Establish an ABAC Standard requiring environment, device-health, and geo-based rules for sensitive applications.

2.  **Just-in-Time Privileged Access Management**

    - **Control:** Deploy time-bounded elevation for privileged actions with approval workflows.

    - **Policy:** Create a Privileged Access Management Standard defining approval, expiry, logging, and session oversight.

3.  **Conditional Access / Risk-Based Authentication**

    - **Control:** Enforce policy gates for impossible travel, unmanaged devices, risky sign-ins, and high-value apps.

    - **Policy:** Publish a Conditional Access and Device Compliance Policy requiring risk scoring for every authentication event.

4.  **Zero-Trust Micro-Segmentation**

    - **Control:** Implement default-deny east-west segmentation between production, finance, and corporate systems.

    - **Policy:** Define Zero-Trust Segmentation Standard mandating microsegments for high-value systems and explicit allow lists.

5.  **SSH Certificate Authentication**

    - **Control:** Replace static SSH trust with signed short-lived SSH certificates.

    - **Policy:** Create an Administrative Access Certificate Policy covering issuance, expiry, and revocation.

6.  **Data Access Controls**

    - **Control:** Apply masking, tokenization, and minimum-necessary data exposure for sensitive records.

    - **Policy:** Create a Data Access Control Policy for sensitive fields, logs, exports, and tenant-isolation requirements.

7.  **Entitlement Reviews**

    - **Control:** Review high-risk and privileged access on a recurring schedule.

    - **Policy:** Create a Periodic User Access Review Policy with quarterly certification and evidence retention.

8.  **Physical Access Strengthening**

    - **Control:** Add visitor management, zoning, escort controls, and secure-room badge-plus-PIN requirements.

    - **Policy:** Create a Controlled Facility Access Policy for visitors, escorts, secure zones, and after-hours restrictions.

9.  **RFID Asset and Media Control**

    - **Control:** Tag movable devices and removable media, and log custody changes.

    - **Policy:** Create an Asset Tagging and Media Control Policy.

10. **Biometric Safeguards for Sensitive Zones**

- **Control:** Where biometrics are used, require liveness detection, encryption, and fallback methods.

- **Policy:** Create a Biometric Security and Privacy Policy.

  **Network Infrastructure Risk Management Control**

> 11\. **Adopt Zero Trust Micro-Segmentation**

- **Control:** Implement default-deny east-west controls and allow-list only approved service-to-service communications.

- **Policy:** Create a **Micro-Segmentation Standard** requiring segmentation validation, explicit trust boundaries, and periodic enclave review.

> **12. Strengthen Internal Segmentation Firewalling**

- **Control:** Enforce segmentation between finance, engineering, production, and administrative environments with policy-based internal firewalls.

- **Policy:** Create an **Internal Firewall Baseline Policy** with change control and periodic rules review.

> **13. Improve Secure Administrative Access**

- **Control:** Require all sensitive administration to pass through bastions or jump servers with strong MFA and device-compliance checks.

- **Policy:** Create a **Privileged Access Path Policy** requiring bastion-only access to sensitive network enclaves.

> **14. Expand Detection and Prevention Coverage**

- **Control:** Deploy IDS/IPS coverage at enclave boundaries and strengthen WAF rule tuning for public-facing services and APIs.

- **Policy:** Create a **Network Threat Detection Policy** defining boundary-monitoring, signature lifecycle, anomaly-detection, and tuning requirements.

> **15. Implement Network Access Control**

- **Control:** Enforce 802.1X and posture validation before endpoints can join internal network zones.

- **Policy:** Create a **Network Access Control and Device Compliance Policy**.

> **16. Improve Router Security Baselines**

- **Control:** Enforce secure management protocols, routing authentication, restrictive management ACLs, and hardened device baselines.

- **Policy:** Create a **Routing Security Standard** covering secure routing adjacencies, admin access, and integrity requirements.

> **17. Establish Configuration Integrity and Backup Protections**

- **Control:** Maintain encrypted version-controlled backups of router and firewall configurations and validate integrity before restoration.

- **Policy:** Create a **Network Configuration Backup and Integrity Policy**.

> **18. Introduce Cryptographic Agility Planning**

- **Control:** Inventory TLS and SSH dependencies, strengthen rotation practices, and prepare for future algorithm transition needs.

- **Policy:** Create a **Crypto Agility Standard** covering certificates, SSH trust, and key-rotation planning.

**Network Infrastructure Management Security Risk Management Controls**

> **19. Strengthen Ports, Protocols, and Services Governance**

- **Control:** Restrict exposed ports, protocols, and services to only those required for approved business operations and remove unnecessary service exposure.

- **Policy:** Create a Ports, Protocols, and Services Governance Policy requiring approved service inventories, business justification, and regular exposure review.

> **20. Require Regular Port Audits**

- **Control:** Perform recurring reviews of exposed ports and active services to reduce unnecessary attack surface and detect legacy exposure.

- **Policy:** Create a Network Service Exposure Review Policy requiring scheduled audits of externally and internally exposed service paths.

> **21. Strengthen Device Security Baselines**

- **Control:** Enforce secure configuration, encryption, and patching requirements for endpoints, appliances, and other network-connected devices.

- **Policy:** Create an Endpoint and Network-Connected Device Security Baseline Policy requiring secure configuration, disk encryption, and managed hardening.

> **22. Implement Defined Critical Patch Timelines**

- **Control:** Require critical vulnerabilities affecting endpoints and network-connected systems to be remediated within a defined and enforceable time window.

- **Policy:** Create a Critical Patch and Remediation Policy requiring documented deadlines, validation, and escalation for overdue high-risk patches.

> **23. Formalize Just-In-Time Protocol for Managed Devices**

- **Control:** Replace standing privileged access on managed systems with approval-based, time-limited elevation where possible.

- **Policy:** Create a Privileged Endpoint Access Policy requiring controlled, monitored, and temporary elevation for high-risk administrative actions.

> **24. Expand Device Monitoring and Security Telemetry**

- **Control:** Centralize logging, endpoint telemetry, and monitored security events from managed devices to improve detection and investigation.

- **Policy:** Create a Device Monitoring and Centralized Logging Policy requiring event collection, retention, review, and escalation for security-relevant device activity.

> **25. Improve Security Event Correlation**

- **Control:** Correlate security events across endpoints, remote access, and network-management systems to improve triage and anomaly detection.

- **Policy:** Create a Security Logging and Correlation Policy requiring centralized review and correlation of security telemetry across monitored systems.

> **26. Strengthen AAA Governance for Network Access**

- **Control:** Centralize network-related identity, authentication, and access governance through approved federation, MFA, and role-based access decisions.

- **Policy:** Create a Network AAA Governance Policy requiring centralized authentication, MFA enforcement, and minimum-necessary access assignment.

> **27. Strengthen Access Accounting and Review**

- **Control:** Log and review security-relevant authentication and authorization activity for network-managed access paths and remote connections.

- **Policy:** Create an Access Accounting and Review Policy requiring logging, retention, and review of sensitive network and remote-access events.

> **28. Expand Network Traffic Analysis Visibility**

- **Control:** Improve visibility into suspicious packets, protocol anomalies, and malicious sessions on relevant network paths.

- **Policy:** Create a Network Traffic Visibility and Detection Policy requiring traffic-analysis coverage and monitoring of critical network paths.

> **29. Adopt ATT&CK-Aligned Detection Mapping**

- **Control:** Map detection use cases and monitoring rules to adversary tactics and techniques to improve coverage and detection quality.

- **Policy:** Create a Detection Coverage Mapping Policy requiring ATT&CK-aligned review of network detection capability.

> **30. Introduce SOAR-Driven Preventive Orchestration**

- **Control:** Automate enrichment, triage, and first-step containment actions for recurring suspicious network events where feasible.

- **Policy:** Create a Security Automation and Orchestration Policy requiring repeatable handling for high-frequency network alert scenarios.

> **31. Require Scheduled Independent Penetration Testing**

- **Control:** Perform recurring penetration testing and adversary-simulation-style validation to identify control weaknesses in exposed services and operational network paths.

- **Policy:** Create a Penetration Testing and Security Validation Policy requiring scheduled testing and documented remediation follow-up.

> **32. Strengthen Network Segmentation and VLAN Governance**

- **Control:** Use logical network separation to reduce unnecessary lateral movement between business systems, administrative systems, and sensitive assets.

- **Policy:** Create a Network Segmentation and VLAN Policy requiring approved segmentation design, documented trust boundaries, and change review.

> **33. Improve Layer 2 Protections**

- **Control:** Enable protections against spoofing, insecure switching behavior, and unauthorized local network attachment where technically appropriate.

- **Policy:** Create a Layer 2 Network Protection Policy requiring local-network abuse protections and secure switching controls.

> **34. Disable Unused Access Paths**

- **Control:** Disable unused switch ports and other unnecessary connectivity paths to reduce unauthorized physical or logical access opportunities.

- **Policy:** Create a Switch Port and Unused Connectivity Control Policy requiring shutdown of unnecessary switch interfaces and review of unused network access points.

> **35. Strengthen Remote Access VPN Governance**

- **Control:** Require approved VPN technologies, encrypted tunnels, and managed remote-access practices for access from untrusted networks or into sensitive internal systems.

- **Policy:** Create a Virtual Private Network Security Policy requiring approved VPN usage, encryption, and controlled remote-access enforcement.

> **36. Improve VPN Logging and Alerting**

- **Control:** Record and monitor VPN activity centrally and alert on unusual login patterns, new devices, failed MFA attempts, and other suspicious remote-access indicators.

- **Policy:** Create a VPN Access Logging and Remote Access Alerting Policy requiring centralized review and alerting for suspicious VPN activity.

> **37. Restrict VPN Reachability by Role**

- **Control:** Limit remote users to only the internal systems and services required for their job responsibilities.

- **Policy:** Create a Role-Based Remote Access Policy requiring least-privilege remote-access entitlements for VPN users.

> **38. Govern Split Tunnelling and Exception Paths**

- **Control:** Restrict or tightly govern split tunnelling and exception-based remote connectivity to prevent uncontrolled exposure of internal traffic paths.

- **Policy:** Create a Split Tunnelling and Remote Access Exception Policy requiring security approval and documented justification for exceptions.

**Database Management Risk Controls**

**39. Formalize a Database Credential Management Standard**

- **Control:** Require all database credentials to be stored outside application source code, rotated on a defined schedule, assigned uniquely per business function, and restricted on a need-to-know basis.

- **Policy:** Create a Database Credentials Coding Policy.

**40. Strengthen Database Service Account Governance**

- **Control:** Document all service accounts that connect to production databases, enforce unique credentials per service, and prohibit credential sharing between applications.

- **Policy:** Create a Service Account and Application Credential Policy.

**41. Implement Database-Specific Least Privilege Reviews**

- **Control:** Require periodic review of roles, grants, and access paths to production databases and related administrative services.

- **Policy:** Create a Database Access Review Policy.

**42. Adopt Time-Bound Privileged Database Administration**

- **Control:** Use approval-based, time-limited elevated access for database and production administration tasks.

- **Policy:** Create a Privileged Database Access Policy.

**43. Improve Segmentation Around Database-Connected Assets**

- **Control:** Separate application, administrative, and data paths more explicitly so compromise in one area does not easily spread into database services.

- **Policy:** Create a Database Network Segmentation Policy.

**44. Formalize Secure Secrets Handling in Development and CI/CD**

- **Control:** Require secrets to remain outside repositories and ensure credential scanning, review, and rotation are integrated into development workflows.

- **Policy:** Create a Secure Secret Handling and CI/CD Credential Policy.

**45. Establish Defined Patch Windows for Database-Relevant Systems**

- **Control:** Require critical security patches for database hosts, supporting infrastructure, and privileged endpoints to be validated and applied within a defined time window.

- **Policy:** Create a Database Platform Patching Policy.

**46. Create Database Change Integrity Controls**

- **Control:** Require approval and review for schema-affecting, migration-related, or sensitive operational configuration changes.

- **Policy:** Create a Database Change and Migration Control Policy.

**47. Strengthen Monitoring of Database Access Paths**

- **Control:** Expand logging and review around sensitive database access, especially administrative and service-account activity.

- **Policy:** Create a Database Activity Logging and Monitoring Policy.

**48. Expand Recovery Validation for Critical Database Workloads**

- **Control:** Perform targeted validation of restores for the most critical operational and financial data paths.

- **Policy:** Create a Database Backup Validation and Restore Testing Policy.

**Application Security Risk Management Controls**

> **49. Data masking and tokenization**

- **Control:** Apply masking and tokenization to customer- and investment-related sensitive data in application views, analytics, logs, and exports.

- **Policy:** Create a Data Masking and Tokenization Policy.

**50. Sensitive-data field encryption**

- **Control:** Apply column-level encryption to especially sensitive structured application data.

- **Policy:** Create a Sensitive Data Field Encryption Policy.

**51. Key management and rotation**

- **Control:** Enforce centralized KMS governance with scheduled key rotation, access restriction, and rekey procedures.

- **Policy:** Create a Key Management and Rotation Policy.

**52. Privileged access hardening**

- **Control:** Replace standing privileged access with approval-based, time-bound elevation for sensitive administrative actions.

- **Policy:** Create a Privileged Access Policy.

**53. Audit retention and evidence preservation**

- **Control:** Retain high-value security and application logs for at least one year where operational or investigative needs require it.

- **Policy:** Create an Audit Retention and Evidence Preservation Policy.

**54. Infrastructure as Code governance**

- **Control:** Manage critical application and infrastructure configuration through reviewed, version-controlled IaC.

- **Policy:** Create an Infrastructure as Code Security Policy.

**55. System hardening baselines**

- **Control:** Apply documented hardening baselines across application servers, runners, endpoints, and administrative systems.

- **Policy:** Create a System Hardening Baseline Policy.

**56. Automated configuration governance**

- **Control:** Detect and remediate security-configuration drift across production and supporting environments.

- **Policy:** Create an Automated Security Configuration Management Policy.

**57. Cloud security posture review**

- **Control:** Perform recurring posture reviews of cloud assets supporting APIs, storage, logging, and backup workflows.

- **Policy:** Create a Cloud Security Posture Management Policy.

**58. Patch automation**

- **Control:** Automate prioritization and rollout of security updates for critical application-supporting systems and administrative infrastructure.

- **Policy:** Create a Security Patch Automation Policy.

**59. Zero-trust application access**

- **Control:** Enforce identity, device, and context-based access decisions between application tiers, administrative paths, and sensitive production assets.

- **Policy:** Create a Zero-Trust Application Access Policy.

**Wireless Risk Management Controls**

60. **Enterprise wireless authentication**

- **Control:** Require enterprise wireless access to use 802.1x-oriented controls with strong EAP-based frameworks, prioritizing higher-assurance methods such as EAP-TLS where feasible.

- **Policy:** Create an Enterprise Wireless Authentication Policy.

61. **Wireless encryption governance**

- **Control:** Require WPA3 where supported and, at minimum, WPA2/RSN with AES-CCMP for authorized wireless communications handling company data.

- **Policy:** Create a Wireless Encryption Standard Policy.

62. **SSID governance**

- **Control:** Maintain an approved SSID list, restrict association with unapproved networks where feasible, and document when SSID broadcast should be disabled in limited environments.

- **Policy:** Create an SSID and Authorized Wireless Network Governance Policy.

63. **Home wireless hardening**

- **Control:** Require strong credentials, changed defaults, current router firmware, and modern WPA-based protection for home networks used to access GitLab-managed data.

- **Policy:** Create a Home Wireless Hardening Policy.

64. **Bluetooth governance**

- **Control:** Govern Bluetooth use under IEEE 802.15.1 / WPAN expectations, including approved versions, device classes, and required secure settings.

- **Policy:** Create a Bluetooth Security Governance Policy.

65. **Secure Bluetooth pairing**

- **Control:** Require Secure Simple Pairing with stronger pairing modes such as Numeric Comparison, Passkey Entry, or Out-of-Band where supported, and prohibit “Just Works” where higher assurance is needed.

- **Policy:** Create a Secure Bluetooth Pairing Policy.

66. **Wireless peripheral governance**

- **Control:** Restrict or tightly govern wireless mice and keyboards, require approved encrypted models where used, and disable unnecessary peripherals on sensitive endpoints.

- **Policy:** Create a Wireless Peripheral Security Policy.

67. **Discoverability restrictions**

- **Control:** Disable discoverable/connectable states by default unless operationally required and approved.

- **Policy:** Create a Wireless Discoverability and Connectivity Policy.

68. **Mobile and PED security**

- **Control:** Require passcodes, device encryption, current supported OS, patching, MFA, VPN / SSL/TLS use, and controlled mobile access paths for phones, tablets, PDAs, and wireless email devices.

- **Policy:** Create a Mobile and PED Wireless Security Policy.

69. **Cellular and messaging safeguards**

- **Control:** Prohibit sensitive company discussions over SMS/MMS, require approved channels such as Slack or Zoom for work messaging, and require compensating controls where carrier-layer protections are insufficient.

- **Policy:** Create a Cellular and Messaging Security Policy.

70. **RFID data and reader governance**

- **Control:** Do not store sensitive data directly on RFID tags unless encrypted, restrict reader use, and segment any network-connected RFID reader infrastructure from critical systems.

- **Policy:** Create an RFID Data Protection and Reader Governance Policy.

71. **Wireless boundary enforcement**

- **Control:** Place wireless access points, controllers, gateways, and concentrators behind screened subnets, VLANs, DMZ-style boundaries, or equivalent enforcement controls with monitoring.

- **Policy:** Create a Wireless Boundary and Segmentation Policy.

### VIII. Risk Response Strategy – Recommended Hardening Response Controls and Policies.

**Access Risk Management Controls**

> 1\. **Centralized Monitoring and Response**

- **Response Control:** Tune SIEM and alerting rules for anomalous access, privilege changes, and unusual exports.

- **Response Policy:** Create a SIEM Monitoring and Access Incident Response Policy.

> 2\. **Automated Incident Containment**

- **Response Control:** Revoke sessions, disable accounts, rotate secrets, and quarantine endpoints when compromise is suspected.

- **Response Policy:** Create an Automated Identity Containment Policy.

> 3\. **Privileged Access Incident Response**

- **Response Control:** Immediately rebase line privileged groups after incidents and force recertification.

- **Response Policy:** Create a Privileged Account Incident Response Policy.

> 4\. **Device and Asset Recovery Procedures**

- **Response Control:** Establish rapid process for lost devices, removed media, and physical intrusion review.

- **Response Policy:** Create an Endpoint and Physical Asset Recovery Policy.

> 5\. **Access Log Preservation and Forensics**

- **Response Control:** Preserve authentication, authorization, and admin logs to support investigation.

- **Response Policy:** Create an Access Forensics and Evidence Retention Policy.

> 6\. **Incident Communications**

- **Response Control:** Prepare breach, fraud, and access-compromise communication steps.

- **Response Policy:** Create an Identity and Access Incident Communications Policy.

  **Network Infrastructure Risk Management Control**

> **7. Incident Response and Management**

- **Response Control:** Define containment, eradication, and recovery workflows for network infrastructure incidents across GitLab environments.

- **Response Policy:** Create a **Security Incident Response Policy** with severity levels, escalation paths, and infrastructure-specific handling procedures.

> **8. Major Incident Communications**

- **Response Control:** Formalize outage and breach communications for customers, legal stakeholders, and internal leadership.

- **Response Policy:** Create a **Major Incident Communications Policy**.

> **9. DDoS / Availability Response**

- **Response Control:** Establish emergency traffic filtering, WAF response rules, rate-limiting, and edge-provider escalation procedures.

- **Response Policy:** Create a **DDoS Response Runbook**.

> **10. Service Degradation and Failover**

- **Response Control:** Define controlled degradation, failover triggers, rollback procedures, and recovery validation steps.

- **Response Policy:** Create a **Service Degradation and Failover SOP**.

> **11. Forensic Readiness**

- **Response Control:** Preserve router, firewall, edge, and authentication logs with time synchronization and protected retention.

  **Response Policy:** Create a **Network Device Logging Preservation Policy**.

> **12. Evidence Handling and Chain of Custody**

- **Response Control:** Ensure collected network evidence is hashed, stored, transferred, and documented correctly.

- **Response Policy:** Create an **Evidence Handling and Chain-of-Custody Procedure**.

> **13. Disaster Recovery and Business Continuity**

- **Response Control:** Define recovery time and recovery point objectives by infrastructure criticality and test restoration periodically.

- **Response Policy:** Create an **RTO/RPO Policy** and a **Quarterly Restoration Testing Policy**.

> **14. Containment Playbooks for Network Compromise**

- **Response Control:** Create rapid isolation, known-good restoration, config rollback, key rotation, and session invalidation procedures for router/firewall compromise.

- **Response Policy:** Create a **Router / Firewall Compromise Containment SOP** and a **Credential Rotation and Session Kill Procedure**.

**Network Infrastructure Management Security Risk Management Controls**

> **15. Ports, Protocols, and Services Incident Handling**

- **Response Control:** Immediately restrict or disable unauthorized ports, protocols, and exposed services when suspicious exposure or misuse is detected.

- **Response Policy:** Create a Ports, Protocols, and Services Emergency Restriction Procedure.

> **16. Device Compromise Response**

- **Response Control:** Quarantine compromised endpoints or network-connected devices, preserve telemetry, and initiate credential review where device abuse is suspected.

- **Response Policy:** Create a Compromised Device Isolation and Investigation Policy.

> **17. Centralized Monitoring and Escalation**

- **Response Control:** Escalate anomalous device and network alerts through centralized monitoring workflows and preserve event records for investigation.

- **Response Policy:** Create a SIEM Escalation and Event Preservation Policy.

> **18. Authentication, Authorization, and Accounting Incident Response**

- **Response Control:** Disable affected accounts, revoke sessions, enforce reauthentication, and review access assignments after suspicious authentication or authorization events.

- **Response Policy:** Create a Network Access and Identity Incident Response Policy.

> **19. Network Intrusion Detection Response**

- **Response Control:** Investigate network-detection alerts through defined playbooks, correlate evidence with centralized logging, and contain malicious traffic where necessary.

- **Response Policy:** Create a Network Detection Alert Handling and Investigation Policy.

> **20. Switch and VLAN Misconfiguration Response**

- **Response Control:** Correct unauthorized VLAN changes, disable unsafe ports, and validate local network protections when switching-layer abuse or misconfiguration is detected.

- **Response Policy:** Create a Switch Misconfiguration and VLAN Recovery Procedure.

> **21. VPN Session Investigation and Containment**

- **Response Control:** Review suspicious VPN sessions, terminate risky connections, investigate unusual remote-access behavior, and preserve VPN logs for forensics.

- **Response Policy:** Create a VPN Session Investigation and Containment Policy.

**Database Management Risk Control**

> **22. Database Credential Exposure Response**

- **Response Control:** Immediately rotate affected credentials, terminate active sessions, validate access logs, and confirm removal from code or insecure locations.

- **Response Policy:** Create a Database Credential Exposure Response Policy.

> **23. Privileged Database Access Revocation**

- **Response Control: I**mmediately suspend elevated access, revalidate approvals, and preserve logs after suspicious administrator activity.

- **Response Policy:** Create a Privileged Database Access Revocation Policy.

> **24. Database Incident Containment**

- **Response Control:** When suspicious queries, access attempts, or replication anomalies are detected, isolate affected services and restrict affected access paths.

- **Response Policy:** Create a Database Incident Containment Playbook Policy.

> **25. Emergency Failover and Recovery**

- **Response Control:** Where database service integrity or availability is at risk, initiate controlled failover or restore workflows using documented recovery paths.

- **Response Policy:** Create a Database Emergency Failover and Recovery Policy.

> **26. Database Forensic Collection**

- **Response Control:** Capture audit logs, database activity records, authentication events, and relevant infrastructure evidence for analysis and preservation.

- **Response Policy:** Create a Database Forensic Collection and Preservation Policy.

> **27. Service Account Compromise Response**

- **Response Control:** If an application credential is suspected compromised, disable the account, rotate credentials, review downstream trust, and validate dependent systems**.**

- **Response Policy:** Create a Service Account Compromise Response Policy.

> **28. Schema and Data Integrity Recovery**

- **Response Control:** If unauthorized change is suspected, preserve evidence, compare with approved change records, restore from a trusted state if necessary, and validate application consistency.

- **Response Policy**: Create a Schema and Data Integrity Recovery Policy.

> **29. Database Incident Communication Escalation**

- **Response Control:** Escalate incidents affecting the availability, confidentiality, or integrity of core operational and financial datasets to the appropriate response stakeholders.

- **Response Policy**: Create a Database Incident Communication Escalation Policy.

> **30. Post-Incident Database Validation**

- **Response Control:** After containment, validate restored integrity, review permissions, confirm credential hygiene, and verify that similar weaknesses do not remain.

- **Response Policy:** Create a Post-Incident Database Validation Policy.

> **31. Backup-Restore Exercise Procedures**

- **Response Control:** After a serious incident, run targeted recovery validation to prove recoverability of the affected service and dataset.

- **Response Policy:** Create a Database Backup-Restore Exercise Policy.

> .

**Application Security Risk Management Controls**

> **32. Application compromise response**

- **Response Control:** Establish containment, evidence preservation, rollback, and recovery-validation procedures for confirmed application compromise.

- **Response Policy:** Create an Application Security Incident Response Policy.

> **33. Customer-data exposure response**

- **Response Control:** Isolate affected services, restrict data access, review logs, and rotate exposed credentials or keys when sensitive customer or financial data may be exposed.

- **Response Policy:** Create a Customer Data Exposure Response Policy.

> **34. Privileged access breach response**

- **Response Control:** Revoke elevated sessions, revalidate approvals, rotate affected credentials, and review privileged access history when misuse is suspected.

- **Response Policy:** Create a Privileged Access Breach Response Policy.

> **35. Key compromise response**

- **Response Control:** Revoke and rotate affected key material, re-encrypt data where necessary, and validate dependent systems.

- **Response Policy:** Create a Key Compromise Response Policy.

> **36. Log preservation and forensics**

- **Response Control:** Preserve immutable logs, export evidence, document timeline and scope, and maintain chain of custody for application incidents.

- **Response Policy:** Create a Log Preservation and Forensic Response Policy.

> **37. Cloud misconfiguration response**

- **Response Control:** Identify exposed resources, restrict public access, validate blast radius, and perform post-remediation assurance checks.

- **Response Policy:** Create a Cloud Misconfiguration Response Policy.

> **38. Patch emergency response**

- **Response Control:** Use emergency remediation procedures for high-severity vulnerabilities when normal patch cycles are too slow.

- **Response Policy:** Create a Patch Emergency Response Policy.

> **39. CI/CD compromise response**

- **Response Control:** Isolate affected runners, suspend impacted pipelines, validate artifact integrity, and review recent changes when the delivery path is suspected compromised.

- **Response Policy:** Create a CI/CD Security Event Response Policy.

> **40. Service isolation and recovery**

- **Response Control:** Segregate affected application components, use controlled rollback or restore workflows, and validate data integrity before restoration.

- **Response Policy:** Create a Service Isolation and Recovery Policy.

> **41. Customer communication and escalation**

- **Response Control:** Use defined escalation criteria and communication paths for material application-security incidents affecting customers, compliance, or trust.

- **Response Policy:** Create a Customer Communication and Escalation Policy.

**Wireless Risk Management Controls**

**42. Rogue wireless access point response**

- **Response Control:** Immediately isolate affected users, block association with the rogue network, review exposed sessions, and reset affected credentials when rogue AP activity is suspected**.**

- **Response Policy:** Create a Rogue Wireless Access Point Response Policy.

**43. Wireless credential exposure response**

- **Response Control:** Revoke exposed sessions, rotate passwords or authentication factors, review recent wireless access logs, and revalidate device trust.

- **Response Policy:** Create a Wireless Credential Exposure Response Policy.

**44. Mobile device compromise response**

- **Response Control:** Remotely revoke access, review impacted accounts, rotate tokens or credentials, and validate whether company mobile data was exposed.

- **Response Policy:** Create a Mobile Device Compromise Response Policy.

**45. Bluetooth compromise and unauthorized pairing response**

- **Response Control:** Remove unauthorized pairings, revoke link trust, inspect nearby endpoints, and review device logs for spoofing, MITM, or relay indicators.

- **Response Policy:** Create a Bluetooth Compromise and Unauthorized Pairing Response Policy.

**46. Wireless peripheral incident response**

- **Response Control:** Replace affected wireless mice, keyboards, or receivers, inspect impacted workstations, and verify that no unauthorized input or keystroke capture occurred.

- **Response Policy:** Create a Wireless Peripheral Incident Response Policy.

**47. Unsafe home network exposure response**

- **Response Control:** Temporarily restrict access from the affected environment, require remediation of the home wireless setup, and review for credential or session exposure before restoring access.

- **Response Policy:** Create an Unsafe Home Network Exposure Response Policy.

**48. Cellular messaging exposure response**

- **Response Control:** Contain exposed information, move ongoing communication to approved channels, notify internal stakeholders, and determine whether regulated or customer data were affected.

- **Response Policy:** Create a Cellular Messaging Exposure Response Policy.

**49. RFID scanning or reader abuse response**

- **Response Control:** Disable affected readers, inspect connected reader paths, review whether tag data was exposed, and reconfigure segmentation before restoration.

- **Response Policy:** Create an RFID Scanning or Reader Abuse Response Policy.

**50. Wireless boundary breach response**

- **Response Control:** Isolate affected wireless segments, validate firewall, VLAN, gateway, and concentrator configurations, and review lateral-movement opportunity across wireless-to-wired boundaries.

- **Response Policy:** Create a Wireless Boundary Breach Response Policy.

**51. High-sensitivity mobile access incident response**

- **Response Control:** When high-value financial or engineering workflows are exposed through weaker mobile paths, immediately suspend access, rotate impacted credentials, and reapprove access only through stronger managed channels.

- **Response Policy:** Create a High-Sensitivity Mobile Access Incident Response Policy.

**52. Wireless customer communication and escalation**

- **Response Control:** Use defined escalation and internal communication paths when a wireless or mobile incident affects customer trust, internal confidentiality, or platform reputation.

- **Response Policy:** Create a Wireless Customer Communication and Escalation Policy.

### VIII. Applicable Government Regulations and Industry Standards

**I. ISO/IEC 27001:**

ISO/IEC 27001 provides a structured framework for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS). For GitLab Inc., this standard is highly applicable because the company operates a global DevSecOps platform, relies on remote-first access, manages sensitive source code, customer records, billing-related information, production systems, and security logs, and depends on consistent governance across identity, network, database, application, and wireless security domains. GitLab’s documented use of access controls, audit logging, SIEM-oriented monitoring, device security, encryption, backup and recovery, and incident response aligns strongly with ISO/IEC 27001 principles for protecting confidentiality, integrity, and availability. Adopting ISO/IEC 27001 as a formal governance baseline would strengthen enterprise-wide risk assessment, third-party assurance, policy consistency, and security accountability across GitLab’s distributed environment.

**II. NIST Cybersecurity Framework (CSF):**

The NIST Cybersecurity Framework provides a comprehensive model for identifying, protecting, detecting, responding to, and recovering from cybersecurity threats. This framework is especially relevant to GitLab because the company’s environment spans remote endpoints, cloud services, CI/CD pipelines, source-code repositories, production infrastructure, audit systems, and wireless access paths. GitLab’s implementation controls across access management, network segmentation, VPN governance, database protection, application security testing, monitoring, and incident response already align with the CSF’s core functions. Applying the NIST CSF more formally would improve GitLab’s ability to manage security consistently across distributed engineering, operational, and customer-facing environments while reducing exposure to privilege misuse, service disruption, and data leakage.

**III. COBIT (Control Objectives for Information and Related Technologies):**

COBIT provides a governance-focused framework that links cybersecurity controls to business objectives, risk management, assurance, and compliance oversight. This is well aligned to GitLab’s needs as a public software company that must balance secure engineering operations, customer trust, auditability, and executive visibility into cyber risk. By using COBIT, GitLab could improve process maturity in areas such as change management, secure software development lifecycle, incident governance, access review, evidence retention, and vendor oversight. COBIT’s emphasis on separating governance from operational execution would help GitLab leadership maintain visibility into security posture while allowing security, engineering, and operations teams to execute controls in a structured and measurable way.

**IV. ISO/IEC 27002 (Security Controls Guidance):**

ISO/IEC 27002 expands on ISO/IEC 27001 by providing detailed control guidance across access management, cryptography, logging, monitoring, physical security, operations security, asset management, and supplier relationships. This aligns strongly with GitLab’s environment, where identity governance, device monitoring, VPN protections, network logging, repository security, database resilience, application hardening, and wireless endpoint governance are all important. Implementing ISO/IEC 27002 guidance would enhance GitLab’s control maturity in practical areas such as secure administrative access, secrets handling, logging review, segmentation, backup protection, and security configuration standards.

**V. Sarbanes-Oxley Act (SOX):**

Sarbanes-Oxley is relevant because weaknesses in access control, change management, logging, and segregation of duties can directly affect the integrity of financial reporting and internal control over financial systems. GitLab’s assets include cash, short-term investments, and accounts receivable, so weaknesses affecting administrative access, approval chains, audit evidence, or financial-system integrity can create SOX-relevant exposure. The access-control and audit-control improvements discussed in earlier modules support stronger SOX alignment.

**VI. Gramm-Leach-Bliley Act (GLBA):**

GLBA is relevant where financial information, billing information, account-linked identifiers, or customer financial workflows are involved. Although GitLab is not a bank, its financial data assets, payment-related workflows, and customer records make GLBA-style safeguards conceptually relevant for protecting sensitive financial information, limiting unnecessary access, and documenting administrative safeguards.

**VII. PCI DSS Standard:**

PCI DSS is relevant because GitLab handles financially relevant systems and records, including assets tied to cash and cash equivalents and accounts receivable, and because payment-related environments require strong access control, monitoring, encryption, logging, and audit practices. The database and auditing controls identified in the assignments, including MFA, centralized logging, immutable logs, access restrictions, and backup protections, align closely with PCI DSS expectations for protecting payment-related systems and reducing the risk of unauthorized access or data compromise.

**VII. GDPR:**

The General Data Protection Regulation is relevant because GitLab operates globally and handles customer, employee, and user-related data across distributed systems. GDPR is especially applicable where GitLab processes personal data in access systems, audit trails, customer accounts, support systems, remote workforce tooling, or hosted service workflows. Controls around least privilege, authentication, logging, classification, confidentiality, secure processing, and incident response all support GDPR’s broader requirements for protecting personal data and reducing breach risk across international operations.

**VIII. CCPA / CPRA:**

The California Consumer Privacy Act and California Privacy Rights Act are relevant because GitLab is headquartered in California and may handle personal information associated with customers, applicants, employees, and users. These laws make governance over data access, retention, disclosure, monitoring, and incident handling especially important. GitLab’s controls around authentication, authorization, logging, data protection, and incident response contribute to a stronger compliance posture under California privacy obligations.

### IX. Rank Asset Risks and Vulnerability Risks

<table>
<thead>
<tr>
<th><strong>Domain</strong></th>
<th><strong>Top 3 Asset Risks</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3"><strong>Access Control</strong></td>
<td>1. <strong>Privileged access to A6 Intangible Assets (net):</strong> Unauthorized access to source code, internal security configurations, secrets-related material, and other intellectual property could expose GitLab’s most sensitive non-physical business assets.</td>
</tr>
<tr>
<td>2. <strong>Over-permissioned access affecting A1 Cash and Cash Equivalents:</strong> Compromise of finance-linked identities or administrative approvals could lead to fraud, unauthorized transactions, or misuse of treasury-related systems.</td>
</tr>
<tr>
<td>3. <strong>Weak access governance over A3 Accounts Receivable (net):</strong> Billing, invoicing, and customer financial workflows may be exposed if access reviews, least privilege, or stronger authentication controls are incomplete.</td>
</tr>
<tr>
<td rowspan="3"><strong>Network Infrastructure</strong></td>
<td>1. <strong>Compromise of core network paths affecting A6 Intangible Assets (net):</strong> Weak segmentation or poorly isolated east-west traffic could expose code, repositories, and internal engineering assets</td>
</tr>
<tr>
<td>2. <strong>Public-facing service disruption affecting A5 Goodwill:</strong> Edge-service outages, DDoS events, or firewall failures could significantly damage GitLab’s reputation and customer confidence.</td>
</tr>
<tr>
<td>3. <strong>Remote access or enclave compromise affecting A1 Cash and Cash Equivalents:</strong> Attackers who gain deeper administrative footholds could pivot into financially sensitive systems and supporting internal services.</td>
</tr>
<tr>
<td rowspan="3"><strong>Network Infrastructure Management</strong></td>
<td>1. <strong>Weak monitoring or network-device governance affecting A6 Intangible Assets (net):</strong> Missing visibility into routers, switches, VPN sessions, or service exposure can increase the likelihood of undetected access to critical intellectual property.</td>
</tr>
<tr>
<td>2. <strong>Configuration drift affecting A5 Goodwill:</strong> Mismanaged firewall rules, device baselines, or exposed services can cause outages or visible incidents that erode trust.</td>
</tr>
<tr>
<td><strong>3. Poor VPN, AAA, or NIDS tuning affecting A3 Accounts Receivable (net):</strong> Compromised remote sessions or under-detected suspicious access can expose customer billing and financial records.</td>
</tr>
<tr>
<td rowspan="3"><strong>Database</strong></td>
<td>1. <strong>Unauthorized access to production and customer-related data affecting A3 Accounts Receivable (net):</strong> Billing records and related financial information become high-value targets if database access control or audit visibility is weak.</td>
</tr>
<tr>
<td>2. <strong>Exposure of sensitive platform and operational data affecting A6 Intangible Assets (net):</strong> Repository-related metadata, configuration data, and system-state information are highly valuable if database protections fail.</td>
</tr>
<tr>
<td>3. <strong>Loss of confidence and regulatory fallout affecting A5 Goodwill:</strong> A database breach involving customer or internal records would have major trust and reputational consequences.</td>
</tr>
<tr>
<td rowspan="3"><strong>Applications</strong></td>
<td>1. <strong>Application-layer compromise affecting A6 Intangible Assets (net):</strong> Weak application security can expose source code, CI/CD workflows, secrets, deployment logic, and intellectual property.</td>
</tr>
<tr>
<td>2. <strong>Public-facing exploit impacting A5 Goodwill:</strong> Vulnerable web application services could lead to service outages, customer-visible incidents, and reputational damage.</td>
</tr>
<tr>
<td>3. <strong>Abuse of application-connected financial workflows affecting A3 Accounts Receivable (net):</strong> Broken access control, input-validation issues, or poor configuration management can affect customer-facing financial records and billing operations.</td>
</tr>
<tr>
<td rowspan="3"><strong>Wireless</strong></td>
<td>1. <strong>Compromised remote or wireless-originating endpoints affecting A6 Intangible Assets (net):</strong> Weak Wi-Fi, Bluetooth, RFID, or PED governance can become an entry path to sensitive code, repositories, and internal configurations.</td>
</tr>
<tr>
<td>2. <strong>Wireless-driven incident impacting A5 Goodwill:</strong> A mobile or wireless breach can create customer-facing trust damage, especially in a remote-first company</td>
</tr>
<tr>
<td>3. <strong>Wireless-enabled credential abuse affecting A1 Cash and Cash Equivalents:</strong> Weak mobile-device trust, insecure wireless environments, or compromised remote access sessions can increase risk to finance-related systems.</td>
</tr>
</tbody>
</table>

**IX.I Top Asset Risk Across All Categories**

| **Control Type** | **Top Asset Risk (Across all categories)** |
|:---|----|
| **Access Control Security Risk** | Compromise of privileged or over-permissioned identities **A6 Intangible Assets** can expose source code, internal systems, customer records, and finance-related workflows across GitLab’s environment. |
| **Network Infrastructure Security Risk** | Weak segmentation, exposed management pathways, or poorly governed remote connectivity can enable lateral movement into critical services and high-value data stores affecting **A3 Accounts Receivable** |
| **Database Security Risk** | Unauthorized access to high-value billing, operational, and repository-linked data can result in data exposure, data manipulation, regulatory consequences, and reputational damage affecting **A1 Cash and Cash Equivalents** |

> The most serious **asset risk across all categories** is the possibility that a compromised or over-privileged identity could reach GitLab’s financial workflows and high-value approval paths, particularly around A1 and A2. This follows directly from the importance of identity-centric controls in GitLab’s environment and the previously documented weaknesses around ABAC, JIT access, segmentation, and contextual controls.
>
> The second most serious asset risk is compromise of GitLab’s **intangible assets**, especially source code, CI/CD workflows, secrets, architecture information, and internal repositories. This aligns with the role of GitLab as a DevSecOps platform whose value depends heavily on software, delivery pipelines, and trusted administrative access.
>
> The third major asset risk is **goodwill and trust erosion** following breach, outage, public disclosure, or prolonged incident duration. That pattern already appears in the threat tables and in the wireless and network sections where operational visibility and resilience matter.

**IX.II Top 3 Vulnerability Risks**

<table>
<thead>
<tr>
<th><strong>Domain</strong></th>
<th><strong>Top 3 Asset Risks</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3"><strong>Access Control</strong></td>
<td>1. <strong>Lack of strong contextual access controls:</strong> Without stronger context-aware access decisions, users may retain access from risky devices, locations, or sign-in patterns.</td>
</tr>
<tr>
<td>2. <strong>Incomplete privileged access governance:</strong> Standing or weakly governed elevated access increases the likelihood of privilege misuse and account abuse.</td>
</tr>
<tr>
<td>3. <strong>Incomplete entitlement review coverage:</strong> Stale privileges and insufficient recurring reviews increase risk of excessive access remaining in place.</td>
</tr>
<tr>
<td rowspan="3"><strong>Network Infrastructure</strong></td>
<td>1. <strong>Absence of stronger zero-trust micro-segmentation:</strong> Flat or weakly segmented network paths increase the risk of lateral movement after initial compromise.</td>
</tr>
<tr>
<td>2. <strong>Incomplete secure administrative access controls:</strong> Weak bastion, jump-path, or privileged network administration governance increases risk to high-value enclaves.</td>
</tr>
<tr>
<td>3. <strong>Insufficient depth in inspection and traffic restriction:</strong> Missing stronger boundary inspection, allow-listing, and detection controls can allow malicious traffic to move deeper into the environment.</td>
</tr>
<tr>
<td rowspan="3"><strong>Network Infrastructure Management</strong></td>
<td>1. <strong>Configuration drift and weak device-management discipline:</strong> Inconsistent rules, outdated baselines, and poor change oversight can expose critical services.</td>
</tr>
<tr>
<td>2. <strong>Insufficient centralized monitoring of device and protocol behavior:</strong> Weak visibility into ports, services, and device events delays detection of compromise.</td>
</tr>
<tr>
<td>3. <strong>Weak remote-access alerting and AAA governance:</strong> Poor alerting for risky logins, VPN anomalies, or network-authentication abuse can increase dwell time.</td>
</tr>
<tr>
<td rowspan="3"><strong>Database</strong></td>
<td>1. <strong>Insufficient data confidentiality controls:</strong> Missing stronger DLP, field-level controls, or processing protections increases risk of data exposure.</td>
</tr>
<tr>
<td>2. <strong>Weak data-integrity assurance:</strong> If integrity controls, immutable mechanisms, or stronger verification are incomplete, unauthorized changes may not be detected quickly.</td>
</tr>
<tr>
<td>3. <strong>Insufficient monitoring and auditing depth:</strong> Missing stronger analytics, audit review, or anomaly detection increases the risk of silent data misuse.</td>
</tr>
<tr>
<td rowspan="3"><strong>Applications</strong></td>
<td>1. <strong>Weak input validation and application-layer defense depth:</strong> Applications remain exposed to injection, broken logic, or abuse if validation and runtime protection are incomplete.</td>
</tr>
<tr>
<td>2. <strong>Poor secrets and configuration hygiene:</strong> Hard-coded secrets, weak environment isolation, or poor deployment governance increase exposure.</td>
</tr>
<tr>
<td>3. <strong>Insufficient dependency and testing rigor:</strong> Outdated libraries and incomplete pre-deployment assurance can introduce exploitable weaknesses.</td>
</tr>
<tr>
<td rowspan="3"><strong>Wireless</strong></td>
<td>1. <strong>Weak wireless-boundary enforcement:</strong> Poor separation between wireless-originating devices and core internal systems increases propagation risk</td>
</tr>
<tr>
<td>2. <strong>Weak Bluetooth / PAN governance:</strong> Insecure pairing, discoverability, or peripheral-device trust can expose endpoints.</td>
</tr>
<tr>
<td>3. <strong>Weak mobile/PED governance on untrusted networks:</strong> Remote devices on unsafe networks can become a path for credential theft, malware delivery, or access compromise.</td>
</tr>
</tbody>
</table>

**IX.III Top Vulnerability Risk Across All Categories**

| **Control Type** | **Top Asset Risk (Across all categories)** |
|:---|----|
| **Access Control Vulnerability Risk** | Incomplete privileged-access governance and weak contextual access enforcement increase the likelihood of excessive permissions and unauthorized internal access. |
| **Network Infrastructure Vulnerability Risk** | Weak segmentation and incomplete boundary inspection increase the chance of lateral movement, hidden malicious traffic, and deeper compromise of internal services. |
| **Database Vulnerability Risk** | Insufficient monitoring, incomplete confidentiality protections, and weak integrity assurance increase the likelihood of undetected data exposure or tampering. |

> The most serious **vulnerability risk across all categories** is incomplete contextual access control. A repeated theme across the access and network sections is that uniform ABAC, conditional access, and stronger privilege-timing controls are not consistently implemented.
>
> The second most serious vulnerability risk is weak internal containment: incomplete micro-segmentation, incomplete IDS/IPS depth, and incomplete internal access restrictions increase the chance that one foothold can spread to more sensitive systems.
>
> The third major vulnerability risk is incomplete data-protection depth across stored data, logs, backups, and application/database workflows. This appears in the database and application sections where encryption depth, masking, query monitoring, CSPM/configuration control, and backup integrity are still incomplete.

### X. Cybersecurity Workforce Risk Management Implementation

**A. List of Cybersecurity Specialty Areas that exist in Gitlab Inc.**

- Risk Management (RSK)

- Systems Architecture (ARC)

- Systems Administration (ADM)

- Cybersecurity Management (MGT)

- Strategic Planning and Policy (SPP)

- Cybersecurity Defense Analysis (CDA)

- Cybersecurity Defense Infrastructure Support (INF)

- Incident Response (CIR)

- Vulnerability Assessment and Management (VAM)

- Cyber Operational Planning (OPL)

- Network Services (NET)

- Digital Forensics (FOR)

**B. List of Cybersecurity Work Roles that exist in Gitlab Inc.**

<table>
<thead>
<tr>
<th><blockquote>
<p><strong>Existing Cybersecurity Work Role at Gitlab</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Work Role ID</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr>
<td><blockquote>
<p>Security Control Assessor</p>
</blockquote></td>
<td><blockquote>
<p>SP-RSK-002</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>Security Architect</p>
</blockquote></td>
<td><blockquote>
<p>SP-ARC-002</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>System Administrator</p>
</blockquote></td>
<td><blockquote>
<p>OM-ADM-001</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>Information Systems Security Manager</p>
</blockquote></td>
<td><blockquote>
<p>OV-MGT-001</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>Cyber Policy and Strategy Planner</p>
</blockquote></td>
<td><blockquote>
<p>OV-SPP-002</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>Cyber Defense Analyst</p>
</blockquote></td>
<td><blockquote>
<p>PR-CDA-001</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>Cyber Defense Infrastructure Support Specialist</p>
</blockquote></td>
<td><blockquote>
<p>PR-INF-001</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>Cyber Defense Incident Responder</p>
</blockquote></td>
<td><blockquote>
<p>PR-CIR-001</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>Vulnerability Assessment Analyst</p>
</blockquote></td>
<td><blockquote>
<p>PR-VAM-001</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>Cyber Ops Planner</p>
</blockquote></td>
<td><blockquote>
<p>CO-OPL-002</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>Network Operations Specialist</p>
</blockquote></td>
<td><blockquote>
<p>OM-NET-001</p>
</blockquote></td>
</tr>
</tbody>
</table>

**C. List of Cybersecurity Tasks that exist in Gitlab Inc.**

<table>
<thead>
<tr>
<th><p><strong>Task ID</strong></p></th>
<th><p><strong>Task Description</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><blockquote>
<p>T0244</p>
</blockquote></td>
<td><blockquote>
<p>Verify that application software/network/system security postures are implemented as stated, document deviations, and recommend required corrective actions.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0328</p>
</blockquote></td>
<td><blockquote>
<p>Evaluate security architectures and designs to determine the adequacy of proposed security design and architecture.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0144</p>
</blockquote></td>
<td><blockquote>
<p>Manage accounts, network rights, and access to systems and equipment.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0003</p>
</blockquote></td>
<td><blockquote>
<p>Advise senior management on risk levels and security posture.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0074</p>
</blockquote></td>
<td><blockquote>
<p>Develop policy, programs, and guidelines for implementation.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0214</p>
</blockquote></td>
<td><blockquote>
<p>Receive and analyze network alerts from various sources within the enterprise and determine possible causes of such alerts.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0180</p>
</blockquote></td>
<td><blockquote>
<p>Perform system administration on specialized cyber defense applications and systems, including installation, configuration, maintenance, backup, and restoration.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0163</p>
</blockquote></td>
<td><blockquote>
<p>Perform cyber defense incident triage, including determining scope, urgency, and potential impact and recommending remediation.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0549</p>
</blockquote></td>
<td><blockquote>
<p>Perform technical and nontechnical risk and vulnerability assessments of relevant technology focus areas.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0622</p>
</blockquote></td>
<td><blockquote>
<p>Develop, review, and implement planning guidance in support of cyber operations.</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0035</p>
</blockquote></td>
<td><blockquote>
<p>Configure and optimize network hubs, routers, and switches.</p>
</blockquote></td>
</tr>
</tbody>
</table>

**D. Comparison of the NCWF Recommended Cybersecurity Specialty Areas with Gitlab’s Existing Cybersecurity Specialty Areas**

| **NICE Cybersecurity Specialty** | **Present / Absent at Gitlab** |
|----|:--:|
| Risk Management (RSK) | Present |
| Software Development (DEV) | Absent |
| Systems Architecture (ARC) | Present |
| Technology R&D (TRD) | Absent |
| Systems Requirements Planning (SRP) | Absent |
| Test and Evaluation (TST) | Absent |
| Systems Development (SYS) | Absent |
| Data Administration (DTA) | Absent |
| Knowledge Management (KMG) | Absent |
| Customer Service and Technical Support (STS) | Absent |
| Network Services (NET) | Present |
| Systems Administration (ADM) | Present |
| Systems Analysis (ANA) | Absent |
| Legal Advice and Advocacy (LGA) | Absent |
| Training, Education, and Awareness (TEA) | Absent |
| Cybersecurity Management (MGT) | Present |
| Strategic Planning and Policy (SPP) | Present |
| Executive Cyber Leadership (EXL) | Absent |
| Program / Project Management and Acquisition (PMA) | Absent |
| Cyber Defense Analysis (CDA) | Present |
| Cyber Defense Infrastructure Support (INF) | Present |
| Incident Response (CIR) | Present |
| Vulnerability Assessment and Management (VAM) | Present |
| Threat Analysis (TWA) | Absent |
| Exploitation Analysis (EXP) | Absent |
| All-Source Analysis (ASA) | Absent |
| Targets (TGT) | Absent |
| Language Analysis (LNG) | Absent |
| Collection Operations (CLO) | Absent |
| Cyber Operational Planning (OPL) | Present |
| Cyber Operations (OPS) | Absent |
| Cyber Investigation (INV) | Absent |
| Digital Forensics (FOR) | Absent |

**E. Comparison of the NCWF Recommended Cybersecurity Work Roles with Gitlab’s Existing Cybersecurity Work Roles**

| **NICE Cybersecurity Specialty** | **Present / Absent at Gitlab** |
|----|:--:|
| Security Control Assessor | Present |
| Security Architect | Present |
| System Administrator | Present |
| Information Systems Security Manager | Present |
| Cyber Policy and Strategy Planner | Present |
| Cyber Defense Analyst | Present |
| Cyber Defense Infrastructure Support Specialist | Present |
| Cyber Defense Incident Responder | Present |
| Vulnerability Assessment Analyst | Present |
| Cyber Ops Planner | Present |
| Network Operations Specialist | Present |
| Knowledge Manager | Absent |
| Threat Analyst | Absent |
| Exploitation Analyst | Absent |
| All-Source Analyst | Absent |
| Target Network Analyst | Absent |
| Collection Operations Specialist | Absent |
| Cyber Operator | Absent |
| Cyber Crime Investigator | Absent |
| Cyber Defense Forensics Analyst | Absent |
| Cyber Instructor | Absent |
| Privacy Officer / Privacy Compliance Manager | Absent |

**F. Comparison of the NCWF Recommended Cybersecurity Tasks with Gitlab’s Existing Cybersecurity Tasks**

<table>
<thead>
<tr>
<th><p><strong>Task ID</strong></p></th>
<th><p><strong>Task Description</strong></p></th>
<th><p><strong>Status</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><blockquote>
<p>T0244</p>
</blockquote></td>
<td><blockquote>
<p>Verify that application software/network/system security postures are implemented as stated, document deviations, and recommend required corrective actions.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0328</p>
</blockquote></td>
<td><blockquote>
<p>Evaluate security architectures and designs to determine the adequacy of proposed security design and architecture.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0144</p>
</blockquote></td>
<td><blockquote>
<p>Manage accounts, network rights, and access to systems and equipment.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0003</p>
</blockquote></td>
<td><blockquote>
<p>Advise senior management on risk levels and security posture.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0074</p>
</blockquote></td>
<td><blockquote>
<p>Develop policy, programs, and guidelines for implementation.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0214</p>
</blockquote></td>
<td><blockquote>
<p>Receive and analyze network alerts from various sources within the enterprise and determine possible causes of such alerts.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0180</p>
</blockquote></td>
<td><blockquote>
<p>Perform system administration on specialized cyber defense applications and systems, including installation, configuration, maintenance, backup, and restoration.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0163</p>
</blockquote></td>
<td><blockquote>
<p>Perform cyber defense incident triage, including determining scope, urgency, and potential impact and recommending remediation.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0549</p>
</blockquote></td>
<td><blockquote>
<p>Perform technical and nontechnical risk and vulnerability assessments of relevant technology focus areas.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0622</p>
</blockquote></td>
<td><blockquote>
<p>Develop, review, and implement planning guidance in support of cyber operations.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0035</p>
</blockquote></td>
<td><blockquote>
<p>Configure and optimize network hubs, routers, and switches.</p>
</blockquote></td>
<td><blockquote>
<p>Present</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0308</p>
</blockquote></td>
<td><blockquote>
<p>Analyze incident data for emerging trends.</p>
</blockquote></td>
<td><blockquote>
<p>Absent</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0390</p>
</blockquote></td>
<td><blockquote>
<p>Review / assess cyber workforce effectiveness to adjust skill and/or qualification standards.</p>
</blockquote></td>
<td><blockquote>
<p>Absent</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0408</p>
</blockquote></td>
<td><blockquote>
<p>Interpret and apply applicable laws, statutes, and regulatory documents and integrate into policy.</p>
</blockquote></td>
<td><blockquote>
<p>Absent</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0486</p>
</blockquote></td>
<td><blockquote>
<p>Implement RMF / Security Assessment and Authorization requirements for dedicated cyber defense systems and maintain records for them.</p>
</blockquote></td>
<td><blockquote>
<p>Absent</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0027</p>
</blockquote></td>
<td><blockquote>
<p>Conduct analysis of log files, evidence, and other information to determine best methods for identifying perpetrators of a network intrusion.</p>
</blockquote></td>
<td><blockquote>
<p>Absent</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0048</p>
</blockquote></td>
<td><blockquote>
<p>Create a forensically sound duplicate of evidence for recovery and analysis.</p>
</blockquote></td>
<td><blockquote>
<p>Absent</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0087</p>
</blockquote></td>
<td><blockquote>
<p>Ensure that chain of custody is followed for all digital media acquired.</p>
</blockquote></td>
<td><blockquote>
<p>Absent</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0103</p>
</blockquote></td>
<td><blockquote>
<p>Examine recovered data for information of relevance to the issue at hand.</p>
</blockquote></td>
<td><blockquote>
<p>Absent</p>
</blockquote></td>
</tr>
<tr>
<td><blockquote>
<p>T0113</p>
</blockquote></td>
<td><blockquote>
<p>Identify digital evidence for examination and analysis in a way that avoids unintentional alteration.</p>
</blockquote></td>
<td><blockquote>
<p>Absent</p>
</blockquote></td>
</tr>
</tbody>
</table>

**G. List of potential threats to Gitlab Inc. that could exploit vulnerabilities of critical assets due to missing Cybersecurity Specialty Areas, Cybersecurity Work Roles, and Cybersecurity Tasks**

- **Delayed detection of emerging attacker tactics:\**
  The absence of a dedicated Threat Analysis (TWA) capability can delay recognition of new attacker behavior targeting GitLab’s access-control, application, and wireless environments.

- **More effective exploitation of newly disclosed vulnerabilities:\**
  Without a dedicated Exploitation Analysis (EXP) function, GitLab may be slower to understand real-world exploitability of newly disclosed weaknesses affecting application, endpoint, or infrastructure assets.

- **Longer attacker dwell time after initial compromise:\**
  Missing deeper analytical and forensic workforce functions can allow attackers to remain inside GitLab systems longer before full scope is identified.

- **Repeated exploitation of the same control weaknesses:\**
  The absence of Knowledge Management (KMG) can reduce institutional retention of lessons learned, allowing similar access, network, or application failures to recur.

- **Higher success rate for social engineering and phishing attacks:\**
  Without a dedicated Training, Education, and Awareness (TEA) function, users and administrators may remain more vulnerable to phishing, MFA fatigue, deepfake impersonation, and remote-work deception.

- **More effective privilege escalation attacks:\**
  If advanced analytical and workforce oversight roles are missing, attackers may exploit over-privileged identities, stale permissions, or weakly monitored admin paths more effectively.

- **Reduced visibility into multi-stage attacks:\**
  The absence of All-Source Analysis (ASA) can weaken the ability to correlate internal telemetry, vendor intelligence, and external warnings into a unified view of attacker campaigns.

- **Undetected abuse of remote access and mobile access paths:\**
  Missing specialized wireless, collection, and analytical workforce coverage can make it harder to identify abuse of VPN sessions, mobile endpoints, or home-network-origin access.

- **Poorer handling of supply-chain attack indicators:\**
  Without deeper threat-analysis and exploitation-oriented capability, malicious changes affecting CI/CD, runners, repositories, or deployment workflows may not be recognized quickly enough.

- **Weak adversary trend interpretation:\**
  The absence of a dedicated Threat Analyst role limits GitLab’s ability to turn raw indicators into meaningful attacker trend analysis and early warnings.

- **Delayed forensic reconstruction after incidents:\**
  Without a dedicated Digital Forensics (FOR) function, GitLab may struggle to reconstruct timelines, validate attacker actions, and preserve defensible evidence after compromise.

- **Weak investigation of covert data-exfiltration patterns:\**
  Missing Collection Operations (CLO) capability can reduce visibility into which logs, telemetry streams, and metadata sources are needed to identify stealthy exfiltration.

- **Insufficient attack-surface targeting awareness:\**
  Without Targets (TGT)-related analytical capability, GitLab may be slower to understand how adversaries prioritize specific business-critical systems and high-value assets.

- **Reduced resilience against advanced reconnaissance activity:\**
  The absence of a dedicated Target Network Analyst-type function can weaken visibility into reconnaissance against internal and customer-facing infrastructure.

- **Greater risk of policy / governance gaps persisting unnoticed:\**
  Missing broader policy-planning and workforce-governance depth can allow strategic gaps in cybersecurity planning to remain unresolved for too long.

- **Weaker coordination during large cyber operations:\**
  The absence of broader Cyber Operations (OPS) capability can reduce coordination strength during complex attack campaigns involving multiple technical domains.

- **Insufficient formal privacy and legal coordination in security operations:\**
  Where dedicated privacy / compliance workforce functions are absent, security teams may respond less effectively to regulated-data incidents or reporting obligations.

- **Reduced ability to identify insider misuse patterns:\**
  Without stronger analytical, forensic, and knowledge-governance coverage, insider misuse or inappropriate internal access may remain harder to detect and interpret.

- **Longer time to identify the true impact of a breach:\**
  Missing advanced forensic, exploitation, and intelligence functions can delay determination of whether source code, repositories, billing data, or financial workflows were affected.

- **Increased likelihood of attackers chaining weaknesses across domains:\**
  Because GitLab’s environment spans access, network, database, application, and wireless domains, missing workforce coverage in analysis, planning, and forensics can allow attackers to exploit relationships between those domains more effectively.

**H. List of potential risks for critical assets where Cybersecurity Specialty Areas, Cybersecurity Work Roles, and Cybersecurity Tasks are missing**

- **Higher risk of prolonged exposure of source code and proprietary workflows:\**
  Missing threat-analysis, exploitation-analysis, and forensic capability increases the chance that compromise of **Intangible Assets** remains undetected for longer.

- **Higher risk of reputational harm after public-facing incidents:\**
  Missing advanced analytical and response-support workforce functions increases the chance that incidents affecting **Goodwill** become more visible, prolonged, and damaging.

- **Higher risk of delayed containment of billing-system abuse:\**
  If advanced monitoring, forensic, and intelligence tasks are missing, compromise affecting **Accounts Receivable** may persist longer before effective containment.

- **Higher risk of fraud-related financial loss:\**
  Where deeper analysis and strategic workforce planning are missing, attacks affecting **Cash and Cash Equivalents** may cause greater fraud impact, recovery cost, or operational disruption.

- **Higher risk of incomplete incident scope determination:\**
  Without stronger forensic and all-source analysis capability, GitLab may not quickly determine whether customer, financial, administrative, or engineering systems were affected.

- **Higher risk of repeated mistakes after incident closure:\**
  The absence of Knowledge Management (KMG) increases the likelihood that lessons learned are not fully institutionalized, allowing recurring weaknesses.

- **Higher risk of insecure user behavior persisting:**\
  Without stronger Training, Education, and Awareness (TEA) coverage, phishing, unsafe mobile behavior, poor secret handling, and weak remote-work hygiene may continue to expose critical assets.

- **Higher risk of weak policy alignment across the cybersecurity program:\**
  If strategic and governance-oriented workforce support is limited, risk treatment may become inconsistent across access, network, application, database, and wireless controls.

- **Higher risk of advanced attacker techniques bypassing current defenses:\**
  Missing Threat Analysis (TWA) and Exploitation Analysis (EXP) capabilities can reduce GitLab’s ability to anticipate and prioritize novel attack methods.

- **Higher risk of incomplete visibility into hidden attacker behavior:\**
  Without All-Source Analysis (ASA) and Collection Operations (CLO) support, GitLab may not collect or correlate enough information to identify covert malicious activity.

- **Higher risk of weak recovery confidence after compromise:\**
  If digital-forensic and evidence-preservation tasks are missing, restoration decisions may be made with less certainty about whether malicious persistence remains.

- **Higher risk of unmanaged telemetry blind spots:\**
  Missing collection and analytic workforce support increases the possibility that important endpoint, network, cloud, or application logs are not fully leveraged.

- **Higher risk to remote-access security:\**
  Weak specialized workforce coverage for remote access, wireless trust, and mobile governance increases exposure to credential theft and session misuse.

- **Higher risk of unrecognized supply-chain compromise:\**
  Missing advanced analytical functions can delay recognition that CI/CD, repositories, secrets, or deployment workflows have been manipulated.

- **Higher risk of deeper compromise of administrative systems:\**
  Because GitLab depends heavily on controlled administrative access, missing advanced workforce capability can increase risk around privileged abuse and delayed detection.

- **Higher risk of incomplete evidence handling during investigations:\**
  Without stronger forensic tasks such as evidence duplication, chain-of-custody handling, and post-incident reconstruction, investigations may be weaker and less defensible.

- **Higher risk of strategic underinvestment in missing cyber capabilities:\**
  If workforce capability reviews are not mature, GitLab may fail to hire, train, or outsource the functions most needed for rising threats.

- **Higher risk of delayed detection of attacks against high-value assets:\**
  Missing dedicated analysis roles can reduce GitLab’s ability to identify targeted activity affecting repositories, secrets, financial workflows, and customer-linked systems.

- **Higher risk of inconsistent cross-team response during major incidents:\**
  Without stronger operational planning and specialized support roles, communication and coordination may be weaker during multi-domain incidents.

- **Higher risk of enterprise-wide control degradation over time:\**
  If missing workforce roles and tasks are not addressed, GitLab may experience gradual decline in monitoring quality, policy maturity, recovery confidence, and resilience across all six security domains.

**I. List of recommended policies for each recommended Cybersecurity Specialty Area, Cybersecurity Work Role, or Cybersecurity Task that should be created to mitigate the identified risks**

1.  **Knowledge Management (KMG):**

- **Policy:** Create a Cybersecurity Knowledge Management Policy requiring incident lessons learned, validated configurations, response procedures, and technical security knowledge to be documented, preserved, and shared across teams.

- **Recommended action:** Educate current staff and assign internal ownership.

2.  **Training, Education, and Awareness (TEA):**

- **Policy:** Create a Cybersecurity Training and Awareness Policy requiring recurring role-based training for administrators, developers, remote employees, and security personnel, including phishing, access-control, wireless, and incident-reporting awareness.

- **Recommended action:** Educate current staff and supplement with external training where needed.

3.  **Threat Analysis (TWA) / Threat Analyst:**

- **Policy:** Create a Threat Intelligence and Threat Analysis Policy requiring regular review of attacker tactics, sector advisories, exploit trends, and threat indicators relevant to GitLab’s environment.

- **Recommended action:** Hire or outsource dedicated threat-intelligence support.

4.  **Exploitation Analysis (EXP) / Exploitation Analyst:**

- **Policy:** Create an Exploitation Analysis and Rapid Vulnerability Review Policy requiring evaluation of newly disclosed vulnerabilities, known exploited flaws, and attacker tradecraft affecting GitLab systems.

- **Recommended action:** Outsource initially, then hire if needed.

5.  **All-Source Analysis (ASA):**

- **Policy:** Create an All-Source Cyber Intelligence Correlation Policy requiring integration of internal telemetry, vendor alerts, sector guidance, open-source intelligence, and external threat reporting to improve situational awareness.

- **Recommended action:** Outsource or augment current staff.

6.  **Collection Operations (CLO):**

- **Policy:** Create a Security Telemetry Collection and Retention Policy defining required endpoint, network, cloud, identity, and application telemetry for investigation, detection, and incident-response purposes.

- **Recommended action:** Educate current staff and strengthen tooling / managed support.

7.  **Digital Forensics (FOR) / Cyber Defense Forensics Analyst:**

- **Policy:** Create a Digital Forensics and Evidence Preservation Policy covering forensic collection, evidence handling, chain of custody, evidence duplication, and post-incident reconstruction requirements.

- **Recommended action:** Outsource through retainer support and train incident-response staff.

8.  **Threat-Driven Trend Analysis Tasks:**

- **Policy:** Create a Security Trend Analysis and Incident Pattern Review Policy requiring periodic analysis of incident data, recurring attack patterns, and emerging exploit methods.

- **Recommended action:** Educate current staff and assign to security operations until a dedicated analyst is hired.

9.  **Workforce Capability Review Tasks:**

- **Policy:** Create a Cybersecurity Workforce Capability Review Policy requiring periodic NICE-aligned review of existing specialty areas, work roles, and task coverage to identify capability gaps.

- **Recommended action:** Internal review led by management, with outside assessment support where needed.

10. **Privacy / Compliance Cyber Governance Support:**

- **Policy:** Create a Cybersecurity Compliance and Privacy Coordination Policy requiring coordination between security, governance, and regulated-data stakeholders for incident readiness, evidence retention, and control documentation.

- **Recommended action:** Assign internally first, then hire or outsource as regulatory burden increases.

11. **Advanced Investigation and Evidence Tasks:**

- **Policy:** Create an Advanced Investigation and Evidence Handling Policy requiring procedures for log-based reconstruction, evidence preservation, and deeper technical investigation when incidents affect critical assets.

- **Recommended action:** Train current responders and maintain external forensic support.

12. **Specialized Cyber Operations Planning:**

- **Policy:** Create a Cyber Operations Planning and Coordination Policy requiring pre-incident planning, cyber readiness coordination, and operational alignment for major incidents affecting multiple security domains.

- **Recommended action:** Educate current staff and assign to existing planning / security leadership functions.

13. **Targeted Attack Surface Analysis:**

- **Policy:** Create a Critical Attack Surface Review Policy requiring periodic analysis of high-value systems, exposed services, privileged pathways, and likely adversary targets across GitLab’s environment.

- **Recommended action:** Educate current staff and integrate with architecture and vulnerability management functions.

14. **Security Documentation and Configuration Preservation:**

- **Policy:** Create a Security Documentation and Configuration Preservation Policy requiring approved storage, review, and version control of security architecture, response documentation, and operational baselines.

- **Recommended action:** Internal ownership with management oversight.

## Security Risk Management Recommendations

### C1. Security Risk Management Recommendations (Prevention & Response) controls, methods and policies with implementation costs and benefits

**C1.A. Security Risk Management Recommendations for HGA**

> Based on the risk assessment, the most important HGA residual risks remain concentrated in system components, financial resources, disclosure-related vulnerabilities, and network-related vulnerabilities. In the current HGA model, the initial total asset risk is **\$1,995,500**, the prevention-strategy residual risk is **\$1,855,500**, the response-strategy residual risk is **\$1,638,600**, and the mixed-strategy residual risk is **\$1,838,000**. The HGA budget that have been developed are **\$19,700** for prevention, **\$18,000** for response, and **\$37,700** for the mixed strategy, these controls are further elaborated upon below:
>
> **List of Prevention Controls for HGA:**

<table>
<thead>
<tr>
<th><p><strong>Proposed Control</strong></p></th>
<th><p><strong>Purpose / Risk Reduction Focused</strong></p></th>
<th><p><strong>Estimated Annual Cost</strong></p>
<p><strong>(USD)</strong></p></th>
<th><p><strong>Vendor Reference Link</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>Multi-Factor Authentication (2FA)</strong></p></td>
<td><p>Reduces unauthorized access and payroll fraud by hardening user authentication for sensitive systems and reducing the chance of credential-based compromise.</p></td>
<td><p>$7,200</p></td>
<td><p>Duo Federal / Duo pricing: $3 per user per month for Essentials.</p>
<p><a href="https://duo.com/editions-and-pricing">https://duo.com/editions-and-pricing</a></p></td>
</tr>
<tr>
<td><p><strong>Virtual Private Network (VPN)</strong></p></td>
<td><p>Protects remote access sessions and data in transit, reducing disclosure risk and exposure to external network attacks.</p></td>
<td><p>$12,000</p></td>
<td><p>AWS Site-to-Site VPN pricing.</p>
<p><a href="https://azure.microsoft.com/en-us/pricing/details/site-recovery/">https://azure.microsoft.com/en-us/pricing/details/site-recovery/</a></p></td>
</tr>
<tr>
<td><p><strong>DMZ / Boundary Segmentation</strong></p></td>
<td><p>Reduces lateral movement and limits exposure of internal systems to external traffic.</p></td>
<td><p>$500</p></td>
<td><p>Microsoft marketplace-style DMZ package was used in the HGA model.</p></td>
</tr>
</tbody>
</table>

> **Total Proposed Prevention Budget for HGA: \$19,700.**
>
> **Benefits for HGA – Prevention Controls**

- Reduces credential-based compromise in payroll and administrative systems.

- Reduces exposure of remote access and communications to interception.

- Improves boundary protection against network-related attacks.

- Closes missing MOT control gaps that contributed to disclosure and access-control weaknesses.

  **List of Response Controls for HGA:**

<table>
<thead>
<tr>
<th><p><strong>Proposed Control</strong></p></th>
<th><p><strong>Purpose / Risk Reduction Focused</strong></p></th>
<th><p><strong>Estimated Annual Cost</strong></p>
<p><strong>(USD)</strong></p></th>
<th><p><strong>Vendor Reference Link</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>Redundant Server</strong></p></td>
<td><p>Improves continuity and availability of the highest-risk operational asset class, especially A2 System Components.</p></td>
<td><p>$8,000</p></td>
<td><p>Example redundant server pricing from market/vendor listing; current Dell R550 market pricing is materially higher in 2026, which confirms the class-model figure is conservative.<br />
<br />
<a href="https://www.dell.com/en-us/shop/dell-poweredge-servers/poweredge-r550-rack-server/spd/poweredge-r550/pe_r550_tm_vi_vp">https://www.dell.com/en-us/shop/dell-poweredge-servers/poweredge-r550-rack-server/spd/poweredge-r550/pe_r550_tm_vi_vp</a></p></td>
</tr>
<tr>
<td><p><strong>Mirror Site / Disaster Recovery Site</strong></p></td>
<td><p>Reduces downtime and improves resilience during major disruption, outage, or destructive attack scenarios.</p></td>
<td><p>$10,000</p></td>
<td><p>Azure Site Recovery is priced per protected instance; your class model used a rounded annual DR estimate. Azure lists protected-instance pricing publicly.<br />
<strong><br />
</strong><a href="https://azure.microsoft.com/en-us/pricing/details/site-recovery/">https://azure.microsoft.com/en-us/pricing/details/site-recovery/</a></p></td>
</tr>
</tbody>
</table>

> **Total Proposed Response Budget for HGA: \$18,000.**
>
> **Benefits for HGA – Response Controls**

- Improves resilience of system components and reduces operational interruption.

- Reduces impact of continuity failures affecting payroll and business records.

- Improves recovery posture after system compromise, outage, or destructive event.

- Strengthens practical organizational resilience rather than only prevention.

**C1.B. Security Risk Management Recommendations for Gitlab Incorporated**

> Based on the risk assessment, the most important Gitlab Inc’s residual risks remain concentrated in compromise of privileged or over-permissioned identities affecting financial and high-value engineering workflows, compromise of intangible assets such as source code, CI/CD logic, secrets, and internal configurations, and goodwill loss after breach, outage, or prolonged incident response. The top vulnerabilities are incomplete contextual access control, weak internal containment / segmentation, and incomplete depth in data protection, monitoring, and integrity assurance. GitLab’s critical asset base in totals **\$1,294,928,000**, therefore the following prevention and response controls are further elaborated upon below:
>
> **List of Prevention Controls for Gitlab Incorporated:**

<table>
<thead>
<tr>
<th><p><strong>Proposed Control</strong></p></th>
<th><p><strong>Purpose / Risk Reduction Focused</strong></p></th>
<th><p><strong>Estimated Annual Cost</strong></p>
<p><strong>(USD)</strong></p></th>
<th><p><strong>Vendor Reference Link</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>Context-Aware Zero Trust Access</strong></p></td>
<td><p>Strengthens contextual access control, device-trust enforcement, and identity-based access restrictions across remote and internal access paths.</p></td>
<td><p>$216,720</p></td>
<td><p>Cloudflare Zero Trust lists pay-as-you-go pricing at <strong>$7 per user/month</strong>; as per 2,580 users.</p>
<p><a href="https://www.cloudflare.com/plans/zero-trust-services/">https://www.cloudflare.com/plans/zero-trust-services/</a></p></td>
</tr>
<tr>
<td><p><strong>ABAC / JIT / Entitlement Review Governance Uplift</strong></p></td>
<td><p>Reduces stale privilege, standing admin access, and excessive permission risk through approval workflows, recertification, and least-privilege discipline.</p></td>
<td><p>$45,000</p></td>
<td><p>Internal implementation is estimated based on staffing, process design, and quarterly review overhead.</p></td>
</tr>
<tr>
<td><p><strong>Data Protection Depth Uplift (masking / tokenization / field-level protections)</strong></p></td>
<td><p>Reduces exposure of high-value structured data, financial data, and sensitive records if application or database compromise occurs.</p></td>
<td><p>$40,000</p></td>
<td><p>Internal implementation is estimated according to the top vulnerabilities, threats and risks in terms of identified confidentiality gaps.</p></td>
</tr>
<tr>
<td><p><strong>System Hardening / Configuration Baseline Program</strong></p></td>
<td><p>Reduces configuration drift, weak baselines, and uneven system security across endpoints, runners, and supporting infrastructure.</p></td>
<td><p>$30,000</p></td>
<td><p>Internal implementation is estimated according to the top vulnerabilities, threats and risks in terms of application and infrastructure configuration gaps.</p></td>
</tr>
</tbody>
</table>

> **Total Proposed Prevention Budget for Gitlab Incorporated: \$331,720.**
>
> **Benefits for Gitlab Incorporated – Prevention Controls**

- Reduces privileged-access abuse and contextual-access weaknesses.

- Shrinks lateral-movement paths through stronger access and segmentation discipline.

- Lowers the risk of source-code, secrets, and billing-data exposure.

- Improves consistency of security posture across distributed cloud, endpoint, and development environments.

> **List of Response Controls for Gitlab Incorporated:**

<table>
<thead>
<tr>
<th><p><strong>Proposed Control</strong></p></th>
<th><p><strong>Purpose / Risk Reduction Focused</strong></p></th>
<th><p><strong>Estimated Annual Cost</strong></p>
<p><strong>(USD)</strong></p></th>
<th><p><strong>Vendor Reference Link</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>Expanded SIEM / Detection / Correlation Capability</strong></p></td>
<td><p>Improves centralized visibility, triage, alerting, investigation speed, and enterprise-scale monitoring.</p></td>
<td><p>$108,040</p></td>
<td><p>Microsoft Sentinel official pricing shows <strong>$296/day</strong> for the 100 GB commitment tier.</p>
<p><a href="https://www.microsoft.com/en-us/security/pricing/microsoft-sentinel">https://www.microsoft.com/en-us/security/pricing/microsoft-sentinel</a></p></td>
</tr>
<tr>
<td><p><strong>Disaster Recovery / Mirrored Recovery Capability</strong></p></td>
<td><p>Improves resilience and recovery confidence for critical systems after outage, ransomware, or destructive compromise.</p></td>
<td><p>$30,000</p></td>
<td><p>Azure Site Recovery lists <strong>$25/month per protected instance</strong> for Azure-to-Azure protection; modeled here for 100 protected instances.</p>
<p><a href="https://azure.microsoft.com/en-us/pricing/details/site-recovery">https://azure.microsoft.com/en-us/pricing/details/site-recovery</a></p></td>
</tr>
<tr>
<td><p><strong>Redundant Recovery Server Infrastructure</strong></p></td>
<td><p>Reduces restoration time and supports controlled failover / recovery capability.</p></td>
<td><p>$12,270</p></td>
<td><p>Dell PowerEdge R550 public pricing.</p>
<p><a href="https://www.dell.com/en-us/shop/dell-poweredge-servers/poweredge-r550-rack-server/spd/poweredge-r550/pe_r550_tm_vi_vp">https://www.dell.com/en-us/shop/dell-poweredge-servers/poweredge-r550-rack-server/spd/poweredge-r550/pe_r550_tm_vi_vp</a></p></td>
</tr>
<tr>
<td><p><strong>Incident Response / Forensic Readiness Program</strong></p></td>
<td><p>Improves incident coordination, evidence handling, chain of custody, and post-incident reconstruction.</p></td>
<td><p>$40,000</p></td>
<td><p>Internal implementation estimated according to the missing NICE / forensic capabilities.</p></td>
</tr>
<tr>
<td><p><strong>Tabletop / Crisis Coordination / Recovery Validation</strong></p></td>
<td><p>Reduces coordination delay, improves decision-making, and validates recoverability after material incidents.</p></td>
<td><p>$25,000</p></td>
<td><p>Internal implementation estimated according to the workforce and resilience gaps.</p></td>
</tr>
</tbody>
</table>

> **Total Proposed Prevention Budget for Gitlab Incorporated: \$215,309.94.**
>
> **Benefits for Gitlab Incorporated – Response Controls**

- Improves enterprise-wide detection speed and reduces attacker dwell time.

- Strengthens forensic defensibility and evidence preservation.

- Improves disaster recovery and restoration confidence.

- Reduces prolonged outage and trust-loss risk after serious incidents.

- Aligns directly with the workforce gaps identified in your NICE / workforce section.

### C2. Total Cost & Total Risk Reduction Benefit

**HGA: Total Cost of Recommended Control Implementation**

The total cost for implementing the recommended cybersecurity controls for HGA is calculated by combining the annual costs of all prevention and response controls. The results are the following:

- **Total Cost =** Prevention Controls + Response Controls

- **Prevention budget =** \$19,700

- **Response budget =** \$18,000

- **Total recommended security budget =** \$37,700

**Estimated Total Risk Reduction Benefit for HGA\**
Based on the risk assessments conducted for HGA, the proposed controls significantly reduce vulnerabilities such as credential compromise, weak remote-access channels, inadequate network segmentation, and insufficient continuity and recovery protections. The controls may provide the following risk reduction benefits:

- **Prevention risk reduction benefit =** \$140,000

- **Response risk reduction benefit =** \$356,900

- **Mixed-strategy risk reduction benefit =** \$157,500

> This demonstrates that the proposed HGA controls reduce expected risk by an amount that exceeds the cost of implementation. The response strategy remains the strongest in direct risk-reduction terms, while the mixed strategy provides a combined control package tied to the total recommended budget.

**Gitlab Inc: Total Cost of Recommended Control Implementation**

> The total cost for implementing the recommended cybersecurity controls for GitLab Incorporated is calculated by combining the annual costs of the proposed prevention and response controls selected from the implementation analysis. The results are the following:

- **Total Cost =** Prevention Controls + Response Controls

- **Prevention budget =** \$331,720

- **Response budget =** \$215,309.94

- **Total recommended security budget =** \$547,029.94

**Estimated Total Risk Reduction Benefit for Gitlab Incorporated\**
Based on the implementation-risk analysis across access control, network infrastructure, database security, applications development, and wireless security, the proposed controls significantly reduce the likelihood and impact of privileged-access abuse, cloud and CI/CD compromise, sensitive-data exposure, and prolonged incident disruption. The controls may provide the following risk reduction benefits:

- **Prevention risk reduction benefit =** \$780,000

- **Response risk reduction benefit =** \$570,000

- **Mixed strategy risk reduction benefit =** \$1,350,000

> This shows that GitLab’s recommended security investment is justified by the scale of the assets at risk and the projected reduction in operational, financial, and reputational exposure. However, since GitLab’s risk assessment was directed towards an implementation plan rather than a complete spreadsheet-based residual-risk model like HGA, the above benefit figures are calculated as estimates derived from the ranked risks and recommended controls.

### C3. Comparing HGA and Gitlab Incorporated at a High Level

**C3.A. High Level Comparison Table**

<table>
<thead>
<tr>
<th><p><strong>Category</strong></p></th>
<th><p><strong>HGA</strong></p></th>
<th><p><strong>Gitlab Incorporated</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>Industry</strong></p></td>
<td><p>HGA operates within government finance and payroll processing for U.S. employees, handling sensitive financial records and personnel information under centralized compliance requirements.</p></td>
<td><p>GitLab operates within the software and DevSecOps industry, supporting global software development, CI/CD operations, and secure code delivery for enterprise customers.</p></td>
</tr>
<tr>
<td><p><strong>Mission</strong></p></td>
<td><p>Ensure secure, accurate, and uninterrupted disbursement of government payroll funds while protecting employee financial and personnel data.</p></td>
<td><p>Securely deliver a global DevSecOps platform while protecting source code, CI/CD pipelines, customer trust, and proprietary engineering assets.</p></td>
</tr>
<tr>
<td><p><strong>Geographic Presence</strong></p></td>
<td><p>Primarily centralized U.S.-based operations with limited distributed dependency.</p></td>
<td><p>Globally distributed remote-first operations with cloud, engineering, and customer-facing infrastructure spanning multiple regions.</p></td>
</tr>
<tr>
<td><p><strong>Number of Employees</strong></p></td>
<td><p>Approximately 1,000 personnel.</p></td>
<td><p>Estimate of approximately 2,641 employees.</p></td>
</tr>
<tr>
<td><p><strong>Network Topology</strong></p></td>
<td><p>Centralized LAN/WAN architecture with payroll systems, administrative consoles, router access, and external network dependency.</p></td>
<td><p>Six-zone defense-in-depth architecture including identity, endpoints, edge/DMZ, application/CI-CD, database/repository, and monitoring/ logging/ backup zones.</p></td>
</tr>
<tr>
<td><p><strong>Critical Assets in $</strong></p></td>
<td><p>Core critical assets used in the risk assessment quantitative analysis total approximately <strong>$350,000</strong> across the key modeled HGA assets.</p></td>
<td><p>Listed critical assets total <strong>$1,294,928,000</strong> across cash, investments, receivables, property/equipment, goodwill, and intangible assets.</p></td>
</tr>
<tr>
<td><p><strong>Threat Environment</strong></p></td>
<td><p>Insider fraud actors, unauthorized staff, credential thieves, remote attackers, and disruption-focused malware operators.</p></td>
<td><p>External attackers, privileged insiders, ransomware actors, CI/CD and supply-chain attackers, cloud misconfiguration exploiters, and wireless/proximity attackers.</p></td>
</tr>
<tr>
<td><p><strong>Top 3 Vulnerabilities &amp; Probabilities</strong></p></td>
<td><p>Improper access controls (90%); insufficient audit logging (85%); inadequate security awareness training (70%).</p></td>
<td><p>Missing VPN segmentation and continuous monitoring across critical environments (70%); insufficient logging and alert correlation across cloud and CI/CD paths (80%); weak security around privileged and high-value engineering environments (80%).</p></td>
</tr>
<tr>
<td><p><strong>Assets with Vulnerabilities</strong></p></td>
<td><p>Financial documents, employee PCs, LAN server, payroll documentation.</p></td>
<td><p>Model repositories, databases, CI/CD runners, admin consoles, cloud platforms, and collaboration systems.</p></td>
</tr>
<tr>
<td><p><strong>Recommended Prevention Controls</strong></p></td>
<td><p>Two-factor authentication; VPN encryption; DMZ segmentation; regular patching; vulnerability scanning; improved access management.</p></td>
<td><p>Zero Trust access; privileged-access governance; internal segmentation; data masking / tokenization; configuration hardening; cloud posture review; stronger monitoring.</p></td>
</tr>
<tr>
<td><p><strong>Top 3 Risk Impacts</strong></p></td>
<td><p>Payroll fraud; data disclosure; continuity disruption of payroll systems.</p></td>
<td><p>Source code and intellectual-property compromise; billing and financial data exposure; customer-visible breach or service disruption.</p></td>
</tr>
<tr>
<td><p><strong>Assets with Risk Impacts</strong></p></td>
<td><p>Financial documents; payroll fraud outcomes; PCs; LAN server; operational records.</p></td>
<td><p>Institutional databases; CI/CD and source-code systems; customer-facing services; admin consoles; internal engineering assets.</p></td>
</tr>
<tr>
<td><p><strong>Recommended Response Controls</strong></p></td>
<td><p>Redundant servers; encrypted backups; failover capability; recovery-site controls.</p></td>
<td><p>SIEM expansion; forensic readiness; mirrored recovery capability; response playbooks; tabletop exercises; service isolation and restore validation.</p></td>
</tr>
<tr>
<td><p><strong>Residual Asset Risk (Post Controls)</strong></p></td>
<td><p><strong>$1,838,000</strong></p></td>
<td><p><strong>$3,850,000</strong></p></td>
</tr>
<tr>
<td><p><strong>Risk Prevention Budget</strong></p></td>
<td><p>$19,700</p></td>
<td><p>$331,720</p></td>
</tr>
<tr>
<td><p><strong>Risk Response Budget</strong></p></td>
<td><p>$18,000</p></td>
<td><p>$215,309.94</p></td>
</tr>
<tr>
<td><p><strong>Total Security Budget</strong></p></td>
<td><p>$37,700</p></td>
<td><p>$547,029.94</p></td>
</tr>
<tr>
<td><p><strong>ROI</strong></p></td>
<td><p>$157,500 ÷ $37,700 = 4.18x</p></td>
<td><p>$1,350,000 ÷ $547,029.94 = 2.47x</p></td>
</tr>
<tr>
<td><p><strong>ROA</strong></p></td>
<td><p>$37,700 ÷ $350,000 =</p>
<p><strong>10.77%</strong></p></td>
<td><p>$547,029.94 ÷ $1,294,928,000 = <strong>0.042%</strong></p></td>
</tr>
<tr>
<td><p><strong>ROHC</strong></p></td>
<td><p>$37,700 ÷ 1,000 =</p>
<p><strong>$37.70 per employee</strong></p></td>
<td><p>$547,029.94 ÷ 2,641 =</p>
<p><strong>$207.13 per employee</strong></p></td>
</tr>
</tbody>
</table>

**Attack Tree for HGA**

**Attack Tree for Gitlab Incorporated**

> **Budget Calculations for HGA**

**Initial Risk (Before Controls):\**
\$1,995,500

**Risk Reduction (Post Controls):\**
\$157,500

> **Residual Asset Risk:\
> Residual Risk = Initial Risk – Risk Reduction\**
> = 1,995,500 – 157,500**\
> = \$1,838,000**
>
> **Risk Prevention Budget:\**
> \$19,700
>
> **Risk Response Budget:\**
> \$18,000
>
> **Total Security Budget:\
> Total Security Budget = Risk Prevention Budget + Risk Response Budget\**
> = 19,700 + 18,000**\
> = \$37,700**
>
> **Return on Investment (ROI):**
>
> **\
> ROI = Risk Reduction ÷ Total Security Budget\**
> = 157,500 ÷ 37,700**\
> = 4.18x**
>
> **Return on Assets (ROA):\**
>
> **ROA = Total Security Budget ÷ Total Critical Assets\**
> = 37,700 ÷ 350,000**\
> = 10.77%**
>
> **Return on Human Capital (ROHC):**
>
> **\
> ROHC = Total Security Budget ÷ Number of Employees\**
> = 37,700 ÷ 1,000**\
> = \$37.70 per employee**
>
> **Budget Calculations for GitLab Incorporated**
>
> **Initial Risk (Before Controls):\**
> \$5,200,000
>
> **Risk Reduction (Post Controls):\**
> \$1,350,000
>
> **Residual Asset Risk:**
>
> **\
> Residual Risk = Initial Risk – Risk Reduction\**
> = 5,200,000 – 1,350,000**\
> = \$3,850,000**
>
> **Risk Prevention Budget:\**
> \$331,720
>
> **Risk Response Budget:\**
> \$215,309.94
>
> **Total Security Budget:**
>
> **\
> Total Security Budget = Risk Prevention Budget + Risk Response Budget\**
> = 331,720 + 215,309.94**\
> = \$547,029.94**
>
> **Return on Investment (ROI):**
>
> **\
> ROI = Risk Reduction ÷ Total Security Budget\**
> = 1,350,000 ÷ 547,029.94**\
> = 2.47x**
>
> **Return on Assets (ROA):**
>
> **\
> ROA = Total Security Budget ÷ Total Critical Assets\**
> = 547,029.94 ÷ 1,294,928,000**\
> = 0.042%**
>
> **Return on Human Capital (ROHC):**
>
> **\
> ROHC = Total Security Budget ÷ Number of Employees\**
> = 547,029.94 ÷ 2,580**\
> = \$212.03 per employee**
>
> **Risk Metrics Comparison**

| **Security Risk Management Metric** | **HGA** | **Gitlab Incorporated** |
|:---|:--:|:--:|
| **Initial Total Asset Security Risk** | \$1,995,500 | \$5,200,000 |
| **Residual Asset Security Risk (After Controls)** | \$1,838,000 | \$3,850,000 |
| **Total Risk Reduction Achieved** | \$157,500 | \$1,350,000 |
| **Risk Prevention Budget** | \$19,700 | \$331,720 |
| **Risk Response Budget** | \$18,000 | \$215,309.94 |
| **Total Security Budget** | \$37,700 | \$547,029.94 |
| **ROI (Risk Reduction ÷ Budget)** | 4.18x | 2.47x |
| **ROA (Budget ÷ Total Critical Asset Value)** | 10.77% | 0.042% |
| **ROHC (Budget ÷ Employees)** | \$37.70 per employee | \$212.03 per employee |

**Conclusion**

> The comparative cybersecurity assessment of HGA and GitLab Incorporated shows that both organizations require structured prevention and response investment to reduce residual risk and protect critical assets. HGA’s risks remain concentrated around payroll integrity, disclosure, and continuity, while GitLab’s risks are broader and more technically distributed across privileged access, cloud services, CI/CD pipelines, financial workflows, and engineering assets.
>
> HGA demonstrates a stronger direct return on security spending because a relatively modest budget produces meaningful reduction against a narrower and more centralized risk environment. GitLab requires a much larger security investment because its infrastructure, threat surface, and critical asset base are significantly larger; however, the projected security improvement remains justified by the scale of operational, financial, and reputational exposure.
>
> Overall, the recommended controls for both organizations are proportionate to their mission, scale, and threat environment. The analysis supports continued investment in identity security, monitoring, resilience, and workforce readiness as the most effective methods for reducing residual asset risk and strengthening overall cybersecurity posture.
>
> **Cybersecurity Workforce Recommendations – HGA**

1.  Designate a Risk Management Officer to oversee continuous identification, assessment, and remediation of payroll and financial system risks.

2.  Train administrative and payroll staff on phishing, data handling, and fraud-awareness techniques.

3.  Require annual fraud-prevention certification for all users interacting with payroll and fund-disbursement systems.

4.  Implement role-based access control administration with regular privilege reviews conducted by trained staff.

5.  Develop an internal incident-response team capable of responding to data manipulation and confidential-information exposure.

6.  Provide security awareness workshops focused on insider-threat detection and reporting behavior anomalies.

7.  Assign log-monitoring responsibility to staff trained in SIEM dashboards for financial-system audit tracking.

8.  Build a cross-department cybersecurity steering committee involving HR, IT, and compliance leads.

9.  Expand staff skills using low-cost training pathways, such as DHS CISA self-paced modules and SANS policy templates.

10. Engage external cybersecurity auditors annually to validate payroll integrity and supply-compliance controls.

> **Cybersecurity Workforce Recommendations – GitLab Incorporated**

1.  Expand threat-analysis and detection-engineering capability to improve visibility across cloud, CI/CD, endpoint, and identity environments.

2.  Strengthen digital-forensics capability to investigate source-code compromise, credential theft, cloud abuse, and insider misuse.

3.  Build deeper knowledge-management and training functions so security lessons learned are captured and reused across teams.

4.  Increase staff responsible for centralized monitoring, logging, alert triage, and cross-platform incident coordination.

5.  Improve security education for developers, platform engineers, and administrators on privileged access, secrets handling, and secure configuration.

6.  Assign dedicated personnel to access-governance review, entitlement recertification, and time-bound privileged access approvals.

7.  Expand tabletop-exercise and crisis-coordination support to improve customer-impact response and recovery decision-making.

8.  Strengthen cloud and application-security staffing to support posture review, configuration validation, and deployment assurance.

9.  Build formal response ownership for CI/CD security events, supply-chain compromise scenarios, and key/credential exposure events.

10. Maintain recurring external validation of critical security functions through assessment, penetration testing, and control-review programs.

## Appendix

### Appendix A — Supporting analysis

> This appendix includes additional data, analysis, controls, mappings, and policy material not inserted into the main body of the paper.
>
> **Additional Data, Analysis, Controls, and Policies Not Included Above**
>
> This appendix contains supporting material referenced throughout Parts A, B, and C but not reproduced in full in the main body of the paper to preserve readability and structure.

**A. Additional HGA Analysis Material**

**A1. HGA System Context**

> HGA is a hypothetical government finance and accounting agency operating a distributed LAN-based environment used for payroll processing, personnel data handling, internal documentation, and interagency connectivity. The environment includes employee PCs, a LAN server, printers, router-based internet connectivity, modem-pool remote access, an administrative console, and WAN connectivity to a multiagency mainframe.

**A2. HGA Critical Asset Set Used in Quantitative Modeling**

> The quantitative HGA model emphasized the following critical assets:

- **A1 – Financial Resources**

- **A2 – System Components**

- **A4 – Contracting and Procurement Documents**

- **A7 – Business Documents**

> These assets formed the main basis for the risk-impact and residual-risk calculations used in the HGA analysis.

**A3. HGA Main Threat Categories**

> The principal HGA threat categories included:

- payroll fraud / financial manipulation

- interruption of operations

- disclosure or brokerage of information

- network-related attacks

- accidental disclosure and destruction

- misuse by authorized users

- theft or loss of equipment or media

**A4. HGA Main Vulnerability Categories**

> The principal HGA vulnerability categories included:

- payroll fraud and unauthorized modification weaknesses

- continuity-of-operations weaknesses

- disclosure / brokerage weaknesses

- network-related attack weaknesses

- weak mainframe authentication and cross-agency dependency risk

- user policy non-compliance

- physical security and endpoint-theft risk

- backup / restore and boundary-control weaknesses

**A5. HGA Prevention Controls Used in the Analysis**

> The prevention strategy in the HGA analysis was based on:

- 2-Factor Authentication (2FA)

- Virtual Private Network (VPN)

- Demilitarized Zone (DMZ)

- implementation of missing MOT prevention controls

**A6. HGA Response Controls Used in the Analysis**

> The response strategy in the HGA analysis was based on:

- implementation of missing MOT response controls

- Redundant Server

- Mirror Site / disaster-recovery capability

**A7. HGA Mixed Strategy Controls**

> The mixed strategy combined the main prevention and response controls in a sequenced model, with the primary goal of balancing residual-risk reduction and control-cost efficiency.

**B. Additional GitLab Analysis Material**

**B1. GitLab Organization Context**

> GitLab Incorporated was analyzed in this plan as a remote-first DevSecOps and software-delivery company with a global customer base. The analysis consistently treated GitLab as the “company” for all modules and used a defense-in-depth architecture spanning identity, endpoint, edge, application, database, and monitoring zones.

**B2. GitLab Critical Asset Set Used Across Domains**

> The GitLab critical assets used consistently across the module analyses were:

- **A1 – Cash and Cash Equivalents**

- **A2 – Short-Term Investments**

- **A3 – Accounts Receivable (net)**

- **A4 – Property and Equipment (net)**

- **A5 – Goodwill**

- **A6 – Intangible Assets (net)**

**B3. GitLab Main Risk Themes Identified Across Domains**

> Across Domains 5–12, the most material GitLab risks were:

- privileged-access abuse

- weak contextual identity governance

- incomplete segmentation and containment depth

- monitoring and alerting gaps

- CI/CD and supply-chain compromise risk

- data-exposure risk affecting financial and engineering assets

- cloud/configuration-drift risk

- wireless and mobile-originated access risk

**B4. GitLab Access Control Security Risk**

> Scope:

- identification credentials

- personal authentication

- authorization

- logical access controls

- physical access controls

- biometric controls

  The main missing-controls included:

<!-- -->

- adaptive / risk-based authentication

- PAM / JIT access

- periodic access reviews

- DLP

- EDR and stronger device trust

- stronger session management

- tighter privileged-governance evidence

**B5. GitLab Network Infrastructure Security Risk**

> Scope:

- enclave protection

- firewall controls

- router-security governance

  The main missing-controls included:

<!-- -->

- micro-segmentation

- jump-server enforcement

- IDS / IPS depth

- internal segmentation firewalls

- router ACLs

- router configuration integrity / backup

- stronger routing-management restrictions

**B6. GitLab Network Infrastructure Management Risk**

> Scope:

- ports, protocols, and services

- device management and monitoring

- AAA security

- intrusion detection and prevention

- switches and VLAN segmentation

- VPN governance

  The main missing-controls included:

<!-- -->

- NGFW / IPS coverage

- router and switch ACL governance

- stronger patching timelines

- JIT privileged access

- deeper traffic analysis

- VLAN and PVLAN isolation

- VPN logging / alerting and exception governance

**B7. GitLab Database Security Risk**

> Scope:

- authentication

- authorization

- confidentiality

- data integrity

- auditing

- replication and federation

- clustering

- backup and recovery

- OS protections

- application protections

- network protections

- security design and configuration

- enclave / computing environment

- business continuity

- vulnerability and incident management

  The main missing-controls included:

<!-- -->

- stronger adaptive authentication

- RBAC / ABAC refinement

- DLP

- FIM

- SIEM / UEBA maturity

- stronger backup validation

- regular vulnerability scanning and SOAR

- stronger zero-trust and network-protection depth

**B8. GitLab Application Development Security Themes**

> Scope:

- application data handling

- authentication

- cryptography

- user accounts

- input validation

- auditing

- configuration management

- testing

- deployment

  The main missing-controls included:

<!-- -->

- data masking / tokenization

- field-level encryption

- centralized key rotation

- JIT privileged access

- one-year log retention

- IaC-based configuration consistency

- security hardening baselines

- CSPM posture review

- patch automation

- stronger zero-trust deployment patterns

**B9. GitLab Wireless Security Themes**

> Scope:

- wireless LAN risk management

- wireless PAN risk management

- wireless WAN risk management

- RFID-related risk management

- PED / mobile-device risk management

  The main missing-controls included:

<!-- -->

- stronger WLAN protections

- WPA3 / AES-CCMP governance

- SSID and rogue-association controls

- secure Bluetooth pairing and discoverability controls

- secure handling of wireless peripherals

- stronger high-sensitivity mobile-device separation

- stronger wireless-boundary governance

**C. Additional Policy Material Not Included in Full in the Main Body**

> The full paper referenced multiple policy drafts and policy titles across the modules. The following policy areas were developed or proposed but were not all reproduced in full in the main paper body:

**C1. HGA Policy Areas**

- stronger server administration procedures

- one-time password controls

- digital-signature support

- SETA uplift

- screen-lock policy

- disk-encryption support

- modem / remote-access encryption

- mainframe communications encryption

- contingency, backup, and disaster-recovery improvements

**C2. GitLab Policy Areas**

- remote access policy

- router and switch security policy

- VPN policy

- remote access tools policy

- database credentials coding policy

- web application security policy

- wireless communication policy

- privilege and access-governance policies

- cloud posture and configuration-management policies

- incident-response, forensic-readiness, and crisis-coordination policies

**D. Additional Workforce Analysis Material**

The NICE-related workforce worksheets across the spreadsheets supported role-selection and workforce recommendations used in the appendices and conclusions. The recurring NICE-related areas and work roles included:

- Security Control Assessor

- Security Architect

- Network Operations Specialist

- System Administrator

- Information Systems Security Manager

- Cyber Policy and Strategy Planner

- Cyber Defense Analyst

- Cyber Defense Infrastructure Support Specialist

- Cyber Defense Incident Responder

- Vulnerability Assessment Analyst

- Cyber Operations Planner

These were used to support workforce recommendations for both HGA and GitLab, especially where gaps in monitoring, architecture, incident response, network defense, governance, and resilience were identified.

**E. Additional Supporting Note for Appendix 2**

Appendix 2 is intended to preserve the analytical logic behind the paper without overloading the main report body. It therefore functions as a supporting repository for extended control mappings, policy references, background assumptions, workbook-supported analysis, and supplementary organizational detail derived from the uploaded modules and HGA support materials.

### Appendix B — GitLab network topology

> Detailed Network Topology (Defense-in-Depth) for GitLab Incorporated.
>
> ![GitLab network topology - six-zone defense-in-depth](assets/gitlab-defense-in-depth-topology.png)

[^1]: <https://www.clay.com/dossier/gitlab-headquarters-office-locations>
