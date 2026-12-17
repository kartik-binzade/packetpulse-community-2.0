# RMP-16 — Practical Labs & Lab Management

**Status:** OPEN — product scope is partly confirmed; detailed technical requirements and implementation validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 17 December 2026  
**Scope:** Lab catalogue, logical topology, simulated CLI, logical device state and behaviour, lab authoring/import, tasks, validation, evidence, access, lifecycle and operations.

> This is a product-requirements document. It does not demonstrate that any lab engine, importer, simulator or application workflow has been implemented.

## 1. Purpose and product fit

Define a useful, low-resource practical-learning capability for the journey **Learn → Practice → Prove → Verify → Connect → Get hired → Grow**.

Approved Members should be able to inspect a network topology, interact with logical devices through a controlled vendor-style CLI and graphical controls, complete technical tasks, and receive evidence-based feedback. A lab attempt is practice evidence; it is not, by itself, an assessment result or verified skill.

The approved product direction is a **logical network practice environment**, not a network emulation or virtual-device hosting platform.

## 2. Existing product and governance constraints

- **Access:** Protected labs are available only to Approved Members who satisfy the relevant lab, account, prerequisite and entitlement checks. Pending Members may read only explicitly public content; registration alone does not grant protected lab access.
- **RMP-15:** RMP-15 owns courses, learning paths, enrolment, prerequisites and course progression. RMP-16 owns practical labs, lab attempts and lab evidence. A course-to-lab relationship must be explicit.
- **RMP-11:** Owner-approved practical-lab activity events are a saved lab checkpoint, a validated task result and a completed practical exercise. Count only persisted events linked to the Member and lab/task, with a server-recorded timestamp and supporting evidence where required. Lab launches, reconnects, ordinary autosaves and reopening an existing task do not qualify.
- **RMP-06 / RMP-08 — lab-management boundary:** Only Community Admin or a normal Admin with an active, explicit RMP-08 grant for the relevant RMP-16 module, action and lab/asset record scope may import, create, add, edit, configure, test, review, approve, publish, unpublish, archive or remove shared lab content. Each normal-Admin action and scope must be explicitly granted; Admin status alone is not sufficient. Once delegated, an Admin acts within the grant without per-action Community Admin approval. Only Community Admin may create, change or revoke Admin grants. HR, Mentor / Instructor, Volunteer and Member roles have no lab-authoring/import rights by default.
- **RMP-17:** Assessment authoring, grading, assessment outcomes and verified-skill decisions remain separate. Lab completion must not automatically award a verified skill or badge.
- **RMP-10:** Apply the approved export, deletion, retention and backup rules to lab records, evidence and imported source material.

## 3. Confirmed product scope and architecture direction

### 3.1 Logical-only environment — CONFIRMED

The lab experience is logical and interactive for learning purposes. The current scope does **not** include:

- Physical network hardware or access to a user's real network.
- Per-device VMs, containers, hypervisors or virtual appliances.
- Vendor operating-system images, firmware images or appliance licensing.
- Genuine Cisco, Juniper, Fortinet or other vendor operating-system runtimes.
- Real SSH, Telnet, console, vendor API or shell execution.
- Actual packet transmission, packet capture or packet-level performance measurement.
- Arbitrary scripts, shell commands, process execution or access to the host filesystem/network.

A device shown on the canvas is a logical node. A link represents a logical relationship. Neither creates or starts a real or virtual network device.

### 3.2 Logical topology and shared state — CONFIRMED direction

A lab topology is represented as a graph:

- A topology contains logical nodes and links.
- A node has a device family, visual asset, vendor/CLI profile, supported features and interfaces.
- A link joins defined interface endpoints on two nodes or connects an interface to a supported logical network object.
- Each node has a normalized logical state, independent of how a vendor CLI expresses its configuration.
- GUI controls, simulated CLI commands, protocol/traffic demonstrations and validation cases read and update the same logical state.

The topology is not runnable in EVE-NG, Packet Tracer or another emulator from within PacketPulse. Logical behaviour is calculated by PacketPulse rules.

### 3.3 Simulated vendor CLI — CONFIRMED direction

The CLI is a controlled parser and response generator. It provides a supported subset of vendor-style commands and modes. Accepted commands are translated into operations on the normalized logical state.

The product must label this experience as simulated. It must not claim complete vendor OS compatibility, exact release parity, real packet forwarding or genuine device output. Unsupported syntax must return a clear, helpful error. A failed command must not partially modify device state.

### 3.4 Visual assets versus topology data — CONFIRMED

Topology images and vendor icons are visual assets. An uploaded diagram does not automatically become a structured network graph. An authorised author must create or confirm the logical nodes, interfaces and links, either in the topology builder or through a supported import-and-mapping workflow.

