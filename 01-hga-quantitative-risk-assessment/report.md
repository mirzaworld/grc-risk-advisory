# Security Risk Analysis: Hypothetical Government Agency (HGA)

> Full deliverable (converted from the final class paper). See [README](README.md) for the executive summary.


### III. Executive Summary

III.I Information System Categorization

<table>
<thead>
<tr>
<th><p><strong>Assets</strong></p></th>
<th><p><strong>Confidentiality</strong></p>
<p><strong>(C)</strong></p></th>
<th><p><strong>Integrity</strong></p>
<p><strong>(I)</strong></p></th>
<th><p><strong>Availability</strong></p>
<p><strong>(A)</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Financial Resources</p></td>
<td><p>High</p></td>
<td><p>High</p></td>
<td><p>Medium</p></td>
</tr>
<tr>
<td><p>System Components</p></td>
<td><p>Medium</p></td>
<td><p>High</p></td>
<td><p>High</p></td>
</tr>
<tr>
<td><p>Contracting &amp; Procurement Documents</p></td>
<td><p>High</p></td>
<td><p>High</p></td>
<td><p>Medium</p></td>
</tr>
<tr>
<td><p>Business Documents</p></td>
<td><p>High</p></td>
<td><p>High</p></td>
<td><p>Medium</p></td>
</tr>
</tbody>
</table>

> **Organization Name:** Hypothetical Government Agency (HGA)


III.II Senior Management

**Name:** Daniel R. Whitman

**Title:** Chief Executive Officer (CEO)


**Name:** Nadia K. Hassan

**Title:** Chief Financial Officer (CFO)


**Name:** Michael J. Alvarez

**Title:** Chief Operating Officer (COO)


**Name:** Priya S. Menon

**Title:** Chief Information Security Officer (CISO)


Information System Operational Status: **Operational**

Information System Type: **Distributed LAN (Local Area Network) system**

III.III System Description:

> HGA is involved in a pivotal role of transferring U.S Government funds to individuals.

III.IV System Topology:

> HGA operates a distributed computing environment that supports day-to-day office work and a time and attendance workflow that ultimately drives payroll disbursement. Most staff (clerical, technical and managerial) use office PCs with local storage. These PCs connect to an internal LAN where a LAN server provides shared storage, shared applications and basic logical access controls (access control lists). Users authenticate to the server using a User ID and Password to access permitted files and services.
>
> The LAN environment also supports shared printing (multiple LAN-connected printers across the building complex). For external connectivity, the LAN connects to the internet through a router that performs packet filtering and is configured to restrict traffic primarily to email. Remote access for travelling staff is provided through a modem pool that allows dial-in to reach email only (no other server functions are allowed during the dial in sessions). Administrative activities (account creation, configuration and privileged maintenance) are restricted to a special administrator console rather than normal PCs or dial in sessions.
>
> HGA also connects to an interagency X.25-based WAN used for transferring information to and from other systems, including a large multiagency mainframe. The mainframe is used for sharing processing and storage services, including personnel databases. Importantly for system scoping, the WAN and mainframe are operated by external organizations, even though HGA depends on them operationally.
>
> 

> **System Name:** Hypothetical Government Agency (HGA)

**Type of Organization:** Finance and Accounting Agency – Public Sector

**Type of Agreement:** Government Contract

**Establishment Date:** 31 March, 1982

**FIPS 199 Category:** High

**CA Status:** Certified and Accredited

**Authorizing Official:** Daniel R. Whitman

III.V List of Applicable Laws, Policies, Frameworks, Standards and Regulations

**III.V.I** Federal Information Security Modernization Act (FISMA)

**III.V.II** OMB Circular A-130 (Security of Federal Information Resources)

**III.V.III** FIPS 199 and FIPS 200 (Security categorization and minimum requirements)

**III.V.IV** NIST SP 800-37 (Risk Management Framework)

**III.V.V** NIST SP 800-30 (Risk Assessment)

**III.V.VI** NIST SP 800-53 (Security and Privacy Controls)

**III.V.VII** Privacy Act of 1974 (Personnel and Payroll related records)

**III.V.VIII** HGAs internal controls and policies (periodic reassessments, system configuration controls, secure software distribution backups and recovery capability, contingency planning and security training awareness).

**III.V.IX**

| **Security Control** | **Observation** | **Status** | **Control Type** | **Responsible Authority** |
|:---|:---|----|----|:--:|
| Personnel Security (PS) | All employees are screened before being granted system credentials, ensuring trustworthiness and minimizing insider risk. | Implemented | Common | CISO |
| Contingency Planning (CP) | A recovery and backup plan exists, but regular testing and awareness across departments are still being improved. | In Progress | Common | CISO |
| Configuration Management (CM) | Change approvals and version tracking are performed through an internal review mechanism to prevent unauthorized system changes. | Implemented | Common | CISO |
| Incident Response (IR) | The agency maintains a defined response procedure to manage security events quickly and limit operational disruption. | Implemented | Common | CISO |
| System and Communications Protections (SC) | Network boundaries are protected through routers and filters. However, end-to-end encryption and link monitoring require enhancement. | In Progress | Common | CISO |
| Identification and Authentication (IA) | Mult-factor authentication and password standards are applied to validate user identity before granting system access. | Implemented | Common | CISO |
| Access Control (AC) | Role-based privileges ensure that users can access only the data and applications necessary for their job responsibilities. | Implemented | Common | CISO |
| Physical Environmental Protection (PE) | Physical entry is controlled through ID-based access and surveillance, with safeguards for power and cooling continuity. | Implemented | Common | Facilities Security Officer (FSO) |

**Information Security Plan Completion Date: 10/01/2026**

**Information Security Approval Date: 18/04/2026**

### IV. List of Assets

**Total Valuation of HGA is: \$ 380,000**

<table>
<thead>
<tr>
<th><p><strong>Asset ID</strong></p></th>
<th><p><strong>Asset Name</strong></p></th>
<th><p><strong>Asset Value</strong></p></th>
<th><p><strong>Asset Description</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>A1</strong></p></td>
<td><p>Financial Resources</p></td>
<td><p>$ 95,000</p></td>
<td><p>Payroll exposure is naturally “big number” for any organization processing pay at scale. We anchor this to <strong>real-world wage baselines</strong> and “business impact if payroll is disrupted/manipulated”. Median earnings benchmarks and payroll scale justify <strong>tens of millions</strong> rather than thousands (Assumption: HGA payroll volume is comparable to a mid-size org processing payroll at scale).</p>
<p><a href="https://www.ic3.gov/AnnualReport/Reports/2023_IC3Report.pdf">https://www.ic3.gov/AnnualReport/Reports/2023_IC3Report.pdf</a></p></td>
</tr>
<tr>
<td><p><strong>A2</strong></p></td>
<td><p>System Components<br />
(A2.1: PCs, A2.2: LAN Server, etc.,)</p></td>
<td><p>$ 90,000</p></td>
<td><p>System compromise affects payroll integrity/availability and incident response cost. IBM’s breach cost benchmarks justify multi-million loss events, and outage reports show large business impact when systems fail. This asset is priced as a <strong>critical operational “engine.”</strong></p>
<p><a href="https://www.ibm.com/downloads/documents/us-en/107a02e94948f4ec/">https://www.ibm.com/downloads/documents/us-en/107a02e94948f4ec/</a></p></td>
</tr>
<tr>
<td><p><strong>A3</strong></p></td>
<td><p>Personnel Information</p></td>
<td><p>$ 10,000</p></td>
<td><p>May include highly sensitive HR and personally identifiable information (PII) records, as well as payroll/benefits details, background checks, performance reviews, and contact data maintained for workforce administration. High value due to privacy/legal exposure, but <strong>not a critical asset</strong> subset as it is not solely focused on core operational infrastructure.</p></td>
</tr>
<tr>
<td><p><strong>A4</strong></p></td>
<td><p>Contracting and Procurement Documents</p></td>
<td><p>$ 85,000</p></td>
<td><p>Business Email Compromise (BEC) and payment-redirection style fraud drives large real-world losses; IC3 reports billions in BEC losses annually. Contract payment instruction integrity is a classic high-impact fraud target.</p>
<p><a href="https://www.ic3.gov/AnnualReport/Reports/2023_IC3Report.pdf">https://www.ic3.gov/AnnualReport/Reports/2023_IC3Report.pdf</a></p></td>
</tr>
<tr>
<td><p><strong>A5</strong></p></td>
<td><p>Draft Regulations</p></td>
<td><p>$ 8,000</p></td>
<td><p>These may include documents which are non critical and are not considered reliable documents for any any type of endorsements, instead they may only be useful for tips. Sized below critical assets (order magnitude separation).<br />
<br />
<a href="https://www.ic3.gov/AnnualReport/Reports/2023_IC3Report.pdf">https://www.ic3.gov/AnnualReport/Reports/2023_IC3Report.pdf</a></p></td>
</tr>
<tr>
<td><p><strong>A6</strong></p></td>
<td><p>Internal Correspondence</p></td>
<td><p>$ 5,000</p></td>
<td><p>May refer to Internal emails/memos supporting decisions and coordination; disclosure or loss can disrupt workflow and create reputational harm. However, It is <strong>not</strong> considered a <strong>Critical</strong> asset as the risk can be distributed among many endpoints, it may be prevented or controlled by implementing control policies.</p></td>
</tr>
<tr>
<td><p><strong>A7</strong></p></td>
<td><p>Business Documents</p></td>
<td><p>$ 80,000</p></td>
<td><p>May include operational records, internal reports and official documents, contracts, etc., It is considered <strong>Critical</strong> as any loss or compromise may impact integrity and availability of business operations and compliance obligations amongst various other issues.</p>
<p><a href="https://www.ic3.gov/AnnualReport/Reports/2023_IC3Report.pdf">https://www.ic3.gov/AnnualReport/Reports/2023_IC3Report.pdf</a></p></td>
</tr>
<tr>
<td><p><strong>A8</strong></p></td>
<td><p>Reputation</p>
<p>(Intangible)</p></td>
<td><p>$ 10,000</p></td>
<td><p>Reflects the organizational trust and credibility with stakeholders, partners and the public. It Is considered <strong>Non critical</strong> in terms of core mission critical assets.</p></td>
</tr>
<tr>
<td><p><strong>A9</strong></p></td>
<td><p>Employee Confidence<br />
(Intangible)</p></td>
<td><p>$ 5,000</p></td>
<td><p>May include operational records, internal reports and official documents, contracts, etc., It is considered <strong>Critical</strong> as any loss or compromise may impact integrity and availability of business operations and compliance obligations amongst various other issues.</p></td>
</tr>
</tbody>
</table>

