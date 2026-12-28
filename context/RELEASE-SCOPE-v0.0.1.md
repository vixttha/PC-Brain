# PC-Brain v0.0.1 candidate release scope

Baseline catalog: 6b0cc0dc994a7f8257973e11a7436edb4a46cff0. Planning allocation only; no implementation, release membership or publication asserted. All 184 canonical records remain unchanged. 118 included; 66 deferred.

## Scope boundaries

- PC Graphify is an adapter and synthetic fixture only; no live filesystem or hardware scan. Second unrelated reference application uses the same engine.
- Context is a bounded derived view. Revision guards and current revision identity do not require full historical snapshots. Migration support is exercised with synthetic prior schema.
- Layer 2 includes Markdown plus machine schema and validation; Layer 3 includes minimal core skills and documented internal extension interface, no external executable plugin loader. Layer 4 JSON-first CLI; Layer 5 read-only MCP tools/resources. Workflow validation is mechanical, not autonomous agent orchestration.
- Search covers generic indexed fixture metadata, entities and relationships; no arbitrary file content ingestion. FTS5 indexes authorized fixture fields only. Graph traversal is bounded.
- Security features 114–125 and 129–133 apply to all accepted input, configured paths and outputs; no live scanner or archive extraction. Trusted ingestion is separately authorized; consuming agents read-only. Secret detectors fail closed. No broad network discovery.
- Default resource envelope: 1.5 GB RAM, 5 GB storage, two workers; no background scan or extraction in this release. Packaging and actual three-OS tests required. Free public runners only; if unavailable, stop and report.
- No AI provider or federation. Optional AI cannot be needed for core operation. SQLite storage adapter contract; Rust-first canonical core and native interfaces in a Cargo workspace; Python only optional isolated integrations, not a core runtime. TypeScript/HTML/CSS dashboard remains deferred. Go retained as qualification alternative; C/C++/Zig restricted candidates; C# alternative not adopted. Wasm/WIT future proposal only, no external executable plugin loader. Exact dependencies and language qualification remain open. Owner architecture lock PCB-STACK-001 (2026-12-28) supersedes Python-first direction without changing feature allocation. Integrated and independently usable components. REST loopback/authenticated. No BNAI Layer 1 or Provenistem product dependency.
- Native package and dependency licensing remain verification obligations; public alpha target does not authorize publication. Historical 84 decision wording remains incomplete.

## Release gates

1. Offline deterministic engine and schema validation, stable identity, registered relationship types and evidence policies; conflict detection.
2. Library and standalone service work independently; same core for CLI, REST and MCP. Two unrelated application adapters prove reuse.
3. Contract and skills validate without conferring authority; JSON-first CLI and read-only MCP parity for same principal/revision.
4. Deny-by-default grants, secret detection/redaction/failure tests, bounded retrieval and resource limits; no live scans.
5. Recovery, install/uninstall and actual Windows/Linux/macOS verification; pinned dependencies and reproducible evidence. No Layer 1 or model dependency.
6. All included feature criteria must be individually verified before release; deferred records remain in roadmap. No implementation authorization in this allocation.

## Exact allocation