### 3.5 Technical taxonomy — CONFIRMED

Use one primary lab category, aligned with the approved IT recruitment families:

1. Network Engineering, Network Operations & Support
2. Network Security & Security Operations
3. Systems & Infrastructure
4. Cloud & Platform Infrastructure
5. DevOps, SRE & IT Automation
6. IT Support & Service Management
7. Other Related IT Technical Operations

Allow multiple technical-area, technology, vendor, product and version tags. A lab has one primary category. Pure software/application development is outside the intended scope; infrastructure-focused DevOps/SRE and IT operations remain in scope.

## 4. Lab definition and logical data model

A published lab definition must be separate from each Member's lab run/attempt. Historical attempts must remain associated with the exact lab and validation versions used.

### 4.1 Lab metadata

A lab definition should include:

- Stable lab ID, title, summary and learning outcome.
- Primary category, technical tags, vendor and technology tags.
- Difficulty/level, prerequisites and estimated effort.
- Intended audience and access conditions.
- Topology reference and structured topology version.
- Ordered instructions, tasks, hints and resources.
- Validation cases and completion rules.
- Version, publication state, author, reviewer and timestamps.
- Source and rights/provenance information for imported or uploaded assets.

### 4.2 Topology graph

The logical topology model should support:

- Topology ID and version.
- Node IDs, node type/family, display name, profile reference and canvas position.
- Interface IDs, interface labels, interface type and administrative state.
- Link IDs and the two interface endpoints, or an explicitly supported logical network endpoint.
- Link type and supported logical properties.
- Labels, annotations and optional visual background assets.

The system must validate that referenced nodes/interfaces exist and that the selected device profile supports the configured interfaces and features.

### 4.3 Device profile and logical state

A device profile should declare its family, vendor-style CLI dialect, applicable OS/version label, supported command catalogue and supported feature set. The OS/version label identifies a syntax profile; it does not identify an installed or running OS image.

The normalized logical state may include, where supported:

- Hostname and basic device settings.
- Interfaces, administrative/link state and interface descriptions.
- MAC learning and logical Ethernet switching state.
- IPv4 addresses, subnet masks and connected networks.
- VLANs, access/trunk properties and SVIs.
- Static/default routes and supported routing-protocol configuration/state.
- ACL and basic firewall policy rules.
- Source NAT/PAT logical mappings.
- DHCP pools, exclusions, leases and endpoint configuration.
- Controlled DNS records and service settings.
- Supported wireless, WAN or cloud-network constructs only when those feature families are added.

Only state fields declared by the device profile and feature matrix may be configured or validated.

### 4.4 Task and validation model

Each task should define its objective, starting context, Member instructions, permitted interactions, expected outcome, hints and completion rule.

A reusable validation case should include:

- Stable case ID and version.
- Applicable device/profile/feature conditions.
- Type: command, configuration, functional-behaviour or best-practice check.
- Prerequisites and applicability conditions.
- Expected logical state or behaviour.
- Validation rule and accepted variants, where applicable.
- Mandatory, advisory or conditional severity.
- Expected result and Member-facing feedback.
- Status, author, reviewer and test history.

Validation rules should be declarative and controlled. Do not execute arbitrary author-supplied code.

## 5. Device families, vendor profiles and feature rollout

### 5.1 Device-family direction

The initial priority should favour logical routers, Layer 2/Layer 3 switches, firewalls, endpoints and simple DHCP/DNS/NTP service logic. Wireless, WAN/SD-WAN and cloud networking are later feature groups. Specialist appliances, IDS/IPS and load balancers are lower-priority extensions.

### 5.2 Proposed rollout

The following is a recommended scope sequence, not a promise that every feature or vendor will be available at first release.

| Priority | Device/profile direction | Candidate capability |
|---|---|---|
| P1 | Routers, L2/L3 switches, firewalls, endpoints and basic service objects | Core IPv4, VLAN, static routing, basic security policy, DHCP/DNS and logical connectivity |
| P2 | Wireless, WAN/SD-WAN and cloud-network objects | Basic wireless mapping, path selection, site-to-site VPN concepts and VPC/VNet constructs |
| P3 | Specialist appliances, IDS/IPS and load balancers | Advanced inspection and specialist networking concepts |

P1 CLI-style profiles proposed for developer assessment:

- Cisco IOS/IOS-XE-style router and L2/L3 switch subset.
- FortiOS-style logical firewall subset.
- Linux networking endpoint subset.
- Windows PowerShell networking endpoint subset.