### V. List of Threats (NIST 20.3)

| **Threat ID** | **Threat Title** | **Threats Description** |
|----|:---|:---|
| **T1** | Payroll Fraud / Financial Manipulation | Intentional manipulation of time-and-attendance or payroll processing to generate improper payments (e.g., falsified hours, bogus employees, unauthorized pay changes). Can be insider-driven or enabled by unauthorized system access and weak reviews. |
| **T2** | Payroll Errors | Unintentional mistakes in time entry, approvals, or payroll processing that cause over/underpayment, incorrect leave balances, or incorrect benefits/tax withholdings. Often driven by manual processes, delays in paperwork, or data-entry inaccuracies. |
| **T3** | Interruption of Operations | Loss of availability of HGA systems or business functions due to equipment failure, malware/virus spread, data corruption, network outages, or operational disruption. Impacts the ability to run payroll, access records, and perform mission tasks within acceptable downtime limits. |
| **T4** | Disclosure or Brokerage of Information | Unauthorized access, viewing, copying, selling, or leaking of sensitive HGA information (e.g., personnel data, payroll/time records, procurement or business documents). May occur through weak need-to-know enforcement, poor physical handling of paper/media, or improper access controls. |
| **T5** | Network Related Attacks | Attacks leveraging Internet or dial-in/network connectivity to compromise systems (e.g., spoofing, intrusion attempts, malware delivery, denial-of-service, interception of communications). Even with router/email-only restrictions, misconfiguration, protocol weaknesses, and internal pivoting remain plausible. |
| **T6** | Other Threats | Catch-all category for additional threats affecting HGA not fully captured above, including physical events (fire/water), insider misuse not tied to payroll, or emerging technical risks. |
| **T7** | Accidental Disclosure | Sensitive information exposed accidentally or through human error. This instance may include misfiled documents, mistaken email attachments, etc.,) |
| **T8** | Accidental Destruction / Alteration | This may refer to the accidental deletion, overwriting or corruption as well as misconfiguration of documents, files, databases which directly effects the integrity of data and its availability. |
| **T9** | Misuse by Authorized User | Authorized users may exceed their access to data that is provided on need-to-know basis and misuse such access. The users might browse, copy, export such data while bypassing the controls placed on it. |
| **T10** | Theft / Loss of Equipment or Media | Physical loss or theft of PCs, hard drives, disks, tapes and printed documents which consequently causes exposure and/or interruption of operations |

### VI. List of Vulnerabilities (NIST 20.5)

<table>
<thead>
<tr>
<th><p><strong>Vulnerability ID</strong></p></th>
<th><p><strong>Vulnerability Description</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>V1</strong></p></td>
<td><p><em>Compounding Vulnerabilities related to Payroll Fraud and Financial Manipulation includes the following:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V1.1</strong></td>
<td><em>Falsified Time Sheets</em></td>
</tr>
<tr>
<td><strong>V1.2</strong></td>
<td><em>Unauthorized Access</em></td>
</tr>
<tr>
<td><strong>V1.3</strong></td>
<td><em>Bogus Time &amp; Attendance Apps</em></td>
</tr>
<tr>
<td><strong>V1.4</strong></td>
<td><em>Unauthorized Modifications</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V2</strong></p></td>
<td><p><em>Vulnerabilities related to Payroll Errors includes process/system gaps (delayed paperwork, weak validation/reconciliation) that let payroll mistakes occur or persist.</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V2.1</strong></td>
<td><em>Manual re-entry mistakes / inconsistent data entry</em></td>
</tr>
<tr>
<td><strong>V2.2</strong></td>
<td><em>Weak validation leading to incorrect payroll outcomes</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V3</strong></p></td>
<td><p><em>Compounding Vulnerabilities related to Continuity of Operations includes</em> the following<em>:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V3.1</strong></td>
<td><em>COG Contingency Planning</em></td>
</tr>
<tr>
<td><strong>V3.2</strong></td>
<td><em>Division Contingency Planning</em></td>
</tr>
<tr>
<td><strong>V3.3</strong></td>
<td><em>Virus Prevention</em></td>
</tr>
<tr>
<td><strong>V3.4</strong></td>
<td><em>Accidental Corruption / Loss of Data</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V4</strong></p></td>
<td><p><em>Compounding vulnerabilities related to Disclosure / Brokerage of Information include the following:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V4.1</strong></td>
<td><em>Information Brokering</em></td>
</tr>
<tr>
<td><strong>V4.2</strong></td>
<td><em>Time &amp; Attendance data delays</em></td>
</tr>
<tr>
<td><strong>V4.3</strong></td>
<td><em>Lan Sniffer Programs</em></td>
</tr>
<tr>
<td><strong>V4.4</strong></td>
<td><em>Fraudulent modifications with access to WAN</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V5</strong></p></td>
<td><p><em>Compounding vulnerabilities related to Network Related Attacks includes the following:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V5.1</strong></td>
<td><em>Lack of assurance on server access controls</em></td>
</tr>
<tr>
<td><strong>V5.2</strong></td>
<td><em>Use of microwave stations or satellites as relays</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V6</strong></p></td>
<td><p><em>Compounding vulnerabilities related to Weak Mainframe Authentication<strong>,</strong> Includes weaknesses in mainframe identification/authentication and dependency exposure created by cross-agency access and control boundaries as provided below:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V6.1</strong></td>
<td><em><strong>Password-based authentication weakness,</strong> reliance on passwords alone increases risk of guessing, reuse, theft, or replay, weakening overall authentication assurance.</em></td>
</tr>
<tr>
<td><strong>V6.2</strong></td>
<td><em><strong>Cross-agency dependency pathway</strong> HGA’s reliance on other agencies for mainframe operations introduces an external access pathway; compromise of that environment can cascade into full mainframe compromise impacting HGA data.</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V7</strong></p></td>
<td><p>Compounding Vulnerabilities related to User Policy Non-Compliance and Weak Operational Enforcement as provided below<em>:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V7.1</strong></td>
<td><em><strong>Password/credential handling non-compliance,</strong> users may share passwords, fail to change them periodically, or choose weak passwords, undermining I&amp;A controls.</em></td>
</tr>
<tr>
<td><strong>V7.2</strong></td>
<td><em><strong>Workstation session control weaknesses:</strong> users may fail to log off/lock systems when unattended, increasing risk of unauthorized access or data exposure from an unattended terminal.</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V8</strong></p></td>
<td><p>Compounding Vulnerabilities related to Physical Security Weaknesses and Theft/Exposure Risk, as provided below<em>:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V8.1</strong></td>
<td><em><strong>Insufficient protection of paper records and removable media,</strong> sensitive time/attendance documents or removable media may be left exposed (even in “locked office” scenarios), raising disclosure/tampering risk.</em></td>
</tr>
<tr>
<td><strong>V8.2</strong></td>
<td><em><strong>Endpoint/asset theft exposure,</strong> PCs or local storage (hard disks) may be stolen or accessed physically, enabling loss of information and unauthorized access paths.</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V9</strong></p></td>
<td><p>Compounding Vulnerabilities related to Backup/Restore Gaps and Data Loss Exposure, as provided below<em>:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V9.1</strong></td>
<td><em><strong>User-managed PC backup weakness,</strong> policy relies on PC users to back up local hard disks weekly; non-compliance can lead to unrecoverable data loss.</em></td>
</tr>
<tr>
<td><strong>V9.2</strong></td>
<td><em><strong>Third-party mainframe backup dependency,</strong> HGA has limited direct control over mainframe administrative backups; failures or delays can increase risk of payroll/time-attendance data loss.</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V10</strong></p></td>
<td><p>Compounding Vulnerabilities related to Network Boundary Control Weaknesses and Spoofing/Bypass Risk, as provided below<em>:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V10.1</strong></td>
<td><em><strong>Router filtering / protocol indicator reliance,</strong> restricting traffic (e.g., “email-only”) depends on correct configuration and trustworthy packet indicators; spoofing or misconfig may allow unauthorized services.</em></td>
</tr>
<tr>
<td><strong>V10.2</strong></td>
<td><em><strong>Dial-in restriction enforcement weakness:</strong> restricting dial-in sessions to email assumes configurations remain intact and checks catch violations; failures enable unauthorized remote interaction attempts.</em></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

**VI.I** Assets being considered

| **Asset ID** | **Asset Name** | **Asset Value** | **Asset Description** | **Justification of Critical Nature** |
|:---|:---|:---|:---|:---|
| **A1** | Financial Resources | **\$ 95,000** | May include funds, budgets, financial accounts, payment processes, and financial management systems used for revenue, procurement, payroll, and organizational operations. | Any compromise may cause direct financial loss and / or fraud, payroll funds can be misappropriated and affect budget’s integrity. |
| **A2** | System Components | **\$ 90,000** | The components may commonly include the general hardware and software building blocks supporting HGA operations such as; workstations, operating systems, applications, storage, and shared infrastructure elements used across business processes. | Any compromise may lead to access / manipulation / control across mission systems. |
| **A4** | Contracting and Procurement Documents | **\$ 85,000** | May include contracts, vendor records, and procurement files | Any compromise may affect the integrity of financial & compliance outcomes adversely impacting continuity of operations. |
| **A7** | Business Documents | **\$ 80,000** | May include operational records, internal reports, official documents, contracts and fixed asset ownership deeds among valuable documents. | Any compromise of core operating records, may negatively impact the integrity and availability of business operations and compliance obligations |

**VI.II** List of threats being considered (NIST 20.3)

