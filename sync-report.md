pinned:   714ea2f9431179344ecd9bc673a9881a773c9f47
upstream: 8f482d7765591d86cdcdd295a55a1de1a4c74710
UP_TO_DATE=false

## Changed files in watched paths
CHANGELOG.md                                       |  233 +++
 common/AI-FUNCTIONS-CORE.md                        |  108 ++
 common/COMMON-CLI-quick-reference.md               |   52 +
 common/COMMON-CLI-recipes.md                       |  542 +++++++
 common/COMMON-CLI-skill-essentials.md              |   28 +
 common/COMMON-CLI.md                               |  546 +------
 ...UTHORING-CORE-eventstream-lifecycle-rest-api.md |  225 +++
 ...AM-AUTHORING-CORE-eventstream-resource-model.md |  418 ++++++
 ...UTHORING-CORE-operators-destinations-streams.md |  367 +++++
 common/EVENTSTREAM-AUTHORING-CORE.md               |  892 +-----------
 common/SQLDW-CONSUMPTION-CORE.md                   |    6 +-
 .../powerbi-authoring/.claude-plugin/plugin.json   |    8 +-
 .../powerbi-authoring/.github/plugin/plugin.json   |    7 +-
 .../common/COMMON-CLI-quick-reference.md           |   52 +
 .../powerbi-authoring/common/COMMON-CLI-recipes.md |  542 +++++++
 plugins/powerbi-authoring/common/COMMON-CLI.md     |  546 +------
 .../skills/powerbi-report-authoring/SKILL.md       |  411 ------
 .../powerbi-report-authoring/references/card.md    |  509 -------
 .../references/cartesian.md                        | 1497 --------------------
 .../references/conditional-formatting.md           |  640 ---------
 .../powerbi-report-authoring/references/map.md     |   96 --
 .../references/powerbi-desktop.md                  |  176 ---
 .../references/powerbi-report-author-cli.md        |   42 -
 .../skills/powerbi-report-cli/SKILL.md             |  261 ++++
 .../references/authoring-part-02.md                |  207 +++
 .../references/authoring-part-03.md                |  248 ++++
 .../references/authoring-part-04.md                |   66 +
 .../powerbi-report-cli/references/authoring.md     |  283 ++++
 .../references/authoring/authoring-workflows.md}   |   83 +-
 .../references/authoring/bookmark.md               |  478 +++++++
 .../references/authoring/button-part-02.md         |  349 +++++
 .../references/authoring/button-part-03.md         |  136 ++
 .../references/authoring/button.md                 |  295 ++++
 .../references/authoring/card-part-02.md           |  331 +++++
 .../references/authoring/card-part-03.md           |  246 ++++
 .../references/authoring/card.md                   |  130 ++
 .../references/authoring/cartesian-part-02.md      |  478 +++++++
 .../references/authoring/cartesian-part-03.md      |  326 +++++
 .../references/authoring/cartesian-part-04.md      |  398 ++++++
 .../references/authoring/cartesian.md              |  471 ++++++
 .../references/authoring}/color-strategy.md        |    6 +-
 .../authoring/conditional-formatting-part-02.md    |  292 ++++
 .../authoring/conditional-formatting-part-03.md    |  289 ++++
 .../authoring/conditional-formatting-part-04.md    |  375 +++++
 .../authoring/conditional-formatting-part-05.md    |  375 +++++
 .../authoring/conditional-formatting-part-06.md    |  306 ++++
 .../authoring/conditional-formatting-part-07.md    |  384 +++++
 .../references/authoring/conditional-formatting.md |  242 ++++
 .../references/authoring/custom-visuals.md         |  292 ++++
 .../references/authoring}/expressions.md           |  158 ++-
 .../references/authoring/field-parameters.md       |  112 ++
 .../references/authoring}/filter-pane.md           |   10 +-
 .../references/authoring}/filters.md               |   18 +-
 .../references/authoring}/formatting-overview.md   |   54 +-
 .../references/authoring/formatting-part-02.md     |   55 +
 .../references/authoring}/formatting.md            |  105 +-
 .../references/authoring}/image.md                 |    6 +-
 .../powerbi-report-cli/references/authoring/kpi.md |   59 +
 .../powerbi-report-cli/references/authoring/map.md |  311 ++++
 .../references/authoring/model-binding.md          |  165 +++
 .../references/authoring}/page-formatting.md       |   28 +-
 .../references/authoring/powerbi-desktop.md        |   52 +
 .../authoring/powerbi-report-author-cli-part-02.md |   69 +
 .../authoring/powerbi-report-author-cli.md         |  236 +++
 .../references/authoring/preview-part-02.md        |  338 +++++
 .../references/authoring/preview-part-03.md        |   66 +
 .../references/authoring/preview-part-04.md        |   47 +
 .../references/authoring/preview.md                |  299 ++++
 .../references/authoring/re-theming-part-02.md}    |  142 +-
 .../references/authoring/re-theming-part-03.md     |   93 ++
 .../references/authoring/re-theming.md             |   26 +
 .../references/authoring}/screenshot-review.md     |   17 +-
 .../references/authoring}/shape.md                 |   34 +-
 .../references/authoring/slicers-part-02.md        |  443 ++++++
 .../references/authoring}/slicers.md               |  295 +---
 .../references/authoring}/table.md                 |  110 +-
 .../references/authoring}/textbox.md               |    7 +
 .../references/authoring/theming-part-02.md        |  159 +++
 .../references/authoring}/theming.md               |  161 +--
 .../references/authoring}/version-control.md       |   33 +-
 .../references/design.md}                          |  119 +-
 .../references/design}/accessibility.md            |   26 +-
 .../references/design}/anti-patterns.md            |   23 +-
 .../references/design}/archetype-composition.md    |    0
 .../design}/archetypes/analytical-canvas.md        |   34 +-
 .../archetypes/comparative-benchmark-part-02.md    |  144 ++
 .../design}/archetypes/comparative-benchmark.md    |  166 +--
 .../design}/archetypes/executive-summary.md        |   30 +-
 .../design}/archetypes/narrative-story.md          |   32 +-
 .../design}/archetypes/operational-monitor.md      |   29 +-
 .../references/design}/assets/base.json            |    0
 .../references/design}/brownfield.md               |   22 +-
 .../references/design}/chart-selection.md          |   17 +-
 .../references/design}/color.md                    |   27 +-
 .../references/design/design-brief-part-02.md}     |  211 +--
 .../references/design/design-brief.md              |  209 +++
 .../references/design}/interactivity.md            |   44 +-
 .../references/design}/layout.md                   |   21 +-
 .../references/design}/pre-flight-checklist.md     |   26 +-
 .../references/design}/signatures.md               |   25 +
 .../references/design}/tone-catalog.md             |   18 +
 .../references/design}/typography.md               |   19 +-
 .../references/design/visual-cookbook-part-02.md   |  219 +++
 .../references/design}/visual-cookbook.md          |  245 +---
 .../references/management-part-02.md               |  425 ++++++
 .../references/management-part-03.md               |   77 +
 .../references/management-part-04.md               |  243 ++++
 .../powerbi-report-cli/references/management.md    |  178 +++
 .../references/planning-part-02.md                 |  280 ++++
 .../powerbi-report-cli/references/planning.md      |  452 ++++++
 .../skills/powerbi-report-management/SKILL.md      |  540 -------
 .../skills/powerbi-report-planning/SKILL.md        |  580 --------
 .../skills/semantic-model-authoring/SKILL.md       |  475 ++-----
 .../references/connection-binding.md               |  208 ---
 .../references/create-model.md                     |   75 +
 .../references/dax-guidelines.md                   |  343 -----
 .../references/dax-perf-decision-guide.md          |  384 -----
 .../references/dax-perf-patterns.md                |  814 -----------
 .../references/direct-lake-guidelines.md           |   77 -
 .../semantic-model-authoring/references/kb/dax.md  |  229 +++
 .../references/kb/modeling-standards.md            |  143 ++
 .../semantic-model-authoring/references/kb/pbip.md |  152 ++
 .../references/kb/service-apis.md                  |  116 ++
 .../semantic-model-authoring/references/kb/tmdl.md |  292 ++++
 .../references/manage-model.md                     |   81 ++
 .../references/metadata-discovery.md               |  184 ---
 .../references/modeling-guidelines.md              |  279 ----
 .../references/modify-model.md                     |   60 +
 .../references/naming-conventions.md               |  114 --
 .../references/optimize-for-ai.md                  |   59 +
 .../references/optimize-performance.md             |   63 +
 .../semantic-model-authoring/references/pbip.md    |  119 --
 .../references/review-model.md                     |   80 ++
 .../references/semantic-model-ai-readiness.md      |  145 --
 .../references/semantic-model-rest-api.md          |  494 -------
 .../references/test-model.md                       |   72 +
 .../references/tmdl-guidelines.md                  |  581 --------
 137 files changed, 17220 insertions(+), 11898 deletions(-)

## New CHANGELOG entries
## [Unreleased]

## [0.3.25] - 2026-12-10