Additional vendor profiles may include Junos, EOS, PAN-OS, AOS-CX, VRP, Gaia and NX-OS. Their placement and exact support scope require product prioritisation and developer feasibility review.

### 5.3 Proposed feature catalogue

**P1 candidate features:** hostname/basic device settings; interfaces; IPv4 addressing; VLAN/access/trunk; SVIs and inter-VLAN routing; static/default routes; ARP/MAC inspection; logical ping/traceroute; basic DHCP/DNS; standard/extended ACL; basic firewall zones/rules; source NAT/PAT; single-area OSPF.

**P2 candidates:** RSTP/STP; EtherChannel/LACP; multi-area OSPF; basic eBGP; basic IPsec site-to-site; wireless SSID/VLAN mapping; SD-WAN path selection; cloud VPC/VNet constructs.

**P3 candidates:** advanced BGP; MPLS/EVPN/VXLAN; advanced inspection/IDS/IPS; advanced wireless.

Exact vendor/feature compatibility, command support and rollout order remain subject to developer review and explicit product prioritisation.

## 6. P1 simulated CLI catalogue and command safety

The P1 command catalogue should be implemented as an allowlisted parser, not as a shell or vendor terminal process.

Candidate command groups:

- **Cisco-style:** navigation/modes; show/inspection commands; VLAN creation; access/trunk interface configuration; SVI/IP configuration; static routes; basic single-area OSPF; basic ACL; basic DHCP; save/verify.
- **FortiOS-style:** system/interface inspection; interface configuration; static routes; address objects; ordered firewall policies; basic source NAT/PAT.
- **Linux endpoint:** controlled forms of **ip link**, **ip addr**, **ip route**, **ip neigh**, **getent hosts**, simulated **ping** and **traceroute**.
- **Windows PowerShell endpoint:** controlled forms of **Get-NetIPConfiguration**, **Get-NetIPAddress**, **Get-NetIPInterface**, **Get-NetRoute**, **Get-NetNeighbor**, DNS cmdlets, **Test-NetConnection**, **New-NetIPAddress** and **New-NetRoute**.

For every supported command, define syntax and variants, valid modes, prerequisites, read-only or state-changing classification, normalized state operation, response template, negative tests, boundary tests and consistency tests.

**Prohibited execution paths:** shell/PowerShell process execution, scripts, arbitrary exec/eval, host filesystem or network access, SSH/Telnet, vendor API calls, external device connections and unreviewed destructive commands. A failed or unsupported command must not mutate state.

## 7. Logical protocol and traffic-behaviour model

The following is a recommended deterministic logical model for the supported feature subset. It demonstrates concepts; it is not a real packet simulator. Vendor-specific differences may be modelled when explicitly supported rather than assuming one universal forwarding pipeline.

### 7.1 Logical flow representation

A logical flow may carry source/destination MAC and IPv4 addresses, VLAN, protocol, ports, TTL, ingress interface, selected route and next-hop information. It is an internal data object, not a packet transmitted over a network.

### 7.2 Ethernet, VLAN and ARP

- Model access/trunk membership and VLAN boundaries.
- Model MAC learning and known-unicast forwarding.
- Model unknown-unicast/broadcast flooding only within the applicable logical VLAN.
- Disabled or invalid interfaces do not forward.
- Resolve same-subnet destinations or remote next-hop MACs through logical ARP state.
- Do not claim STP/RSTP loop convergence in P1. Reject or clearly flag unsupported Layer 2 loops.

### 7.3 IPv4 routing and OSPF

- Validate IPv4 addressing and subnet membership.
- Derive connected routes from eligible interfaces.
- Support static/default routes and longest-prefix match.
- Define deterministic tie-breaking for equal-prefix/equal-preference candidates.
- An unresolved next hop or unusable egress interface prevents forwarding.
- P1 OSPF is a simplified, single-area Area 0 logical model: router IDs, interface participation/eligibility, basic neighbour state, route advertisement/selection and configured cost.
- Do not claim genuine OSPF packet exchange, complete link-state databases or full convergence fidelity.

### 7.4 ACL, firewall and NAT

- ACLs use ordered rules with source/destination, protocol/port, permit/deny, interface and direction as applicable.
- Basic firewall rules use interface/zone, address, protocol/service, first-match order and accept/deny.
- Basic stateful sessions and source NAT/PAT may be modelled logically.
- Use a documented and testable logical evaluation sequence; do not present it as a universal real-vendor packet pipeline.
- Advanced inspection, complex DNAT and complex policy routing are outside P1.

### 7.5 DHCP, DNS, ping and traceroute