| Feature | Title | Target |
| --- | --- | --- |
| [FEAT-000001](../features/records/FEAT-000001.json) | Deterministic intelligence engine | v0.0.1 candidate |
| [FEAT-000002](../features/records/FEAT-000002.json) | Mechanical rule evaluation | v0.0.1 candidate |
| [FEAT-000003](../features/records/FEAT-000003.json) | Operation execution engine | v0.0.1 candidate |
| [FEAT-000004](../features/records/FEAT-000004.json) | Capability discovery | v0.0.1 candidate |
| [FEAT-000005](../features/records/FEAT-000005.json) | Mechanical policy evaluation | v0.0.1 candidate |
| [FEAT-000006](../features/records/FEAT-000006.json) | Deterministic relationship resolution | v0.0.1 candidate |
| [FEAT-000007](../features/records/FEAT-000007.json) | Contradiction detection | v0.0.1 candidate |
| [FEAT-000008](../features/records/FEAT-000008.json) | Structured uncertainty reporting | v0.0.1 candidate |
| [FEAT-000009](../features/records/FEAT-000009.json) | Reproducible operation results | v0.0.1 candidate |
| [FEAT-000010](../features/records/FEAT-000010.json) | Intelligence engine configuration | v0.0.1 candidate |
| [FEAT-000011](../features/records/FEAT-000011.json) | Universal entity model | v0.0.1 candidate |
| [FEAT-000012](../features/records/FEAT-000012.json) | Universal relationship model | v0.0.1 candidate |
| [FEAT-000013](../features/records/FEAT-000013.json) | Observation records | v0.0.1 candidate |
| [FEAT-000014](../features/records/FEAT-000014.json) | Evidence records | v0.0.1 candidate |
| [FEAT-000015](../features/records/FEAT-000015.json) | Capability records | v0.0.1 candidate |
| [FEAT-000016](../features/records/FEAT-000016.json) | Policy records | v0.0.1 candidate |
| [FEAT-000017](../features/records/FEAT-000017.json) | Operation records | v0.0.1 candidate |
| [FEAT-000018](../features/records/FEAT-000018.json) | Context records | v0.0.1 candidate |
| [FEAT-000019](../features/records/FEAT-000019.json) | Stable entity identifiers | v0.0.1 candidate |
| [FEAT-000020](../features/records/FEAT-000020.json) | Canonical SQLite database | v0.0.1 candidate |
| [FEAT-000021](../features/records/FEAT-000021.json) | Database schema versioning | v0.0.1 candidate |
| [FEAT-000022](../features/records/FEAT-000022.json) | Database migrations | v0.0.1 candidate |
| [FEAT-000023](../features/records/FEAT-000023.json) | Evidence provenance tracking | v0.0.1 candidate |
| [FEAT-000024](../features/records/FEAT-000024.json) | Evidence freshness tracking | Deferred roadmap |
| [FEAT-000025](../features/records/FEAT-000025.json) | Observation deduplication | v0.0.1 candidate |
| [FEAT-000026](../features/records/FEAT-000026.json) | Relationship deduplication | v0.0.1 candidate |
| [FEAT-000027](../features/records/FEAT-000027.json) | Knowledge revision history | Deferred roadmap |
| [FEAT-000028](../features/records/FEAT-000028.json) | Historical snapshot comparison | Deferred roadmap |
| [FEAT-000029](../features/records/FEAT-000029.json) | Knowledge invalidation | Deferred roadmap |
| [FEAT-000030](../features/records/FEAT-000030.json) | Knowledge consistency validation | v0.0.1 candidate |
| [FEAT-000031](../features/records/FEAT-000031.json) | PC Graphify application adapter | v0.0.1 candidate |
| [FEAT-000032](../features/records/FEAT-000032.json) | Storage volume discovery | Deferred roadmap |
| [FEAT-000033](../features/records/FEAT-000033.json) | Multi-drive inventory | Deferred roadmap |
| [FEAT-000034](../features/records/FEAT-000034.json) | Directory discovery | Deferred roadmap |
| [FEAT-000035](../features/records/FEAT-000035.json) | File discovery | Deferred roadmap |
| [FEAT-000036](../features/records/FEAT-000036.json) | File metadata extraction | Deferred roadmap |
| [FEAT-000037](../features/records/FEAT-000037.json) | File type identification | Deferred roadmap |
| [FEAT-000038](../features/records/FEAT-000038.json) | File hashing | Deferred roadmap |
| [FEAT-000039](../features/records/FEAT-000039.json) | Duplicate file detection | Deferred roadmap |
| [FEAT-000040](../features/records/FEAT-000040.json) | Incremental filesystem scanning | Deferred roadmap |
| [FEAT-000041](../features/records/FEAT-000041.json) | Filesystem change detection | Deferred roadmap |
| [FEAT-000042](../features/records/FEAT-000042.json) | Deleted file reconciliation | Deferred roadmap |
| [FEAT-000043](../features/records/FEAT-000043.json) | Text content extraction | Deferred roadmap |
| [FEAT-000044](../features/records/FEAT-000044.json) | Document content extraction | Deferred roadmap |
| [FEAT-000045](../features/records/FEAT-000045.json) | Archive inspection | Deferred roadmap |
| [FEAT-000046](../features/records/FEAT-000046.json) | Project directory discovery | Deferred roadmap |
| [FEAT-000047](../features/records/FEAT-000047.json) | Git repository discovery | Deferred roadmap |
| [FEAT-000048](../features/records/FEAT-000048.json) | Git branch discovery | Deferred roadmap |
| [FEAT-000049](../features/records/FEAT-000049.json) | Git working-tree inspection | Deferred roadmap |
| [FEAT-000050](../features/records/FEAT-000050.json) | Programming language detection | Deferred roadmap |
| [FEAT-000051](../features/records/FEAT-000051.json) | Dependency discovery | Deferred roadmap |
| [FEAT-000052](../features/records/FEAT-000052.json) | Project configuration discovery | Deferred roadmap |
| [FEAT-000053](../features/records/FEAT-000053.json) | Graphify integration adapter | Deferred roadmap |
| [FEAT-000054](../features/records/FEAT-000054.json) | Source code relationship extraction | Deferred roadmap |
| [FEAT-000055](../features/records/FEAT-000055.json) | Installed software inventory | Deferred roadmap |
| [FEAT-000056](../features/records/FEAT-000056.json) | Executable discovery | Deferred roadmap |
| [FEAT-000057](../features/records/FEAT-000057.json) | Operating system discovery | Deferred roadmap |
| [FEAT-000058](../features/records/FEAT-000058.json) | CPU discovery | Deferred roadmap |
| [FEAT-000059](../features/records/FEAT-000059.json) | GPU discovery | Deferred roadmap |
| [FEAT-000060](../features/records/FEAT-000060.json) | RAM discovery | Deferred roadmap |
| [FEAT-000061](../features/records/FEAT-000061.json) | Storage hardware discovery | Deferred roadmap |
| [FEAT-000062](../features/records/FEAT-000062.json) | System resource observation | Deferred roadmap |
| [FEAT-000063](../features/records/FEAT-000063.json) | Machine-readable operating contract | v0.0.1 candidate |
| [FEAT-000064](../features/records/FEAT-000064.json) | Agent identity contract | v0.0.1 candidate |
| [FEAT-000065](../features/records/FEAT-000065.json) | Agent role and authority contract | v0.0.1 candidate |
| [FEAT-000066](../features/records/FEAT-000066.json) | Capability permission contract | v0.0.1 candidate |
| [FEAT-000067](../features/records/FEAT-000067.json) | Procedure definitions | v0.0.1 candidate |
| [FEAT-000068](../features/records/FEAT-000068.json) | Workflow definitions | v0.0.1 candidate |
| [FEAT-000069](../features/records/FEAT-000069.json) | Validation contract | v0.0.1 candidate |
| [FEAT-000070](../features/records/FEAT-000070.json) | Recovery and stop conditions | v0.0.1 candidate |
| [FEAT-000071](../features/records/FEAT-000071.json) | Structured handoff contract | v0.0.1 candidate |
| [FEAT-000072](../features/records/FEAT-000072.json) | Skill discovery | v0.0.1 candidate |
| [FEAT-000073](../features/records/FEAT-000073.json) | Skill metadata and registration | v0.0.1 candidate |
| [FEAT-000074](../features/records/FEAT-000074.json) | Portable skill execution interface | v0.0.1 candidate |
| [FEAT-000075](../features/records/FEAT-000075.json) | Plugin capability interface | v0.0.1 candidate |
| [FEAT-000076](../features/records/FEAT-000076.json) | CLI discovery commands | v0.0.1 candidate |
| [FEAT-000077](../features/records/FEAT-000077.json) | CLI search commands | v0.0.1 candidate |
| [FEAT-000078](../features/records/FEAT-000078.json) | CLI inspection commands | v0.0.1 candidate |
| [FEAT-000079](../features/records/FEAT-000079.json) | CLI graph commands | v0.0.1 candidate |
| [FEAT-000080](../features/records/FEAT-000080.json) | CLI verification commands | v0.0.1 candidate |
| [FEAT-000081](../features/records/FEAT-000081.json) | CLI context commands | v0.0.1 candidate |
| [FEAT-000082](../features/records/FEAT-000082.json) | CLI status commands | v0.0.1 candidate |
| [FEAT-000083](../features/records/FEAT-000083.json) | CLI capability commands | v0.0.1 candidate |
| [FEAT-000084](../features/records/FEAT-000084.json) | Structured JSON output | v0.0.1 candidate |
| [FEAT-000085](../features/records/FEAT-000085.json) | Structured error reporting | v0.0.1 candidate |
| [FEAT-000086](../features/records/FEAT-000086.json) | Operation receipts | v0.0.1 candidate |
| [FEAT-000087](../features/records/FEAT-000087.json) | Revision guards | v0.0.1 candidate |
| [FEAT-000088](../features/records/FEAT-000088.json) | MCP server | v0.0.1 candidate |
| [FEAT-000089](../features/records/FEAT-000089.json) | MCP tools | v0.0.1 candidate |
| [FEAT-000090](../features/records/FEAT-000090.json) | MCP resources | v0.0.1 candidate |
| [FEAT-000091](../features/records/FEAT-000091.json) | MCP capability discovery | v0.0.1 candidate |
| [FEAT-000092](../features/records/FEAT-000092.json) | CLI and MCP behavioral parity | v0.0.1 candidate |
| [FEAT-000093](../features/records/FEAT-000093.json) | Harness-independent integration | v0.0.1 candidate |
| [FEAT-000094](../features/records/FEAT-000094.json) | SQLite FTS5 full-text search | v0.0.1 candidate |
| [FEAT-000095](../features/records/FEAT-000095.json) | Filename search | Deferred roadmap |
| [FEAT-000096](../features/records/FEAT-000096.json) | Path search | Deferred roadmap |
| [FEAT-000097](../features/records/FEAT-000097.json) | Metadata search | v0.0.1 candidate |
| [FEAT-000098](../features/records/FEAT-000098.json) | Content search | Deferred roadmap |
| [FEAT-000099](../features/records/FEAT-000099.json) | Entity search | v0.0.1 candidate |
| [FEAT-000100](../features/records/FEAT-000100.json) | Relationship search | v0.0.1 candidate |
| [FEAT-000101](../features/records/FEAT-000101.json) | Search filtering | v0.0.1 candidate |
| [FEAT-000102](../features/records/FEAT-000102.json) | Deterministic result ranking | v0.0.1 candidate |
| [FEAT-000103](../features/records/FEAT-000103.json) | Bounded context retrieval | v0.0.1 candidate |
| [FEAT-000104](../features/records/FEAT-000104.json) | Evidence-linked context packages | v0.0.1 candidate |
| [FEAT-000105](../features/records/FEAT-000105.json) | Graph traversal | v0.0.1 candidate |
| [FEAT-000106](../features/records/FEAT-000106.json) | Dependency exploration | Deferred roadmap |
| [FEAT-000107](../features/records/FEAT-000107.json) | Local web dashboard | Deferred roadmap |
| [FEAT-000108](../features/records/FEAT-000108.json) | Interactive graph visualization | Deferred roadmap |
| [FEAT-000109](../features/records/FEAT-000109.json) | Filesystem inventory explorer | Deferred roadmap |
| [FEAT-000110](../features/records/FEAT-000110.json) | Project explorer | Deferred roadmap |
| [FEAT-000111](../features/records/FEAT-000111.json) | Hardware and software dashboard | Deferred roadmap |
| [FEAT-000112](../features/records/FEAT-000112.json) | Historical change explorer | Deferred roadmap |
| [FEAT-000113](../features/records/FEAT-000113.json) | Search result evidence navigation | Deferred roadmap |
| [FEAT-000114](../features/records/FEAT-000114.json) | Read-only agent access | v0.0.1 candidate |
| [FEAT-000115](../features/records/FEAT-000115.json) | Explicit access authorization | v0.0.1 candidate |
| [FEAT-000116](../features/records/FEAT-000116.json) | Metadata access policies | v0.0.1 candidate |
| [FEAT-000117](../features/records/FEAT-000117.json) | Content access policies | v0.0.1 candidate |
| [FEAT-000118](../features/records/FEAT-000118.json) | Path inclusion policies | v0.0.1 candidate |
| [FEAT-000119](../features/records/FEAT-000119.json) | Path exclusion policies | v0.0.1 candidate |
| [FEAT-000120](../features/records/FEAT-000120.json) | Sensitive directory protection | v0.0.1 candidate |
| [FEAT-000121](../features/records/FEAT-000121.json) | Secret pattern detection | v0.0.1 candidate |
| [FEAT-000122](../features/records/FEAT-000122.json) | Multiple secret detection mechanisms | v0.0.1 candidate |
| [FEAT-000123](../features/records/FEAT-000123.json) | Sensitive content redaction | v0.0.1 candidate |
| [FEAT-000124](../features/records/FEAT-000124.json) | Fail-closed secret handling | v0.0.1 candidate |
| [FEAT-000125](../features/records/FEAT-000125.json) | Symlink and junction safety | v0.0.1 candidate |
| [FEAT-000126](../features/records/FEAT-000126.json) | Archive traversal protection | Deferred roadmap |
| [FEAT-000127](../features/records/FEAT-000127.json) | Archive expansion limits | Deferred roadmap |
| [FEAT-000128](../features/records/FEAT-000128.json) | Extraction resource isolation | Deferred roadmap |
| [FEAT-000129](../features/records/FEAT-000129.json) | Loopback-only service defaults | v0.0.1 candidate |
| [FEAT-000130](../features/records/FEAT-000130.json) | Service authentication | v0.0.1 candidate |
| [FEAT-000131](../features/records/FEAT-000131.json) | Request permission enforcement | v0.0.1 candidate |
| [FEAT-000132](../features/records/FEAT-000132.json) | Audit event logging | v0.0.1 candidate |
| [FEAT-000133](../features/records/FEAT-000133.json) | No raw secret exposure in outputs | v0.0.1 candidate |
| [FEAT-000134](../features/records/FEAT-000134.json) | Windows compatibility | v0.0.1 candidate |
| [FEAT-000135](../features/records/FEAT-000135.json) | Linux compatibility | v0.0.1 candidate |
| [FEAT-000136](../features/records/FEAT-000136.json) | macOS compatibility | v0.0.1 candidate |
| [FEAT-000137](../features/records/FEAT-000137.json) | Background scanning scheduler | Deferred roadmap |
| [FEAT-000138](../features/records/FEAT-000138.json) | Bounded worker concurrency | v0.0.1 candidate |
| [FEAT-000139](../features/records/FEAT-000139.json) | RAM budget enforcement | v0.0.1 candidate |
| [FEAT-000140](../features/records/FEAT-000140.json) | Storage budget enforcement | v0.0.1 candidate |
| [FEAT-000141](../features/records/FEAT-000141.json) | File size limits | Deferred roadmap |
| [FEAT-000142](../features/records/FEAT-000142.json) | Extraction timeouts | Deferred roadmap |
| [FEAT-000143](../features/records/FEAT-000143.json) | Extraction memory limits | Deferred roadmap |
| [FEAT-000144](../features/records/FEAT-000144.json) | Graceful cancellation | v0.0.1 candidate |
| [FEAT-000145](../features/records/FEAT-000145.json) | Interrupted scan recovery | Deferred roadmap |
| [FEAT-000146](../features/records/FEAT-000146.json) | Database transaction recovery | v0.0.1 candidate |
| [FEAT-000147](../features/records/FEAT-000147.json) | Database integrity checking | v0.0.1 candidate |
| [FEAT-000148](../features/records/FEAT-000148.json) | Index rebuilding | v0.0.1 candidate |
| [FEAT-000149](../features/records/FEAT-000149.json) | Resource usage diagnostics | v0.0.1 candidate |
| [FEAT-000150](../features/records/FEAT-000150.json) | Health monitoring | v0.0.1 candidate |
| [FEAT-000151](../features/records/FEAT-000151.json) | Structured diagnostic logs | v0.0.1 candidate |
| [FEAT-000152](../features/records/FEAT-000152.json) | Configuration validation | v0.0.1 candidate |
| [FEAT-000153](../features/records/FEAT-000153.json) | Native platform packaging | v0.0.1 candidate |
| [FEAT-000154](../features/records/FEAT-000154.json) | Automated unit testing | v0.0.1 candidate |
| [FEAT-000155](../features/records/FEAT-000155.json) | Integration testing | v0.0.1 candidate |
| [FEAT-000156](../features/records/FEAT-000156.json) | Security regression testing | v0.0.1 candidate |
| [FEAT-000157](../features/records/FEAT-000157.json) | Three-OS compatibility testing | v0.0.1 candidate |
| [FEAT-000158](../features/records/FEAT-000158.json) | Deterministic reproducibility testing | v0.0.1 candidate |
| [FEAT-000159](../features/records/FEAT-000159.json) | Free public CI verification | v0.0.1 candidate |
| [FEAT-000160](../features/records/FEAT-000160.json) | Dependency and license verification | v0.0.1 candidate |
| [FEAT-000161](../features/records/FEAT-000161.json) | Embeddable core library | v0.0.1 candidate |
| [FEAT-000162](../features/records/FEAT-000162.json) | Standalone intelligence service | v0.0.1 candidate |
| [FEAT-000163](../features/records/FEAT-000163.json) | REST API | v0.0.1 candidate |
| [FEAT-000164](../features/records/FEAT-000164.json) | Shared mechanical engine interfaces | v0.0.1 candidate |
| [FEAT-000165](../features/records/FEAT-000165.json) | Application adapter registration | v0.0.1 candidate |
| [FEAT-000166](../features/records/FEAT-000166.json) | Application-specific entity types | v0.0.1 candidate |
| [FEAT-000167](../features/records/FEAT-000167.json) | Application-specific observation providers | v0.0.1 candidate |
| [FEAT-000168](../features/records/FEAT-000168.json) | Adapter isolation | v0.0.1 candidate |
| [FEAT-000169](../features/records/FEAT-000169.json) | Second independent reference application | v0.0.1 candidate |
| [FEAT-000170](../features/records/FEAT-000170.json) | Integrated product distribution | v0.0.1 candidate |
| [FEAT-000171](../features/records/FEAT-000171.json) | Independent component distribution | v0.0.1 candidate |
| [FEAT-000172](../features/records/FEAT-000172.json) | Optional local embedding provider | Deferred roadmap |
| [FEAT-000173](../features/records/FEAT-000173.json) | Optional semantic search | Deferred roadmap |
| [FEAT-000174](../features/records/FEAT-000174.json) | Optional local LLM adapter | Deferred roadmap |
| [FEAT-000175](../features/records/FEAT-000175.json) | AI-generated suggestion isolation | Deferred roadmap |
| [FEAT-000176](../features/records/FEAT-000176.json) | Explicit federation authorization | Deferred roadmap |
| [FEAT-000177](../features/records/FEAT-000177.json) | Trusted computer registration | Deferred roadmap |
| [FEAT-000178](../features/records/FEAT-000178.json) | Remote capability discovery | Deferred roadmap |
| [FEAT-000179](../features/records/FEAT-000179.json) | Scoped federated queries | Deferred roadmap |
| [FEAT-000180](../features/records/FEAT-000180.json) | Federated evidence provenance | Deferred roadmap |
| [FEAT-000181](../features/records/FEAT-000181.json) | Portable JSON knowledge export | Deferred roadmap |
| [FEAT-000182](../features/records/FEAT-000182.json) | Validated knowledge import | Deferred roadmap |
| [FEAT-000183](../features/records/FEAT-000183.json) | Backup and restore | Deferred roadmap |
| [FEAT-000184](../features/records/FEAT-000184.json) | Versioned interoperability contracts | v0.0.1 candidate |