### Added
- **`fabric-iq`** -- new focused plugin combining existing `fabriciq`
  exploration with the new `context-authoring-cli` skill. `context-authoring-cli`
  ships only in `fabric-iq`; `fabric-skills` keeps `fabriciq`.
- **`context-authoring-cli`** -- create and manage semantic-model topics,
  or distill topic guidance from model metadata, Verified Answers, reports,
  and Fabric apps.
- **`context-authoring-cli`** -- author SQL, DAX, and KQL query templates
  for a Data Agent's existing data sources. Templates are saved on the
  Data Agent, not on the semantic model.
- **`context-authoring-cli`** -- its helper scripts need only Python 3 and the
  Azure CLI, so the skill also runs in Linux environments without PowerShell.

## [0.3.24] - 2026-12-03


### Added
- **`eventhouse-cli`** -- new `table-shortcuts` mode: create, list, inspect and delete OneLake table shortcuts in a KQL database, so a Lakehouse, Warehouse or other KQL database table can be queried with `external_table()` without copying it. Each create is followed to completion and failures are reported with the service's error code; query acceleration can be turned on or off afterwards.

### Changed
- **`semantic-model-authoring`** - reorganized around task-specific workflows, with a stronger focus on guidance and standards for building, reviewing, and maintaining well-designed Power BI semantic models.
- `spark-cli` adds pandas and PySpark AI Functions guidance for text, images and PDFs, including runtime setup, model selection, structured output and the direct OpenAI client. Code-only requests return inline code without execution or unrequested files.
- `sqldw-cli` adds Warehouse AI Functions guidance for bounded previews and persisted enrichment, with input limits, throughput caveats, NULL/error handling and verification of saved results.
- `sqldb-cli` distinguishes native T-SQL chunking and embedding functions from Spark and Warehouse AI Functions and explains the external-model prerequisite.
- `dataflows-cli` links to official Dataflow Gen2 `FabricAI.Prompt` documentation without offering AI authoring or execution workflows.
- **`semantic-model-authoring`** - strengthened DAX validation for unexpected result shapes, blank-row retention, top-N ties and totals, multi-column filters, and time-intelligence boundaries.

### Removed
- **Legacy editor rules** -- Cursor and Windsurf now use the shared `AGENTS.md`
  instructions instead of `.cursorrules` and `.windsurfrules`. For manual setups,
  use `AGENTS.md` at your project root.

### Fixed
- `sqldb-cli` keeps general SQL database queries, changes and diagnostics in scope when routing questions about native AI functions.

## [0.3.23] - 2026-11-19

### Added
- **`plan-cli`** -- Create, rename, update descriptions and delete Microsoft
  Fabric Plan items, with explicit target selection and completion checks.
  Read and validate saved Plan definitions, or summarize Plan visuals as prose
  or JSON from supplied values or an authorized host reader. Summaries preserve
  the supplied labels, units and coverage without calculating new figures.
  Narratives, definitions, sheets, visuals and model bindings remain read-only.

### Changed
- **`activator-cli`** -- Answer "when did my alert fire?" through the public
  Activator `queryActivations` API, using read-only KQL for activation history
  and per-rule counts. Answers state the checked time window and claim a rule
  never fired only after checking its full history.
- **`fabriciq`** -- Read relevant model-authored topics before answering Power BI
  questions, including topic bodies omitted from schema overviews, while
  preserving verified-answer precedence.

## [0.3.22] - 2026-11-12

### Added
- **`fabric-policies-cli`** -- discover current Fabric governance policies and
  updates from official documentation, then translate intent into PolicySet
  configurations using verified contracts. Resolve scenario objects and required
  roles through read-only discovery, present one reviewable plan, and execute its
  API lifecycle only after explicit approval. Respect offline requests, keep
  unverified APIs design-only, and propose weekly knowledge updates for review.

### Fixed
- Correct `spark-cli` job-history requests to paginate retained runs before
  client-side sorting and recent-run selection, rather than using an
  undocumented server-side limit.
- Correct `deployment-pipelines-authoring-cli` Warehouse definition retrieval
  guidance and distinguish deployment support from feature-specific preview
  qualifications without inferring production readiness.
- MCP registration scripts now require `-AllowInsecureHttp` / `--allow-insecure-http` for non-loopback HTTP endpoints; use HTTPS, or explicitly opt in only on a trusted network.

## [0.3.21] - 2026-11-05

### Added
- **`databasehub-cli`** -- added read-only database estate inventory,
  cross-engine health, issues and suggestions, and security posture analysis
  through Entra-authenticated Fabric APIs.

### Changed
- **`ontology-cli`** -- the unified Microsoft Fabric Ontology skill is now named `ontology-cli`. This is a breaking skill-ID rename: replace explicit `fabriciq-ontology-cli` invocations with `ontology-cli`. Natural-language Ontology requests continue to route to its authoring and consumption modes.
- **`ontology-cli`** -- asking a question about a new-experience (V2) Fabric Ontology now goes straight to the ontology's own agent endpoint, which resolves your wording against the ontology model, queries the bound data, and returns a plain-language answer. It can also return grounded, runnable KQL, SQL, DAX or Python when you name the language and execution target. During preview, this path requires delegated user sign-in; service principals are not supported. CLI authoring remains limited to legacy V1 definitions and cannot create or upgrade V2 items.
- `project-osmos` shows its run card and follow-up, pause/resume, deletion, and feedback guidance together immediately after a successful start or resume response, before further task operations or acting on follow-ups, while preserving confirmation and execution-capacity safeguards.
- `project-osmos` reads task status/messages, reports progress, then returns control to the user. The startup handoff and later progress checks remain available when browser launch fails.
- `project-osmos` selects existing tasks from conversation or recovery context, asks for confirmation when ambiguous, and distinguishes resuming a run from sending a follow-up message.
- `project-osmos` handles explicit Resume requests for completed tasks using the same task's run endpoint. Offline request planning stays offline across follow-up turns unless the user explicitly authorizes live execution.
- `project-osmos` keeps task-splitting and medallion-build requests assigned to Osmos in one task across all requested layers and entities, rather than substituting an architecture-planning workflow.
- `project-osmos` preserves message IDs and submission-state recovery guidance when a custom continuation transport raises a network or incomplete-response error, without retrying or switching transports.

### Removed
- **`ontology-cli`** -- the consumption mode no longer reads an Ontology's definition and hand-writes a source query for Lakehouse, Warehouse, or Eventhouse. That path skipped the Ontology agent's grounding and validation. For supported new-experience Ontologies, ask the Ontology directly; when you request runnable code, the answer is grounded in its real bindings.
- **`ontology-cli`** -- V1 Ontologies no longer support natural-language consumption. The skill stops without querying and tells you to upgrade or recreate the item in the new Ontology experience; it never substitutes a legacy or hand-written source query.

### Fixed
- **`ontology-cli`** -- response-capture examples preserve the prepared question or schema request instead of replacing it with a discovery request.
- **`ontology-cli`** -- validates absolute PowerShell request-file paths before contacting the Ontology Agent, preventing malformed requests when the shell and .NET working directories differ.
- **`ontology-cli`** -- legacy authoring validates Eventhouse binding identities before confirmation, preventing a KQL database ID from being used where the parent Eventhouse item ID is required.
- **`ontology-cli`** -- preserves the saved Ontology Agent answer when a streamed response is followed by a progress notification, without repeating the billed request.
- **`ontology-cli`** -- honors explicit verbatim schema requests by constructing and checking replies against the saved service text, preserving identifiers instead of abbreviating them or switching to a summary.
- **`ontology-cli`** -- includes the complete authoring change-set preview, including retained parts, in the final confirmation message instead of leaving it only in earlier output.
- **`ontology-cli`** -- submits confirmed authoring request files without Windows JSON-quoting loss and reads definitions back in the same PowerShell process; a failed write requires fresh confirmation before another attempt.
- `project-osmos` rejects invalid Lakehouse URLs before authentication or execution and may request a valid URL for the intended environment without automatically switching targets. It returns the complete requested offline plan on each follow-up turn; explanation-only requests do not authenticate or change saved task state.
- `project-osmos` uses canonical task endpoints; existing tasks keep their IDs and history without migration.
- `project-osmos` checks workspace capacity before execution, explains trial-capacity restrictions and unknown eligibility, and keeps read-only task inspection available. Generic Spark failures no longer trigger an automatic retry.
- `project-osmos` rejects untrusted saved task hosts and redirects, and stops saved-task execution when the workspace no longer has a capacity assignment.
- `project-osmos` retains follow-up message recovery IDs when a transport or run-conflict lookup fails, distinguishing an unconfirmed submission from a message already posted.
- `project-osmos` also preserves follow-up recovery context for truncated HTTP responses and refuses redirects during capacity metadata checks.
- `project-osmos` preserves saved tenant and capacity context in PowerShell check-only preflight, validates saved backend routes separately from browser URLs, and distinguishes missing capacity assignments from unknown SKU eligibility.
- `project-osmos` handles selected Fabric targets, authentication and same-task continuation in one skill, without an additional plugin or token library. Existing saved routing remains usable; production capacity policy stays scoped to production.
- `project-osmos` preserves the target from a Lakehouse URL or saved routing through credential refresh, task links and uploads, without silently substituting production.
- `project-osmos` stops execution, including standalone capacity checks, when the current workspace capacity assignment is unreadable, missing or invalid; acknowledging unknown SKU eligibility cannot bypass that check. Capacity-SKU read timeouts leave eligibility unknown and require explicit acknowledgment.
- **`git-integration-operations-cli`** - Generates or condenses Fabric Git
  commit comments to the API's 300-character maximum before submission,
  validates externally supplied pipeline comments locally, and handles
  synchronous, asynchronous, throttled and failed commit responses explicitly.