- DHCP may model a simplified Discover/Offer/Request/Ack exchange, pool/exclusions, gateway/DNS options and endpoint lease. P1 is limited to the same logical broadcast domain; DHCP relay is deferred.
- DNS uses controlled logical records and a configured logical DNS service; no public DNS lookup is performed.
- Ping evaluates the source, addressing, ARP, VLAN/switching, ACL, routes, firewall/NAT, destination and return path. A successful result requires a valid logical return path.
- Traceroute uses the same logical route model and TTL progression; it must not display a hard-coded route.

### 7.6 Dependency recalculation and failure reasons

Changes to interfaces, VLANs, IP addresses, routes, OSPF, ACL, firewall, NAT, DHCP or DNS must invalidate/recalculate dependent logical state consistently.

Candidate standard failure codes:

- IF_DOWN
- VLAN_MISMATCH
- ARP_UNRESOLVED
- NO_ROUTE
- ACL_DENIED
- FIREWALL_DENIED
- NAT_INVALID
- DNS_NOT_FOUND
- DHCP_NO_ADDRESS
- TTL_EXPIRED
- DESTINATION_UNREACHABLE
- RETURN_PATH_FAILED

The same unchanged topology and state must produce deterministic results across CLI inspection, GUI inspection, logical ping/traceroute and validation cases.

**P1 exclusions:** IPv6; STP/RSTP loop convergence; advanced switching; multi-area OSPF; advanced BGP; complex policy routing; advanced IDS/IPS; complex DNAT; DHCP relay; advanced DNS; packet capture; and real latency, throughput or packet-loss measurements.

## 8. Application-level resource management

There is no per-device CPU/RAM allocation because there are no per-device VMs or executable appliances.

The application should instead control:

- Maximum logical nodes and links per topology.
- Maximum configuration/state size per node and per lab.
- Maximum commands per request and command-processing time.
- Maximum validation cases, steps and evaluation time per submission.
- Concurrent Member sessions and per-account request rates.
- Session expiry and checkpoint/persistence limits.
- Upload file size, archive expansion, file count and storage quotas.
- Background job concurrency and platform-wide application capacity.
- Abuse controls for repeated resets, imports or validation requests.

Use bounded parsers, deterministic rule evaluation and bounded state transitions. Do not allow arbitrary code, unbounded loops or user-controlled background jobs. Exact numerical limits and performance targets are **OPEN — developer review**. This section does not authorise per-device compute or a real emulation service.

## 9. Lab Authoring Studio and topology-builder workflow

### 9.1 Authoring areas

The Community Operations Centre should provide a Lab Authoring Studio with these functional areas:

1. **Lab overview:** identity, category, learning outcomes, prerequisites, level, estimated effort, owner, version and status.
2. **Topology builder:** device palette, vendor visual assets, canvas, node placement, interface connection, link editing, labels, zoom/pan and topology validation.
3. **Device configuration:** device profile, supported features, interfaces and initial logical state.
4. **CLI profile/command coverage:** supported syntax profile, command allowlist, modes, response preview and unsupported-command feedback.
5. **Task editor:** instructions, expected outcomes, hints, task sequence and completion requirements.
6. **Validation editor:** structured mandatory/advisory/conditional cases, prerequisites, expected logical state and Member feedback.
7. **Test sandbox:** isolated authoring data, command and state tests, positive/negative cases, validation report and reset to the draft's initial state.
8. **Review/publication:** completeness report, version diff, reviewer notes, approval decision, publication and archive controls.

These are functional areas, not a commitment to a particular screen layout or component implementation.

### 9.2 Topology-builder actions

- Adding a palette item creates a logical node only.
- Selecting a vendor icon changes its visual asset; selecting a device profile defines CLI/feature compatibility.
- A profile must be selected before profile-specific configuration is accepted.
- Connecting two interfaces creates a logical link between explicit endpoints.
- Duplicating a node creates a new node with independent state and a new ID.
- Deleting a node warns about dependent links and state.
- Uploaded topology diagrams remain reference/background assets unless an author maps them to structured nodes and links.
- Saving creates a versioned topology definition.

### 9.3 Validation before publication

The authoring system should flag at least:

- Missing or duplicate node/interface identifiers.
- Links that reference missing interfaces.
- Unsupported interface/link combinations.
- Invalid IP/subnet configuration.
- Trunk VLANs that do not exist.
- Features unavailable in the selected profile.
- Missing task outcomes or mandatory validation cases.
- Unrecognised imported commands or configuration lines.
- Missing asset provenance or required rights evidence.

### 9.4 Authoring lifecycle and delegated authority

Recommended lifecycle: **Draft → Testing → Review (where required by the content policy) → Published → New draft/version or Archived**.