| **Threat ID** | **Threat Title** | **Threats Description** |
|----|:---|:---|
| **T1** | Payroll Fraud / Financial Manipulation | Intentional manipulation of time-and-attendance or payroll processing to generate improper payments (e.g., falsified hours, bogus employees, unauthorized pay changes). Can be insider-driven or enabled by unauthorized system access and weak reviews. |
| **T3** | Interruption of Operations | Loss of availability of HGA systems or business functions due to equipment failure, malware/virus spread, data corruption, network outages, or operational disruption. Impacts the ability to run payroll, access records, and perform mission tasks within acceptable downtime limits. |
| **T4** | Disclosure or Brokerage of Information | Unauthorized access, viewing, copying, selling, or leaking of sensitive HGA information (e.g., personnel data, payroll/time records, procurement or business documents). May occur through weak need-to-know enforcement, poor physical handling of paper/media, or improper access controls. |
| **T5** | Network Related Attacks | Attacks leveraging Internet or dial-in/network connectivity to compromise systems (e.g., spoofing, intrusion attempts, malware delivery, denial-of-service, interception of communications). Even with router/email-only restrictions, misconfiguration, protocol weaknesses, and internal pivoting remain plausible. |

**VI.III** List of vulnerabilities being considered (NIST 20.5)

<table>
<thead>
<tr>
<th><p><strong>Vulnerability ID</strong></p></th>
<th><p><strong>Vulnerability Description</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p><strong>V1</strong></p></td>
<td><p><em>Compounding Vulnerabilities related to Payroll Fraud and Financial Manipulation includes the following:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V1.1</strong></td>
<td><em>Falsified Time Sheets</em></td>
</tr>
<tr>
<td><strong>V1.2</strong></td>
<td><em>Unauthorized Access</em></td>
</tr>
<tr>
<td><strong>V1.3</strong></td>
<td><em>Bogus Time &amp; Attendance Apps</em></td>
</tr>
<tr>
<td><strong>V1.4</strong></td>
<td><em>Unauthorized Modifications</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V3</strong></p></td>
<td><p><em>Compounding Vulnerabilities related to Continuity of Operations includes</em> the following<em>:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V3.1</strong></td>
<td><em>COG Contingency Planning</em></td>
</tr>
<tr>
<td><strong>V3.2</strong></td>
<td><em>Division Contingency Planning</em></td>
</tr>
<tr>
<td><strong>V3.3</strong></td>
<td><em>Virus Prevention</em></td>
</tr>
<tr>
<td><strong>V3.4</strong></td>
<td><em>Accidental Corruption / Loss of Data</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V4</strong></p></td>
<td><p><em>Compounding vulnerabilities related to Disclosure / Brokerage of Information include the following:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V4.1</strong></td>
<td><em>Information Brokering</em></td>
</tr>
<tr>
<td><strong>V4.2</strong></td>
<td><em>Time &amp; Attendance data delays</em></td>
</tr>
<tr>
<td><strong>V4.3</strong></td>
<td><em>Lan Sniffer Programs</em></td>
</tr>
<tr>
<td><strong>V4.4</strong></td>
<td><em>Fraudulent modifications with access to WAN</em></td>
</tr>
</tbody>
</table></td>
</tr>
<tr>
<td><p><strong>V5</strong></p></td>
<td><p><em>Compounding vulnerabilities related to Network Related Attacks includes the following:</em></p>
<table>
<thead>
<tr>
<th><strong>ID</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>V5.1</strong></td>
<td><em>Lack of assurance on server access controls</em></td>
</tr>
<tr>
<td><strong>V5.2</strong></td>
<td><em>Use of microwave stations or satellites as relays</em></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

### VII. Threat / Vulnerability Pairs

1\. **T1 Payroll Fraud** exploits **V1 (*Payroll Fraud and Financial Manipulation)*** on Assets **A1, A2, A4 & A7.**

2\. **T3 Interruption of Operations** exploits **V3 (*Lack of Contingency Planning)*** on Assets **A2 & A7.**

3\. **T4 Disclosure / Brokerage of Information** exploits V4 **(*Information Brokering)*** on Assets **A1, A2, A4 & A7.**

4\. **T5 Network Related Attacks** exploits V5 **(Lack of assurance on server access controls)** on Assets **A1, A2, A4 & A7.**

| **Case**                      | **T1** | **T3** | **T4** | **T5** |
|-------------------------------|:------:|:------:|:------:|:------:|
| V1 on Assets (A1, A2)         |   60   |   45   |   40   |   35   |
| V3 on Assets (A2, A7)         |   40   |   55   |   35   |   45   |
| V4 on Assets (A1, A2, A4, A7) |   45   |   35   |   50   |   50   |
| V5 on Assets (A1, A2, A4, A7) |   50   |   55   |   50   |   55   |

> **Total Asset Risk = 541,500 + 670,500 + 331,500 + 452,000 = \$1,995,500**

**VII.I** Explanation of Threats / Vulnerability Pairs

<table>
<thead>
<tr>
<th><strong>Threat ID &amp; Title</strong></th>
<th><strong>Asset ID &amp; Name</strong></th>
<th><strong>Explanation of Exploit</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="4"><strong>T1 – Payroll Fraud</strong></td>
<td><strong>A1 – Financial Resources</strong></td>
<td>Fraud targets A1 directly by manipulating time-and-attendance or payroll inputs so HGA pays money it shouldn’t (fake hours, ghost employees, altered pay rates), or by diverting funds via unauthorized changes. <strong>V1 exists for A1.</strong> Thence, T1 can translate into real financial loss.</td>
</tr>
<tr>
<td><strong>A2 – System Components</strong></td>
<td>T1 attacks A2 by abusing or compromising the infrastructure that processes payroll (server accounts, privileged functions, authentication mechanisms, application execution environment) to gain the ability to alter payroll data or approvals, <strong>V1 exists strongly on A2</strong>, so the system layer becomes the control point for fraud.</td>
</tr>
<tr>
<td><strong>A4 – Procurement/ Contracting Documents</strong></td>
<td>T1 does not primarily <strong>exploit A4 via V1</strong> (A4 lacks V1), but fraud can still reach A4 indirectly if procurement records are used to justify improper payments or hide fraudulent vendor arrangements.</td>
</tr>
<tr>
<td><strong>A7 – Business Documents</strong></td>
<td>Similarly, A7 is not a primary V1 host, but business records can be falsified to support or conceal payroll fraud (e.g., internal approvals or documentation trails), Hence, A7 can become a supporting target for cover-up instead of a core entry point.</td>
</tr>
<tr>
<td rowspan="4"><strong>T3 – Interruption of Operations</strong></td>
<td><strong>A1 – Financial Resources</strong></td>
<td>An operational outage attacks A1 by disrupting payroll execution, fund transfers, and finance workflows, money may not move on time and cause reconciliations to fail, and HGA may need to estimate pay temporarily, creating downstream financial risk even if funds aren’t stolen.</td>
</tr>
<tr>
<td><strong>A2 – System Components</strong></td>
<td>T3 attacks A2 directly because failures or malware at the infrastructure layer (server downtime, storage failures, workstation disruptions, network/router issues) can stop the time &amp; attendance application and related services. <strong>V3 exists on A2</strong>, so continuity weaknesses translate into real outages.</td>
</tr>
<tr>
<td><strong>A4 – Procurement/ Contracting Documents</strong></td>
<td>T3 hits A4 when document access is unavailable (system outage, file server disruption), delaying procurement actions, approvals, or compliance deliverables; A4 is impacted mainly through system dependency rather than being the root asset.</td>
</tr>
<tr>
<td><strong>A7 – Business Documents</strong></td>
<td>T3 attacks A7 through loss of availability and integrity of operational records. if backups/ restores are incomplete or malware corrupts shared documents, business operations stall and decision-making suffers; as <strong>V3 exists on A7</strong>, continuity gaps are a direct risk driver.</td>
</tr>
<tr>
<td rowspan="4"><strong>T4 – Disclosure / Brokerage of Information</strong></td>
<td><strong>A1 – Financial Resources</strong></td>
<td>Disclosure attacks A1 by exposing sensitive financial data (payroll amounts, account identifiers, internal financial reports, transaction details) through improper access, weak need-to-know enforcement, or mishandling; <strong>since A1 has V4</strong>, the risk is significantly high even with training and policies.</td>
</tr>
<tr>
<td><strong>A2 – System Components</strong></td>
<td>T4 attacks A2 by exploiting access-control weaknesses or user/session behaviors on the LAN server and endpoints, once access is gained, the attacker can read or copy sensitive datasets stored or processed on core infrastructure; <strong>V4 on A2</strong> makes it the common platform where disclosure may occur at scale.</td>
</tr>
<tr>
<td><strong>A4 – Procurement/ Contracting Documents</strong></td>
<td>T4 targets A4 by leaking contracts, vendor pricing, negotiations, and procurement decisions, this can create compliance problems, reputational damage, and financial disadvantage; <strong>A4 has V4</strong> so disclosure is a direct concern (documents are inherently disclosure-sensitive).</td>
</tr>
<tr>
<td><strong>A7 – Business Documents</strong></td>
<td>T4 attacks A7 by leaking internal reports, operational records, and official documents often via over-broad internal access, unsecured storage, or poor handling; <strong>A7 has V4</strong> so the main harm is confidentiality loss plus secondary impacts (trust, legal exposure).</td>
</tr>
<tr>
<td><strong>T5 – Network Related Attacks</strong></td>
<td><strong>A1 – Financial Resources</strong></td>
<td>Network attacks reach A1 when attackers use phishing, spoofing, or network intrusion to obtain credentials or pivot into systems that handle finance, once inside, they can exfiltrate or manipulate financial data and disrupt transactions; <strong>A1 has V5</strong> so the exposure exists through network paths.</td>
</tr>
<tr>
<td></td>
<td><strong>A2 – System Components</strong></td>
<td>T5 primarily attacks A2 because infrastructure is the network-connected surface. Whereas, misconfigurations, weak assurance around access controls, lateral movement opportunities, or exploitation of exposed services can compromise servers/ endpoints and then everything running on them; <strong>V5 on A2</strong> makes it the highest impact target for network threats.</td>
</tr>
<tr>
<td></td>
<td><strong>A4 – Procurement/ Contracting Documents</strong></td>
<td>T5 attacks A4 by compromising document repositories or intercepting communications related to procurement (email-based delivery, shared drives, network-based access), enabling theft or tampering of contracting records; <strong>A4 has V5</strong>, hence network compromise is a direct path to this asset.</td>
</tr>
<tr>
<td></td>
<td><strong>A7 – Business Documents</strong></td>
<td>T5 attacks A7 similarly, network intrusion or interception enables mass access to shared operational documents, ransomware can encrypt them, or attackers can alter them to disrupt operations; since <strong>A7 has V5</strong>, network attacks are a strong driver of both availability and integrity risk.</td>
</tr>
</tbody>
</table>

