# RMP-16 — Practical Labs & Lab Management

**Status:** PARTIALLY RESOLVED — logical-lab boundaries, 23–24 December 2026 practice/session/evidence/import policies, and the initial production-release device/profile/P1/P2 scope were confirmed by the Product Owner on 27 December 2026; exact CLI/parser/protocol compatibility, technical schemas, importer first-release decision, NTP/wireless decisions, retention/resource/support mapping, implementation and independent validation remain open  
**Priority:** Critical (recommended)  
**Owner:** Product Owner  
**Reviewed:** 27 December 2026  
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

### 5.2 Initial device/profile scope — CONFIRMED 27 December 2026



The following bounded simulated profile families and logical service objects are approved for the same full production release. They are product profiles, not real OS runtimes or vendor appliances.



| Profile | Confirmed logical purpose | Explicit boundary |

|---|---|---|

| Cisco IOS/IOS-XE-style logical router | IPv4 interfaces, connected/static/default routes, approved OSPF subset and logical diagnostics | Not an authentic IOS/IOS-XE runtime or full release compatibility |

| Cisco IOS/IOS-XE-style logical Layer 2/Layer 3 switch | VLAN/access/trunk, SVI, MAC learning, inter-VLAN routing and approved switching subset | No physical switch or hardware behaviour |

| FortiOS-style logical firewall | Interfaces/zones, address objects, ordered policy, basic stateful flow and source NAT/PAT | No FortiGate OS, firmware, appliance, real crypto or vendor API |

| Linux networking endpoint | Allowlisted interface, IPv4, route, neighbour, DNS and simulated diagnostics | No real host shell/process, package/service administration or arbitrary scripts |

| Windows PowerShell networking endpoint | Allowlisted network configuration/inspection and simulated diagnostics | No real PowerShell process, host OS or arbitrary script execution |

| Logical DHCP/DNS service objects | Controlled DHCP scopes/leases/options and DNS records/resolution | Internal logical services only; no live server or public DNS lookup |



Additional vendor profiles (Junos, EOS, PAN-OS, AOS-CX, VRP, Gaia, NX-OS and others) are outside the initial supported matrix. Future inclusion requires a separate Product Owner scope decision and a defined compatibility/evidence contract.



### 5.3 Initial feature coverage — CONFIRMED 27 December 2026



**Required P1 foundation in the first production release:**



- Logical topology, nodes, interfaces and links.

- IPv4 addressing/subnets, interface state, connected routes and gateway checks.

- VLAN access/trunk, VLAN membership, SVI and inter-VLAN routing.

- MAC learning, logical ARP and deterministic failure states.

- Static/default routing and longest-prefix matching.

- Single-area OSPF Area 0 bounded logical behaviour.

- Standard/extended ACL subset and basic firewall zone/policy rules.

- Basic stateful logical flow handling and source NAT/PAT.

- Basic same-broadcast-domain DHCP pools, exclusions, leases and options; controlled DNS records/resolution.

- Logical ping and traceroute derived from configured path, security policy and return path.

- Consistent normalized state across topology GUI, simulated CLI, logical evaluation and validation.



**Six bounded P2 capabilities also included in the same first production release:**



| Capability | Confirmed minimum logical behaviour |

|---|---|

| Basic STP/RSTP | Deterministic root/port forwarding-blocking state sufficient for supported loop-prevention scenarios; no full vendor convergence claim |

| EtherChannel/LACP | Logical member links and aggregation state with deterministic validation/failure |

| Multi-area OSPF | Bounded area membership, ABR boundaries and deterministic route behaviour |

| Basic eBGP | Controlled peer state and prefix exchange; no advanced policy/scale/convergence claim |

| Basic IPsec site-to-site | Logical peer/selector/tunnel state and route impact; no cryptographic execution or real tunnel |

| Provider-neutral VPC/VNet | Logical network/subnet/route-table/security-group or NSG-style constructs and validated logical peering/gateway links; no cloud account/API/deployment |



These P2 capabilities are not optional post-release deferrals. Claude must define bounded behaviours, profile/feature compatibility, dependencies, deterministic outcomes and test cases. If an approved item is infeasible or unsafe, Claude returns a documented alternative and impact for Product Owner disposition; do not silently remove, downgrade or claim support.



**Outside the initial supported matrix:** SD-WAN path selection, advanced BGP, MPLS, EVPN/VXLAN, advanced IDS/IPS/deep inspection, advanced wireless, specialist appliances/load balancers and additional vendor profiles. These may be proposed later through separate Product Owner scope approval; this boundary does not cancel future product evolution.



**Still OPEN for separate Product Owner decision:** basic NTP service logic; basic wireless SSID/VLAN mapping; and whether EVE-NG conversion-only import is itself a first-release requirement or whether manual/PacketPulse-neutral authoring is sufficient. Native Cisco Packet Tracer import remains disabled.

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

**Product direction: CONFIRMED — conversion-only import; no source emulator execution.** The objective is to reuse supported topology and configuration information by translating it into PacketPulse's logical model. Exact source formats, parser coverage, supported versions, rights checks and production implementation remain subject to legal/security and developer review.

### 10.1 Import principle — CONFIRMED

External lab import is a **conversion into PacketPulse's logical data model**, not execution of an EVE-NG, Packet Tracer or other source environment. PacketPulse may parse supported topology metadata and supported text configuration, map the understood parts to logical nodes/links/device profiles and normalized state, and create an unpublished draft after explicit Admin acceptance. PacketPulse must not install, host, boot or operate the source emulator, virtual appliances, vendor OS images or external lab infrastructure.

Only Community Admin or a normal Admin whose active RMP-08 grant explicitly covers the relevant RMP-16 import action and target lab/asset scope may upload, import, map, correct, accept or discard an import. Other roles may not upload source packages into the authoring/import pipeline. Imported content remains a private draft until an authorised Admin completes the review and publication steps.

An imported lab must never automatically publish. Import success must not imply that every device, command, feature, scoring rule or protocol behaviour was preserved.

### 10.2 EVE-NG — candidate first importer