Community Admin may act globally. An Admin may perform only actions included in their active RMP-08 grant, including publishing or archiving only when those exact actions are granted. A delegated Admin does not need case-by-case Community Admin approval for actions already covered by the grant. Mentor / Instructor may submit technical suggestions or source material but receives no implied authoring, approval or publication rights.

Published lab versions and their validation definitions are immutable. Changes create a new draft/version. Historical Member attempts remain tied to the version originally attempted. Unpublishing/archiving prevents new starts as defined by policy but must not erase historical evidence.

### 9.5 RMP-16 authoring, import and shared-content permission boundary

**CONFIRMED — Admin-only shared lab management.** All actions that create or change a shared lab definition or any reusable lab asset are restricted to Community Admin and normal Admins with the relevant active RMP-08 grant.

The restricted actions include, individually as applicable:

- Importing EVE-NG or other supported source files, uploading source assets, and accepting or mapping an import.
- Creating labs, topologies, nodes, links, device profiles, interface definitions and shared initial configurations.
- Adding, replacing or editing vendor icons, visual assets, CLI profiles, command catalogues and supported-feature definitions.
- Creating or changing instructions, tasks, hints, validation cases, completion rules and scoring/result presentation rules.
- Testing or changing shared drafts, reviewing, approving, publishing, unpublishing, archiving, withdrawing or deleting a lab/version/asset.
- Exporting or downloading private source files and authoring materials where the active grant explicitly includes that action.

Community Admin has global authority. A normal Admin must have each relevant RMP-16 module/action and lab, content-type or asset scope explicitly included in the active grant. A broad Admin role, a different content grant, HR access, Mentor / Instructor status or Volunteer duties do not imply RMP-16 authoring/import rights. Only Community Admin may create, change or revoke the grants.

**Member runtime interaction is separate from lab authoring.** An Approved Member may issue supported simulated CLI commands, use permitted GUI controls, change logical state within their own lab attempt, save their own checkpoints and submit their own task results. Those actions must affect only that Member's attempt/session state. They must never modify the published lab definition, shared topology, initial device state, device profiles, command catalogue, tasks, validation rules, shared assets or another Member's attempt.

Members and other non-authoring roles may report an issue or submit a suggestion through an approved feedback route. A report or suggestion is not a write to lab content and must enter an Admin-controlled review workflow. No Member, HR user, Mentor / Instructor or Volunteer may directly import, add, edit, configure, test or publish shared lab content.

Every authoring/import mutation must be server-authorized, scoped to the active grant, versioned and auditable with actor, action, target/version, scope, timestamp and outcome. UI hiding alone is not an authorization control.

## 10. External lab import and conversion

**Status: RECOMMENDED — requires technical and rights review.** The objective is to reuse suitable topology and configuration work without running the original simulator or importing device images.

### 10.1 Import principle

Import is a **conversion into PacketPulse's logical data model**, not execution of an EVE-NG or Packet Tracer environment. A source file is parsed in a restricted import pipeline, mapped to logical nodes/links/device profiles, reviewed by an authorised author and saved as an unpublished draft.

Only Community Admin or a normal Admin whose active RMP-08 grant explicitly covers the relevant RMP-16 import action and target lab/asset scope may upload, import, map, correct, accept or discard an import. Other roles may not upload source packages into the authoring/import pipeline. Imported content remains a private draft until an authorised Admin completes the review and publication steps.

An imported lab must never automatically publish. Import success must not imply that every device, command, feature, scoring rule or protocol behaviour was preserved.

### 10.2 EVE-NG — candidate first importer

EVE-NG's official documentation describes an XML lab format, ZIP-based lab/folder export and import, and text-file startup-configuration import/export. The Professional Cookbook also documents configuration sets and per-node startup configurations. See the [EVE-NG feature list](https://www.eve-ng.net/index.php/features/) and [EVE-NG Professional Cookbook, version 7.4 (June 2026)](https://www.eve-ng.net/wp-content/uploads/2026/06/EVE-PE-BOOK-7.4-2026.pdf).

Recommended import scope, subject to parser validation:

- Accept a supported .unl lab file or an EVE-NG exported ZIP package.
- Parse supported topology metadata into candidate logical nodes, links, interface endpoints, labels and canvas positions where available.
- Read supported text startup configurations only as input to a controlled vendor-configuration parser.
- Map each recognised node to a PacketPulse device family and supported CLI profile.
- Convert recognised configuration lines into normalized logical state.
- Report unknown node templates, missing mappings, unsupported commands, unsupported feature dependencies and missing configuration.
- Let the author correct mappings and confirm the resulting topology/state before saving the draft.