### VIII. Assets Impacted by Threat / Vulnerability Pairs

<table>
<thead>
<tr>
<th><strong>Asset ID</strong></th>
<th><strong>Asset Name</strong></th>
<th><strong>Vulnerability ID</strong></th>
<th><strong>Vulnerability Description</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3"><strong>A1</strong></td>
<td rowspan="3">Financial Resources</td>
<td>V1</td>
<td>Weaknesses enabling falsified time sheets, unauthorized changes, bogus apps, or privilege misuse in payroll workflows.</td>
</tr>
<tr>
<td>V4</td>
<td>Need-to-know, physical handling, workstation/ session, or access-control weaknesses exposing sensitive information.</td>
</tr>
<tr>
<td>V5</td>
<td>Weak assurance/ segmentation/ boundary controls or insecure communications that increase exposure to external network attacks.</td>
</tr>
<tr>
<td rowspan="4"><strong>A2</strong></td>
<td rowspan="4">System Components</td>
<td>V1</td>
<td>Weaknesses enabling falsified time sheets, unauthorized changes, bogus apps, or privilege misuse in payroll workflows.</td>
</tr>
<tr>
<td>V3</td>
<td>Gaps in contingency planning, backups/restores, malware prevention, and recovery readiness causing prolonged outages/data loss.</td>
</tr>
<tr>
<td>V4</td>
<td>Need-to-know, physical handling, workstation/ session, or access-control weaknesses exposing sensitive information.</td>
</tr>
<tr>
<td>V5</td>
<td>Weak assurance/ segmentation/ boundary controls or insecure communications that increase exposure to external network attacks.</td>
</tr>
<tr>
<td rowspan="2"><strong>A4</strong></td>
<td rowspan="2">Business Documents</td>
<td>V4</td>
<td>Need-to-know, physical handling, workstation/ session, or access-control weaknesses exposing sensitive information.</td>
</tr>
<tr>
<td>V5</td>
<td>Weak assurance/ segmentation/ boundary controls or insecure communications that increase exposure to external network attacks.</td>
</tr>
<tr>
<td rowspan="3"><strong>A7</strong></td>
<td rowspan="3">Contracting and Procurement Documents</td>
<td>V3</td>
<td>Gaps in contingency planning, backups/restores, malware prevention, and recovery readiness causing prolonged outages/data loss.</td>
</tr>
<tr>
<td>V4</td>
<td>Need-to-know, physical handling, workstation/ session, or access-control weaknesses exposing sensitive information.</td>
</tr>
<tr>
<td>V5</td>
<td>Weak assurance/ segmentation/ boundary controls or insecure communications that increase exposure to external network attacks.</td>
</tr>
</tbody>
</table>

**M-O-T Controls**

<table>
<thead>
<tr>
<th><p><strong>Management</strong></p></th>
<th><p><strong>Operational</strong></p></th>
<th><p><strong>Technical</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Policies</p>
<p>(M1)</p></td>
<td><p>Personnel / User Issues</p>
<p>(M2)</p></td>
<td><p>Identification and Authentication</p>
<p>(M3)</p></td>
</tr>
<tr>
<td><p>Program Management</p>
<p>(M4)</p></td>
<td><p>Preparing for Contingencies and Disasters</p>
<p>(M5)</p></td>
<td><p>Logical Access Control</p>
<p>(M6)</p></td>
</tr>
<tr>
<td><p>Risk Management</p>
<p>(M7)</p></td>
<td><p>Incident Reporting and Handling (M8)</p></td>
<td><p>Audit Trails</p>
<p>(M9)</p></td>
</tr>
<tr>
<td><p>Life Cycle Planning</p>
<p>(M10)</p></td>
<td><p>Awareness, Training and Education</p>
<p>(M11)</p></td>
<td><p>Cryptography</p>
<p>(M12)</p></td>
</tr>
<tr>
<td><p>Assurance</p>
<p>(M13)</p></td>
<td><p>Security Considerations in Support and Operations</p>
<p>(M14)</p></td>
<td></td>
</tr>
<tr>
<td></td>
<td><p>Physical and Environmental Security</p>
<p>(M15)</p></td>
<td></td>
</tr>
</tbody>
</table>

**M-O-T Current Security Controls & Policies List (NIST 20.4)**

| **Control Set** | **Category** | **Description** | **Level** |
|----|----|:---|:---|
| **CSCP1** | 20.4.1 General Admin | Only **System Administrators** can establish logins/passwords on multiuser systems. | **M1, M2** |
| **CSCP2** | 20.4.1 General Admin | Only **HGA employees/authorized contractors** may use systems after **written authorization** by supervisor/CO/contracting officer. | **M3, M2** |
| **CSCP3** | 20.4.1 General Admin | New users must complete **security awareness training** and **sign acknowledgement** of responsibilities before account activation. | **M6, M2** |
| **CSCP4** | 20.4.1 General Admin | Secret user IDs/passwords; **no sharing**, periodic password procedures; noncompliance triggers penalties. | **M2, M12** |
| **CSCP5** | 20.4.1 Access Control | Need-to-know access: disclosure-sensitive access granted only to those whose job requires it. | **M11, M9** |
| **CSCP6** | 20.4.2 Payroll Fraud / Errors | Weekly **signed timesheets**; clerk enters; server app validates and limits entry to authorized functions | **M5, M7** |
| **CSCP7** | 20.4.2 Payroll Fraud / Errors | Supervisor reviews/initials; irregularities/fraud escalated to Payroll Office. | **M11, M14** |
| **CSCP8** | 20.4.2 Separation of Duties | Time sheet data/corrections affecting pay/benefits must be validated by **at least two authorized individuals** (not the affected person). | **M14, M12** |
| **CSCP9** | 20.4.2 Unauthorized execution | Only Time & Attendance Supervisors can approve/submit; supervisors can’t approve their own time. | **M8, M9** |
| **CSCP10** | 20.4.2 App integrity | Only System Administrator can grant special privilege to server programs; bogus app blocked from WAN/mainframe communications. | **M13, M11** |
| **CSCP11** | 20.4.2 App Execution Design | Time & attendance executes on **server** (not PC) because PCs lack strong I&A/access controls. | **M1, M9** |
| **CSCP12** | 20.4.2 Payroll Error Reduction | Clerks enter each time sheet **twice**; mismatches flagged and corrected. | **M1, M3** |
| **CSCP13** | 20.4.2 Sanity Checks | Supervisor runs checks for out-of-range values before approval; errors returned for correction. | **M1, M4** |
| **CSCP14** | 20.4.2 Mainframe Transfer | Approved data sent to mainframe via WAN; payroll produces exception reports for missing agency input 24 hours pre-pay. | **M8, M11** |
| **CSCP15** | 20.4.2 Backups / Data Retention | COG nightly server backups; weekly tape transport to sister agency; server retains time/attendance online 1 year then archived. | **M10, M5** |
| **CSCP16** | 20.4.3 Continuity Planning | COG contingency plan; annual testing; prioritizes apps; agreements with nearby agencies for spare capacity. | **M5, M15** |
| **CSCP17** | 20.4.3 Change Control | No network interfaces/devices connected without written approval of COG manager; timely patching required. | **M1, M4** |
| **CSCP18** | 20.4.3 Spare Capacity | Inventory of spare PCs/server/disk drives/cabling for rapid restoration. | **M4, M5** |
| **CSCP19** | 20.4.3 Malware Controls | Only approved admins install licensed software from approved list; monthly virus detection/spot checks; incident escalation. | **M1, M14** |
| **CSCP20** | 20.4.3 Monitoring | COG reviews server audit logs; reports indicative violations to incident-handling team. | **M9, M13** |
| **CSCP21** | 20.4.4 Disclosure Controls | Need-to-know with personnel screening; secure paper storage; PC key locks; lock PC/office; server group access controls; logoff training. | **M4, M14, M15** |
| **CSCP22** | 20.4.5 Network Safeguards | Router is sole Internet interface; configured to allow **email only**, blocks other traffic/remote logins. | **M4, M14** |
| **CSCP23** | 20.4.5 Dial-in Restriction | Dial-in sessions limited to **email utility only**; modem installation on PCs prohibited (enforced by checks). | **M14, M15** |
| **CSCP24** | 20.4.5 WAN Privilege Control | WAN interface accessible only to programs with special privilege; only System Admin assigns; only special apps have it. | **M14, M15** |
| **CSCP25** | 20.4.6 Third-Party Systems | Non-HGA systems can’t process/store/transmit HGA info without explicit permission and written commitment of commensurate safeguards. | **M1, M3** |

### IX. MOT – Which MOT Controls are covered by Current HGA Controls (Histogram)

Frequency of MOT Controls according to their occurrence for Current Security Controls and Policies

**New Security Controls & Policies List (NIST 20.6)**