## [0.3.20] - 2026-10-29

### Added
- **`onelake-catalog-cli`** -- one skill for the OneLake catalog. It picks the right mode from your request: the four existing governance modes (tenant-admin and data-owner audits and guarded remediation of domains, workspace assignment, capacity, labels, tag definitions, workspace tags, certification, refresh and item identity), and a new **curate** mode that helps item owners make Microsoft Fabric items easier to find by suggesting a description, display name, and tags based on the item's content, plus descriptions for its tables and columns, and applying each suggestion only after the owner reviews and confirms it. Curate works on one item, a list of items, or one workspace. Governance audits report description and tag coverage; to fix the gaps you pick, they hand off to curate, which still asks you to approve every suggestion.

### Changed
- **Skill and plugin paths** -- governance moved from `skills/onelake-catalog-govern-cli` to `skills/onelake-catalog-cli` with its references at the same relative paths. Anything pinning the old path moves to the new one. Item descriptions, display names and item tags are now written only by curate mode; governance keeps workspace tags and tenant tag definitions, and no longer writes item descriptions or item tags itself.

### Removed
- **`onelake-catalog-govern-cli`** -- replaced by the governance modes of `onelake-catalog-cli`. Existing governance prompts keep working.

## [0.3.19] - 2026-10-01

### Changed
- **`synapse-migration`** -- Dedicated SQL Pool-to-Lakehouse migrations can now optionally repoint exact dependent Azure Data Factory and Synapse procedure callers after their generated Fabric notebooks are ready, while preserving explicit approval and no-automatic-execution safeguards.
- **`powerbi-report-cli`** -- mandatory validation screenshots now use a
  temporary per-run directory under the local application-data location when no
  validation location is supplied. Explicit save/export/keep destinations are
  retained, while project or synchronized locations receive an exposure warning.
- **`powerbi-report-cli`** -- multi-turn publish workflows reduce repeated
  workspace, item, file, and semantic-model discovery while preserving binding
  validation. Definition downloads retain the required `?format=PBIR` query,
  and publish flows resolve the supplied workspace name before asking how to
  handle the semantic model.
- **`powerbi-report-cli`** -- locked-spec planning now reuses a complete schema
  and page plan supplied in the request instead of redundantly inspecting an
  unrelated local report project.
- **`powerbi-report-cli`** -- greenfield build-and-publish requests now stop at
  the locked-spec approval barrier until the user approves in a later reply.

### Fixed
- **`synapse-migration`** -- generated Fabric notebooks are now rejected before publication when their parameter handling could accept missing required values, mis-handle SQL NULL, or alter source behavior.
- **`synapse-migration`** -- Dedicated Pool discovery now handles incomplete DACPAC scripting safely, schema deployment is resumable without altering incompatible existing targets, notebook publication validates persisted definitions, and approved special-character columns are supported in new Delta tables.
- **`synapse-migration`** -- Dedicated Pool procedures containing dynamic SQL, cursors, or control-flow loops now remain in manual review instead of being treated as automatic conversion candidates.
- **`synapse-migration`** -- Dedicated Pool migrations now provide clearer progress and resumable recovery for large conversions while preserving detailed audit evidence.
- **`powerbi-report-cli`** -- corrected split-reference navigation so report
  authoring, formatting, preview, theming, and management guidance resolves to
  the physical continuation file that contains each referenced section.

## [0.3.18] - 2026-09-24

### Added
- **`skills/powerbi-report-cli`** -- added detailed guidance for same-report
  drillthrough, bookmarks, buttons and actions, custom visuals, field parameters,
  KPI visuals, semantic-model binding, and Desktop or service preview workflows.
- **`project-osmos`** — run complex, long-running Fabric and OneLake data-engineering outcomes from local agents with safe intake, continuation, and task lifecycle guidance; Fabric portal Copilot explains current availability and how to install the Skills for Fabric marketplace in GitHub Copilot CLI.

### Changed
- **`powerbi-report-cli`** -- strengthened planning, design, authoring, validation, screenshot review, and Fabric publishing guidance, including safer preview routing and pre-publish model-binding checks
- **`powerbi-report-cli`** -- routes normal Desktop work through
  `powerbi-report-author preview` and adds model-aware reload guidance with the
  required semantic-model processing, DAX verification, and rendered review.
- **`synapse-migration`** now migrates dedicated SQL pools in Synapse workspaces or standalone deployments to Fabric Lakehouse as schema and code artifacts without source rows, or to Fabric Warehouse with compatibility assessment, security migration, validation, and optional separately approved data movement.

### Fixed
- **`powerbi-report-cli`** -- fixed broken reference anchors and made the
  planning contract continuation mandatory before producing an approved report
  specification; split-guide navigation now names the continuation file instead
  of linking to headings that are not present in the current document.

## [0.3.17] - 2026-09-17

### Added
- **`skills/semantic-model-authoring`** -- adds guidance for creating, editing, reordering, renaming, and deleting Power BI field parameters through the modeling MCP or TMDL.
- **`powerbi-report-cli`** -- one Power BI report skill covering the whole report item. It picks the right mode from your request: planning for requirements, scope and the approval gate; design for tone, page archetype, chart choice, layout, colour, typography and accessibility; authoring for local PBIR/PBIP page, visual, filter, slicer, theme and formatting edits plus PBIR validation and Power BI Desktop verification; and management for publishing, rebinding and updating report items in Fabric.

### Changed
- **`powerbi-authoring` bundle** -- now ships the single `powerbi-report-cli` skill in place of the four separate Power BI report skills. Existing report prompts keep working and you no longer need to pick a skill per phase; ask for the report outcome you want and the skill selects the mode.
- **FabricIQ MCP server** -- the endpoint moved from `https://api.fabric.microsoft.com/v1/mcp/fabricaihub/integrations/m365` to `https://fabriciq.svc.cloud.microsoft/v1/mcp/fabriciq`, and the required routing header changed from `X-VARIANTS: Fabric.Routing.PowerBIDataExploration` to `X-VARIANTS: Fabric.Routing.FabricIQ.V1`. Your existing token keeps working: the new endpoint accepts both the Power BI audience (`https://analysis.windows.net/powerbi/api`) and the Fabric audience (`https://api.fabric.microsoft.com`), so nothing needs re-minting. The bundled configuration is already updated; if you registered FabricIQ by hand in your own MCP client config, re-register it with the new URL and header — the MCP setup instructions have the updated commands.
- **FabricIQ skill and agent** -- the `ResolveReportIdFromUrl(url)` tool is replaced by `ResolveFabricItem(fabricItemId=<guid-or-url>)` on the new endpoint. It accepts a bare item GUID (preferred) as well as a supported Fabric or Power BI artifact URL, and returns the canonical `fabricItemId`, `itemType`, `workspaceId` when known, plus optional next-step instructions. The other FabricIQ tools (`DiscoverArtifacts`, `GetReportMetadata`, `GetSemanticModelSchema`, `ValueSearch`, `ExecuteQuery`) are unchanged, so the rest of the documented workflow is unaffected.
- **APM packaging** -- installing the collection, or the FabricIQ skill on its own, now registers the new endpoint and routing header.

### Removed
- **`powerbi-report-authoring`**, **`powerbi-report-design`**, **`powerbi-report-management`** and **`powerbi-report-planning`** -- replaced by the matching modes of `powerbi-report-cli`. This is a **rename as well as a merge**: the four skills carried no access-method suffix and the merged skill adds the `-cli` discriminator, so if you pin any of those four skills by name, switch to `powerbi-report-cli`.

### Fixed
- **FabricIQ lost automatic Azure CLI sign-in in Claude Code** — the bundled plugin attaches a native Azure CLI `headersHelper` to its remote MCP servers by matching the Fabric API host. Because FabricIQ now answers on its own service host, it no longer matched and was shipped as the only remote server in the bundle with no way to authenticate, so its tools failed to connect after install. Host detection now covers the FabricIQ endpoint as well, and all three bundled remote MCP servers again sign in from your existing `az login` with no extra prompt.
- **Claude Desktop registration was broken for every MCP server, not just FabricIQ** -- the provided registration scripts wrote a bridge entry invoking `@anthropic/mcp-proxy`, which is not a published npm package, so the generated configuration could never start. They now write a pinned `mcp-remote` entry and forward the routing header and bearer token through its `--header` flag, which is what FabricIQ needs to authenticate.
- **The registration scripts no longer write a Claude credential that cannot work** -- when asked for API-key authentication they produced `Authorization: api-key <key>`, which is not a real authentication scheme, and when asked for bearer authentication without a token they wrote the literal text `${FABRIC_MCP_TOKEN}` as the credential, because Claude passes those values through unchanged instead of substituting them. Both cases now skip the header and tell you exactly what to re-run, so a broken sign-in surfaces immediately instead of as a confusing connection failure later.
- **Manual VS Code setup instructions** -- the example used the legacy `github.copilot.chat.mcpServers` setting and omitted the routing header and token, so following it produced a server that connected and then failed on every call. It now shows the current `mcp.json` `servers` shape with a `headers` object and a prompted, password-masked token input.