Do **not** import, host or execute EVE QEMU/KVM images, vendor OS images, virtual appliances, Docker images, firmware, binaries, scripts or external device connections. Do not attempt to boot the original lab. EVE-NG's own workflow uses node images and resource settings for emulation; PacketPulse's conversion path intentionally does not.

A ZIP importer must defend against path traversal, archive bombs, excessive file counts/sizes, malformed input and malicious content. Inspect entries without executing them, enforce allowlists and reject executable or image payloads.

### 10.3 Cisco Packet Tracer — native import gated

Direct .pkt / .pka import is **not approved for the current baseline**. Cisco's Packet Tracer Offer Description, modified 10 September 2025, states that the offer and related documentation may be used to create, display or run simulations with .pkt, .pkz and .pka files in connection with Cisco Networking Academy or for other purposes approved by Cisco in writing; it excludes other uses, including courseware, without prior written approval. See [Cisco Packet Tracer Software — Offer Description, clause 4.1](https://www.cisco.com/c/dam/en_us/about/doing_business/legal/seula/cisco-packet-tracer-software.pdf).

Therefore:

- Do not build or deploy a native .pkt / .pka parser, converter or redistribution workflow until the Product Owner obtains appropriate written Cisco approval and legal review confirms the intended PacketPulse use.
- Do not assume that a user uploading a file proves the user has rights to convert, host, reproduce or publish its contents.
- Pending that clearance, an author may manually recreate a topology using material they are authorised to use, such as their own diagram/reference image and configuration text, or use a future vendor-neutral PacketPulse interchange format.
- Do not extract or reproduce Packet Tracer activity scoring/answer data as a workaround for this restriction.

### 10.4 Vendor-neutral interchange format

Recommend a documented PacketPulse JSON interchange schema for supported topology graphs, device profiles, interfaces, links, initial logical state, tasks and validation cases. It should be the preferred long-term import/export boundary because it describes PacketPulse's logical model directly and avoids coupling the product to third-party emulator internals.

The schema, versioning, validation rules and sample package remain OPEN for developer specification.

### 10.5 Import preview and conversion report

Before an import is accepted, show:

- Source type and file/version metadata.
- Recognised and unrecognised nodes and links.
- Proposed PacketPulse device/profile mappings.
- Configuration lines parsed, converted, rejected or requiring manual review.
- Unsupported features/commands and fidelity limitations.
- Required author corrections and rights/provenance declaration.

Keep the original source private and access-controlled where retention is permitted. Record its provenance, uploader, timestamp, source hash and conversion result. Imported material must follow RMP-08 content governance and RMP-10 retention/deletion controls.

## 11. Member lab experience, results and evidence

### 11.1 Access and run flow

Before creating a run, enforce server-side checks for account status, lab publication state, prerequisites, applicable RMP-15 enrolment/path rules and any approved service entitlement.

A Member should be able to review the topology and instructions, interact through supported GUI/CLI controls, submit tasks for validation, save checkpoints where supported, review outcomes and end/restart a run according to policy.

The interface must show truthful states. Do not show a command as accepted, a checkpoint as saved or a task as validated until the server confirms it.

### 11.2 Result model

Keep distinct records for:

- Task opened/attempted.
- Checkpoint saved.
- Task result validated.
- Practical exercise completed.
- Lab run completed.
- Skill verified under a separate approved RMP-17 process.

Each validation case has one of three roles:

- **Mandatory:** required for task/lab completion.
- **Advisory:** reported to the Member but does not block completion.
- **Conditional:** evaluated only when its declared applicability condition is met; otherwise marked Not Applicable.

Show mandatory progress transparently, such as passed/required checks. Do not introduce hidden weighting, an unapproved composite score or a public leaderboard through RMP-16. Error or inconclusive validation must not be presented as a Member failure. Every attempt is separate and tied to the exact lab/topology/test-case version.

### 11.3 Evidence and RMP-11 events

Persist evidence with Member, lab/version, attempt, task/case, server timestamp, outcome, validation source and evidence reference as applicable. Enforce idempotency so replayed or client-generated events cannot inflate analytics.

Only the owner-approved RMP-11 qualifying events count: saved lab checkpoint, validated task result and completed practical exercise. Launches, reconnects, ordinary autosaves and reopening an existing task do not count.

A lab result is not a verified skill, assessment grade or employment credential.

## 12. Access, privacy and security