<table>
<thead>
<tr>
<th><p><strong>Control Set</strong></p></th>
<th><p><strong>Description</strong></p></th>
<th><p><strong>Sub-Category</strong></p></th>
<th><p><strong>Current Control / Policy</strong></p></th>
<th><p><strong>Levels</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3"><p><strong>NC1</strong></p></td>
<td rowspan="3"><p>Controls Mitigating Vulnerabilities Related to Payroll Fraud</p></td>
<td><p><strong>NC1.1</strong></p></td>
<td><p>Server admin procedures &amp; bug-fixes</p></td>
<td><p><strong>M1, M3, M4</strong></p></td>
</tr>
<tr>
<td><p><strong>NC1.2</strong></p></td>
<td><p>One-time passwords</p></td>
<td><p><strong>M2, M4, M10</strong></p></td>
</tr>
<tr>
<td><p><strong>NC1.3</strong></p></td>
<td><p>Digital signatures</p></td>
<td><p><strong>M12, M14, M9</strong></p></td>
</tr>
<tr>
<td><p><strong>NC2</strong></p></td>
<td><p>Controls Mitigating Payroll Error</p></td>
<td><p><strong>NC 2.1</strong></p></td>
<td><p>Controls mitigating Payroll Error</p></td>
<td><p><strong>M2, M5, M12</strong></p></td>
</tr>
<tr>
<td rowspan="3"><p><strong>NC3</strong></p></td>
<td rowspan="3"><p>Controls</p>
<p>Mitigating Vulnerabilities Related to Continuity of Operations</p></td>
<td><p><strong>NC3.1</strong></p></td>
<td><p>SETA</p></td>
<td><p><strong>M7, M13, M11</strong></p></td>
</tr>
<tr>
<td><p><strong>NC3.2</strong></p></td>
<td><p>Mainframe MOU</p></td>
<td><p><strong>M5, M3, M1</strong></p></td>
</tr>
<tr>
<td><p><strong>NC3.3</strong></p></td>
<td><p>Automated email reminders &amp; backups</p></td>
<td><p><strong>M6, M15, M14</strong></p></td>
</tr>
<tr>
<td rowspan="2"><p><strong>NC4</strong></p></td>
<td rowspan="2"><p>Controls Mitigating Vulnerabilities Related to Disclosure or Brokerage of</p>
<p>information</p></td>
<td><p><strong>NC4.1</strong></p></td>
<td><p>Screen locks</p></td>
<td><p><strong>M3, M11, M7</strong></p></td>
</tr>
<tr>
<td><p><strong>NC4.2</strong></p></td>
<td><p>Hard disk encryption</p></td>
<td><p><strong>M9, M10, M1</strong></p></td>
</tr>
<tr>
<td rowspan="3"><p><strong>NC5</strong></p></td>
<td rowspan="3"><p>Controls Vulnerabilities Related to Network-</p>
<p>Related Attacks</p></td>
<td><p><strong>NC5.1</strong></p></td>
<td><p>Stronger I&amp;A</p></td>
<td><p><strong>M1, M13, M8</strong></p></td>
</tr>
<tr>
<td><p><strong>NC5.2</strong></p></td>
<td><p>Encrypting modems</p></td>
<td><p><strong>M4, M2, M14</strong></p></td>
</tr>
<tr>
<td><p><strong>NC5.3</strong></p></td>
<td><p>Mainframe comms encryption</p></td>
<td><p><strong>M15, M6, M14</strong></p></td>
</tr>
</tbody>
</table>

### X. MOT – Which MOT Controls are covered by Current and which are covered by new CISO proposed HGA Controls (Histogram)

### XI. Optimized Security Risk Prevention Strategy:

> *Security Risk (\$) calculations by implementing proposed controls by new CISO, missing MOT controls, 2-Factor Authentication, VPN and DMZ. Estimate a Risk Prevention budget. Compare the list of current HGA controls plus CISO proposed prevention controls plus missing MOT prevention controls plus 2-Factor Authentication, VPN and DMZ risk controls to the 178 risk controls from Common Criteria.*

**The controls proposed are:**

**I.** 2-Factor Authentication (2FA)

**II.** VPN

**III.** DMZ (Demilitarized Zone)

**IV.** Missing MOT controls implementation

> **Risk Prevention Budget:**
>
> **I. 2-Factor Authentication (2FA):**
>
> Assuming HGA currently has about an approximate of 200 users which require MFA. If we apply Duo Essentials package it would annually cost:
>
> **Per User / per month = \$ 3**
>
> **200 x 3 x 12 = \$ 7,200/ year**
>
> **Prices ascertained from:** <https://duo.com/editions-and-pricing>
>
> Hence, applying this control would only cost **\$ 7,200 per year**
>
> **II. Virtual Private Network (VPN):**
>
> Assuming HGA’s requirements are equal to the simple class model package for applying a VPN control. If we apply the Amazon Web Services VPN attachment, the pricing typically is \$ 1000/ month which includes the annualized admin cost and service fees. package it would annually cost:
>
> **VPN Cost = \$ 12,000/year**
>
> **Prices ascertained from:** <https://aws.amazon.com/vpn/pricing/>
>
> Hence, applying this control would only cost **\$ 12,000 per year** and applying it with 2FA will cost **\$ 19,200/-**

**III.** **Demilitarized Zone (DMZ)**

> Assuming HGA’s requirements are equal to implementing a basic firewall with certain configurations. The price of implementing such control is around is \$ 2000-5000 based upon its complexity, and whether it is dependent on physical hardware or cloud computing . For a basic firewall I found an ad which provides implementation for about **\$ 500** which includes the device and the setup labor costs:
>
> **DMZ Cost = \$ 500/ year**
>
> **Prices ascertained from:** <https://marketplace.microsoft.com/en-us/product/southrivertech1586314123192.dmz-ent-payg-ng?tab=PlansAndPrice>
>
> Hence, applying this control would only cost **\$ 500** and applying it with 2FA and VPN will cost **\$ 19,700/- per year**.
>
> **Total Cost: \$19,700/-**

**XI.I Threat/Vulnerability Table after Applying the Prevention Controls:**

| **Case** | **T1** | **T3** | **T4** | **T5** |
|:---|----|----|----|----|
| **V1 on Assets (A1, A2)** | **60** | **45** | **40** | **35** |
| **V3 on Assets (A2, A7)** | **40** | **55** | **35** | **45** |
| **V4 on Assets (A1, A2, A4, A7)** | **45** | **35** | **50** | **50** |
| **V5 on Assets (A1, A2, A4, A7) (After 2FA, VPN and DMZ)** | **40** | **45** | **40** | **45** |

**XI.II Risk Impact Table:**

| **Assets** | **T1 x V1** | **T1 x V3** | **T1 x V4** | **T1 x V5** | **T3 x V1** | **T3 x V3** | **T3 x V4** | **T3 x V5** | **T4 x V1** | **T4 x V3** | **T4 x V4** | **T4 x V5** | **T5 x V1** | **T5 x V3** | **T5 x V4** | **T5 x V5** |
|----|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **A1** | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 |
| **A2** | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 |
| **A4** | 0 | 0 | 100 | 100 | 0 | 0 | 100 | 100 | 0 | 0 | 100 | 100 | 0 | 0 | 100 | 100 |
| **A7** | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 |

**XI.III Row Sums**

**V1 = 60 + 45 + 40 + 35 = 180**

**V3 = 40 + 55 + 35 + 45 = 175**

**V4 = 45 + 35 + 50 + 50 = 180**

**V5 = 40 + 45 + 40 + 45 = 170**

**XI.IV Residual Asset Security Risk**

**Formula:**

``` math
\mathbf{Risk}\left( \mathbf{Ai} \right)\mathbf{= \ }\frac{\mathbf{AssetValue\ *\ (Sum\ of\ values\ where\ this\ Asset\ occurs\ in\ T/V}}{\mathbf{100}}
```

**i) Asset A1 (exists in V1, V4, V5)**

> **=\>** using the values from, Sum of all Rows:
>
> 180 + 180 + 170 **= 530**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{1} \right)\mathbf{=}\frac{\mathbf{95,000*}\left( \mathbf{530} \right)}{\mathbf{100}}\mathbf{= \ 503,500}
> ```
>
> **Risk of Asset A1 is \$ 503,500**
>
> **ii) Asset A2 (exists in V1, V3, V4, V5)**
>
> **=\>** using the values from, Sum of all Rows:
>
> 180 + 175 + 180 + 170 **= 705**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{2} \right)\mathbf{=}\frac{\mathbf{90,000*}\left( \mathbf{705} \right)}{\mathbf{100}}\mathbf{= \ }634,500
> ```
>
> **Risk of Asset A2 is \$ 634,500**
>
> **iii) Asset A4 (exists in V4, V5)**
>
> **=\>** using the values from, Sum of all Rows:
>
> 180 + 170 **= 350**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{4} \right)\mathbf{=}\frac{\mathbf{85,000*}\left( \mathbf{350} \right)}{\mathbf{100}}\mathbf{= \ 297,500}
> ```
>
> **Risk of Asset A4 is \$ 297,500**
>
> **iv) Asset A7 (exists in V2, V4, V5)**
>
> **=\>** using the values from, Sum of all Rows:
>
> **175 + 180 + 170 = 525**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{7} \right)\mathbf{=}\frac{\mathbf{80,000*}\left( \mathbf{525} \right)}{\mathbf{100}}\mathbf{= \ 420,000}
> ```
>
> **Risk of Asset A7 is \$ 420,000**
>
> **Total Asset Risk = 503,500 + 634,500 + 297,500 + 420,000**
>
> **= \$ 1,855,500**

**XI.V Residual Vulnerability Security Risk**

> **Formula:**
>
> ``` math
> \mathbf{Risk}\left( \mathbf{Vi} \right)\mathbf{=}\frac{\mathbf{Sum\ of\ All\ Asset\ Values\ that\ have\ Vi*}\left( \mathbf{Sum\ of\ Vi\ T}\textit{\textbf{/}}\mathbf{V\ row} \right)}{\mathbf{100}}
> ```
>
> **i) Vulnerability V1 (exists in A1, A2)**
>
> **=\>** using the values from Sum of all Rows:
>
> **180**
>
> **=\> plotting the sum in the formula**
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{1} \right)\mathbf{=}\frac{\mathbf{95000\  + \ 90000\ *}\left( \mathbf{180} \right)}{\mathbf{100}}\mathbf{= \ \$\ 333,000}
> ```
>
> **Risk of Vulnerability V1 is \$ 333,000**
>
> **ii) Vulnerability V3 (exists in A2, A7)**
>
> **=\>** using the values from Sum of all Rows**:**
>
> **175**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{3} \right)\mathbf{=}\frac{\mathbf{90,000\  + \ 80,000\ *}\left( \mathbf{175} \right)}{\mathbf{100}}\mathbf{= \ 297,500}
> ```
>
> **Risk of Vulnerability V3 is \$ 297,500**
>
> **iii) Vulnerability V4 (exists in A1, A2, A4, A7)**
>
> **=\>** using the values from Sum of all Rows:
>
> **180**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{4} \right)\mathbf{=}\frac{\mathbf{95,000\  + \ 90,000\  + \ 85,000\  + \ 80,000\ *}\left( \mathbf{180} \right)}{\mathbf{100}}\mathbf{= \ 630,000}
> ```
>
> **Risk of Vulnerability V4 is \$ 630,000**
>
> **iv) Vulnerability V5 (exists in A1, A2, A4, A7)**
>
> **=\>** using the values from **4.1.3** Sum of all Rows:
>
> **170**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{4} \right)\mathbf{=}\frac{\mathbf{95,000\  + \ 90,000\  + \ 85,000\  + \ 80,000\ *}\left( \mathbf{170} \right)}{\mathbf{100}}\mathbf{= \ 595,000}
> ```
>
> **Risk of Vulnerability V5 is \$ 595,000**
>
> **Total Vulnerability Risk = 333,000 + 297,500 + 630,000 + 595,000**
>
> **= \$ 1,855,500**

