# SampleTech Ransomware Readiness
## Day 6 — Audit the Backups and Plan Recovery

**Organization in brief:** SampleTech, 25-person office

**Prepared for:** LogicFast Cybersecurity Internship

**Submission date:** 31 December 2026

**Purpose:** Identify backup failure paths and set a practical, testable recovery plan.

> **Current-state boundary:** The findings below use only the supplied SampleTech brief. All future-state frequencies, targets, roles, and controls are recommendations—not claims that SampleTech already has them. Confirm system size, service capabilities, owner assignments, legal duties, and costs before implementation.

## 1. Failure Analysis of the Current Backup Setup

The current arrangement does not establish that SampleTech can recover. A nightly copy is useful only if it survives the incident, contains the needed data, and can be restored in time. None of those outcomes has been proven.

1. **The USB backup is exposed to the server.** It stays plugged into the file server. Ransomware running with access to the server may encrypt or delete the attached drive as well as the live files. It is not an air gap, and the brief gives no indication of immutability or isolated credentials. A nightly schedule does not help if both the source and its attached copy are damaged in the same event.
2. **No restore has ever been tested.** The backup could be incomplete, corrupted, unreadable, missing important files, or dependent on unavailable keys or software. A successful-looking backup job is not proof that files can be recovered. Until representative restores are performed and checked, the backup is a hope rather than a recovery plan.
3. **Payroll has no stated backup.** Payroll lives only on the finance laptop. If that laptop is encrypted, lost, or unavailable, the only stated copy is unavailable. This is a separate single point of failure from the file server and could disrupt a pay run, create reconciliation work, and delay employee payments.
4. **Microsoft 365 has no separate backup.** Email and cloud files may be affected by account takeover, malicious or accidental deletion, or loss of access. Built-in retention and recycle features are not a substitute for an independently controlled backup with known retention and tested recovery. The brief does not state what retention settings exist, so no recovery window can be assumed.
5. **There is no recovery order or known restore duration.** Staff would have to decide under pressure what to restore first, who may approve actions, and whether a proposed restore is timely. Unknown restore time prevents realistic downtime planning; lack of an order can waste scarce recovery time on lower-impact data while essential communications or client work remain unavailable.

**Overall finding:** The permanently connected USB is the most dangerous backup weakness because one server-side ransomware event can reach both the live file server and its only stated backup copy. The unbacked-up payroll laptop and unprotected Microsoft 365 data are additional independent gaps.

## 2. Practical 3-2-1 Backup Plan for a 25-Person Office

**Recommended target:** Maintain at least three copies (production plus two backups), on at least two storage types, with one copy off-site and offline or immutable. Use encryption in transit and at rest, restrict backup administration to separate accounts with MFA, and keep recovery credentials available to authorized responders without leaving them only on the systems being backed up. Retention and deletion controls must be configured and tested.

| Data set | Copy 1: live source | Copy 2: independent backup and frequency / RPO | Copy 3: protected copy and frequency / location | Recovery note |
| --- | --- | --- | --- | --- |
| File server (client project files and shared work) | File server | Nightly backup to a separate, access-restricted NAS or backup appliance; target RPO: 24 hours | Nightly copy to a separate off-site cloud object-storage account with Object Lock/immutability and versioning; retain at least 30 days as a starting policy. Also rotate an encrypted external drive off-site weekly as an offline fallback. | Do not count the USB that remains plugged into the server as an offline copy. Confirm the chosen cloud service supports enforced retention and separate administrative credentials. |
| Payroll / finance data | Finance laptop until migrated to an approved restricted location | Nightly encrypted backup to a restricted NAS/appliance location; target RPO: 24 hours | Nightly copy to the separate immutable off-site object-storage account; weekly encrypted offline rotation as an additional fallback | Immediately identify the authoritative payroll files, limit access to authorized finance staff, and verify recovery with the finance owner. |
| Microsoft 365 email and cloud files | Microsoft 365 tenant | Daily backup by a separate Microsoft 365 backup service, independent of the production tenant; target RPO: 24 hours | Daily protected export/copy to a separate immutable object-storage account with locked retention, or a separately controlled encrypted offline export at least weekly if immutable export is not supported | Verify that the service covers the actual mailboxes and cloud-file locations, supports granular restore, and does not rely solely on the same tenant's administrator account. |