- Enforce authoring grants, Member run access and record-level privacy server-side on every relevant route/API.
- Deny all shared lab authoring/import mutations to Members, HR, Mentors / Instructors and Volunteers. For normal Admins, enforce each RMP-16 action and target scope from the active RMP-08 grant; Community Admin retains global authority.
- Keep Member CLI/GUI mutations confined to the Member's own attempt/session state; never persist them into a shared published lab definition or another user's records.
- Members may view their own lab history and evidence only. Changing an ID or URL must not expose another Member's run or evidence.
- Mentor / Instructor access is limited to assigned learners/sessions and only the lab records required by that assignment, where explicitly granted.
- HR visibility is not automatic. It follows approved candidate visibility, Member consent, purpose and the relevant HR scope.
- Admin access to drafts, imported source files, validation definitions and Member evidence requires the relevant explicit grant.
- Do not store real production credentials, customer data or unauthorised employer/client information in labs.
- Restrict uploads by file type, size, count and content validation. Sanitize visual assets; never render active content or execute uploaded files.
- Separate public/Member-visible published assets from drafts, private import sources and rights evidence.
- Log sensitive authoring, publication, import, access and administrative actions.
- Apply RMP-10 export/deletion/retention requirements. Authentication secrets remain non-exportable.

## 13. Session, checkpoint and reset lifecycle

The lab has a logical session/state lifecycle, not an environment-provisioning lifecycle.

Recommended concepts:

- A temporary session records the current interaction and logical state for a defined period.
- A resumable attempt may restore only a server-confirmed checkpoint and the associated lab version.
- Inactivity may expire a session; expiry must not silently erase evidence that the retention policy requires.
- Reset/restart must explain which current logical state and unsaved work will be discarded before confirmation.
- Checkpoints and validated task evidence are stored separately from transient session state.

Exact session TTL, checkpoint frequency, resume rules, reset semantics, attempt limits, retention and deletion behaviour remain OPEN pending product decisions and developer review. Do not apply VM suspend/restore, device boot, image cleanup or per-device compute-reclamation concepts.

## 14. Recommended acceptance criteria

1. A Pending Member cannot start a protected lab through either the UI or a direct API request.
2. A published lab shows accurate learning outcomes, prerequisites, supported profile/features and version.
3. Every topology node and link is a logical object; no device VM, container, hypervisor or vendor OS image is started.
4. CLI commands are allowlisted and map only to declared logical state operations.
5. Unsupported, malformed or failed commands return safe feedback and do not partially mutate state.
6. GUI, CLI, logical behaviour checks and validators read the same normalized state.
7. Identical supported inputs against unchanged state produce deterministic results.
8. Positive, negative, boundary and dependency-recalculation tests pass for each published validation case.
9. Mandatory/advisory/conditional checks are represented and reported correctly.
10. Historical attempts preserve the exact lab, topology and test-case versions used.
11. Checkpoints and validated results are persisted with server-side timestamps and evidence references where required.
12. Duplicate/replayed/client-generated events cannot inflate RMP-11 analytics.
13. Members cannot read another Member's private lab history or evidence.
14. An Admin cannot exceed or alter their active RMP-08 grant; delegated actions do not depend on per-action CA approval.
15. Imported files are staged as drafts, safely parsed, rights/provenance recorded and unsupported content reported; no imported binaries or device images execute.
16. EVE-NG import is tested against representative .unl, exported ZIP and text configuration samples before being declared supported.
17. Packet Tracer native import remains disabled unless written Cisco approval and legal review are recorded.
18. Session, upload, topology, command and validation limits are enforced and load-tested against agreed targets.
19. Lab completion is never presented as verified skill unless a separate approved RMP-17 criterion is met.
20. Only Community Admin or a normal Admin with the exact active RMP-08 grant can import or mutate shared lab definitions, topology, profiles, CLI catalogues, validation, assets or publication state; direct API attempts by all other roles are denied.
21. Member CLI/GUI actions can change only that Member's own attempt/session state and cannot modify shared content or another Member's records.
22. Every accepted authoring/import mutation records actor, action, target/version, scope, timestamp and outcome.

## 15. Decision and status register