**XI.VII Ranking of Asset Security Risk:**

| **Asset** | **Residual Security Risk** | **Ranking** |
|-----------|----------------------------|-------------|
| **A2**    | **\$ 634,500**             | **1**       |
| **A1**    | **\$ 503,500**             | **2**       |
| **A7**    | **\$ 420,000**             | **3**       |
| **A4**    | **\$ 297,500**             | **4**       |

**XI.VIII Ranking of Vulnerability Security Risk:**

| **Asset** | **Residual Security Risk** | **Ranking** |
|-----------|----------------------------|-------------|
| **V4**    | **\$ 630,000**             | **1**       |
| **V5**    | **\$ 595,000**             | **2**       |
| **V1**    | **\$ 333,000**             | **3**       |
| **V3**    | **\$ 297,500**             | **4**       |

### XII. Security Risk Response (Resilience) Strategy:

**XII.I** Security Risk (\$) calculations by implementing proposed controls by new CISO, missing MOT controls, Redundant Server and Mirror Site. Estimate a Risk Response budget. Compare the list of current HGA controls plus CISO proposed prevention controls plus missing MOT prevention controls plus Redundant Server and Mirror Site risk controls to the 178 risk controls from Common Criteria.

**The controls proposed are:**

**I.** Implementing Missing MOT controls

**II.** Redundant Server

**III.** Mirror Site

> **Risk Prevention Budget:**
>
> **I. Redundant Server**
>
> Assuming HGA’s requirements are equal to implementing a basic redundant server hardware. The price of implementing such control is around is \$ 7,000 – 10,000 based upon its complexity. For a basic firewall I found an ad which provides implementation for about **\$ 8000** which includes the device and the setup labor costs:
>
> **Redundant Server Cost = \$ 8000 (Full cost)**
>
> **The price has been ascertained from:** <https://www.broadberry.com/superservers-supermicro-servers/sys-221h-tnr?srsltid=AfmBOooDTFWgmR8Erk7ahAWv7ZqOh5gwe56VqSCeHy5uM2f7zrBnzr2a>
>
> Hence, applying this control would only cost **\$ 8000/-**
>
> **II. Mirror Site**
>
> Assuming HGA’s requirements are equal to implementing a basic mirror site architecture. The price of implementing such control is around is \$ 10,000 - 12000 per year. For a basic mirror site provided by Amazon Web Services may cost around \$ 10,000/ year which includes the secondary environment, storage and administration costs:
>
> **Mirror Site Cost = \$ 10,000/ year**
>
> **The price has been ascertained from:** <https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/#pricing>
>
> Hence, applying this control would only cost **\$ 10,000 per year**
>
> **Total Cost: \$18,000/-**

**XII.II Threat/Vulnerability Table after Applying Multiple Controls:**

> The table below represents an additional control of Redundant Server applied to the Initial T/V Table Matrix at **VII**. The new control is applied to and impacts A2 directly as it was the highest in Residual Risk Asset Ranking, therefore, only the RI for A2 will be reduced, as redundancy helps availability.

| **Case**                                      | **T1** | **T3** | **T4** | **T5** |
|:----------------------------------------------|--------|--------|--------|--------|
| **V1 on Assets (A1, A2)**                     | **60** | **45** | **40** | **35** |
| **V3 on Assets (A2, A7)**                     | **40** | **55** | **35** | **45** |
| **V4 on Assets (A1, A2, A4, A7) (After VPN)** | **30** | **25** | **40** | **40** |
| **V5 on Assets (A1, A2, A4, A7) (After 2FA)** | **40** | **45** | **40** | **45** |

**XII.III Risk Impact Table:**

| **Assets** | **T1 x V1** | **T1 x V3** | **T1 x V4** | **T1 x V5** | **T3 x V1** | **T3 x V3** | **T3 x V4** | **T3 x V5** | **T4 x V1** | **T4 x V3** | **T4 x V4** | **T4 x V5** | **T5 x V1** | **T5 x V3** | **T5 x V4** | **T5 x V5** |
|----|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **A1** | 60 | 0 | 30 | 40 | 45 | 0 | 25 | 45 | 40 | 0 | 40 | 40 | 35 | 0 | 40 | 45 |
| **A2** | 60 | 40 | 30 | 40 | 45 | 55 | 25 | 45 | 40 | 35 | 40 | 40 | 35 | 45 | 40 | 45 |
| **A4** | 0 | 0 | 30 | 40 | 0 | 0 | 25 | 45 | 0 | 0 | 40 | 40 | 0 | 0 | 40 | 45 |
| **A7** | 0 | 40 | 30 | 40 | 0 | 55 | 25 | 45 | 0 | 35 | 40 | 40 | 0 | 45 | 40 | 45 |

> Values in this RI table above have been sourced from the T/V table above and plotted according to each pair corresponding to its relevant asset.

| **Assets** | **T1 x V1** | **T1 x V3** | **T1 x V4** | **T1 x V5** | **T3 x V1** | **T3 x V3** | **T3 x V4** | **T3 x V5** | **T4 x V1** | **T4 x V3** | **T4 x V4** | **T4 x V5** | **T5 x V1** | **T5 x V3** | **T5 x V4** | **T5 x V5** |
|----|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **A1** | 60 | 0 | 30 | 40 | 45 | 0 | 25 | 45 | 40 | 0 | 40 | 40 | 35 | 0 | 40 | 45 |
| **A2** | 54 | 36 | 27 | 36 | 40.5 | 49.5 | 22.5 | 40.5 | 36 | 31.5 | 36 | 36 | 31.5 | 40.5 | 36 | 40.5 |
| **A4** | 0 | 0 | 30 | 40 | 0 | 0 | 25 | 45 | 0 | 0 | 40 | 40 | 0 | 0 | 40 | 45 |
| **A7** | 0 | 40 | 30 | 40 | 0 | 55 | 25 | 45 | 0 | 35 | 40 | 40 | 0 | 45 | 40 | 45 |

> A2 calculation explanation for Asset A2:\
> Reducing all threat and vulnerability pair probabilities by 10%.

**XII.IV Row Sums**

**V1 = 60 + 45 + 40 + 35 = 180**

**V3 = 40 + 55 + 35 + 45 = 175**

**V4 = 30 + 25 + 40 + 40 = 135**

**V5 = 40 + 45 + 40 + 45 = 170**

**XII.V Residual Asset Security Risk**

**Formula:**

``` math
\mathbf{Risk}\left( \mathbf{Ai} \right)\mathbf{= \ }\frac{\mathbf{AssetValue\ *\ (Sum\ of\ values\ where\ this\ Asset\ occurs\ in\ T/V}}{\mathbf{100}}
```

**i) Asset A1 (exists in V1, V4, V5)**

> **=\>** using the values from Sum of all Rows:
>
> 180 + 135 + 170 **= 485**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{1} \right)\mathbf{=}\frac{\mathbf{95,000*}\left( \mathbf{485} \right)}{\mathbf{100}}\mathbf{= \ 460,750}
> ```
>
> **Risk of Asset A1 is \$ 460,750**
>
> **ii) Asset A2 (exists in V1, V3, V4, V5)**
>
> **=\>** using the values from Sum of all Rows:
>
> 180 + 175 + 135 + 170 **= 660**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{2} \right)\mathbf{=}\frac{\mathbf{90,000*}\left( \mathbf{660} \right)}{\mathbf{100}}\mathbf{\ *\ 0.9 = \ }534,600
> ```
>
> **Risk of Asset A2 is \$ 534,600**
>
> **iii) Asset A4 (exists in V4, V5)**
>
> **=\>** using the values from Sum of all Rows:
>
> 135 + 170 **= 305**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{4} \right)\mathbf{=}\frac{\mathbf{85,000*}\left( \mathbf{305} \right)}{\mathbf{100}}\mathbf{= \ 259,250}
> ```
>
> **Risk of Asset A4 is \$ 259,250**
>
> **iv) Asset A7 (exists in V2, V4, V5)**
>
> **=\>** using the values from Sum of all Rows:
>
> 175 + 135 + 170 **= 480**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{7} \right)\mathbf{=}\frac{\mathbf{80,000*}\left( \mathbf{480} \right)}{\mathbf{100}}\mathbf{= \ 384,000}
> ```
>
> **Risk of Asset A7 is \$ 384,000**
>
> **Total Asset Risk = 460,750 + 594,000 + 259,250 + 384,000**
>
> **= \$ 1,638,600**

**XII.VI Residual Vulnerability Security Risk**