## [0.3.16] - 2026-09-10

### Added
- Added a root `apm.yml` plus a generated `skills/<name>/apm.yml` for every skill, so a user can install a single skill with `apm install microsoft/skills-for-fabric --skill <name>` instead of a whole plugin bundle.
- Documented the APM bootstrap and the single-skill install flow, including the scope difference between Copilot CLI (`-g`, `~/.copilot/mcp-config.json`) and VS Code (project scope, `.vscode/mcp.json`).

### Changed
- Corrected the MCP setup reference in `sqldw-cli` to link the `mcp-setup/README.md` file rather than the directory, so the link resolves for a single installed skill.

### Fixed
- The `fabric-skills` plugin reuses Azure CLI sign-in for remote MCP connections in local Claude Code. Added matching Codex configuration and guidance for older registrations, without copying access tokens or registering another OAuth application.
- Improved plugin installation compatibility with older Claude Code versions.

## [0.3.15] - 2026-09-04


### Added
- **`skills/sqldw-cli`** -- added a read-only Capacity Metrics workflow that discovers the installed metrics model, adapts to timestamped or fixed-window schema variants, identifies costly Warehouse and Lakehouse SQL endpoint items, and analyzes every Query Insights request overlapping the Capacity Metrics spike range. Results keep fixed-window capacity health separate from broader item history, disclose timeframe and 30-day Query Insights limits, and treat SQL statement candidates as best-effort correlation because Capacity Metrics Operation Id and Query Insights `distributed_statement_id` are different identifiers.
- **`onelake-catalog-govern-cli`** -- audits and safely remediates Microsoft Fabric OneLake catalog governance across domains, workspaces, capacities, protection, and curation, with separate permission-aware modes for tenant admins and data owners.

### Changed
- **`skills/sqldw-cli`** -- expanded composite diagnostics for failed and canceled requests, SQL pool pressure, resource concentration, Lakehouse table health, performance regressions, optimization targets, and user/application activity. Custom SQL pool guidance now uses recurring historical contention and stable application classifiers rather than converting Capacity Metrics CU seconds or Query Insights CPU milliseconds into pool percentages.
- **`skills/sqldw-cli`** -- made operations follow-ups user-facing: results now turn evidence into concrete actions on the investigated workload, SQL item, capacity, or correlation report, while retaining timezone, retention, lag, and confidence caveats as limitations rather than skill-development suggestions.

### Fixed
- **`skills/sqldw-cli`** -- corrected pressure intervals to use the complete pool-state event stream and exact pool matching, included canceled requests in non-success analysis, limited Lakehouse health checks to Lakehouse SQL analytics endpoints, and stopped recommending result-set caching while the feature is unavailable.
- **`skills/sqldw-cli`** -- retained command-less and legitimate Query Insights-referencing requests in historical custom-pool profiles, excluding only agent-labeled diagnostics, and widened duration and CPU aggregation to `bigint`.
- **`semantic-model-authoring`** -- preserves existing Prep data for AI configuration during unrelated semantic model edits and uses the Power BI modeling MCP for read-only metadata discovery when available.
- `synapse-migration` now handles Dedicated SQL Pool DACPAC and zipped SQL-project schema and code migrations more reliably, validates generated Spark SQL, safely resumes interrupted operations, and isolates concurrent migrations across multiple datamarts.


## Guidance-level diff (semantic-model-authoring)
diff --git a/plugins/powerbi-authoring/skills/semantic-model-authoring/SKILL.md b/plugins/powerbi-authoring/skills/semantic-model-authoring/SKILL.md
index 1b2efb1..3ba9cf3 100644
--- a/plugins/powerbi-authoring/skills/semantic-model-authoring/SKILL.md
+++ b/plugins/powerbi-authoring/skills/semantic-model-authoring/SKILL.md
@@ -1,6 +1,6 @@
 ---
 name: semantic-model-authoring
-description: "Manages Power BI semantic models, including tables, columns, measures, relationships, DAX authoring and tuning, Import, DirectQuery and Direct Lake designs, sources, connections, permissions, refresh, and deployment. Load this skill before acting on a semantic model, unless it is part of publishing a PBIP project, which powerbi-report-management owns. For natural-language data questions use fabriciq; for visuals use powerbi-report-authoring."
+description: "Creates, inspects, modifies Power BI semantic models in Fabric, Desktop or PBIP/TMDL: DAX, metadata, AI readiness, best-practice reviews, connections, refresh, permissions, deployment. Load before any semantic-model operation, even read-only. Report authoring and PBIP reload/preview belong to powerbi-report-cli; business-data questions to fabriciq."
 ---
 
 > **Telemetry — MANDATORY.** Every `api.fabric.microsoft.com` call must carry
@@ -10,410 +10,147 @@ description: "Manages Power BI semantic models, including tables, columns, measu
 > **CRITICAL NOTES**
 > 1. To find the workspace details (including its ID) from workspace name: list all workspaces and, then, use JMESPath filtering
 > 2. To find the item details (including its ID) from workspace ID, item type, and item name: list all items of that type in that workspace and, then, use JMESPath filtering