| Item | Status | Requirement boundary |
|---|---|---|
| D1 — Logical-only practice environment | CONFIRMED | No per-device VM/container, hypervisor, real OS image, genuine vendor runtime or real packet exchange |
| D2 — Session/state lifecycle | RECOMMENDED; detailed policy OPEN | Logical sessions/checkpoints only; exact TTL, resume, reset and retention rules remain open |
| D3 — IT lab taxonomy | CONFIRMED | Seven vendor-neutral families aligned with RMP-07; one primary category plus multiple tags |
| D4 — Lab content model | CONFIRMED direction | Topology assets/graph, device context, CLI tasks and predefined validation; exact schema remains for developer specification |
| D5 — Logical architecture modules | RECOMMENDED | Topology presentation, CLI/profile handling, logical state, validation, evidence/results |
| D6 — Reusable CLI validation cases | CONFIRMED direction | Profile applicability, prerequisites, variants, expected result, severity, version and sandbox testing |
| D7 — Logical evaluation engine | RECOMMENDED | Normalized state and deterministic logical rules; no vendor OS runtime or external device adapter |
| D8 — Vendor/profile registry | RECOMMENDED | CLI dialect, supported command/feature subset and compatibility metadata; no OS image registry |
| D9 — Results and evidence separation | CONFIRMED direction | Separate attempts, checks, checkpoints, practical completion and verified-skill status; no hidden lab score |
| D10 — Resource management | CONFIRMED scope boundary; limits OPEN | Application-level quotas and limits only; no per-device CPU/RAM allocation |
| D11 — Device/feature support matrix | CONFIRMED direction; exact matrix RECOMMENDED | Phased logical device-family and feature rollout, with exact compatibility subject to review |
| D12 — P1 CLI catalogue | CONFIRMED direction; command details RECOMMENDED | Four candidate CLI-style profiles; allowlisted parser and safe state mutation |
| D13 — Protocol/traffic-behaviour model | CONFIRMED direction; detailed rules RECOMMENDED | Logical, deterministic L2/L3 and service behaviour; no real packet simulation |
| D14 — Lab Authoring Studio workflow | CONFIRMED direction; detailed screens/schema RECOMMENDED | Author, build topology, configure, define tasks/checks, sandbox test, review and publish under RMP-08 |
| D15 — External lab import/conversion | RECOMMENDED; legal/developer review OPEN | EVE-NG logical conversion candidate; Packet Tracer native import gated by written Cisco approval; prefer neutral interchange schema |
| D16 — Lab authoring/import permission boundary | CONFIRMED | Shared lab import, creation, editing, configuration, testing, approval and publication are Admin-only: Community Admin globally, normal Admins only within explicit active RMP-08 grants; Member activity is limited to own attempt/session state |

## 16. Open decisions and developer assessment

**Product decisions still OPEN:**

- Exact initial P1 vendor/device/feature commitment and any feature deferrals.
- Exact session TTL, checkpoint, resume, reset and attempt-limit policy.
- Evidence formats, manual-review scenarios and support/incident ownership.
- Service entitlement and paid-access dependency on RMP-20/RMP-12.
- Whether PacketPulse will seek written Cisco approval for Packet Tracer native import.
- Exact topology and interchange schema, asset policy and import-source retention period.

**Developer review required:**

- Logical graph, normalized state and schema design.
- CLI parser implementation, supported syntax, deterministic state transitions and safe failure behaviour.
- Protocol-rule feasibility, dependency recalculation and test strategy.
- Vendor-profile compatibility and command/feature coverage.
- Topology builder, authoring workflow and versioning model.
- EVE-NG .unl/ZIP/config conversion feasibility, parser coverage and secure archive handling.
- PacketPulse-neutral import/export schema design.
- Numerical quotas, concurrency, latency, storage and performance targets.
- Threat model, file-upload security, authorization and privacy tests.

Developers should return a written feasibility/security assessment, proposed limits, supported-source test results, known fidelity gaps and implementation estimates. Technical feasibility does not itself approve a change in product scope, external integration or vendor licensing.

## 17. Change control and source references

Owner-confirmed requirements and approved directions are distinguished from recommendations and developer-review items in the decision register. Do not treat this specification as evidence of implementation. Do not mark RMP-16 resolved while material product decisions or required technical/security reviews remain open.

Relevant project sources:

- [Role × Module × Permission Matrix — RMP-06/RMP-08 delegation and content authority](../governance/role-module-permission-matrix.md)
- [Product Guide — RMP-06/RMP-08/RMP-11 product rules](../docs/product.md)
- [Users, Screens & Page Flows — access and member workflows](../docs/user-flows.md)
- [RMP-15 — Learning & Course Management](rmp-15-learning-course-management.md)
- [RMP-17 — Assessments, Skill Verification & Certificates](rmp-17-assessments-skill-verification-certificates.md)

External format/licensing references reviewed 17 December 2026:

- [EVE-NG official feature list](https://www.eve-ng.net/index.php/features/) — describes the XML lab format, topology designer and import/export capabilities.
- [EVE-NG Professional Cookbook, version 7.4 (June 2026)](https://www.eve-ng.net/wp-content/uploads/2026/06/EVE-PE-BOOK-7.4-2026.pdf) — documents ZIP lab import/export and text startup-configuration import/export.
- [Cisco Packet Tracer Software — Offer Description](https://www.cisco.com/c/dam/en_us/about/doing_business/legal/seula/cisco-packet-tracer-software.pdf) — clause 4.1 contains the limited-use terms relevant to .pkt, .pkz and .pka files.