> **Formula:**
>
> ``` math
> \mathbf{Risk}\left( \mathbf{Vi} \right)\mathbf{=}\frac{\mathbf{Sum\ of\ All\ Asset\ Values\ that\ have\ Vi*}\left( \mathbf{Sum\ of\ Vi\ T}\textit{\textbf{/}}\mathbf{V\ row} \right)}{\mathbf{100}}
> ```
>
> **i) Vulnerability V1 (exists in A1, A2)**
>
> **=\>** using the values from Sum of all Rows:
>
> **180**
>
> **=\> plotting the sum in the formula**
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{1} \right)\mathbf{=}\frac{\mathbf{(95000\  + \ (90000\ *\ 0.9))\ *}\left( \mathbf{180} \right)}{\mathbf{100}}\mathbf{= \ \$\ 316,800}
> ```
>
> **Risk of Vulnerability V1 is \$ 316,800**
>
> **ii) Vulnerability V3 (exists in A2, A7)**
>
> **=\>** using the values from Sum of all Rows**:**
>
> **175**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{3} \right)\mathbf{=}\frac{\mathbf{((90,000\ *\ 0.9)\  + \ 80,000)\ *}\left( \mathbf{175} \right)}{\mathbf{100}}\mathbf{\  = \ 281,750}
> ```
>
> **Risk of Vulnerability V3 is \$ 281,750**
>
> **iii) Vulnerability V4 (exists in A1, A2, A4, A7)**
>
> **=\>** using the values from Sum of all Rows:
>
> **135**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{4} \right)\mathbf{=}\frac{\mathbf{(95,000\  + \ (90,000\ *\ 0.9)\  + \ 85,000\  + \ 80,000)\ *}\left( \mathbf{135} \right)}{\mathbf{100}}\mathbf{= \ 460,350}
> ```
>
> **Risk of Vulnerability V4 is \$ 460,350**
>
> **iv) Vulnerability V5 (exists in A1, A2, A4, A7)**
>
> **=\>** using the values from Sum of all Rows:
>
> **170**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{4} \right)\mathbf{=}\frac{\mathbf{(95,000\  + \ (90,000\ *\ 0.9)\  + \ 85,000\  + \ 80,000)\ *}\left( \mathbf{170} \right)}{\mathbf{100}}\mathbf{= \ 579,700}
> ```
>
> **Risk of Vulnerability V5 is \$ 579,700**
>
> **Total Vulnerability Risk = 316,800 + 281,750 + 460,350 + 579,700**
>
> **= \$ 1,638,600**

**XII.VII Ranking of Asset Security Risk:**

| **Asset** | **Residual Security Risk** | **Ranking** |
|-----------|----------------------------|-------------|
| **A2**    | **\$ 534,600**             | **1**       |
| **A1**    | **\$ 460,750**             | **2**       |
| **A7**    | **\$ 384,000**             | **3**       |
| **A4**    | **\$ 259,250**             | **4**       |

**XII.VIII Ranking of Vulnerability Security Risk:**

| **Asset** | **Residual Security Risk** | **Ranking** |
|-----------|----------------------------|-------------|
| **V5**    | **\$ 579,700**             | **1**       |
| **V4**    | **\$ 460,350**             | **2**       |
| **V1**    | **\$ 316,800**             | **3**       |
| **V3**    | **\$ 281,750**             | **4**       |

### XIII. Optimized Security Risk Mixed Strategy:

> Create a list of the Optimal sequence of proposed prevention and response security controls to minimize Security Risk and a list of the Optimal sequence of proposed prevention and response controls to maximize ROI. Estimate a Mixed Strategy budget to minimize Asset Risk. Estimate a Mixed Strategy budget to maximize ROI.
>
> **Proposed controls in an optimal sequence to minimize Residual Security Risk:**
>
> **I. 2-Factor Authentication (2FA),** Reduces credential compromise and unauthorized system access that enables payroll fraud and manipulation.
>
> **Cost:**
>
> **Per User / per month = \$ 3**
>
> **200 x 3 x 12 = \$ 7,200/ year**
>
> **Prices ascertained from:** <https://duo.com/editions-and-pricing>
>
> Hence, applying this control would only cost **\$ 7,200 per year**
>
> **II. Virtual Private Network (VPN),** Reduces exposure of remote access and protects data in transit, lowering disclosure and compromise risks across multiple assets.
>
> **Cost:**
>
> **VPN Cost = \$ 12,000/ year**
>
> **Prices ascertained from:** <https://aws.amazon.com/vpn/pricing/>
>
> Hence, applying this control would only cost **\$ 12,000 per year**
>
> **III. Demilitarized Zone (DMZ),** Segments external facing services from internal systems to reduce lateral movement and limit breach impact.
>
> **Cost:**
>
> **DMZ Cost = \$ 500/ year**
>
> **Prices ascertained from:**<https://marketplace.microsoft.com/en-us/product/southrivertech1586314123192.dmz-ent-payg-ng?tab=PlansAndPrice>
>
> **IV. Redundant Server,** Improves service continuity for critical system components and reduces downtime from outages or targeted disruption.
>
> **Cost:**
>
> **Redundant Server Cost = \$ 8000 (Full cost)**
>
> **The price has been ascertained from:** <https://www.broadberry.com/superservers-supermicro-servers/sys-221h-tnr?srsltid=AfmBOooDTFWgmR8Erk7ahAWv7ZqOh5gwe56VqSCeHy5uM2f7zrBnzr2a>
>
> Hence, applying this control would only cost **\$ 8000/-**
>
> **V. Mirror Site (Disaster Recovery Site),** Supports recovery and operational continuity in major disruption scenarios.
>
> **Cost:**
>
> **Mirror Site Cost = \$ 10,000/ year**
>
> **The price has been ascertained from:** <https://azure.microsoft.com/en-us/pricing/details/microsoft-fabric/#pricing>
>
> Hence, applying this control would only cost **\$ 10,000 per year**
>
> **VI. New CISO Recommendations (Governance uplift),** Strengthens organization-wide policy alignment, enforcement, and accountability.
>
> **VII. Missing MOT Controls (fill gaps),** Identify and implement missing Management, Operational, and Technical controls to close gaps revealed by assessment.
>
> **Security Control Budget** = \$7,200 + \$12,000 + \$500 + \$8,000 + \$10,000
>
> **= \$ 37,700/-**
>
> **Optimal sequence to maximize ROI:**
>
> **I. Virtual Private Network (VPN),** Reduces exposure of remote access and protects data in transit, lowering disclosure and compromise risks across multiple assets.
>
> **II. Demilitarized Zone (DMZ),** Segments external facing services from internal systems to reduce lateral movement and limit breach impact.
>
> **III. 2-Factor Authentication (2FA),** Reduces credential compromise and unauthorized system access that enables payroll fraud and manipulation.
>
> **IV. New CISO Recommendations (Governance uplift),** Strengthens organization-wide policy alignment, enforcement, and accountability.
>
> **V. Missing MOT Controls (fill gaps),** Identify and implement missing Management, Operational, and Technical controls to close gaps revealed by assessment.
>
> **VI. Redundant Server,** Improves service continuity for critical system components and reduces downtime from outages or targeted disruption.
>
> **VII. Mirror Site (Disaster Recovery Site),** Supports recovery and operational continuity in major disruption scenarios.
>
> **Security Control Budget** = \$7,200 + \$12,000 + \$500 + \$8,000 + \$10,000

**= \$37,700/-**

**XIII.I** **Threat/Vulnerability Table after Applying Multiple Controls:**

| **Case**                                      | **T1** | **T3** | **T4** | **T5** |
|:----------------------------------------------|--------|--------|--------|--------|
| **V1 on Assets (A1, A2)**                     | **60** | **45** | **40** | **35** |
| **V3 on Assets (A2, A7)**                     | **40** | **55** | **35** | **45** |
| **V4 on Assets (A1, A2, A4, A7) (After VPN)** | **30** | **25** | **40** | **40** |
| **V5 on Assets (A1, A2, A4, A7)**             | **50** | **55** | **50** | **55** |

**XIII.II Risk Impact Table:**

| **Assets** | **T1 x V1** | **T1 x V3** | **T1 x V4** | **T1 x V5** | **T3 x V1** | **T3 x V3** | **T3 x V4** | **T3 x V5** | **T4 x V1** | **T4 x V3** | **T4 x V4** | **T4 x V5** | **T5 x V1** | **T5 x V3** | **T5 x V4** | **T5 x V5** |
|----|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **A1** | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 |
| **A2** | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 |
| **A4** | 0 | 0 | 100 | 100 | 0 | 0 | 100 | 100 | 0 | 0 | 100 | 100 | 0 | 0 | 100 | 100 |
| **A7** | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 | 0 | 100 | 100 | 100 |

**XIII.III Row Sums**

**V1 = 60 + 45 + 40 + 35 = 180**

**V3 = 40 + 55 + 35 + 45 = 175**

**V4 = 45 + 35 + 50 + 50 = 135**

**V5 = 40 + 55 + 50 + 55 = 210**

**XIII.IV Residual Asset Security Risk**

**Formula:**

``` math
\mathbf{Risk}\left( \mathbf{Ai} \right)\mathbf{= \ }\frac{\mathbf{AssetValue\ *\ (Sum\ of\ values\ where\ this\ Asset\ occurs\ in\ T/V}}{\mathbf{100}}
```

**i) Asset A1 (exists in V1, V4, V5)**

> **=\>** using the values from Sum of all Rows:
>
> 180 + 135 + 210 **= 525**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{1} \right)\mathbf{=}\frac{\mathbf{95,000*}\left( \mathbf{525} \right)}{\mathbf{100}}\mathbf{= \ 498,750}
> ```
>
> **Risk of Asset A1 is \$ 498,750**
>
> **ii) Asset A2 (exists in V1, V3, V4, V5)**
>
> **=\>** using the values from Sum of all Rows:
>
> 180 + 175 + 135 + 210 **= 700**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{2} \right)\mathbf{=}\frac{\mathbf{90,000*}\left( \mathbf{700} \right)}{\mathbf{100}}\mathbf{= \ }630,000
> ```
>
> **Risk of Asset A2 is \$ 630,000**
>
> **iii) Asset A4 (exists in V4, V5)**
>
> **=\>** using the values from Sum of all Rows:
>
> 135 + 210 **= 345**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{4} \right)\mathbf{=}\frac{\mathbf{85,000*}\left( \mathbf{345} \right)}{\mathbf{100}}\mathbf{= \ 293,250}
> ```
>
> **Risk of Asset A4 is \$ 293,250**
>
> **iv) Asset A7 (exists in V2, V4, V5)**
>
> **=\>** using the values from Sum of all Rows:
>
> **175 + 135 + 210 = 520**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{A}\mathbf{7} \right)\mathbf{=}\frac{\mathbf{80,000*}\left( \mathbf{520} \right)}{\mathbf{100}}\mathbf{= \ 416,000}
> ```
>
> **Risk of Asset A7 is \$ 416,000**
>
> **Total Asset Risk = 498,750 + 630,000 + 293,250 + 416,000**
>
> **= \$ 1,838,000**

**XIII.V Residual Vulnerability Security Risk**