EVE-NG's official feature list identifies an XML lab-file format and import/export capabilities. The current official Professional Cookbook is version 7.10 (October 2026); it documents EVE lab export/import as ZIP and separately documents configuration-set ZIPs and single-node startup configurations as `.txt` files. EVE-NG's release-notes page lists Professional platform release 7.4.0-2 dated 1 November 2026; cookbook version 7.10 and platform release 7.4.0-2 are separate version identifiers. See the [EVE-NG feature list](https://www.eve-ng.net/index.php/features/), [Professional Cookbook 7.10 (October 2026)](https://lv.eve-ng.net/files/CookBook.pdf), and [EVE-NG Professional release notes](https://www.eve-ng.net/index.php/documentation/release-notes/).

Recommended import scope, subject to parser validation:

- **P1 topology input:** accept one EVE-NG exported lab `.zip` package. Inspect only supported XML lab-definition files (commonly `.unl`) and verified topology metadata inside that archive. EVE-NG documents that the exported lab is saved as ZIP and that the ZIP is the importable lab package. Do not accept a standalone `.unl` file in P1 until separately validated against representative exports.
- **Optional P1 configuration input:** an authorised Admin may attach supported plain-text startup configuration `.txt` files separately to the same conversion job and map each file to a node. Do not assume these files are embedded in the lab ZIP. Do not accept a separate EVE configuration-set ZIP in P1; it remains a future input candidate until independently tested.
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

Keep the uploaded package in a restricted, encrypted quarantine only for the conversion job and configured expiry period; it is not part of the published lab. By default, delete the raw package and raw configuration text after conversion or expiry. Retain the source hash, uploader, timestamp, source/package metadata, parser version, mapping decisions and conversion report. Never retain or log unredacted credential values as part of the import report. Any longer source-file retention requires an explicit, reviewed retention policy under RMP-10. Imported material must follow RMP-08 content governance and RMP-10 retention/deletion controls.

### 10.6 EVE-NG importer — detailed technical requirements

**Status: RECOMMENDED; PENDING DEVELOPER REVIEW.** This section defines a conversion workflow, not a connection to an EVE-NG server or a promise of compatibility with every EVE-NG release.

#### 10.6.1 Supported input boundary for P1

- Accept one EVE-NG exported **ZIP package** per import job. The author uploads the exported ZIP as-is; they are not asked to unzip it first.
- Inspect the lab ZIP for supported EVE XML lab-definition files (commonly `.unl`) and metadata entries verified by the supported sample set. Treat separately attached startup-config `.txt` files as optional companion inputs to the import job; do not assume they exist inside the lab ZIP.
- The official EVE-NG Professional Cookbook 7.10 documents lab export and import as ZIP and separately documents startup-configuration import from `.txt`. Its configuration-set ZIP is a distinct workflow and is excluded from P1. The exact lab ZIP layout, XML field structure, file relationships and supported topology metadata must still be verified against representative real exports before compatibility is declared.
- Do not accept a standalone `.unl` file in P1. Consider it only after separate sample-based compatibility tests.
- Do not connect to an EVE-NG instance, invoke an EVE-NG API, launch a console, or request credentials to an EVE server. This is offline file conversion only.
- Do not support nested archives, config-set ZIPs inside the main ZIP, arbitrary scripts, vendor appliance images, virtual disks, firmware, ISO files, Docker images, executables, certificates/private-key bundles or other binary runtime assets in P1. Unsupported entries must be reported; suspicious or prohibited payloads must cause the package to be rejected.
- Do not import EVE custom topology pictures or vendor logo files automatically in P1. Use PacketPulse's approved visual-asset library; unresolved visual references fall back to a neutral PacketPulse device icon after Admin review.

The P1 importer must not claim full EVE-NG format compatibility. Maintain explicit tested parser versions/package variants. Unknown, malformed or untested schema variants fail safely with a clear report; do not guess at fields or silently generate a potentially incorrect topology.

#### 10.6.2 Admin-only permission checks and import job lifecycle

Only Community Admin or a normal Admin with an active RMP-08 grant that explicitly includes the relevant RMP-16 import and target lab/asset scope may upload or process an EVE-NG package.

Recommended action names for the RMP-08 grant catalogue (names are proposed implementation identifiers, not additional roles):

- `rmp16.import.eve_zip` — upload and start an EVE-NG ZIP import.
- `rmp16.import.review` — inspect the import report, resolve node/config mappings and accept or reject conversion.
- `rmp16.lab.create` — create a new lab draft from the conversion.
- `rmp16.lab.update` — create/update a draft version of an existing lab within the granted record scope.
- `rmp16.lab.test` — run the authoring sandbox and validation tests.
- `rmp16.lab.publish` — publish a reviewed lab version.
- `rmp16.lab.archive` — archive or withdraw a lab within the applicable scope.

Community Admin has global authority. A normal Admin needs each relevant action and the relevant lab/asset scope explicitly granted. A grant for generic content editing, a different content type or another lab does not imply EVE import permission. Only Community Admin can create, change or revoke these grants. An Admin with an existing grant acts independently within it; do not add an unapproved per-import CA approval gate.

Server-side authorization must run before upload, before parsing, when accepting mappings, when creating/updating a draft, when testing and when publishing. Revoked or expired grants stop subsequent actions. A client-side hidden button is not an access control.

Recommended job states:

1. `RECEIVED` — authorised upload received and hashed.
2. `INSPECTING` — archive and file safety checks are running.
3. `MAPPING_REQUIRED` — source elements require Admin mapping or confirmation.
4. `READY_FOR_REVIEW` — conversion preview and warnings are available.
5. `DRAFT_CREATED` — Admin explicitly accepted conversion and a new PacketPulse draft/version was created.
6. `REJECTED` or `FAILED` — input was rejected or processing failed; no partial lab draft is published.

Import never auto-publishes. It must not overwrite a published lab or silently merge into an existing draft. An Admin may choose to create a new lab draft or create a new draft version of a specific existing lab, but the target and scope must be explicitly confirmed before writing.

#### 10.6.3 Secure ZIP and XML processing

- Stream the uploaded ZIP to a restricted quarantine area while calculating a cryptographic source hash. Do not extract it to a public or web-served folder.
- Validate the archive directory and every entry before processing. Reject absolute paths, path traversal, duplicate/conflicting paths, symbolic links, encrypted entries, nested archives, malformed ZIP structures and prohibited executable/runtime payloads.
- Enforce developer-defined maximum compressed size, total expanded size, compression ratio, number of entries, per-entry size, XML depth/element count, text/config size, node/link count and processing time. Exact numeric limits remain OPEN pending developer benchmarking.
- Parse XML with external entities and DTD processing disabled. No external network resolution, XInclude, stylesheets, script execution or filesystem references are permitted. Apply bounded parser depth, size and time limits.
- Treat every filename, XML attribute, label, node name, link name, comment and configuration line as untrusted data. Escape it for display and reject malformed encoding or control characters that are outside the supported format.
- Do not execute, boot, mount, inspect with vendor tools or otherwise run any file from the package.
- If a package contains a prohibited VM image, executable, firmware or other runtime payload, reject the package rather than retaining the payload and continuing as if the input were clean. The report may identify the rejected file name/type, but must not expose file contents.

#### 10.6.4 Topology conversion and mapping

The conversion pipeline should use staged, versioned adapters:

1. **Package inventory:** identify supported lab-definition files, text configuration files and unsupported/unknown entries.
2. **Lab-definition parse:** parse only schema fields verified by the supported EVE sample set. Extract candidate lab name/description, logical node records, network objects, links, interface endpoints, labels and canvas positions only where the source schema actually provides them.
3. **Node mapping:** map source node template/type identifiers to PacketPulse device families and supported CLI profiles through a versioned mapping registry. Exact matches may be suggested automatically, but the Admin must confirm the resulting mapping. Unrecognised templates remain unresolved; never map them to a guessed vendor/device.
4. **Interface/link mapping:** resolve source interface identifiers to PacketPulse interface definitions and logical link endpoints. If source port numbering or interface types cannot be mapped confidently to the selected profile, require correction. Do not create a link with a guessed endpoint.
5. **Network-object mapping:** convert a source network/cloud/bridge object only when an explicit PacketPulse logical network-object mapping exists. It becomes an internal logical segment, never an external network connection, NAT gateway to the public Internet or bridge to real hardware. Unknown network-object types remain unresolved.
6. **Layout mapping:** preserve node coordinates, labels and supported text annotations when they are understood and validated. Unsupported shapes, custom pictures, overlays and visual assets are listed in the report and are not silently recreated.
7. **Candidate topology preview:** render the proposed PacketPulse logical graph and show all unresolved, dropped or changed elements before acceptance.

The imported node/template identity is metadata for mapping; it does not cause an EVE appliance, OS image, boot image, CPU/RAM setting or virtual hardware configuration to be imported.

#### 10.6.5 Startup-configuration conversion

- Accept only Admin-selected plain-text startup-configuration `.txt` files attached as optional companion inputs to the authorised import job. P1 does not parse a separate configuration-set ZIP. Validate file encoding, size and line count before parsing.
- Show candidate configuration-to-node matches using verified EVE metadata or exact filename/node-name matches. Similar names or partial matches may be suggested but must never be silently assigned. The Admin confirms every mapping.
- Parse each configuration using the same allowlisted, vendor-style command/configuration parser and normalized state operations defined in RMP-16/D12. Do not create a separate command interpreter for imports.
- Parse only supported configuration commands and supported features for the selected PacketPulse device profile. Convert recognised commands into candidate normalized logical state.
- Report unsupported, ambiguous, malformed, contradictory or order-dependent lines for Admin review. Do not silently discard such lines or claim a complete import.
- Configuration lines must never be executed in a shell, PowerShell process, vendor runtime, EVE device or external network.
- Detect and redact credential-bearing or sensitive configuration, including passwords/hashes, enable secrets, local-user secrets, SNMP communities, shared/pre-shared keys, private keys, certificates, API tokens and AAA/RADIUS/TACACS secrets. These values must not enter logical state, Member-visible output, ordinary logs or conversion reports. The report may state that a secret-bearing line was excluded, without showing the value.
- If redaction or parsing cannot safely distinguish a secret from usable configuration, exclude the line and require Admin review rather than risking disclosure.
- Imported configs may establish initial logical state only. They do not establish that the source vendor OS version or complete runtime behaviour is supported by PacketPulse.

#### 10.6.6 Conversion report and explicit acceptance

Before creating the PacketPulse draft, show an Admin-only report containing:

- Source package hash, detected package type/version markers and parser-adapter version.
- Supported lab-definition files and text configuration files found.
- Recognised, unresolved and rejected nodes, network objects, interfaces and links.
- Candidate PacketPulse device/profile mappings and every Admin-confirmed correction.
- Count of configuration commands converted, excluded as secrets, unsupported, ambiguous or requiring manual review.
- Unsupported source features, assets, custom shapes and fidelity limitations.
- Security checks and rejected package entries.
- Rights/provenance declaration and the identity of the authorised uploader/reviewer.
- The intended target: create a new draft or create a new draft version of a named existing lab.

The Admin must explicitly accept the conversion before PacketPulse creates the draft. The created draft must display an import-origin marker and retain the conversion report, mappings, source hash, parser version and audit reference. It must remain unpublished until the separately authorised test/review/publication steps are completed.

#### 10.6.7 Low-resource execution model

The importer performs bounded file parsing and graph/configuration conversion only:

- No EVE-NG server or EVE management VM is installed or started by PacketPulse.
- No device VM, container, emulator, hypervisor, guest OS or appliance image is launched.
- No device-specific CPU/RAM allocation exists.
- Do not run virtual boot, device startup, packet capture, terminal console, traffic generation or external connectivity.
- Process the ZIP and configuration text with streaming/bounded parsers and a bounded import-job queue. Avoid expanding an entire package into persistent storage.
- Enforce limits on upload size, expanded archive size, file count, parser depth, number of nodes/links, configuration lines, mapped commands, validation work and job duration.
- Exact limits, concurrency and acceptable processing time are OPEN pending developer benchmarks. The developer must measure import CPU, memory, temporary storage and processing time using representative small, medium and near-limit packages.

#### 10.6.8 Import audit, retention and idempotency

Record the acting Admin, active grant/scope, import time, source hash, source type/version marker, parser version, conversion report, mapping decisions, target draft/version and job outcome. Do not store raw credentials or secret-bearing configuration values in audit logs.

A repeated upload of the same source hash must be detected and shown to the Admin. Do not silently create duplicate published labs. The Admin may explicitly start a new conversion when duplication is intentional; each attempt has its own audit record.

The raw source package remains in restricted quarantine only for the conversion job and configured expiry period. Delete the raw package and raw configuration text after completion or expiry by default; retain only the source hash, safe metadata, mapping record and redacted conversion report under the approved retention policy. Exact quarantine TTL and any exceptional source-retention policy remain OPEN under RMP-10.

#### 10.6.9 Developer test requirements

Before declaring EVE-NG import supported, test representative exported ZIPs from the EVE-NG versions proposed for support, including:

- A minimal lab with two nodes and one link.
- Multiple nodes, multiple interfaces and several links.
- Several network-object types, including an unsupported object.
- Nodes with and without startup configurations.
- Multiple vendor-style configuration samples and unsupported command lines.
- Duplicate/ambiguous node names or configuration filenames.
- Unknown node templates, missing interface mappings and missing links.
- Unsupported node properties, custom topology pictures and visual overlays.
- Malformed ZIP/XML, invalid encoding and truncated files.
- ZIP path traversal, duplicate paths, symlink, encrypted archive, high expansion ratio and oversized entries.
- XML DTD/external-entity attempts, deep nesting and oversized text.
- Credential-bearing configuration and private-key material.
- Duplicate source hash and interrupted/failed conversion.
- Grant revocation during import and attempts by non-authorised roles to upload, inspect, accept or publish.

A failed, unsupported or interrupted conversion must not leave a partial published lab. Re-running the same valid input against the same parser version and mapping registry should produce the same candidate topology and normalized initial state.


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

**CONFIRMED Product Owner policy — 24 December 2026:**

- Each authenticated lab session follows the revised RMP-09 policy: **no inactivity-based expiry**; expire after the **48-hour absolute lifetime**. Enforce the absolute lifetime server-side. User activity does not extend it. At 10 minutes before expiry, show the RMP-09 session warning with an accurate countdown and a contextual **Save checkpoint** action when available; saving or dismissing does not extend the session.
- Session expiry ends the authenticated interaction session; it does **not** delete the lab attempt, historical runs, saved checkpoints, submitted evidence or recorded results. After re-authentication and fresh access checks, the Member may resume from the latest server-confirmed checkpoint against the same lab version.
- A checkpoint becomes durable only after the Member explicitly saves it and the server confirms persistence. Show a truthful saved/not-saved state and last confirmed checkpoint. Any autosaved working state, if implemented, is not a durable checkpoint and does not by itself qualify as an RMP-11 event.
- Work/configuration changes after the last confirmed checkpoint are not guaranteed to survive interruption, session expiry or reset. The interface must distinguish unsaved changes from saved checkpoints; do not imply recovery that the server cannot provide.
- Reset offers two clear choices: **Reset to the lab's initial state** or **Restore from a saved checkpoint**. Before either action, explain the state/unsaved changes that will be replaced and require explicit confirmation. A restore does not rewrite the original checkpoint or prior evidence.
- Reset/restart changes only the Member's current practice state. It never deletes prior attempts, checkpoints, submitted evidence or recorded results. A subsequent run remains separately traceable.
- Members may repeat practice without an arbitrary product-level attempt cap. Technical abuse, concurrency and resource controls may be applied only when evidence-based and proportionate; disclose them where they affect a Member. Such controls must not erase attempt history or saved evidence.

Checkpoint frequency, internal persistence strategy, autosave implementation, storage schema and operational retention mechanics remain Claude-owned technical design, constrained by the confirmed policy above and RMP-10. Do not apply VM suspend/restore, device boot, image cleanup or per-device compute-reclamation concepts.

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
17. Native Cisco Packet Tracer import remains disabled; no parser/converter is implemented unless written Cisco approval, legal clearance and a separate Product Owner approval are recorded.
18. Session, upload, topology, command and validation limits are enforced and load-tested against agreed targets.
19. Lab completion is never presented as verified skill unless a separate approved RMP-17 criterion is met.
20. Only Community Admin or a normal Admin with the exact active RMP-08 grant can import or mutate shared lab definitions, topology, profiles, CLI catalogues, validation, assets or publication state; direct API attempts by all other roles are denied.
21. Member CLI/GUI actions can change only that Member's own attempt/session state and cannot modify shared content or another Member's records.
22. Every accepted authoring/import mutation records actor, action, target/version, scope, timestamp and outcome.
23. P1 EVE-NG import accepts only a supported EVE exported ZIP package; raw .unl and nested archives are not accepted in P1.
24. The importer processes only verified XML lab-definition data and supported plain-text startup configurations; unknown schemas, nodes, interfaces and links are reported for correction or rejected without guessing.
25. No VM/appliance image, firmware, executable, container, guest OS, external connection or real network activity is imported or run.
26. Credential-bearing configuration is excluded and redacted before persistence, display or logging; raw credentials never enter normalized lab state or Member-facing output.
27. ZIP/XML safety limits, parser resource bounds, source quarantine expiry, duplicate detection and non-authorised role denial are tested.
28. An import creates only a private draft after explicit Admin acceptance; it cannot overwrite a published lab or auto-publish.
29. Representative source packages, supported EVE version markers, positive/negative cases and low-resource measurements pass developer acceptance tests before the importer is described as supported.
30. Lab authenticated sessions have no inactivity-based expiry and expire server-side after the 48-hour absolute lifetime; user activity does not extend it.
31. Session expiry does not delete a lab attempt, saved checkpoint, submitted evidence or historical result; after re-authentication and fresh access checks, a Member can resume from the latest server-confirmed checkpoint for the same lab version.
32. Only an explicitly saved and server-confirmed checkpoint is represented as durable. Any autosaved working state is not presented as a durable checkpoint or an RMP-11 qualifying event.
33. Reset clearly offers initial state or saved-checkpoint restore, explains what will be replaced, requires confirmation and preserves all prior attempts/checkpoints/evidence/results.
34. Repeated practice has no arbitrary product-level attempt cap; any technical abuse/resource control is evidence-based, proportionate, disclosed where it affects Members and does not erase history.
35. The initial Member lab task flow does not accept arbitrary file attachments. Where a task requires an explanation, use structured text input; any future attachment capability requires separate scope and security/retention approval.
36. Objective tasks use deterministic automated validation as the normal path. Disputed, exceptional and non-deterministic cases may enter explicitly scoped human review; technical/inconclusive validator failures are not represented as Member task failures.
37. Native Cisco Packet Tracer .pkt/.pka import remains disabled; no parser/converter is implemented and PacketPulse is not committed to pursue Cisco approval under the current baseline.
38. The RMP-09 ten-minute absolute-session-expiry warning is displayed once per authenticated lab session using server expiry time; it offers the existing explicit checkpoint save action where available, does not create duplicate warnings across tabs, and does not extend the 48-hour lifetime.
39. If the tab resumes from background/offline, the lab reconciles with the server and shows only the actual remaining time; at expiry, the session is invalidated and the Member must reauthenticate. Saved checkpoints/evidence remain available after fresh access checks; unsaved logical changes are not represented as saved.

## 15. Decision and status register

| Item | Status | Requirement boundary |
|---|---|---|
| D1 — Logical-only practice environment | CONFIRMED | No per-device VM/container, hypervisor, real OS image, genuine vendor runtime or real packet exchange |
| D2 — Session/state lifecycle | CONFIRMED Product Owner policy (24 Dec 2026); implementation OPEN | no inactivity-based expiry / 48-hour absolute authenticated-session lifetime aligned with revised RMP-09; explicit server-confirmed checkpoints; resume only from saved checkpoint; reset to initial state or restore checkpoint after confirmation; preserve all history/evidence; no arbitrary attempt cap |
| D3 — IT lab taxonomy | CONFIRMED | Seven vendor-neutral families aligned with RMP-07; one primary category plus multiple tags |
| D4 — Lab content model | CONFIRMED direction | Topology assets/graph, device context, CLI tasks and predefined validation; exact schema remains for developer specification |
| D5 — Logical architecture modules | RECOMMENDED | Topology presentation, CLI/profile handling, logical state, validation, evidence/results |
| D6 — Reusable CLI validation cases | CONFIRMED direction | Profile applicability, prerequisites, variants, expected result, severity, version and sandbox testing |
| D7 — Logical evaluation engine | RECOMMENDED | Normalized state and deterministic logical rules; no vendor OS runtime or external device adapter |
| D8 — Vendor/profile registry | RECOMMENDED | CLI dialect, supported command/feature subset and compatibility metadata; no OS image registry |
| D9 — Results and evidence separation | CONFIRMED direction | Separate attempts, checks, checkpoints, practical completion and verified-skill status; no hidden lab score |
| D10 — Resource management | CONFIRMED scope boundary; limits OPEN | Application-level quotas and limits only; no per-device CPU/RAM allocation |
| D11 — Device/feature support matrix | CONFIRMED Product Owner scope (27 Dec 2026); technical compatibility OPEN | Four initial simulated profile families; logical DHCP/DNS service objects; P1 foundation and six bounded P2 capabilities are in the same full production release. Additional vendors and specialist P3 capabilities are outside the initial supported matrix; future additions require separate scope approval. |
| D12 — CLI profile families | CONFIRMED Product Owner scope (27 Dec 2026); command grammar/parser OPEN for Claude design | IOS/IOS-XE-style router and L2/L3 switch; FortiOS-style logical firewall; Linux networking endpoint; Windows PowerShell networking endpoint. All are bounded simulated profiles, not real runtimes. |
| D13 — Protocol/traffic-behaviour model | CONFIRMED logical-only P1/P2 scope; detailed deterministic rules OPEN for Claude design | Approved bounded P1 and selected P2 logical behaviours share one normalized state; no real packet simulation, OS runtime or live network. |
| D14 — Lab Authoring Studio workflow | CONFIRMED direction; detailed screens/schema RECOMMENDED | Author, build topology, configure, define tasks/checks, sandbox test, review and publish under RMP-08 |
| D15 — External lab import/conversion | CONFIRMED product boundary (24 Dec 2026); compatibility/design OPEN | EVE-NG remains a candidate conversion-only source subject to representative testing; native Cisco Packet Tracer import stays disabled and PacketPulse has no current commitment to seek Cisco approval; prefer authorised manual recreation or PacketPulse-neutral interchange |
| D16 — Lab authoring/import permission boundary | CONFIRMED | Shared lab import, creation, editing, configuration, testing, approval and publication are Admin-only: Community Admin globally, normal Admins only within explicit active RMP-08 grants; Member activity is limited to own attempt/session state |
| D17 — EVE-NG conversion-only importer direction | DEFERRED — NOT REQUIRED FOR FIRST PRODUCTION RELEASE | EVE-NG import is not a launch requirement. Use native PacketPulse Lab Authoring Studio and manual authoring for the initial release. A future conversion-only importer requires a separate Product Owner proposal/approval, supported-version corpus, rights/security/fidelity gates and resource tests; it must never execute source emulators/devices. Native Cisco Packet Tracer import remains disabled. |

## 16. Open decisions and developer assessment

**Product Owner decisions remaining OPEN:** none for the currently approved first-release lab feature scope. The following first-release exclusions are CONFIRMED by the Product Owner on 30 December 2026: no basic NTP service object; no basic wireless SSID/VLAN mapping; and no EVE-NG conversion importer requirement. Native Packet Tracer import remains disabled. Any future addition requires a separate scope proposal and approval.

**Claude technical design / implementation work remains OPEN:** detailed CLI syntax/variants, command allowlists, profile-to-feature compatibility, normalized state/protocol rules, validation catalogue, deterministic outcomes, evidence schema/persistence/retention, topology/interchange schema, asset policy, measured resource limits, operational/support ownership and RMP-20/RMP-12 entitlement integration. These are not new Product Owner decisions unless Claude identifies a material scope, cost, privacy, permission or safety change.

**Future import:** native PacketPulse authoring is the first-release path. EVE-NG conversion-only import may be proposed after launch as a separate decision; if ever approved, it must pass supported-version, rights, security, fidelity and resource gates and never execute source emulators/devices. Native Cisco Packet Tracer import stays disabled; any reconsideration needs a separate Product Owner decision.

**Developer validation:** independent validation follows Claude's completed implementation/handoff. No preliminary Developer design gate is required.

**Developer review required:**

- Logical graph, normalized state and schema design.
- CLI parser implementation, supported syntax, deterministic state transitions and safe failure behaviour.
- Protocol-rule feasibility, dependency recalculation and test strategy.
- Vendor-profile compatibility and command/feature coverage.
- Topology builder, authoring workflow and versioning model.
- EVE-NG lab ZIP/XML conversion feasibility, representative package layouts, tested platform/cookbook versions, optional separately attached `.txt` configuration mapping, parser coverage and secure archive handling.
- Confirm EVE-NG lab ZIP structure and XML lab-definition parser adapters against representative exports from the platform/cookbook versions proposed for support; verify exact `.unl` fields rather than assumptions.
- Validate optional separate `.txt` startup-configuration inputs and node-mapping workflow. Treat EVE configuration-set ZIP as a separate future candidate, not as P1 support.
- EVE node-template, interface, link and network-object mapping registry; confirm manual mapping/confirmation UX and unresolved-item handling.
- Reuse of the RMP-16 allowlisted CLI/configuration parser for startup-config conversion, including credential detection/redaction and secret-safe diagnostics.
- ZIP/XML threat model, quarantine lifecycle, idempotency, audit fields, import queue and measured CPU/RAM/temp-storage/processing-time limits.
- Representative EVE-NG package test corpus and acceptance evidence for every claimed supported version.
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

- [EVE-NG official website](https://www.eve-ng.net/) — feature list identifies XML lab-file format and lab/configuration import/export; version and support claims must be checked at implementation time.
- [EVE-NG Professional Cookbook 7.10 (October 2026)](https://lv.eve-ng.net/files/CookBook.pdf) — sections 7.2.2.5–7.2.2.6 document lab ZIP export/import; sections 10.3.11–10.3.14 document configuration-set ZIP and individual `.txt` startup-configuration import/export. These references establish the source workflow, not PacketPulse parser compatibility.
- [Cisco Packet Tracer Software — Offer Description](https://www.cisco.com/c/dam/en_us/about/doing_business/legal/seula/cisco-packet-tracer-software.pdf) — clause 4.1 contains the limited-use terms relevant to .pkt, .pkz and .pka files.

## Product Owner decisions approved — 23 December 2026

The Product Owner approved the following product-policy baseline. It complements the confirmed logical-only architecture, IT taxonomy, Admin-only shared authoring/import boundary, result/evidence separation and conversion-only import boundary already recorded above.

1. **Practice and attempts:** Members may repeat practice. Do not impose an arbitrary product-level attempt cap. Any technical abuse, concurrency or resource limits must be evidence-based, disclosed where they affect the Member and must not erase historical attempts.
2. **Reset and history:** A reset may return the Member's current practice state to the lab's defined initial/checkpoint state, but must not erase prior attempts, persisted checkpoints, submitted evidence or recorded results. A subsequent run remains separately traceable.
3. **Checkpoints and resume:** Explicitly saved checkpoints are the durable resume points for the Member's own lab work. A temporary session expiry or interruption must not delete a saved checkpoint, submitted evidence or historical attempt. The session timeout, reset options and resume policy were settled by the additional Product Owner decision dated 24 December 2026 below; checkpoint persistence/frequency, autosave implementation and retention mechanics remain technical design details and must preserve this policy.
4. **Validation and review:** Deterministic automated validation is the normal path for objective lab tasks. Human review is reserved for disputed, exceptional or non-deterministic submissions where automation cannot reliably decide. Reviewer authority and evidence access remain explicitly scoped and auditable.
5. **Scoring and verification:** Do not create a hidden general lab score or imply that lab completion itself awards a verified skill, badge, assessment grade or certificate. RMP-11 qualifying lab events remain the already-approved persisted checkpoint, validated task result and completed practical exercise. RMP-17 owns assessment and verified-skill decisions.
6. **Entitlements:** RMP-16 does not create lab prices or paid-access rules. Do not introduce a paid lab gate until the applicable RMP-20 entitlement and RMP-12 finance policy is approved.
7. **Rights and imported assets:** Authors/operators must have the right to submit, convert, host or publish the source material. Preserve provenance, attribution and required licence/permission evidence. Raw source packages remain restricted and follow RMP-10 retention/deletion requirements. No uploaded executable, binary, virtual appliance or vendor OS image may be run.
8. **External import:** EVE-NG remains a candidate conversion source, not a compatibility guarantee. Claude must validate representative exports, versions, XML/ZIP handling, mappings, secrets redaction, parser safety and measured limits before any supported-version claim. Native Cisco Packet Tracer import remains disabled unless written Cisco approval and legal clearance are obtained. This decision does not commit PacketPulse to seek that approval.
9. **Device/feature coverage:** The logical-only product boundary is confirmed, but the exact first-release device, CLI command and protocol-feature matrix is not approved yet. Claude must return a compatibility-tested recommendation before the Product Owner decides the supported matrix.

**Remaining OPEN / technical work:** supported P1 vendor/device/feature matrix; exact CLI/parser and protocol behaviour; logical graph/state schema; asset and neutral interchange schema; technical checkpoint persistence/frequency/autosave mechanics; detailed evidence schema and retention implementation; support/incident ownership; EVE-NG compatibility and importer safety; numeric resource/concurrency/performance limits; service entitlements; and any future Cisco-import proposal that may arise from a material product need. Claude owns the technical assessment and implementation. The Developer independently validates the completed implementation; no preliminary Developer gate is required.

## Product Owner decisions approved — 24 December 2026

The Product Owner approved the following three recommendation groups. They extend and clarify the 23 December 2026 baseline; they do not change the logical-only environment, Admin-only shared lab-authoring/import authority, RMP-11 event rules, RMP-17 assessment ownership, RMP-10 retention/deletion controls or the no-paid-gate rule pending RMP-20/RMP-12.

### 1. Session, checkpoint, resume and reset policy — CONFIRMED

- Authenticated lab sessions follow revised RMP-09: no inactivity timeout; 48-hour absolute lifetime for every account category. Activity does not extend the absolute lifetime.
- Expiry ends the authenticated interaction session, not the lab attempt or its history. Re-authentication and fresh access checks permit resumption from the latest server-confirmed checkpoint against the same lab version.
- Explicit save followed by server confirmation is required for a durable checkpoint. Autosaved transient state, if implemented, is not a durable checkpoint or RMP-11 event.
- Unsaved changes after the last confirmed checkpoint are not guaranteed to survive interruption, expiry or reset. The UI must distinguish saved and unsaved state truthfully.
- Reset choices are (a) return to initial lab state or (b) restore from a saved checkpoint. Explain the replacement/discard effect and require confirmation. Never delete prior attempts, checkpoints, submitted evidence or results.
- Practice attempts have no arbitrary product-level cap. Evidence-based, proportionate technical abuse/resource controls may apply if disclosed where they affect Members and must preserve history.

### 2. Evidence and review policy — CONFIRMED

- Automatically generated, server-persisted evidence is the default: relevant logical-state snapshots, supported configuration/command outcomes, saved checkpoints, task validation outcomes and practical-completion records, linked to the Member, lab/version, attempt/task and server timestamp as applicable.
- Where a task genuinely requires a learner explanation, use a structured text response. Do not introduce arbitrary file uploads/attachments in the initial Member lab experience.
- Any future attachment requirement must return for separate Product Owner scope approval and define permitted formats, size/count limits, malware/content checks, private storage/access, evidence linkage, retention/deletion and operational ownership before implementation.
- Deterministic automated validation is the normal route for objective tasks. Human review is reserved for disputed, exceptional or non-deterministic submissions that automation cannot reliably decide. Reviewers must be Community Admin or an Admin with the exact active RMP-08 review action and lab/record scope; Mentor/Instructor status alone grants no review or grading authority.
- A technical error or inconclusive validation is a distinct technical/inconclusive state, never a Member failure. The disputed/exceptional case may enter the scoped review path. Detailed support/incident ownership remains open.

### 3. External import policy — CONFIRMED

- Keep EVE-NG as the candidate first conversion-only importer. This does not guarantee compatibility with every EVE-NG version/export. Claude must test representative ZIP/XML packages and optional separately attached .txt configurations, mappings, credential redaction, parser safety and resource bounds before declaring any source version supported.
- Native Cisco Packet Tracer .pkt/.pka import remains disabled. PacketPulse has no current commitment to seek Cisco approval; do not build a native parser/converter or a workaround that extracts Packet Tracer activity/scoring content.
- Prefer authorised manual recreation or a future PacketPulse-neutral interchange format where source material may lawfully be used. Reconsider native Packet Tracer import only if a material product need is demonstrated and the Product Owner separately approves pursuing written permission and legal review.

### Status and ownership

These three policy groups are CONFIRMED. RMP-16 remains PARTIALLY RESOLVED because the P1 vendor/device/feature support matrix, CLI/protocol compatibility, logical schema, importer feasibility/security, numerical resource limits, detailed evidence schema, support/incident ownership, entitlements, technical implementation and independent validation remain open. Claude owns technical assessment/design and implementation. The Developer independently validates after Claude's completed handoff. No implementation or validation is claimed by this decision record.


### Superseding Product Owner session decision — 24 December 2026

The Product Owner removed the 1-hour inactivity timeout globally under RMP-09. Lab sessions must not expire solely because a Member is idle. The 48-hour absolute session lifetime remains in force for all account categories; activity does not extend it. At absolute expiry, re-authentication with registered email/password and required role-based MFA is required. Saved checkpoints, attempts, submitted evidence and historical results remain preserved across session expiry. This decision supersedes the 1-hour inactivity wording in the earlier 24 December lab-session approval. Mandatory MFA, server-side absolute expiry and security-driven session revocation remain unchanged.

## Historical Product Owner recommendation — full production-release lab coverage and supported capability matrix (superseded by CONFIRMED decision, 27 December 2026)

**Purpose and decision boundary.** This recommendation defines a coherent, production-ready first-release scope for RMP-16 without changing the confirmed logical-only environment, existing attempt/session/checkpoint/evidence rules, Admin-only authoring/import permissions, no-paid-gate rule, RMP-10 retention controls or RMP-11 event definitions. It is a recommendation for Product Owner disposition, not an approved feature matrix, engineering estimate or implementation claim.

### 1. Release principle

- Deliver one complete production-ready practical-labs capability for the explicitly supported logical networking and infrastructure scenarios. Do not call it an MVP or pilot, and do not imply that it emulates every vendor, OS, appliance or protocol.
- Define completeness by end-to-end learner use cases supported by the approved matrix, not by a large count of device icons or partially implemented command names. A supported scenario must work consistently through topology state, GUI, simulated CLI, logical behaviour, validation, persisted evidence, authoring/versioning and access controls.
- P1 remains the required foundation. Promote a limited set of high-value P2 capabilities into the proposed first-release baseline where they are needed for credible enterprise/network/security/cloud scenarios. P2/P3 labels remain prioritisation recommendations until the Product Owner approves exact coverage.
- Do not claim hands-on practical coverage for a technology when the environment cannot demonstrate it. Where a real VM, hypervisor, cloud account, endpoint operating system, packet capture or arbitrary script execution would be required, RMP-17 must use a separately justified scenario/knowledge/artefact/human-reviewed evidence route or mark the practical lab route unsupported. Course completion or a generic lab pass is not a substitute.

### 2. Proposed initial device and service profiles

| Proposed first-release profile | Supported logical purpose | Boundary and non-claim |
|---|---|---|
| Cisco IOS/IOS-XE-style router | IPv4 interfaces, connected/static/default routes, supported OSPF subset, logical routing/diagnostics | A PacketPulse syntax profile, not Cisco IOS/IOS-XE runtime or full release compatibility |
| Cisco IOS/IOS-XE-style Layer 2/Layer 3 switch | VLAN, access/trunk, SVI, MAC learning, inter-VLAN routing and approved P1/P2 switching subset | No real switch OS, physical port, frame or hardware behaviour |
| FortiOS-style logical firewall | Interfaces/zones, address objects, ordered policy, basic stateful flow and source NAT/PAT | Simulated firewall policy only; no FortiGate appliance, firmware, real crypto or vendor API |
| Linux networking endpoint | Allowlisted interface, IPv4, route, neighbour, DNS lookup and simulated connectivity commands | Network-focused command subset only; no host shell, process execution, package/service administration or arbitrary scripts |
| Windows PowerShell networking endpoint | Allowlisted network configuration/inspection and simulated connectivity cmdlets | Network-focused cmdlet subset only; no real PowerShell process, host OS or arbitrary script execution |
| Logical DHCP/DNS service objects | Controlled DHCP scopes/leases/options and DNS zones/records used by lab scenarios | Internal logical services only; no public network lookups or real server runtime |
| Optional logical NTP service object | Simple time-source/configuration dependency for labs, only if Claude can define deterministic behaviour and measurable tasks | Not part of the current P1 commitment; keep OPEN pending explicit scope and feasibility |

- Do not add Junos, EOS, PAN-OS, AOS-CX, VRP, Gaia or NX-OS to first-release support merely because they appear as possible future profiles. Add a profile only after its exact command/feature subset, rights/provenance, compatibility tests and supported-version statement are defined.
- Every profile must publish a machine-readable capability declaration: profile ID/version, syntax label, supported device roles, command allowlist, feature IDs, state fields, validation applicability and known limitations. The label 'IOS/IOS-XE-style' or 'FortiOS-style' must be displayed as simulated style, never as authentic vendor OS execution.

### 3. Proposed feature coverage for the first production release

**3.1 Required P1 foundation — recommend inclusion in the first release**

| Capability family | Proposed first-release coverage |
|---|---|
| Topology and interfaces | Logical routers, L2/L3 switches, firewall, endpoints and service objects; nodes/interfaces/links; admin/link state; topology validation |
| IPv4 and addressing | IPv4 interface addressing, subnet validation, connected routes, gateway and address conflict checks |
| Ethernet and VLAN | Access/trunk mode, allowed VLAN set, VLAN membership, SVI and inter-VLAN routing |
| Switching state | MAC learning, known-unicast forwarding and scoped broadcast/unknown-unicast behaviour within a logical VLAN |
| Routing | Static/default routes, longest-prefix match, deterministic route selection and single-area OSPF Area 0 subset |
| Neighbour resolution | Logical ARP resolution and clear failure states |
| Security policy | Standard/extended ACL subset, ordered rules, basic firewall zones/policies and logical stateful session handling |
| Address translation | Basic source NAT/PAT mappings and validation; no complex DNAT or policy-routing claims |
| Network services | Basic same-broadcast-domain DHCP pool/exclusion/lease flow; controlled DNS records/resolution; no DHCP relay or external DNS |
| Diagnostics | Logical ping and traceroute derived from the same topology, policy, routing and return-path model; never hard-coded results |
| CLI and GUI parity | All supported read/write operations update one normalized logical state; a failed/unsupported command never partially mutates it |

**3.2 Promote selected P2 capabilities into the proposed full-release baseline**

The following P2 candidates are recommended as high-value extensions for a complete first production release, subject to Claude's technical feasibility assessment and Product Owner approval. Their promotion does not mean they are currently supported or implemented.

| P2 candidate | Recommendation | Minimum bounded first-release behaviour |
|---|---|---|
| STP/RSTP | Promote basic deterministic loop prevention | Basic bridge/root and port forwarding/blocking state sufficient to prevent unsupported L2 loops; no claim of complete vendor convergence fidelity |
| EtherChannel/LACP | Promote a basic supported subset | Logical member links, aggregation state and deterministic failure when member/configuration requirements are not met |
| Multi-area OSPF | Promote a bounded multi-area subset | Area membership, ABR/area-boundary route behaviour and deterministic route selection; no full vendor protocol-stack claim |
| Basic eBGP | Promote only a basic single-AS/peer route-exchange subset | Explicit peer configuration/state and controlled prefix advertisement/selection; defer advanced policy, scale and convergence claims |
| Basic IPsec site-to-site | Promote a logical tunnel concept | Peer/selector/configuration compatibility and tunnel up/down effects on logical routes; no cryptographic execution, packet encryption or real tunnel |
| Basic VPC/VNet constructs | Promote a provider-neutral logical cloud-network subset | Virtual network, subnet, route-table and security-group/NSG-style controls, with explicit peering/gateway links where validated; no cloud account/API/provider deployment |

These promoted items are a recommendation, not confirmed requirements. If any cannot be implemented deterministically and safely within the logical-only model, Claude must propose a narrower supported subset and identify the resulting learning/evidence gap for Product Owner decision. Do not quietly downgrade them to P3 or omit them from the coverage plan.

**3.3 Keep as later specialist extensions unless a material first-release need is approved**

- SD-WAN path selection and complex multi-site policy.
- Advanced BGP, route reflectors, advanced policy/scale and convergence behaviour.
- MPLS, EVPN, VXLAN and complex overlay fabrics.
- Advanced wireless/radio/RF behaviour and enterprise controller simulation.
- IDS/IPS, deep packet inspection and specialist security-appliance behaviour.
- Load balancers and specialist appliance profiles.
- IPv6, complex DNAT, DHCP relay, advanced DNS, complex policy routing and packet capture remain outside the current P1 candidate. If the approved launch curriculum requires any of them, return an explicit product decision and evidence plan; do not infer inclusion from a tag or course title.

### 4. CLI catalogue and command contract

- Keep the four proposed profile families: Cisco IOS/IOS-XE-style router/switch, FortiOS-style firewall, Linux networking endpoint and Windows PowerShell networking endpoint. Service objects use controlled structured authoring rather than an assumed shell profile.
- Each command is explicitly allowlisted and versioned by profile. Its record must specify exact syntax/variants, accepted modes, prerequisites, read-only/state-changing classification, normalized state operation, expected response, failure semantics, validation cases and compatibility tests.
- Implement command coverage only for features included in the approved capability matrix. A command name appearing in vendor documentation does not make it supported by PacketPulse.
- Keep prohibited execution boundaries: no shell/PowerShell process execution, script execution, arbitrary exec/eval, host filesystem/network access, SSH/Telnet, vendor API, live device or unreviewed destructive command. Unsupported syntax returns an actionable error and leaves state unchanged.
- Display the simulated-profile label and limitations at the terminal entry point and in relevant help/feedback. Never imply a complete authentic vendor command environment.

### 5. Logical protocol, consistency and validation contract

- One normalized logical state is authoritative for topology GUI, CLI commands, logical flow evaluation and task validation. Avoid separate state engines that can disagree.
- For every included feature, define starting conditions, state transitions, dependencies, deterministic expected results, supported failure codes and positive/negative/boundary test cases.
- P1 logical ping/traceroute must evaluate the configured path, ARP, VLAN, routes, ACL/firewall/NAT, destination and return path. Same unchanged state must yield the same results across CLI, GUI, logical diagnostics and validation.
- Add test suites for the approved P2 additions only after their bounded models are specified. No unsupported loop, routing, tunnel, cloud or wireless behaviour should be displayed as successful.
- A failed command, invalid config, parser error or inconclusive technical evaluation must not partially mutate state or be recorded as Member failure. An inconclusive/system error is distinct from a failed task.

### 6. Lab catalogue, authoring, versioning and imported content

- Treat Lab Authoring Studio, topology builder, device configuration, CLI profile editor, task editor, validation editor, test sandbox, review/publication and archive controls as first-release functional requirements, governed by the existing CA/explicit RMP-08 Admin grant boundary.
- Recommend immutable published lab versions. Each attempt is pinned to the exact lab, topology, profile/command catalogue and validation versions. Material changes create a new version; existing attempts/results/evidence remain interpretable against the old version.
- Before publication, validate node/interface IDs, topology/link compatibility, profile feature support, addressing, task outcomes, mandatory checks, unsupported commands, asset provenance/rights and version consistency. Publishing is denied when required checks fail.
- Keep EVE-NG as the candidate first conversion-only importer. For first release, support only the exact package format/version combinations proven by representative tests. Proposed input remains a lab ZIP/XML plus optional separately attached `.txt` startup configurations; EVE configuration-set ZIP is not automatically included.
- Import is conversion, never emulation. Quarantine uploads; validate archive paths, file counts and expansion; reject executables, binaries, virtual appliances and vendor OS images; parse bounded XML; redact secrets from preview/errors; map nodes, interfaces, links and configs to supported PacketPulse profiles; show a conversion report and require explicit Admin acceptance. Unsupported constructs must be listed as omitted/unmapped, never silently approximated.
- If the EVE-NG importer fails security, rights or fidelity gates, do not claim a supported importer in the release; use authorised manual recreation or the PacketPulse-neutral format where available. Native Cisco Packet Tracer import remains disabled under the confirmed 24 December decision.

### 7. Resource, capacity and reliability recommendation

- Keep application-level quotas only: nodes/links per topology, state size, command count/time, validation cases/steps/time, concurrent sessions, per-account request rate, upload size/file count/archive expansion, import job concurrency and checkpoint/persistence limits. No per-device CPU/RAM, VM or container allocation.
- Claude should define a reproducible load/abuse test plan covering single-run complexity, topology size, validation complexity, import expansion, concurrent Members, concurrent imports, save/resume/reset and failure/retry. Record CPU, memory, DB/storage, queue depth, latency, error rate and resource headroom.
- Set numeric limits only from measured infrastructure capacity and tested safety margins. Do not copy arbitrary quotas from other simulators or promise throughput/concurrency before measurement. Limits must preserve saved checkpoints, attempts and submitted evidence, and Member-facing restrictions must be explained.
- Define operational alerts and recovery for stuck imports, failed validation, checkpoint persistence failure, inconsistent state, queue saturation and storage exhaustion. Support/incident ownership is still OPEN for Product Owner disposition.

### 8. Evidence and RMP-15/RMP-17/RMP-11 integration

- Persist evidence against Member, lab/version, attempt, task/validation version and server timestamp as applicable: saved checkpoint, validated task result, completed practical exercise, relevant logical-state snapshot and permitted structured explanation.
- Only the already-approved RMP-11 lab events qualify: persisted saved checkpoint, validated task result and completed practical exercise. Lab launch, reconnect, ordinary autosave, opening a task, attempt reset or reading a result is not a qualifying event.
- Lab completion, a passed task or a lab certificate must not automatically issue a verified skill. RMP-17 decides assessment outcomes and skill/competency verification against its approved skill/version/level/rubric/evidence rules.
- RMP-15 may link a lab as a mandatory or optional activity with an explicit completion contract. Course/path completion remains separate from lab result and verified skill. Do not duplicate lab evidence records inside RMP-15.
- Skills for VM lifecycle, real cloud provisioning, server administration, endpoint management, scripting execution, packet analysis or other unsupported practical environments must not be marked practically verified by this logical simulator. RMP-17 must identify alternative valid evidence routes or retain an explicit limitation.

### 9. First-release acceptance gates

A release candidate must demonstrate, through evidence and not documentation alone:

1. Every approved device/profile/feature combination has a capability declaration and positive, negative, boundary and regression tests.
2. CLI, GUI, logical behaviour and task validation remain consistent against the same normalized state.
3. Unsupported/prohibited commands and imported constructs cannot execute and cannot mutate logical state.
4. Topology/task authoring, versioning, test sandbox, review/publication and RMP-08 permissions work end-to-end.
5. Member access, prerequisites, entitlements, account state, attempt/session rules, saved checkpoints, resets, resume and history preservation work end-to-end.
6. EVE-NG importer passes format/version corpus, secure ZIP/XML, secret-redaction, authorization, audit, idempotency and resource-bound tests for every claimed supported version; otherwise it is not advertised as supported.
7. Resource quotas and concurrency limits are backed by measured load/abuse tests with recovery evidence.
8. Evidence is persisted, correctly linked and consumed only by approved RMP-11/RMP-17/RMP-15 rules; no hidden lab score or automatic skill award.
9. UI and authoring workflows satisfy the project Design System Laws, accessibility, responsive and privacy/security requirements.
10. Developer independently validates the final implementation against the approved matrix and exact release commit; this recommendation itself is not implementation evidence.

### 10. Product Owner decisions initially required — disposition on 27 December 2026

**CONFIRMED by Product Owner on 27 December 2026:**

1. The four first-release simulated profile families and logical DHCP/DNS service objects as listed in Section 2 above.
2. The existing P1 feature foundation as required first-release scope.
3. All six bounded P2 capabilities listed in Section 3.2 (basic STP/RSTP, EtherChannel/LACP, multi-area OSPF, basic eBGP, basic IPsec site-to-site and provider-neutral logical VPC/VNet) are included in the same full production release, subject to Claude's detailed feasibility/design work. They are not optional post-release deferrals.
4. The specialist P3 candidates and additional vendor profiles listed in Section 3.3 remain outside the initial supported matrix. Future inclusion requires a separate scope proposal and Product Owner approval; this is not a cancellation of future product evolution and does not make the release an MVP/pilot.
5. P1/P2 feature availability must be versioned and visible in the lab catalogue/authoring experience; course and skill mappings must not imply support beyond the declared, implemented and validated capability matrix.

**Still OPEN for separate Product Owner decision:** whether basic NTP service logic or basic wireless SSID/VLAN mapping is needed in the first production release; and whether the EVE-NG conversion-only importer is itself a first-release requirement or whether manual/PacketPulse-neutral authoring is sufficient. Native Cisco Packet Tracer import remains disabled under the earlier confirmed decision.

**Claude technical work (not another scope gate):** return the bounded profile/feature compatibility matrix, supported command grammar, deterministic protocol/state model, validation/test catalogue, resource estimates, safe import design and evidence implications. Claude owns the technical assessment/design and implementation; the Developer independently validates after handoff. The existing RMP-16 decision that no preliminary Developer design gate is required remains unchanged.

**Historical status at time of drafting:** RECOMMENDED / NOT APPROVED. This package was superseded by the Product Owner's CONFIRMED decision dated 27 December 2026 below. Current scope is set by that dated decision and the updated Sections 5.2–5.3/D11–D13. Remaining open decisions are limited to NTP, basic wireless, whether EVE-NG import is a first-release requirement, and Claude-owned technical design/feasibility/resource/retention/support details. Claude owns implementation; the Developer independently validates after handoff. No implementation is claimed.

## Product Owner decisions approved — 27 December 2026: initial production-release device and feature scope



**Status: CONFIRMED — Product Owner approval.** The Product Owner approved the RMP-16 full-production-release coverage recommendation as follows. This decision confirms product scope; it does not claim that any profile, command, protocol, importer or lab capability is implemented or technically validated.



### 1. Initial profile families and service objects — CONFIRMED



- **Cisco IOS/IOS-XE-style logical router and L2/L3 switch profiles.** These are bounded syntax/behaviour profiles for PacketPulse logical nodes, not Cisco OS runtimes.

- **FortiOS-style logical firewall profile.** This models only the approved bounded logical firewall behaviours; no FortiGate OS, firmware, appliance, live crypto or vendor API.

- **Linux networking endpoint profile.** Limited to the approved allowlisted network configuration/inspection and simulated diagnostic command subset; no real shell/process or arbitrary script execution.

- **Windows PowerShell networking endpoint profile.** Limited to the approved allowlisted network configuration/inspection and simulated diagnostic cmdlet subset; no real PowerShell process or arbitrary script execution.

- **Logical DHCP and DNS service objects** are included for controlled lab scenarios. They do not create live server processes or public DNS lookups.



### 2. Required P1 foundation — CONFIRMED



The P1 candidate set in Section 3.1 is approved as required first-production-release scope: logical topology/interfaces; IPv4 addressing/subnets; VLAN access/trunk; SVIs/inter-VLAN routing; MAC learning and logical ARP; static/default routing; single-area OSPF Area 0; bounded ACL and basic firewall policy; source NAT/PAT; basic same-broadcast-domain DHCP; controlled DNS; and logical ping/traceroute derived from the actual configured path and return path. GUI, simulated CLI, logical behaviour and task validation must share the same normalized state.



### 3. Six selected P2 capabilities — CONFIRMED for the same first production release



All six bounded capabilities from Section 3.2 are included in the same full production release, not deferred automatically to a later phase:



1. Basic deterministic STP/RSTP loop-prevention behaviour.

2. Bounded EtherChannel/LACP logical aggregation and member-state behaviour.

3. Bounded multi-area OSPF with area membership, ABR boundary and deterministic route behaviour.

4. Basic eBGP peer state and controlled prefix exchange.

5. Basic logical IPsec site-to-site peer/selector/tunnel state and route impact; no cryptographic execution or real tunnel.

6. Provider-neutral logical VPC/VNet, subnet, route-table, security-group/NSG-style constructs, and explicitly validated logical peering/gateway links; no cloud account/API/deployment.



Claude must define the bounded behaviours, compatibility declaration, dependencies, tests and limitations for each. If a technical obstacle makes an approved scope item infeasible or unsafe, Claude must return a documented alternative and impact for Product Owner disposition; it must not silently remove, downgrade or claim support.



### 4. Specialist capabilities outside the initial supported matrix — CONFIRMED boundary



SD-WAN path selection, advanced BGP, MPLS, EVPN/VXLAN, advanced IDS/IPS/deep inspection, advanced wireless and specialist appliances/load balancers remain outside the initial supported matrix. Additional vendor profiles (including Junos, EOS, PAN-OS, AOS-CX, VRP, Gaia and NX-OS) are not part of this initial approval. Future inclusion requires a separate product-scope proposal and explicit Product Owner approval. This does not prohibit future product evolution or reduce the requirement for one complete production-ready release.



### 5. Capability declaration and evidence honesty — CONFIRMED



- Every supported device/profile/feature combination must have a versioned capability declaration visible in the lab catalogue and authoring experience, including supported features/commands, profile version and known limitations.

- RMP-15 course and RMP-17 skill mappings must reference only declared capabilities and must not imply real VM, hypervisor, cloud-provider deployment, live endpoint OS, arbitrary script, packet-capture or real-network execution where those environments are not present.

- A proposed capability is not available to Members until Claude implements it and the Developer independently validates it. Unsupported or unvalidated functionality must not be advertised as supported or used as practical skill-verification evidence.



### 6. Explicitly still OPEN — not decided by this approval



- Whether basic NTP service logic is needed in the first release.

- Whether basic wireless SSID/VLAN mapping is needed in the first release.

- Whether EVE-NG conversion-only import is itself a first-release requirement, conditional on full security/compatibility/fidelity/resource gates, or whether authorised manual recreation/PacketPulse-neutral interchange is sufficient. Existing conversion-only boundary and native Packet Tracer import prohibition remain unchanged.

- Exact command syntax/variants, parser/normalized-state schemas, protocol behaviour details, feature compatibility, resource quotas, retention, support/incident ownership and technical feasibility are Claude's implementation-level assessment/design work. This does not create a preliminary Developer design gate.



**Ownership and status:** Claude owns technical assessment, architecture/design, implementation and implementation-side tests. Developer independently validates after handoff and revalidates fixes. RMP-16 remains PARTIALLY RESOLVED / In Progress until technical design, remaining owner decisions, implementation and independent validation are completed. No implementation or validation is claimed by this approval.

## Product Owner decision approved — 30 December 2026: close remaining first-release lab scope choices

**Status: CONFIRMED.** These decisions close the three remaining Product Owner scope questions left open after the 27 December approval of the four profiles, P1 foundation and six P2 capabilities.

1. **NTP:** Do not include a logical NTP service object in the first production release. Reconsider only through a later, justified scope proposal.
2. **Wireless:** Do not include basic wireless SSID/VLAN mapping or wireless-controller simulation in the first production release. Existing VLAN switching capabilities remain; they do not imply wireless support.
3. **EVE-NG importer:** EVE-NG conversion-only import is not a first-production-release requirement. The initial release uses native PacketPulse Lab Authoring Studio and manual authoring. A future EVE-NG converter may be proposed separately and, if approved, must pass supported-version, rights, security, fidelity and resource gates. It must convert to PacketPulse logical data only and never execute source emulators/devices. Native Cisco Packet Tracer import remains disabled.

The 27 December 2026 approval of four simulated profile families, the P1 foundation, six bounded P2 capabilities and versioned capability declarations is unchanged. This decision does not remove future product extensibility and does not reduce the requirement for one complete production-ready release.

**Remaining work:** Claude owns CLI/parser/protocol/state design, evidence/data schemas, authoring/versioning, safe-native-format design, resource limits and technical implementation. The Developer independently validates after handoff. RMP-16 remains PARTIALLY RESOLVED / In Progress until those steps are complete; no implementation or validation is claimed.
