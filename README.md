# mono-repo-blank-template

Installable templates module of the **A Elite Estrangeira Institute** platform: all blank templates in one organized repository, each with its own release.

The repository holds 169 blank-template folders: the platform and domain bases (Machinery, Electron, Capacitor, Blazor, Extractor, Banking, Cassino, Courtesan, Maturity) and 160 language templates, the complete producible set. Every language template carries a minimal entry point, the operator interlock standard, and its operating system support. The full compatibility matrix lives in `COMPATIBILITY.md`: 36 languages are global strong across Windows, Linux, Android, and iOS; 99 reach all four systems counting limited paths; the rest are desktop and server or server-only.

## Operating model

Work in this repository runs on tickets. Every step is a ticket with an ID and a priority — 1 EMERGENCY, 2 IMMEDIATE, 3 URGENT, 4 ROUTINE, 5 SCHEDULE. A response means the ticket is created and its number returned, and the ticket number is cited in every following communication: commits, releases, and status reports. Maintenance is scheduled with prior notice and never runs automatically. Security and integrity maintenance travels on its own tickets, separate from feature changes. A daily off-site backup protects the repository state.

## Compatibility with Institute Commander Elite

This model is compatible with Institute Commander Elite from the start. Tickets use the same fields the Commander displays — ticket ID, priority, recognized processes, and modifications — so a ticket from this repository loads into the Commander's cycle details without conversion. The interlock carries the same semantics as the Commander's input interlock: inputs locked during an active workflow, unlocked only for the program's own fill and send, released when the workflow completes, is stopped, or is disarmed. Ticket decisions use the same approval markers the Commander already processes, and ticket summaries keep the same short form the Commander forwards, so status from these templates reaches the operator through the same channel as every other checkpoint.

## Trajectory to production

- Platform Ticket 001 — Language folders created (priority 4 ROUTINE) — done: 160 language folders, 169 blank-template folders in total, the complete producible set.
- Platform Ticket 002 — Operating system compatibility matrix (priority 4 ROUTINE) — done: `COMPATIBILITY.md` plus per-template platform support.
- Platform Ticket 003 — Real interlock code in every template (priority 3 URGENT): working lock and unlock per language — inputs locked during a workflow, unlocked only for the program's own fill and send, released on stop or completion. Order: the 13 global-strong languages first, then the limited-path group, then desktop and server.
- Platform Ticket 004 — Runnable minimal application plus build and test proof per language (priority 3 URGENT): each folder builds and runs its minimal application with a passing test, verified per language in batches. No folder is production-ready before this proof.
- Platform Ticket 005 — Platform adapters for Android and iOS (priority 4 ROUTINE): the Android and iOS build path wired per template for the global and limited-path languages.
- Platform Ticket 006 — Continuous integration per folder (priority 4 ROUTINE): Windows and Linux build checks on every change; a failing folder blocks its own release only.
- Platform Ticket 007 — One signed release per template (priority 5 SCHEDULE): each production-ready template gets its own release and update feed.
- Platform Ticket 008 — Documentation and Institute framing (priority 5 SCHEDULE): per-template run instructions, repository About and topics, and the Institute module list kept in sync.
- Platform Ticket 009 — Maintenance model (priority 5 SCHEDULE): scheduled maintenance windows announced in advance, daily off-site backup, and security maintenance separated from feature work.
- Platform Ticket 010 — Production declaration (priority 5 SCHEDULE): the repository is declared production-ready when Platform Ticket 003 and Platform Ticket 004 are closed for every folder, Platform Ticket 005 is closed for the global tier, and continuous integration is green across the repository.
- Platform Ticket 011 — Spoken language support (priority 4 ROUTINE): every template carries local spoken-language data in `data/` with ISO 639-3 and BCP-47 codes, fuzzy search by name, country, and script, SVG assets per language, and a voice coverage field per language. The layer belongs to the A Elite Estrangeira Institute platform as a whole: every module loads the same local language data, fuzzy search, and SVG assets, so spoken-language support is identical across the platform; modules that work with aggregates by language, country, and script run the fuzzy search over those aggregates offline, and credentials are never read. Full specification in `SPOKEN-LANGUAGES.md`.