> **Formula:**
>
> ``` math
> \mathbf{Risk}\left( \mathbf{Vi} \right)\mathbf{=}\frac{\mathbf{Sum\ of\ All\ Asset\ Values\ that\ have\ Vi*}\left( \mathbf{Sum\ of\ Vi\ T}\textit{\textbf{/}}\mathbf{V\ row} \right)}{\mathbf{100}}
> ```
>
> **i) Vulnerability V1 (exists in A1, A2)**
>
> **=\>** using the values from Sum of all Rows:
>
> **180**
>
> **=\> plotting the sum in the formula**
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{1} \right)\mathbf{=}\frac{\mathbf{95000\  + \ 90000\ *}\left( \mathbf{180} \right)}{\mathbf{100}}\mathbf{= \ \$\ 333,000}
> ```
>
> **Risk of Vulnerability V1 is \$ 333,000**
>
> **ii) Vulnerability V3 (exists in A2, A7)**
>
> **=\>** using the values from Sum of all Rows**:**
>
> **175**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{3} \right)\mathbf{=}\frac{\mathbf{90,000\  + \ 80,000\ *}\left( \mathbf{175} \right)}{\mathbf{100}}\mathbf{= \ 297,500}
> ```
>
> **Risk of Vulnerability V3 is \$ 297,500**
>
> **iii) Vulnerability V4 (exists in A1, A2, A4, A7)**
>
> **=\>** using the values from Sum of all Rows:
>
> **135**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{4} \right)\mathbf{=}\frac{\mathbf{95,000\  + \ 90,000\  + \ 85,000\  + \ 80,000\ *}\left( \mathbf{180} \right)}{\mathbf{100}}\mathbf{= \ 472,500}
> ```
>
> **Risk of Vulnerability V4 is \$ 472,500**
>
> **iv) Vulnerability V5 (exists in A1, A2, A4, A7)**
>
> **=\>** using the values from Sum of all Rows:
>
> **210**
>
> **=\>** plotting the sum in the formula
>
> ``` math
> \mathbf{Risk}\left( \mathbf{V}\mathbf{4} \right)\mathbf{=}\frac{\mathbf{95,000\  + \ 90,000\  + \ 85,000\  + \ 80,000\ *}\left( \mathbf{210} \right)}{\mathbf{100}}\mathbf{= \ 735,000}
> ```
>
> **Risk of Vulnerability V5 is \$ 735,000**
>
> **Total Vulnerability Risk = 333,000 + 297,500 + 472,500 + 735,000**
>
> **= \$ 1,838,000**

**XIII.VI Ranking of Asset Security Risk:**

| **Asset** | **Residual Security Risk** | **Ranking** |
|-----------|----------------------------|-------------|
| **A2**    | **\$ 630,000**             | **1**       |
| **A1**    | **\$ 498,750**             | **2**       |
| **A7**    | **\$ 416,000**             | **3**       |
| **A4**    | **\$ 293,250**             | **4**       |

**XIII.VII Ranking of Vulnerability Security Risk**

| **Asset** | **Residual Security Risk** | **Ranking** |
|-----------|----------------------------|-------------|
| **V5**    | **\$ 735,000**             | **1**       |
| **V4**    | **\$ 472,500**             | **2**       |
| **V1**    | **\$ 333,000**             | **3**       |
| **V3**    | **\$ 297,500**             | **4**       |

> **Total Residual Asset Security Risk:** 1,855,500 + 1,638,600 + 1,838,000 = **\$5,332,100**

| **Vulnerability** | **Risk Prevention Budget** | **Risk Response Budget** | **Mixed Strategy Budget** |
|:---|:--:|:--:|:--:|
| Weaknesses enabling falsified time sheets, unauthorized changes, bogus apps, or privilege misuse in payroll workflows. | \$2541 | \$2,450 | \$ 4,991 |
| Gaps in contingency planning, backups/restores, malware prevention, and recovery readiness causing prolonged outages/data loss. | \$10,812 | \$5,120 | \$15,932 |
| Need-to-know, physical handling, workstation/ session, or access-control weaknesses exposing sensitive information. | \$4,103 | \$8,930 | \$13,033 |
| Weak assurance/ segmentation/ boundary controls or insecure communications that increase exposure to external network attacks. | \$2,244 | \$1,500 | \$3,744 |
|  | \$19,700 | \$18,000 | \$37,700 |

### XIV. Conclusion: Risk Reduction and ROI Analysis

#### XIV.I Did the HGA team address all security risks based on your risk assessment for HGA?

Under my risk assessment for HGA, the team addressed the most material security risks, but it would be inaccurate to say they addressed “all” risks in a way that eliminates them. The reason is visible directly in the numbers: regardless of the chosen strategy, a meaningful level of residual risk remains. The residual totals are still high under Prevention (\$1,855,500), Response (\$1,638,600), and Mixed (\$1,838,000). That means the controls and countermeasures are working (they reduce risk), but they do not fully remove exposure across all attack paths and operational realities. In a real environment, this is normal: certain threats persist due to imperfect coverage, implementation limitations, human factors, and the fact that controls reduce likelihood/impact rather than guaranteeing prevention. So, the correct conclusion is that HGA’s work is directionally strong and risk-informed, but it still leaves residual risk that must be managed through ongoing monitoring, incident readiness, and iterative improvement.

#### XIV.II Does the residual risk reduction exceed the budget for proposed controls?

> Yes, the residual risk reduction exceeds the proposed control budgets, and the gap is large enough to justify investment under each option. When we treat the “benefit” as the expected reduction in overall security risk. Under the Prevention strategy, the expected reduction is \$140,000 (\$1,995,500 − \$1,855,500), achieved with a proposed prevention budget cost of \$19,700. Under the Response strategy, the expected reduction is \$356,900 (\$1,995,500 − \$1,638,600), achieved with a proposed response budget cost of \$18,000. Under the Mixed strategy, the expected reduction is \$157,500 (\$1,995,500 − \$1,838,000), achieved with a proposed mixed budget cost of \$37,700. In all three cases, the reduction in expected risk impact (the benefit) is greater than the dollars spent on controls (the cost). This supports the conclusion that the organization is not “overspending” relative to the scale of reduction being achieved, even though the strategies differ significantly in efficiency.

#### XIV.III What is the (expected overall security risk reduction Benefit) / (proposed overall security risk budget Cost) ROI ratios for each of the 4 budgets in XIII?

***Formula:***

***“Reduction = Initial Risk Impact – Risk after Implementing strategy”***

**Asset A1** – Financial Resources

Initial Risk Impact: **\$ 541,500**

Prevention Residual Risk: **\$ 503,500**

Response Residual Risk: **\$ 460,750**

Mixed Residual Risk: **\$** **498,750**

**Prevention =** 541,500 – 503,500 = **\$** **38,000**

**Response =** 541,500 – 460,750 = **\$** **80,750**

**Mixed =** 541,500 – 498,750 = **\$** **42,750**

**Asset A2** – System Components

Initial Risk Impact: **\$ 670,500**

Prevention Residual Risk: **\$ 634,500**

Response Residual Risk: **\$ 534,600**

Mixed Residual Risk: **\$** **630,000**

**Prevention = 670,500 – 634,500 = \$ 36,000**

**Response = 670,500 – 534,600 = \$ 135,900**

**Mixed = 670,500 – 630,000 = \$ 40,500**

**Asset A4** – Procurement/ Contracting Documents

Initial Risk Impact: **\$ 331,500**

Prevention Residual Risk: **\$ 297,500**

Response Residual Risk: **\$ 259,250**

Mixed Residual Risk: **\$ 293,250**

**Prevention = 331,500 – 297,500 = \$ 34,000**

**Response = 331,500 – 259,250 = \$ 72,250**

**Mixed = 331,500 – 293,250 = \$ 38,250**

> **Asset A7** – Business Documents

Initial Risk Impact: **\$ 452,000**

Prevention Residual Risk: **\$ 420,000**

Response Residual Risk: **\$ 384,000**

Mixed Residual Risk: **\$ 416,000**

**Prevention = 452,000 – 420,000 = \$ 32,000**

**Response = 452,000 – 384,000 = \$ 68,000**

**Mixed = 452,000 – 416,000 = \$ 36,000**

**Hence,**

**Prevention Strategy Total Reduction:**

38,000 + 36,000 + 34,000 + 32,000 = **\$ 140,000**

**Response Strategy Total Reduction:**

80,750 + 135,900 + 72,250 + 68,000 = **\$ 356,900**

**Mixed Strategy Total Reduction:**

42,750 + 40,500 + 38,250 + 36,000 = **\$ 157,500**

The ROI ratios strongly favor the Response strategy. For Prevention, ROI equals \$140,000 ÷ \$19,700, which is approximately **7.10.** For Response, ROI equals \$356,900 ÷ \$18,000, which is approximately **19.82.** For Mixed, ROI equals \$157,500 ÷ \$37,700, which is approximately **4.17.** Interpreting these values in plain terms, the Response strategy produces about ***\$19.82 of expected risk reduction for every \$1 spent***, which is almost double the Prevention ROI and roughly four times the Mixed ROI. Prevention is still economically justified because its ROI is well above 1, but it is clearly not the most efficient route given the computed residual totals. Mixed, as defined in calculations, performs worst because it costs the most while delivering only a modest incremental reduction compared to Prevention.

#### XIV.IV Do you recommend a Risk Prevention Strategy or a Risk Response Strategy or a combination such as a Risk reduction strategy or Risk ROI maximization Mixed Strategy?

Based on both the overall reduction outcomes and the ROI ratios, I recommend adopting the Risk Response Strategy as the primary approach, rather than Prevention alone or the Mixed strategy as currently structured. Response achieves the lowest total residual risk (\$1,638,600) and the highest overall reduction (\$356,900), and it does so with the best ROI (19.82). That combination is important because HGA is not only trying to *“spend to look secure”;* it is trying to reduce expected loss as efficiently as possible. A response heavy posture prioritizes detection, containment, recovery, and continuity capabilities that materially reduce impact when incidents occur, especially for critical assets where preventing every event is unrealistic. If HGA wants a combination approach, the most defensible “mixed” outcome would be a selective mix guided by ROI. Which means that Response will be kept as the foundation and then add only the highest-value prevention controls that close the largest remaining gaps instead of committing to the full mixed package that the calculations show to be less cost-effective.