**Media and isolation:** The proposed NAS/appliance uses local disk; the off-site Object Lock destination uses cloud object storage. The weekly encrypted drive rotation is a further removable-media copy: disconnect it after backup, keep it physically off-site under controlled access, and never leave both rotating drives connected. For the immutable copy, use a separate account, MFA, least privilege, and retention lock so ordinary server or tenant administrators cannot shorten retention or delete protected versions. Validate these capabilities with a test before treating them as safeguards.

**RPO meaning and caveat:** RPO is the maximum targeted age of recoverable data. The 24-hour targets are proposed service objectives, not measured current performance. The file server's nightly copy suggests a schedule but has not been test-restored; payroll and Microsoft 365 currently have no separate backup according to the brief. Until implementation and testing, recoverable RPO for those sources is unknown and may be the full period since the last usable copy.

## 3. Recovery Priorities and Target Recovery Times

| Order | Recovery tier | Restore first | Business reason |
| --- | --- | --- | --- |
| First | Tier 1 | Secure access and communications, then the file-server shares needed for active client work | Staff need a trusted way to coordinate and the client files that enable priority work. Restore only from a known-clean point after systems are contained; verify representative files before reopening access. |
| Second | Tier 2 | Payroll and other essential finance data from the finance laptop | Finance data matters for business continuity and the next pay run, but it can follow the minimum communications and active-work services unless a pay-run deadline makes it equally urgent. The Owner and finance lead should explicitly promote it to Tier 1 when that deadline applies. |
| Last | Tier 3 | Lower-impact archives, old project material, and internal templates | These are less time-sensitive than current client work, communication, and payroll. Restore them after critical services are stable, while preserving their backups and integrity. |

### Provisional RTO

**Target:** Restore the minimum usable Tier 1 communications and priority client-file service within **24 hours** of an authorized clean recovery start. RTO is the target time to restore service; it is not a guarantee and the clock start should be recorded during each test.

**Planning assumptions that must be validated:** Up to 500 GB of Tier 1 data is in scope; a clean server or replacement environment is available; sustained usable restore bandwidth is at least 100 Mbps; an IT lead is available immediately and can work through the recovery window; restore credentials and encryption keys are available from a separate protected location; and the backup provider can deliver data at the required rate. At 100 Mbps, 500 GB takes roughly 11 hours in ideal conditions, before verification and setup; the 24-hour target therefore has limited headroom. Actual data volume, throughput, provider throttling, and recovery steps are unknown. Measure them in a timed quarterly exercise, adjust the RTO to evidence, and do not represent this provisional target as a tested capability.

## 4. Restore-Testing Schedule

| Cadence | Test | Owner (recommended role) | Pass criteria |
| --- | --- | --- | --- |
| Monthly | Restore a small, randomly selected set of file-server files and one representative payroll file to a segregated test location; verify the Microsoft 365 backup can locate and restore a selected mailbox item and cloud file without overwriting production. | IT lead coordinates; file owner and finance lead verify their data; Microsoft 365 administrator verifies the cloud restore. | All selected items restore from the stated recovery point, open/read correctly, and match the original checksum where available. Expected files and permissions are present. No production data is overwritten. Record elapsed time and observed RPO. |
| Quarterly | Timed recovery exercise for a clean Tier 1 server/share and core communications access; include a controlled sample restore of payroll and Microsoft 365 data. | IT lead leads; Owner approves recovery priorities; relevant file and finance owners validate results. | Required Tier 1 service is usable within the provisional 24-hour RTO; restored data is from within the 24-hour target RPO; all designated sample files open and match checksums where available; permissions and essential dependencies are verified; test log records start/end times, source, and exceptions. |

**Failure handling:** Stop the affected test before writing questionable data to production. Preserve the test evidence and log the failed item, backup timestamp, error, impact, and suspected root cause. Notify the Owner and affected data owner the same business day; treat a failed backup or restore as an open recovery risk. The IT lead assigns and applies a corrective action immediately, then re-tests the failed path within **five business days** and records the result. If the re-test fails or the fix cannot be completed by that deadline, the Owner escalates for an alternate protected copy or qualified recovery support and communicates the exposure to affected decision-makers. Do not mark the test passed until the pass criteria are met.

## 5. Monday-Morning Ransomware Scenario

**Scenario start: ransomware discovered at 9:00 AM.** Treat this as a suspected incident until scoped. Preserve evidence, use a known-clean device and channel for coordination, and avoid connecting backup media to affected systems. The following is a proposed first-day sequence; actual legal, insurer, and regulatory requirements depend on facts not provided in the brief.