-> 3. Always consider the [Tool selection priority](#tool-selection-priority) when choosing which tool to use for each operation. Do not default to TMDL edits or `az rest` if MCP is available and connected to the target model.
-
-# Power BI Semantic Model Authoring — CLI Skill
-
-## Workflow Selector
-
-Use this decision tree to route to the correct workflow based on user intent:
-
-| User wants to...                                                                | Workflow                                                                             |
-| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
-| Create a semantic model from scratch                                            | [Create new semantic model](#workflow-create-new-semantic-model)                     |
-| Inspect or discover model metadata (tables, columns, measures, relationships)   | [Discover Semantic Model Metadata](#workflow-discover-semantic-model-metadata)      |
-| Add/edit semantic model objects (e.g. measures, tables, columns, relationships) | [Modify an Existing Model](#workflow-modify-an-existing-model)                       |
-| Write or refactor DAX code                                                      | [Modify an Existing Model](#workflow-modify-an-existing-model)                       |
-| Improve DAX query or measure performance                                        | [Optimize DAX Performance](#workflow-optimize-dax-performance)                       |
-| Analyze semantic model against best practices                                   | [Analyze Best Practices](#workflow-analyze-best-practices)                           |
-| Prepare a semantic model for AI consumption (Copilot / Data Agents)             | [Semantic Model AI Readiness](#workflow-semantic-model-ai-readiness)                 |
-| Deploy a model to a Fabric workspace                                            | [Deploy to Fabric](#workflow-deploy-to-fabric)                                       |
-| Refresh a semantic model                                                        | [Refresh Semantic Model](#workflow-refresh-semantic-model)                           |
-| Configure data sources, parameters, or permissions                              | [Manage Semantic Model in Fabric](#workflow-manage-semantic-model-in-fabric)         |
-| Bind a semantic model to a Fabric connection (or unbind)                        | [Bind Semantic Model to a Connection](#workflow-bind-semantic-model-to-a-connection) |
-| Export / Get semantic model definition as PBIP                                  | [Export to PBIP](#workflow-export-to-pbip)           |
-
-## Table of Contents
-
-Load these references on demand when a workflow step requires them. Do not load all at once.
-
-| Topic                            | Reference                                                                          | When to load                                                                                |
-| -------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
-| Modeling Best Practices          | [modeling-guidelines.md](./references/modeling-guidelines.md)                      | Before creating or editing any model                                                        |
-| Naming Conventions               | [naming-conventions.md](./references/naming-conventions.md)                        | When naming or renaming tables, columns, measures                                           |
-| Direct Lake Modeling             | [direct-lake-guidelines.md](./references/direct-lake-guidelines.md)                | When model connects to OneLake                                                              |
-| TMDL Editing                     | [tmdl-guidelines.md](./references/tmdl-guidelines.md)                              | Before generating or editing any TMDL file                                                  |
-| PBIP Projects                    | [pbip.md](./references/pbip.md)                                                    | When working with PBIP folders                                                              |
-| DAX Language                     | [dax-guidelines.md](./references/dax-guidelines.md)                                | When writing or reviewing any DAX code                                                      |
-| Metadata Discovery (DAX INFO functions) | [metadata-discovery.md](./references/metadata-discovery.md)                 | When discovering model metadata via DAX INFO functions (see [Workflow: Discover Semantic Model Metadata](#workflow-discover-semantic-model-metadata)) |
-| DAX Performance Decision Guide   | [dax-perf-decision-guide.md](./references/dax-perf-decision-guide.md)              | Start here when optimizing DAX                                                             |
-| DAX Performance Pattern Catalog  | [dax-perf-patterns.md](./references/dax-perf-patterns.md)                          | Load on demand after the decision guide identifies candidate patterns                       |
-| Semantic Model AI Readiness                | [semantic-model-ai-readiness.md](./references/semantic-model-ai-readiness.md)                          | When preparing a model for Copilot or Data Agents                                           |
-| Semantic Model REST API          | [semantic-model-rest-api.md](./references/semantic-model-rest-api.md)              | When using `az rest` for TMDL CRUD, refresh, parameters, permissions, or property retrieval |
-| Connection Binding               | [connection-binding.md](./references/connection-binding.md)                        | When binding/unbinding a semantic model to a Fabric data connection (gateway, cloud, VNet, automatic, none) |
-| Finding Workspaces/Items         | [COMMON-CLI.md](../../common/COMMON-CLI.md#finding-workspaces-and-items-in-fabric) | When resolving workspace/item IDs                                                           |
-| Fabric Control-Plane API         | [COMMON-CLI.md](../../common/COMMON-CLI.md#fabric-control-plane-api-via-az-rest)   | When using `az rest` patterns, LRO, pagination                                              |
-| Authentication                   | [COMMON-CLI.md](../../common/COMMON-CLI.md#authentication-recipes)                 | When authenticating with `az login`                                                         |
-| Authentication & Token Acquisition | [COMMON-CORE.md § Authentication & Token Acquisition](../../common/COMMON-CORE.md#authentication--token-acquisition) | Wrong audience = 401; read before any auth issue |
-| Core Control-Plane REST APIs | [COMMON-CORE.md § Core Control-Plane REST APIs](../../common/COMMON-CORE.md#core-control-plane-rest-apis) | Includes pagination, LRO polling, and rate-limiting patterns |
-| Definition Envelope              | [ITEM-DEFINITIONS-CORE.md](../../common/ITEM-DEFINITIONS-CORE.md#semanticmodel)    | When building TMDL definition payloads                                                      |
-| Examples                         | [Examples](#examples)                                                              | Reference end-to-end walkthroughs. |
+> 3. Always consider the [Tool selection priority](#tools) when choosing which tool to use for each operation. Do not default to TMDL edits or direct REST API calls if MCP supports the requested operation and is connected to the target model.
+> 4. For operations not exposed by the modeling tools, call the REST API using available tools (see [Service API calls](#service-api-calls)). Verify the authenticated identity and target access before proceeding.
+> 5. For Power BI Report edits in the same task: use `powerbi-report-cli` for report authoring, PBIP reload and rendered-page review. If TMDL also changed, follow its model-aware reload workflow. This skill still owns model edits, processing and DAX verification. For model-only work, follow the reload steps below; PBIP alone is not a reason to invoke the report skill.
 
----
-
-## Tool Selection Priority
-
-Priority order (highest first):
-
-1. **Tier 1 — `powerbi-modeling-mcp` MCP is registered** -> Use MCP for authoring (new or edit) operations against the model from any source: Power BI Desktop, Fabric workspace, or local PBIP folder. MCP is the most reliable and full-featured way to edit semantic models, with immediate effect on the live model and no risk of TMDL desync.
-
-   **Important:** In case of dynamic search tools is available (e.g. `tool_search_tool_regex`) search for an available MCP server matching the pattern `powerbi-modeling-mcp`.
-
-   **This includes BOTH writes AND reads/inspection.**
-   - To inspect or verify changes -> use the corresponding MCP operations (List / Get).
-   - **Anti-pattern:** opening, `view`-ing, `glob`-ing or otherwise reading TMDL files (`*.tmdl`) while MCP is connected. The MCP-loaded model is the source of truth - the on-disk TMDL is stale. The only exceptions is when the user explicitly asks to work with the TMDL files.
-
-2. **Tier 2 — MCP not registered + PBIP folder or Fabric workspace** -> Edit TMDL files directly. Load [tmdl-guidelines.md](./references/tmdl-guidelines.md) and [pbip.md](./references/pbip.md). When the source is a Fabric workspace, use `az rest` to round-trip the TMDL (load [semantic-model-rest-api.md](./references/semantic-model-rest-api.md)): `getDefinition` -> edit TMDL locally -> `updateDefinition`.
-
-**Fallback — none of the above available (e.g., Power BI Desktop with no PBIP and no MCP)** -> STOP. The agent cannot author the model in this configuration. Instruct the user to either (a) install and register the `powerbi-modeling-mcp` MCP server, or (b) save the PBIX as a PBIP project, then restart the workflow.
-
-> **All workflows below are tool-agnostic.** Workflow steps describe the *intent* (connect, create, edit, save, deploy, refresh). The tool used to perform each step is determined here. Always select the highest-priority tool available for the current environment; do not mix tools when a higher-priority option works. Some workflows OVERRIDE this default priority, always check the workflow's own tool-selection rules before defaulting to Tier 1.
-
-### Connecting to a Semantic Model
-
-A semantic model can live in three locations. Resolve the connection per [Tool Selection Priority](#tool-selection-priority):
-
-- **Power BI Desktop**: Locate the running Power BI Desktop instance and connect to its local model.
-- **Fabric workspace**: First, find the workspace and semantic model using the [Finding Workspaces and Items](../../common/COMMON-CLI.md#finding-workspaces-and-items-in-fabric) pattern: list workspaces to resolve the workspace ID by name, then list items of type `SemanticModel` in that workspace to resolve the model ID by name. Then connect to the model (live) or export its TMDL definition for local editing.
-- **PBIP project**: Connect to the `[Name].SemanticModel/definition` folder. Load [pbip.md](./references/pbip.md) to understand the PBIP folder structure - only load the `[Name].SemanticModel/definition` folder that includes the TMDL code.
-
-### Saving Changes to a Semantic Model
-
-How changes are persisted depends on where the model lives and which tool tier (per [Tool Selection Priority](#tool-selection-priority)) is in use:
-
-**Live connection (Tier 1 - MCP against Desktop or Fabric workspace):**
-
-- Changes are applied immediately as each operation executes against the live model. No explicit save step is needed.
-- **PBIP project (live via MCP)**: Serialize the model back to the `[Name].SemanticModel/definition` folder at the end of the session. If the PBIP folder does not exist yet, follow [Export to PBIP](#workflow-export-to-pbip) to create the full structure first.
-
-**Local TMDL editing (Tier 2 - direct file edits or `az rest` round-trip):**
-
-- **PBIP project**: Changes are already written to the TMDL files during editing. No additional save step is needed.
-- **Fabric workspace**: Changes were made to local TMDL files exported from the service. Re-deploy the model (load [semantic-model-rest-api.md](./references/semantic-model-rest-api.md) for the `updateDefinition` flow) to push changes back to the workspace.
-
----
-
-## Workflow: Create new Semantic Model
-
-**When this applies:** User asks to create a new semantic model from scratch.
-
-Steps:
-
-1. **Gather requirements** - interview the user until both reach a shared understanding of: purpose of the model, data source connection details and schemas, and key business entities/facts. **If data source information is not available, STOP and use `ask_user`. Do not guess or fabricate.**
-2. **Determine storage mode** - data source is Fabric OneLake -> **Direct Lake**; otherwise default to **Import**. Only use **DirectQuery** when the user explicitly asks for it.
-3. **Design star schema** - identify fact and dimension tables and relationship keys.
-   - If fact table includes date field(s), create a separate date dimension table and link it to the fact with a relationship. If not explicitly requested, use PowerQuery/M partition instead of DAX calculated table.
-4. **Load applicable guidelines** - **MANDATORY: load [modeling-guidelines.md](./references/modeling-guidelines.md) before building any object** (including the Tier 1 MCP path below); also load [direct-lake-guidelines.md](./references/direct-lake-guidelines.md) if Direct Lake. Don't build from memory.
-5. **Build** - follow [Tool Selection Priority](#tool-selection-priority): **prefer the modeling MCP to build the whole model when one is available; otherwise use the TMDL code-edit path.** Create an empty database (compatibility level 1702+), then for each table follow the execution order from [Modify an Existing Model](#workflow-modify-an-existing-model) (partitions -> columns -> relationships -> measures). Storage-mode specifics:
-   - **Import / DirectQuery** - create M parameters for the data source (`Server`, `Database`, ...) and reference them in partition M code; ensure proper `dataType` and `sourceColumn` mapping on columns.
-   - **Direct Lake** - create a shared named expression for the Direct Lake connection using the `AzureStorage.DataLake` connector; use `EntityPartitionSource` with `directLake` mode mapped to the lakehouse table columns.
-
-   > **Build the whole model in one pass, then deploy once.** Add every table, column, relationship and measure before deploying - don't deploy a partial model and edit-redeploy. On the MCP path, keep the model in the session end to end.
-6. **Deploy or save** - Fabric workspace available -> [Deploy to Fabric](#workflow-deploy-to-fabric); otherwise -> [Export to PBIP](#workflow-export-to-pbip). See [Saving Changes to a Semantic Model](#saving-changes-to-a-semantic-model). Deploy through the same path you built with.
-7. **Validate** - run [Validation Checklist](#validation-checklist).
-
----
-
-## Workflow: Discover Semantic Model Metadata
-
-**When this applies:** User asks to inspect, list, or discover the model's structure - tables, columns, measures, relationships, hierarchies, partitions, roles, or storage internals. Also used internally by other workflows ([Modify](#workflow-modify-an-existing-model), [Analyze Best Practices](#workflow-analyze-best-practices), [AI Readiness](#workflow-semantic-model-ai-readiness)) to inventory the model before editing.
-
-> **Scope:** This workflow covers **metadata** discovery only. To answer natural-language/data questions against the model, use the `FabricIQ` skill instead.
-
-Pick a discovery method (highest priority first):
-
-1. **`powerbi-modeling-mcp` TOM inspection (List / Get)** - the default when `powerbi-modeling-mcp` is registered and connected to the target model **with Write access**. It returns the structured object model directly and stays in sync with pending edits, so it is preferred while authoring.
-
-2. **DAX `INFO` functions** - query the model's `INFO.VIEW.*` / `INFO.*` metadata rowsets. **MANDATORY: before writing or running ANY `INFO`-function DAX, you MUST load [metadata-discovery.md](./references/metadata-discovery.md) first**. Do NOT compose `INFO` queries from memory; load the reference and use its patterns. **Prioritize this method when any of the following is true:**
-   - **You lack Write permission** on the model. `powerbi-modeling-mcp` operations require Write access; with Read or Build access, use `INFO` functions.
-   - **`powerbi-modeling-mcp` is not registered or not available** in the current environment.
- 
-   Execute the `INFO`-function DAX through one of these tools (highest priority first):
-   - **FabricIQ `ExecuteQuery`** - requires only **Read** permission on the model. Load the `FabricIQ` skill for artifact discovery (`DiscoverArtifacts`) and execution mechanics.
-   - **`powerbi-modeling-mcp` `dax_query_operations`** - requires **Write** permission. Use this when the modeling MCP is already connected with Write access.
-
-> **Do NOT use FabricIQ `GetSemanticModelSchema` for authoring metadata discovery** - it is a data-consumption tool that can return stale metadata and miss recent edits. Even when FabricIQ is available, always use the `INFO` functions (via `ExecuteQuery`); they query the live model.
-
-Start narrow: run the scope-estimation and `INFO.VIEW.*` queries first, then project/filter to only the objects relevant to the task (see [metadata-discovery.md](./references/metadata-discovery.md)).
-
----
-
-## Workflow: Modify an Existing Model
-
-**When this applies:** User asks to add/edit/remove measures, tables, columns, relationships, write DAX code, refactor with UDFs, or edit TMDL directly.
-
-Steps:
-
-1. **Connect & discover** - per [Connecting to a Semantic Model](#connecting-to-a-semantic-model) and [Discover Semantic Model Metadata](#workflow-discover-semantic-model-metadata). List tables, relationships, existing measures, and identify storage mode (it dictates which guidelines apply).
-2. **Load applicable guidelines** - [modeling-guidelines.md](./references/modeling-guidelines.md) always; [direct-lake-guidelines.md](./references/direct-lake-guidelines.md) if Direct Lake; [tmdl-guidelines.md](./references/tmdl-guidelines.md) when editing TMDL directly; [dax-guidelines.md](./references/dax-guidelines.md) for any DAX changes (includes UDF refactoring).
-3. **Plan changes** - identify exactly what to add, modify, or remove. Check for naming conflicts and duplicates.
-4. **Execute** in correct order:
-   - **Adding tables** - partitions -> columns -> relationships -> measures.
-   - **Adding relationships** - ensure key columns exist on both sides with matching data types;
-   - **Adding measures** - verify referenced columns/tables exist;
-5. **Save & validate** - per [Saving Changes to a Semantic Model](#saving-changes-to-a-semantic-model) and [Validation Checklist](#validation-checklist).
-
----
-
-## Workflow: Optimize DAX Performance
-
-**When this applies:** User asks to improve DAX query performance, diagnose slow measures, or optimize calculations.
-
-> **Hard requirement:** Requires a trace-capable client (MCP preferred))
-
-Load [dax-perf-decision-guide.md](./references/dax-perf-decision-guide.md) first and follow the framework defined there. Load [dax-perf-patterns.md](./references/dax-perf-patterns.md) only when applying candidate optimization patterns. The framework includes:
-
-1. Tier model for categorizing optimization effort
-2. Trace diagnostics to identify bottlenecks
-3. Pattern catalog with candidate optimization techniques to test and validate
-
----
-
-## Workflow: Analyze Best Practices
-
-**When this applies:** User asks to review, audit, or analyze a semantic model against best practices.
-
-Steps:
+# Power BI Semantic Model Authoring
 
-1. **Connect & inventory** - per [Connecting to a Semantic Model](#connecting-to-a-semantic-model) and [Discover Semantic Model Metadata](#workflow-discover-semantic-model-metadata). Capture all tables, columns, relationships, measures, and storage mode.
-2. **Load applicable guidelines** - [modeling-guidelines.md](./references/modeling-guidelines.md) always; [direct-lake-guidelines.md](./references/direct-lake-guidelines.md) if Direct Lake; [naming-conventions.md](./references/naming-conventions.md) when assessing naming; [dax-guidelines.md](./references/dax-guidelines.md) when assessing DAX.
-3. **Evaluate** - compare the model against the loaded guidelines (star schema, naming, relationship cardinality and cross-filter, explicit measures with `formatString`, column data types and `sourceColumn`, hidden FK columns, calculated-column-vs-measure choices, Direct Lake constraints, etc.).
-4. **Present findings** grouped by severity (critical, recommended, optional). For each item state the rule violated and the proposed fix. Wait for user approval.
-5. **Apply approved fixes** via [Modify an Existing Model](#workflow-modify-an-existing-model).
-6. **Save & validate** - per [Saving Changes to a Semantic Model](#saving-changes-to-a-semantic-model) and [Validation Checklist](#validation-checklist).
+Deliver the requested model change, leave everything outside its scope untouched, and prove the result works. A successful save, deployment or query is one piece of evidence, not proof that the model meets the business need.
 
----
-
-## Workflow: Semantic Model AI Readiness
-
-**When this applies:** User asks to make a semantic model ready for Microsoft Fabric Copilot, a Power BI Data Agent, or any conversational BI experience. Triggers include "Copilot readiness", "AI readiness", "Prep for AI", "prepare model for Copilot".
-
-Load [semantic-model-ai-readiness.md](./references/semantic-model-ai-readiness.md) before starting.
-
-Steps:
-
-1. **Confirm scope & gather context** - via `ask_user`, confirm consumption mode (reports only / conversational BI / both) and model stability per the *When to Apply* section. Collect business context (process, key metrics, common natural-language questions, vocabulary). Do not invent.
-2. **Connect & inventory** - per [Connecting to a Semantic Model](#connecting-to-a-semantic-model). Capture model contents and the source location (PBIP / Fabric workspace / Desktop-only).
-3. **Evaluate & route** - walk the [Readiness Checklist](./references/semantic-model-ai-readiness.md#readiness-checklist) in order; for each gap, classify the fix per [Editing Capability](./references/semantic-model-ai-readiness.md#editing-capability) (agent-editable TOM metadata vs AI-specific artifacts the user configures in the Power BI "Prep data for AI" UI).
-4. **Present findings** grouped by severity, each tagged with routing (agent-applicable vs user-action-required). Wait for approval.
-5. **Apply approved changes** - apply TOM metadata fixes via [Modify an Existing Model](#workflow-modify-an-existing-model); for AI instructions, AI Data Schema, and Verified Answers, instruct the user to configure them in the Power BI "Prep data for AI" UI and, only if the user agrees, offer suggestions per the readiness reference; Desktop-only PBIX -> instruct user.
-6. **Save, validate, recommend live testing** - per [Saving Changes to a Semantic Model](#saving-changes-to-a-semantic-model) and [Validation Checklist](#validation-checklist); advise the user to test representative natural-language prompts in Copilot or the Data Agent and iterate.
-
----
-
-## Workflow: Export to PBIP
+## Start here
 
-**When this applies:** User asks to export or save a semantic model to a PBIP project folder, or there is no Fabric workspace available to deploy to (e.g., after building a model in-memory).
+1. **Understand the outcome.** What the user wants, which model and where it lives, and what you may change. Establish who consumes the model when it affects the requested design or assessment. Reuse what the user already said.
+2. **Pick the workflow before model operations.** Read the selected workflow and only the applicable knowledge sections named by **Uses:**. Complete these reads in a separate step and wait for successful content results before the first model connection, inspection or edit call; do not issue the reads in parallel with model calls. Resolve Uses paths relative to that workflow's folder. Before changing the model, also read [test-model](./references/test-model.md) to select the relevant checks. Reuse guidance already successfully read in this session; skill activation alone, listing a path or reading tool help is not a substitute.
+3. **Set up the tools once** (see [Tools](#tools)) and say which authoring mode you're using.
+4. **Discover before asking.** Inspect the model, its conventions and its sources yourself. Ask only for business decisions you can't retrieve. An explicit, complete request already authorizes its stated operation and scope; don't ask for that approval again.
+5. **Work in small, tested batches.** Change, validate, test, fix, repeat.
+6. **Report back** with the template in [Definition of done](#definition-of-done).
 
-> **Key fact:** Exporting a model only produces the TMDL definition files. It does NOT create the surrounding PBIP folder structure (Report folder, `definition.pbism`, `definition.pbir`, `.pbip` entry point). The agent must scaffold these before exporting, otherwise the result cannot be opened in Power BI Desktop.
+## Workflow selector
 
-Load [pbip.md](./references/pbip.md) before starting and follow the PBIP folder structure defined there.
+| User wants to... | Workflow |
+| --- | --- |
+| Build a new model, or add a new subject area (fact and its dimensions) | [create-model](./references/create-model.md) |
+| Add, change, rename or remove model objects; apply naming conventions | [modify-model](./references/modify-model.md) |
+| Discover/list model metadata only | [review-model](./references/review-model.md) |
+| Review, audit or explain a model | [review-model](./references/review-model.md) |
+| Prepare a model for AI consumption, Copilot or data agents, including descriptions-only work | [optimize-for-ai](./references/optimize-for-ai.md) |
+| Check that a model or a change returns correct results | [test-model](./references/test-model.md) |
+| Make a measure, query or visual faster | [optimize-performance](./references/optimize-performance.md) |
+| Deploy, refresh, inspect refresh history, list permissions, export to PBIP, bind existing Fabric connections, change data sources or access | [manage-model](./references/manage-model.md) |
 
-Steps:
+Workflows are step-by-step procedures in `references/`; follow their checklist, scoped to the requested outcome and affected objects. Load only applicable knowledge sections, reuse evidence already collected, and perform the checks relevant to the change. A narrow request does not require a full-model audit. Let dependencies and risk determine depth, not just the number of objects.
 
-1. **Determine target** - via `ask_user`, get the target folder path and the semantic model name. If only a folder is provided, use the model's database name as the semantic model folder name.
-2. **Scaffold the PBIP structure** - per [pbip.md](./references/pbip.md), ensure `<Name>.SemanticModel/` (with `definition/` and `definition.pbism`), `<Name>.Report/` (with `definition/` and `definition.pbir` using a `byPath` reference), and `<Name>.pbip` exist. Create any missing piece.
-3. **Export TMDL** into `<Name>.SemanticModel/definition/`, per [Tool Selection Priority](#tool-selection-priority):
-   - **Tier 1 (MCP)** - use the MCP export/save operation against the live model.
-   - **Tier 2 (Fabric workspace, no MCP)** - call `getDefinition` (load [semantic-model-rest-api.md](./references/semantic-model-rest-api.md)) and write the returned parts.
-   - **Local TMDL files already on disk** - copy or move them into the `definition/` folder.
-4. **Validate** - confirm the `definition/` folder contains at minimum `model.tmdl` and table `.tmdl` files; confirm `definition.pbism`, `<Name>.Report/definition.pbir` (with correct `byPath` to `../<Name>.SemanticModel`), and `<Name>.pbip` exist and reference each other correctly.
+These apply on top of any workflow:
 
----
+- **Read references narrowly:** use the contents list to select bounded line ranges, or a content-returning search (`grep`/`Select-String`) with enough context to read the applicable section. Do not use filename-only results as guidance. If output is truncated, retrieve only the missing relevant range rather than repeating whole-file reads.
+- **AI readiness, even measure-descriptions-only:** read [optimize-for-ai](./references/optimize-for-ai.md) before editing metadata. A metadata inventory is read-only, not authorization to change descriptions.
+- **Changing the model:** finish with the applicable checks in [test-model](./references/test-model.md); report runtime checks that cannot run offline as not run.
+- **Writing or reviewing DAX** (measures, calculated columns, calculation items, RLS filters, queries): load the applicable sections of [dax](./references/kb/dax.md) first.
+- **Writing or reviewing TMDL:** load [tmdl](./references/kb/tmdl.md) first.
 
-## Workflow: Deploy to Fabric
+## Knowledge files
 
-**When this applies:** User asks to deploy or publish a semantic model to a Fabric workspace.
+Knowledge files in `references/kb/` hold the standards and best practices. Each workflow's **Uses:** line says which of these files and sections to load.
 
-> **Hard rule — this workflow OVERRIDES the default [Tool Selection Priority](#tool-selection-priority).** Do not default to MCP just because it is available. The deployment path is determined by the **source of the model**, not by which tools are connected. If the source is PBIP/TMDL files on disk, you **MUST** use the Fabric REST API even when an MCP session is active.
+| File | Covers |
+| --- | --- |
+| [modeling-standards](./references/kb/modeling-standards.md) | Shape, storage mode, columns and data types, relationships, date table, measures, reusable logic, security, naming, data source parameters |
+| [dax](./references/kb/dax.md) | DAX standards, evaluation context, performance patterns, DAX queries and functions |
+| [tmdl](./references/kb/tmdl.md) | TMDL syntax, rules that break loading, safe edits, validation |
+| [pbip](./references/kb/pbip.md) | Project structure, editing a project open in Desktop, empty report for a model, deploy |
+| [service-apis](./references/kb/service-apis.md) | Fabric model creation with a definition, OneLake sources or empty; connection discovery and binding; definition APIs; Power BI refresh, parameters, permissions and query fallback |
 
-Decision tree (pick exactly one — top-down, first match wins):
+## Tools
 
-1. **Are there PBIP / TMDL files on disk that need to be deployed?**
-   -> **YES — use Fabric REST API.** Call `az rest` with `createItemWithDefinition` (new model) or `updateDefinition` (existing model). Load [semantic-model-rest-api.md](./references/semantic-model-rest-api.md).
-   - Rationale: deploying TMDL files directly via the Fabric API is more reliable, faster, and avoids unnecessarily loading the model into MCP only to push it back out.
-   - **Do NOT** open the PBIP in MCP first and then deploy via MCP. That is an explicit anti-pattern for this workflow.
-2. **Is the model already loaded in a live MCP session** (e.g., just built in-memory, or currently being edited via MCP) **with no PBIP/TMDL files involved?**
-   -> Use MCP tool to deploy with the target workspace and semantic model name.
-3. **Is the model live in Power BI Desktop with no PBIP saved?**
-   -> Use MCP Deploy if MCP is connected to Desktop. If MCP is not available, instruct the user to save as PBIP first, then restart this workflow at step 1.
+Choose one authoring mode at the start of the session and keep it.
 
-Verify deployment succeeded by listing workspace items of type `SemanticModel`.
+1. **Find the modeling tools.** The Power BI authoring MCP server can be registered under any name. Recognize it by its capabilities: operations on tables, columns, measures and relationships, DAX queries, traces, deploy. If you can't see it, search the available tools (for example "semantic model", "Power BI modeling", "DAX query") before you conclude it's missing. Check which targets it supports: a hosted Fabric-only server cannot open Desktop instances or local project folders.
 
-> **Deploy exactly once; the deploy is NOT idempotent.** A retried deploy creates a *second* model with the same name, after which the deploy fails with `There are multiple datasets named '<name>'`. If you hit that error, do NOT retry blindly: list the workspace's semantic models, **delete every duplicate with that name**, then deploy once from the clean state. If deploying a model that may already exist, delete the existing same-named model(s) *before* the single deploy.
+    **Service-only operations:** For operations the modeling MCP doesn't expose, such as Fabric connection binding, check [Service API calls](#service-api-calls) for available APIs and prerequisites. These operations don't require switching authoring mode or accessing TMDL files.
 
----
+2. **Choose the authoring mode.** Prefer modeling MCP tools that support the target and operation. An existing PBIP/TMDL project remains the source of truth, even when open in Desktop.
 
-## Workflow: Refresh Semantic Model
+    | Situation | Mode | How to work |
+    | --- | --- | --- |
+    | Desktop or Fabric-hosted model; MCP available | **Live (MCP)** | Connect and edit the running model. Changes are immediately visible; |
+    | PBIP/TMDL files; MCP available with ability to load local files | **Offline (MCP)** | [Deserialize, edit and serialize](./references/kb/pbip.md#offline-authoring) through MCP. No running database, queries or refreshes. |
+    | MCP unavailable; TMDL available locally or retrievable from Fabric | **File** | Edit [TMDL](./references/kb/tmdl.md) directly. [Service APIs](#service-api-calls) can retrieve, create or update Fabric definitions. |
+    | MCP unavailable and no way to access the model TMDL | **Stop** | Ask the user to enable modeling MCP, provide PBIP/TMDL files, or enable [API access](#service-api-calls) for a Fabric target. |
 
-**When this applies:** User asks to refresh data in a semantic model.
+    After offline or file-mode development, follow the [load/deploy and verification steps](./references/kb/pbip.md#offline-authoring); saving files alone does not update a running model.
 
-Refresh is only possible when working against a live model in Desktop or Fabric Service. If working with local TMDL files, deploy the model first.
+3. **Keep the mode for the session.** The tools hold the model in memory, so a hand edit to a file while connected is either ignored or overwritten on the next save. Never mix modes in one change. Connecting to a live instance after a reload or deploy to run tests is part of the flow, not a switch: use that connection read-only and keep making changes in the folder. If you must switch (the tools disappear, an operation is unsupported, or the user asks), say so, save or discard pending work first, and reload from the source of truth before continuing. Switch only to a mode that supports the same target and meets its prerequisites.
 
-Trigger a refresh per [Tool Selection Priority](#tool-selection-priority):
+In MCP mode (live or offline):
 
-- **Power BI Desktop**: Tier 1 (MCP) only — use the MCP Refresh operation.
-- **Fabric Service**: Tier 1 (MCP Refresh operation) or fallback to the Power BI Enhanced Refresh API (load [semantic-model-rest-api.md](./references/semantic-model-rest-api.md)).
-
-If the refresh fails with a credential error, **stop immediately** and instruct the user to configure the data source connections manually in Power BI Service. Do not attempt to retry or work around credential errors programmatically.
-
----
+- **Read the tool schema before calling it.** Don't write operation names, parameters or enum values from memory: check the tool definition or its help operation, and copy property values from similar objects already in the model.
+- **Batch related changes** in one transaction or batch request where the tools support it, so a failure doesn't leave a half-applied change. A complete database definition may include tables, relationships and measures; separate per-object calls aren't required when the tool supports creating them together.
+- **Read narrowly and reuse evidence.** List, then get what you need. Don't repeat schema discovery, help calls or definition exports whose results are already in context. For a large model, don't export the whole definition to answer a question about one table.
+- **Use the engine.** On a live model (Desktop or Fabric), test with DAX queries, diagnose speed with traces and test security with role or user impersonation. These are the main advantages of tool mode; use them. An offline folder only supports metadata checks until its changes are reloaded or deployed (see [test-model](./references/test-model.md)).
 
-## Workflow: Manage Semantic Model in Fabric
 
-**When this applies:** User asks to configure data sources, update parameters, or manage permissions for a semantic model in Fabric Service.
+### Service API calls
 
-> **Hard rule — this workflow OVERRIDES the default [Tool Selection Priority](#tool-selection-priority).** Do not default to MCP (Tier 1) prefer using `az rest` and REST APIs.
+> **Prerequisite:** Only consider this fallback when an API-capable tool, such as Azure CLI or Fabric CLI, is available and authenticated as the intended principal in the correct tenant, with access to the target Fabric workspace and permission for the requested operation. If these prerequisites are not met, report the limitation and the required setup or manual action instead of attempting API calls.
 
-### Data Sources & Parameters
+For service operations or source discovery not exposed by the modeling tools, call the appropriate REST API using an available tool. Read the applicable section of [service-apis](./references/kb/service-apis.md) for the API, audience and constraints.
 
-Get/update data sources and parameters via Power BI REST API. Load [semantic-model-rest-api.md](./references/semantic-model-rest-api.md#4-data-sources--parameters-power-bi-datasets-api).
+- **Azure CLI (`az rest`):** reuse the existing Azure CLI authentication and the REST patterns in [COMMON-CLI](../../common/COMMON-CLI.md).
+    - Pass `--resource` with the API's token audience from [service-apis](./references/kb/service-apis.md#api-endpoints-and-audiences).
+- **Fabric CLI (`fab`):** use [`fab api`](https://microsoft.github.io/fabric-cli/commands/api/) for REST operations, with `-A fabric` or `-A powerbi` for the target API. It also supports [importing a semantic model folder](https://microsoft.github.io/fabric-cli/examples/item_examples/#import-item) for deployment. Check its current help rather than guessing commands or options.
 
-### Permissions
+Before calling an API, read the authentication, control-plane, pagination and applicable LRO sections of [COMMON-CLI](../../common/COMMON-CLI.md). Do not change CLI saved login without approval. REST supports service operations not exposed by modeling tools, definition inspection/export, and [creating](./references/kb/service-apis.md#create-semantic-model) or [updating](./references/kb/service-apis.md#update-semantic-model-definition) Fabric models from prepared definitions. Follow the mode and source-of-truth rules above. REST cannot edit a local Desktop model.
 
-List/grant/update dataset user permissions via Power BI REST API. Load [semantic-model-rest-api.md](./references/semantic-model-rest-api.md#5-permissions-power-bi-datasets-api).
+## Rules
 
-### Connection Binding
+- **Business meaning first.** Know the grain of every fact and the meaning of every metric before you write DAX. Additive amounts sum; ratios divide totals; entities spanning many rows use distinct counts; balances and snapshots are not additive over time; mixed currencies and units are never summed. A fast or elegant measure that answers the wrong question is a defect.
+- **Never invent business definitions.** Sources, join keys, security rules and definitions such as "active customer", "churn" or "fiscal year" come from the user or the data. If one is missing and you can't ask, don't write a guess into the model: propose two or three concrete options with draft DAX and stop.
+- **Resolve technical ambiguity with evidence.** Exchange-rate direction, units, signs and key formats can usually be settled by querying the data. If they're still unclear, build on a stated assumption, write it in the description and the summary, and give the alternative.
+- **Consistency with what exists comes first.** On an existing model, new work looks like it was always there. Match its naming, measure placement, display folders, format strings and description style, and also its patterns: DAX style and variable naming, how base measures are reused, how time intelligence, currency or scenarios are done (measures, calculation groups or functions), and how relationships and tables are shaped. Do this even where you'd do it differently. You can propose a better approach, but separately, with the reason and the impact, and build with the existing approach unless the user agrees. The exception is a convention that produces wrong results: say so before you follow it. Mention inconsistencies; don't fix them unasked.
+- **Smallest complete change, in scope.** Change only what the request needs. Unrequested renames, reformatted DAX, regenerated lineage tags or a compatibility upgrade turn a small change into a risky one. Technical names (partitions, shared expressions, parameters, functions, roles) stay as they are unless the user names them: scripts, refresh and deployment tools depend on them. Review and inspect requests stay read-only until the user approves changes.
+- **Preserve what you didn't touch.** Keep lineage tags, partitions, roles, translations, perspectives, annotations, AI metadata and anything you don't recognize.
+- **Confirm irreversible or far-reaching changes.** Deleting or renaming objects that reports may use, changing storage mode or data types, upgrading the compatibility level, changing security or overwriting a deployed model need explicit agreement first. Unless the user already authorized that operation and scope, present the exact proposed change so they can approve it in one step.
+- **Check what's current.** Preview features, compatibility levels, Direct Lake limits and Copilot behavior change often. Check learn.microsoft.com or the tool's help before relying on them, and say when you couldn't.
+- **Errors aren't obstacles to remove.** Never delete or recreate a model or object to get past an error. Stop on permission, credential or sensitivity-label errors and explain what is needed.
 
-Load [connection-binding.md](./references/connection-binding.md) and follow it. The reference covers prerequisites, the `bindConnection` endpoint, the discover -> match -> bind -> validate steps, all `connectivityType` values, the unbind pattern, and troubleshooting.
-
-Key rules (full details in the reference):
-
-- Use the Fabric **Bind Semantic Model Connection** REST API (supersedes the legacy Power BI `BindToGateway`).
-- **One bind request per data source reference** - the API does not support bulk binding.
-- Discover the model's data source references via `List Item Connections`, then match `connectionDetails` against `List Connections` to find the target `id`. Create a connection first if no match exists.
-- Validate by re-listing item connections and triggering a refresh.
-
----
-
-## Validation Checklist
-
-Run after any model creation or modification:
-
-**Always (works with PBIP, Desktop, and Fabric Service):**
-
-1. **Check the PBIP structure** - if the model is sourced from a PBIP folder, ensure the folder structure and files are correct (see [pbip.md](./references/pbip.md)).
-2. **Verify against modeling guidelines** - re-check every change against [modeling-guidelines.md](./references/modeling-guidelines.md) (and [direct-lake-guidelines.md](./references/direct-lake-guidelines.md) for Direct Lake models).
-
-**Only when connected to an Analysis Services database (Power BI Desktop or Fabric Service):**
-
-3. **Test new measures** - for each new measure, run a simple DAX query to validate it returns expected results (e.g., `EVALUATE { [Measure Name] }`). Skip this step when working with local TMDL/PBIP files only.
-4. **Test table refresh** - when new tables were created, trigger a refresh to verify that partitions, data source expressions, and column mappings are correct. A failed refresh typically indicates mismatched `sourceColumn` names, invalid M expressions, or incorrect Direct Lake entity references. Skip this step when working with local TMDL/PBIP files only.
-
-If any check fails, fix the issue and re-run validation.
-
----
+## Gotchas
 
-## Must/Prefer/Avoid
+- **Some updates replace the whole object.** Properties you leave out of the request are deleted. Send the complete definition unless the tool documents a partial update.
+- **A successful save isn't a working object.** A measure, calculated column or calculation item can save and still be in an error state. Check after every save.
+- **A TOM model name isn't the Fabric item display name.** After creation or a rename, verify the workspace item by its ID and requested display name. A query against an old connection proves neither the published name nor the deployment location.
+- **Desktop doesn't watch the PBIP folder.** It only sees edits after a reload, and its next save overwrites them (see [pbip](./references/kb/pbip.md#edit-a-project-open-in-desktop)).
BUMPED submodule to 8f482d7765591d86cdcdd295a55a1de1a4c74710 (commit it in the parent repo)