| Time | Actions and decision points |
| --- | --- |
| 09:00–10:00 | The discoverer stops using the affected device and contacts the IT lead from a known-clean device. IT isolates affected endpoints and servers from wired and wireless networks; disconnect the server-attached USB only if it can be done without delaying containment or destroying evidence, and label/quarantine it—do not plug it into another machine. Disable suspected compromised accounts and sessions using a clean admin path, preserve logs and ransom notes, note affected systems and times, and do not wipe or reboot systems unless containment or qualified responders direct it. |
| 10:00–11:00 | IT lead informs the Owner with confirmed facts, immediate business impact, and unknowns. Owner appoints an incident lead and records decisions. Check whether email, identity systems, file server, finance laptop, or backups are affected; restrict network paths and remote access as needed. Confirm a known-clean communications channel and contact list. Do not begin restoration until clean recovery environment, incident scope, and safe backup point are assessed. |
| 11:00–12:00 | Owner checks whether SampleTech has a cyber-insurance policy and its incident-response hotline. If coverage exists, contact the insurer promptly and follow policy instructions before retaining outside responders where required; preserve claim conditions. If no applicable policy exists, consider qualified incident-response support. With counsel/qualified responders as appropriate, decide whether to contact law enforcement or a relevant national cybercrime reporting channel based on extortion, suspected data theft, material disruption, policy requirements, and applicable law. Preserve evidence and record when advice and reports were sought. |
| 12:00–14:00 | IT and responders establish what is affected, whether credentials or backups are compromised, and the safest known-clean recovery point. Check backup logs and integrity without exposing protected copies; keep immutable/offline copies isolated. Owner and data owners rank Tier 1 services and decide if a pay-run deadline raises payroll priority. Prepare a client holding message with only verified facts, known service impact, steps underway, and a next update time; do not claim data was or was not exfiltrated without evidence. Have the Owner and appropriate legal/communications adviser approve before sending. |
| 14:00–16:00 | If containment and clean restore conditions are met, restore Tier 1 to clean/rebuilt systems from a verified protected point, not over infected production. Keep affected systems segregated. Validate access, representative file readability/integrity, and business-owner sign-off before reconnecting a service. If any safety check fails, stop and return to investigation rather than introducing a questionable backup. |
| 16:00–18:00 | Review service status, outstanding scope questions, evidence preservation, and next actions with the Owner. Communicate a factual client update if needed, including known impact and the next update time; avoid speculation and promises. Keep a decision and timeline log, retain protected copies, rotate credentials from a clean device when responders advise it, and schedule overnight monitoring and the next-day recovery briefing. Do not declare the incident resolved solely because files are accessible. |

### Ransom-payment position

**Do not pay as the default response; strongly advise against payment.** Payment does not guarantee a working decryption key, complete recovery, or deletion of stolen data. It funds criminal activity, can make SampleTech a repeat target, may complicate recovery, and can create sanctions or other legal risk depending on the parties and jurisdiction. Preserve evidence and seek insurer, legal, and qualified incident-response advice. Any exception would require explicit Owner approval and legal review; no payment decision should be made under pressure by an individual employee.

## 6. Five Cheapest Changes This Week

1. **Disconnect and rotate the USB backup.** Stop leaving the only stated backup plugged into the server. After a successful backup, disconnect and secure it; use a second encrypted drive for rotation if one is available and suitable, and keep the offline copy off-site. Do not treat this as a completed backup strategy until the restore is tested.
2. **Protect the payroll data now.** Identify the authoritative payroll files with the finance owner and create an encrypted, access-restricted second copy in a location not limited to the finance laptop. Confirm that the copy can be read by an authorized person; then add it to the regular backup schedule.
3. **Run a first restore test.** Restore representative client files to a separate clean location, compare them with originals, and record elapsed time and any missing items. Do not overwrite live files.
4. **Write a one-page recovery order and contact sheet.** Name the Owner, IT lead, finance/data owners, clean communication method, escalation contacts, restore order, and authority to approve recovery. Keep a protected copy available when normal systems are down.
5. **Reduce Microsoft 365 account and data risk.** Require MFA for administrative and user accounts where available, review privileged access and recovery methods, and check retention settings. Separately arrange and test an independent Microsoft 365 backup: retention and recycle-bin settings alone are not a tested independent backup.

---

**Bottom line:** First remove the always-connected USB from the ransomware blast radius and prove a clean restore. Then close the payroll and Microsoft 365 backup gaps and keep testing on a schedule. An untested copy is not a recovery capability.
