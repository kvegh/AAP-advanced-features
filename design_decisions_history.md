# Design decisions history

## 2026-12-13 (CET): Keep transferred TODOs high level

The user required only high-level TODO summaries. Keep each transferred item's
goal, essential constraint and finish check; leave unrelated sections unchanged.
This documentation-only correction preserves deferred scope, private/Vault
boundaries and the existing version.

Documentation `8cbe30b6700cf0c2bcfe5a04e01037a4d0f4a198` was published to `main`;
fresh SSH remote read-back verified the exact tip at 2026-12-13 14:43:02 CET.

## 2026-12-13 (CET): Retain deferred review and security work in the owning TODO

The user instructed a review of all unfinished Beads records, estimated
importance/necessity, and transfer of deferred work into the appropriate
project TODO before closing its old tracking record. Exact message times are
unavailable. The existing TODO now retains all-project rotation/revocation
(`bead-wd-8ee`, agent estimate 10/10), the Job Template count/consolidation
review (`bead-wd-1kf`, 6/10), and the AAP least-privilege assessment
(`bead-wd-tul9`, 7/10), including scope, constraints and acceptance direction.

Known exposure categories remain explicit without protected identifiers or
credential values; exact owning inputs stay in the approved private companions.
The separate historical backup exposure remains with its owning backlog.
Publication must be verified before closing transferred records. Closure means
backlog tracking moved, not that the future review or rotation was performed.
Active work and unanswered decisions remain in Beads. No code, version,
submodule pointer, infrastructure or permission change is part of this update.

Documentation implementation `ddb1fc3ad6b57e230376b33a181a6bf06b44802d` was
published to `main` and independently verified through fresh SSH remote read-back,
recorded 2026-12-13 14:38:20 CET. This records repository transfer only; no
credential rotation, access audit or template consolidation was executed.

## 2026-12-12 (CET): AAP-ActiveDirectory as submodule, version 0.0.10

User request 2026-12-12 (CET): add the Active Directory repository pair to
the umbrella. Only the public `kvegh/AAP-ActiveDirectory` is added as a
submodule (HTTPS URL for GitHub linking); its private
`AAP-ActiveDirectory-secrets` stays out, like every other private -secrets
repository, because this umbrella is public. Further AD decisions (no separate
guest AAP, calling it from the Windows use case) are pending with the user.

## config_exceptions_ng is not rewritten — 2026-12-08 20:19 CET

User decision (2026-12-08 CET, in chat): `config_exceptions_ng` is excluded
from the lean-rewrite review of the use cases; it stays as it is. No code
change.

## intelligent-assistant submodule recorded at 0abbe1c (0.0.9) — 2026-12-08 06:26 CET

User decision (2026-12-08 CET, in chat): the gitlink advances from the initial
`00988e0` to `0abbe1c` ("Note the review pause until the AAP update"), which was
already checked out and pushed. No other change.

## AIOps and Windows submodules without old archives (0.0.8) — 2026-12-08 06:25 CET

User decision (2026-12-08 CET, in chat): the `archive/` folders of
aiops-selfhealing-demo (2.0.10, `90929b0`) and disconnected-windows-patching
(2.3.4, `b4f311e`) were removed with `git rm`; the old code stays in their Git
history. The two gitlinks advance to those commits.

## AutoDeploy submodule replaced by the rewrite; old repository archived (0.0.7) — 2026-12-08 06:21 CET

User decision (2026-12-08 CET, in chat): the old repository
`kvegh/aap_autodeploy_configascode` (underscores) is set to archived on GitHub
(read-only, history kept), and the umbrella uses the rewrite
`kvegh/aap-autodeploy-configascode` (hyphens) instead. Why: the rewrite replaced
the old code, but no archive decision had been recorded and the umbrella still
pointed to the old repository. Alternative not chosen: copying the old code into
an `archive/` folder of the new repository (the AIOps/Windows pattern), which
would add old code to a clean repository.
Change: submodule `aap_autodeploy_configascode` removed, submodule
`aap-autodeploy-configascode` added (HTTPS URL in `.gitmodules`, pinned to
`b442009`); README project row describes the rewrite; links into old documents
now point to the archived repository on GitHub, the backlog link to the new
`TODO.md`. Agent choice: older README prose about the old pipeline stays as
history; a full README review is left for the after-rewrite review. Production
AAP objects that still use the old repository (for example Job template 80 and
Inventory 8) are unchanged; their cleanup is a separate decision.

## AIOps submodule follows the AutoDeploy rename (0.0.6) — 2026-12-08 06:13 CET

Completes 0.0.5: the gitlink `AIOps_selfhealing_demo` advances to `d50add1`,
which contains the AutoDeploy rename commits (`52e57dd`, `900a78b`, `44acd7a`)
and the other chat's host-role documentation, committed and pushed by that
chat after coordination through the user. All other gitlinks and the
pre-existing local modifications stay unchanged.

## Submodules follow the AutoDeploy rename (0.0.5) — 2026-12-08 05:51 CET

User decision (2026-12-07 evening CET, approved in chat): AutoDeploy objects
lose their NGNG names (prefix "AutoDeploy", label `autodeploy_aap`); the
production and v35 objects were renamed in place on 2026-12-08 with the user's
per-run approval. This commit advances only two gitlinks to their pushed
rename commits: `disconnected-windows-patching` to `3b60eaa` and
`RHEL-sniperpatching-rhel9` to `d974091`.
Not advanced (agent choice): `AIOps_selfhealing_demo` — its checkout here
holds uncommitted work of another chat (README, history); its rename commit
`44acd7a` is pushed to its own repository and AAP syncs from there. All other
gitlinks and the pre-existing local modifications stay unchanged.

## Record bounded model acceptance and normal retirement — 2026-11-10

Implementation `04b368ce5439339a09e979c19ad46a4b08dd0cb7` advances only AutoDeploy to
`e0378b2ab7bfdf2a8a2ce34a3ed1bc9a89975160` (0.50.13) and AIOps to
`f6a180920598d64d1ac7af1710889a166f3fe4a6` (deployment release 1.6.3,
documentation follow-up). All twelve other gitlinks and HTTPS URLs remain
unchanged, including colleagues' RHEL and ServiceNow work.

The bounded successor model scenario passed on its recorded functional AIOps
implementation `02627ba8ff0044d89b8abad92a62177f5f0973c6`: actual monitoring
and EDA launched the agent, its model selected the ordinary repair automation,
and both parent and repair child succeeded. Independent service and fresh
monitoring evidence confirmed recovery. This supersedes the earlier failed
parent attempt without relabelling that failure as success.

The subsequent normal successor teardown succeeded on AutoDeploy
`73418cae722657805565fc465c7c9730bd60f0e6` (0.50.11), including the final
access publisher. The later linked 0.50.13 source changes only retirement task
wording and documentation. Both retired namespaces' current allocation and
application CaC entries are absent; shared settings and the advancing counter
are preserved. Publication does not imply that a later executable revision was
rerun live.

The pinned test hypervisor's identity and absence of all libvirt domains were
verified before the approved physical action. The provider installation and
single hardware-reset command returned successfully, but OS completion,
post-reinstall identity and new trust are not yet verified. Fresh v18 AAP
installation has not started; production is excluded. Detailed environment,
provider, job and credential evidence remains in protected tracking. This
umbrella checkpoint performs no live operation or private configuration edit.

## Reference diagnostic repair after the controlled model attempt — 2026-11-10

Implementation `b4babd8053690b2dfdad5922711bfb9c7f618d6b` advances only AIOps to published
`41166495d72264e882bafe9ec2721649b0d70d9e` (1.6.3), whose diagnostic
implementation is `02627ba`. Fifteen focused tests, strict production lint on
four affected files and an independent scoped review passed. No live rerun of
this diagnostic change has occurred.

The existing controlled attempt executed once. Its repair child succeeded;
independent service and fresh monitoring checks confirmed recovery. The parent
failed at its forty-eight-turn limit, so full successor acceptance remains
unfinished. Both event activations are disabled and stopped, with no active
jobs at the recorded verification boundary. The source repair does not establish
successful model-parent acceptance, actual teardown, physical reinstall or a
fresh successor deployment. Those outcomes remain separate from publication.

The latest colleague RHEL commits were fast-forwarded before this update. All
thirteen other gitlinks and HTTPS submodule URLs are preserved. This checkpoint
changes only the source reference and public status/decision documentation;
no runtime job, configuration or completed functional test was repeated.

## Reference native dynamic-address validation and paired preflight success — 2026-11-10

Implementation `0159311f1ba116053677757edec102dedc0af009` advances only AutoDeploy to published
`571454bdc6c73108460cea8cf3b354c3cca38484` (0.50.9), documenting functional
fix `c084ce9` (0.50.8). The prior read-only preview stopped before cleanup:
UUID and bridge matched, but the static-reservation check rejected the actual
dynamic DHCP allocation. A bounded native comparison established that cause.
The corrected validator accepts only a unique, unexpired dynamic allocation
when static ownership is absent; other identity and production guards remain.
Nine native-policy tests covering sixteen address cases, lint, syntax and
scoped review passed. Source verification remains separate from live teardown.

The stalled read-only diagnostic was cancelled with approval, without changing
SSH trust. The subsequent preview passed the new address proof and native UUID,
bridge, persistent/current disk, NIC, MAC, network and grant checks for both
selected instances. It then stopped before deletion at related-resource
ownership. A read-only comparison identified an obsolete supplemental-interface
entry only in the live inventory; existing central allocation and host CaC
already agreed that it was absent. Physical absence was verified, only the
stale inventory field was aligned, and all other primary ownership data was
preserved. The existing related-resource ownership check then passed.

Status implementation `11c015614ac1c8cff51efe67950a52260f32c115` records the final outcome.
The normal check-mode previews for both selected instances then succeeded on
the referenced source, each reaching the explicit preview endpoint with no
failed or unreachable events. Both verified address guards and completed lock
and checkout cleanup. No actual main-play teardown task started. The bounded
source, ownership and preflight repair is complete; actual teardown remains
separate. The final controlled model exercise is still waiting on its native
request and remains the acceptance dependency before cleanup and reinstall.
CloudCLI and new Command Center checks do not add a current-environment gate.
No model-repair success, actual teardown, fresh Command Center acceptance,
physical reinstall or fresh deployment is claimed. Detailed execution evidence
stays in protected tracking.

The latest colleague RHEL reference and history were fast-forwarded before
this checkpoint. All thirteen other gitlinks and HTTPS submodule URLs remain
unchanged. No implementation code, environment configuration or live operation
was changed by this umbrella update. This checkpoint publishes the source
reference and verified preview result without authorizing destructive work.

## Reference repaired teardown loading without claiming completed cleanup — 2026-11-09

Implementation `1fad34014a0a62f5ef051a961165e64e13bca10c` selects AutoDeploy
`ca686daf96a1ad65f1a943736fc792343fa5fc29` (0.50.7). All thirteen other
submodule links and HTTPS URLs remain unchanged. Its underlying changes cover
durable ownership (`c56ac82`), native configuration loading (`859b6cc`) and
boolean-only failure context (`03e09d7`). Their affected source checks passed:
69 for the initial ownership work, 75 for loading, and seven for failure context,
including verbose-output privacy. Scoped lint, syntax and independent review
remain distinct from live teardown acceptance.

The existing two non-token saved job settings were reconciled with credentials
and unrelated properties preserved. The latest read-only preview passed both
configuration loaders, then stopped before deletion at an existing native
ownership, bridge or static-reservation guard. The exact mismatch remains
unknown. New diagnostic context reports booleans without exposing values.

A separate read-only diagnostic remains at an SSH host-key prompt despite its
fingerprint matching the registered pin. No cancellation, retry or SSH trust
change has occurred. Model-baseline and CloudCLI native approvals also remain
pending. Detailed job, thread, timestamp and environment evidence stays in
protected tracking; this public record claims no completed preview, actual
teardown, successful model repair or physical reinstall. New Command Center
live acceptance belongs to the planned successor sequence. Publishing source
and accurate status does not depend on those unfinished live operations.

## Reference durable external teardown while live preview remains incomplete — 2026-11-09

Implementation `8550fa3108474b46da745b0d4a45b2640ab0eff4` advances only the
AutoDeploy link to `bde6ae1e06ec770892e9f0ed65b8d13c91013bc7` (0.50.3), whose
functional implementation is `c56ac82`. All thirteen other links and HTTPS
submodule configuration are preserved, including the current RHEL and ServiceNow
references.

The external teardown implementation consumes existing durable AIOps CaC and
allocation records, including surviving instances, through the existing
authentication and job path. Sixty-nine focused source checks, lint, syntax and
an independent scoped review passed. No authentication mechanism, helper, store
or Job Template is added by this reference update.

The initial read-only preview stopped on two missing saved job prerequisites.
Only those existing settings were aligned; credential assignments and unrelated
properties remained unchanged. The targeted check-mode retry then failed safely
before cleanup at an existing bootstrap prerequisite. Its exact guard is under
read-only comparison with approved CaC. Source verification does not establish
a completed live preview or accepted teardown fix.

Detailed job and approval evidence remains in protected tracking. The public
overview keeps outcomes and scope without private thread identifiers or
environment values. Controlled model repair still awaits its native approval;
no model success is claimed. CloudCLI approval remains outside the v17 gate,
new Command Center live checks belong to v18, and physical reinstall has not
started. This is a local documentation/reference checkpoint only.

## Record completed successor checks and the remaining model exercise — 2026-11-09

Implementation `055b17c6453dbc2d5d3b877506585d2fdae88900` advances only AIOps
to published `1a935649562fff17a3aa9bc1d374e4eb4f050585` (1.6.2). AutoDeploy
`992d331` (0.50.1), Windows `2c275da` (1.1.22), Command Center `afaccec`
(1.1.0), the separate Assistant source reference (1.11.17) and all unrelated
links retain their selected revisions. Current remote RHEL reference/history
updates were merged normally before this change, preserving the other worker's
work and the original implementation commit IDs. HTTPS submodule URLs remain
unchanged.

Normal imports now passed for AIOps (306), Windows (309) and Assistant (312).
The earlier collection-artifact failure is resolved through the normal path,
with integrity checks retained. The Windows reconciliation confirmed actual
successor staged functional tests and normal owned cleanup; its task is closed.
The original workflow needed continuation, but that historical limitation does
not create another deployment or patching requirement.

The agent CLI installer passed three real private MCP checks (317) without a
model request. Producer 319 and its normal import child 322 verified the actual
source inventory host/group, encrypted Git/Vault reload, complete four-client
firewall policy and healthy website for the selected monitoring VM. The
controlled model repair remains testing at this checkpoint; no successful model
result is claimed.

New Command Center infrastructure/domain/browser checks belong to v18.
CloudCLI's pending native approval is separate from the v17 completion gate.
OpenShift runtime stays deferred. The conditional test-hypervisor reinstall has
not started, and production remains excluded. This documentation/reference
publication performs no deployment, API write, approval bypass or new test.

## Reference coordinated sources and the verified successor demonstration — 2026-11-09

Implementation `9dd5aa320abf5e641a29189d6a1717bfb4d981e4` advances only four
existing links: AutoDeploy `992d331` (0.50.1), AIOps `dc9386a` (1.6.0), Windows
`2c275da` (1.1.22) and Command Center `afaccec` (1.1.0). All source heads were
independently read through the existing SSH transport; Command Center's version
was read from that fetched commit's package metadata. The separate Assistant
deployment source is `1e82e00` (1.11.17). It has no corresponding umbrella
submodule, so the different intelligent-assistant link and HTTPS URL are retained.

The current canonical base includes another worker's RHEL documentation update.
All ten unrelated links, including both RHEL projects and ServiceNow, and the
entire HTTPS submodule configuration remain exact. Preparation used an isolated
clone; no canonical checkout, API configuration or runtime resource changed.

The overview now records successful real private MCP queries (283 and 288),
the website outage/restoration/rearm sequence (292, 294 and 296), reset (298)
and normal AutoDeploy self-CaC (300). Those are results on their recorded tested
revisions. The new AIOps import (304) has not executed its playbook because
project sync 305 stopped at a collection artifact hash mismatch. Diagnosis is
read-only and integrity checks remain enforced. Published producer and caller
code does not establish a fresh Windows, Command Center or CloudCLI deployment.
Fresh unattended producer acceptance is also separate.

OpenShift runtime stays deferred. Successor acceptance and scoped cleanup still
precede the conditional test-hypervisor-only reinstall and fresh v18 deployment;
neither has started, and production remains excluded. Source-reference and
documentation checks verify this index update, not a new application test.

## Refresh published demo references and shorten the current overview — 2026-11-09

Implementation `7e800c575450768c468818e3b97ed183ca58f6cf` advances only four
source references: AutoDeploy `ecdf8e6` (0.49.14), AIOps `b78a800` (1.4.1),
Windows `08847a3` (1.1.20) and Command Center `1c533b1` (0.45.1). The last
version was read from its SSH-fetched published package metadata. The separate
Assistant source is 1.11.15; the intelligent-assistant pointer remains unchanged.
All other pointers, including the newly added RHEL configuration project, and
the HTTPS submodule URLs are preserved.

The README now gives current published references, useful verified outcomes and
remaining acceptance gaps instead of repeating a lengthy run diary. Full task
history remains in Beads, its encrypted recovery export and project decision
histories. The approved new monitoring VM record belongs in its existing
per-instance Zabbix VM definition/configuration, using the existing importer.
Normal configuration imports and private-source retrieval have passed; live
firewall reconciliation, MCP builds, fresh applications and the complete
successor workflow remain unfinished. Production pins and the conditional
test-only physical reinstall boundary are unchanged. This update deploys nothing.

## Reference the Ansible/CaC cleanup scope and source inventory — 2026-11-09

AutoDeploy `a44e909` (0.48.28), following scope documentation `e23dad0`, mirrors
the owner's sole-CaC authority, per-instance separation and helper/sidecar
cleanup requirements. Its bounded source inventory is complete; actual file
presence was not inspected. Hactar `50d0395` retains complete encrypted findings.
The immediate firewall rewrite remains unfinished in this conversation, and
the application-builder conversation retains application development.

The offline MCP key-delivery choice is superseded by target-side image builds.
The future registry/build-host option is deferred. This reference checkpoint
does not apply firewall rules, delete server files, deploy software or start
the conditional bare-metal rebuild. Other source references are preserved.

## Reference corrected setup behavior and delegated firewall work — 2026-11-09

AutoDeploy `2b25410` (0.48.26) withdraws the incorrect missing-feature blocker
and keeps the successor rollout under verification. Published CCNG `f6c28a1`
(0.37.0) documents password creation when absent and preservation on updates;
the retained private candidate is separate and has not deployed that revision.
The existing production proxy result remains a distinct completed scope.

The owner chose AIOps ownership for Zabbix-specific access, replacing the
AutoDeploy exception. Building Command Center owns the unfinished integration;
its unvalidated draft is not included. Hactar `71d55df` preserves the corrected
full encrypted task records and public overview. This reference update performs
no deployment, authentication or firewall operation. Other references and
HTTPS submodule URLs remain unchanged.

## Reference the sample-readiness correction and safe held state — 2026-11-08

AutoDeploy `b22e413` (0.48.25) documents the proved missing monitoring-guest
HTTPS permission and pending ownership choice. AIOps implementation `f1b5d64`,
documented at `7e761f1` (1.1.8), requires a fresh successful website sample and
removes failure overrides that masked exhausted retries. Fifteen focused tests
and strict lint passed; live verification is held. The website is restored and
disarmed, and both EDA activations remain disabled.

Hactar `81e6780` preserves the refreshed full encrypted records and public
overview, including both unanswered ownership and MCP artifact-key choices.
The existing saved-image job has no automatic shared-policy publisher; this
limitation is explicit. Other project references are retained. No firewall
permission, credential mechanism or hardware reinstall is applied by this update.

## Separate configured monitoring from its real outage result — 2026-11-08

AutoDeploy `0d02373` (0.48.24) documents the successful normal monitoring
deployment and testserver agent installation on AIOps `3420f92` (1.1.7).
The same owned clone and trusted HTTPS Basic gate passed verification; private
configuration `0db59ca` preserves the final selected-instance settings.
The real website outage then exposed a connection timeout in its monitoring
probe before an event could reach EDA. That active repair is not represented
as a completed recovery demonstration. Hactar `62d6c87` retains the refreshed
encrypted recovery records and sanitized task mirror. This index update
preserves other project references and introduces no runtime operation.

## Allow the observed DNS cache to expire during monitoring setup — 2026-11-08

Implementation `f80756f` advances the AIOps reference to `3420f92` (1.1.7).
The existing monitoring readiness wait was shorter than the controlled zone's
observed ten-minute negative cache. Functional fix `93a30e3` increases only
that bounded retry window; it returns immediately on success and preserves
address, IPv6 and trusted-certificate checks. Fourteen focused regressions and
strict task lint passed. Source publication is independently verified; the
normal owned deployment retry and full repair demonstration remain separate
runtime checks. No extra clone, resolver exception or helper was introduced.
Other project references and HTTPS submodule URLs are preserved.

## Reference verified reset, narrow retirement and offhost recovery — 2026-11-08

Implementation `81b0afd` advances AutoDeploy to `4f171f4` (0.48.23) and public
Windows to `de0687c` (1.1.16). The overview now distinguishes successful staged
functional tests on `c54d4d4`, normal cleanup on `a11695c`, and the separately
authorised predecessor AAP VM-only removal. Original test baselines and later
survivors were verified at their respective boundaries. Fresh unattended
execution and the original masked error's exact cause remain unproved.

The normal Linux deployment and AIOps refresh accepted the new testserver and
TRA, exercising SSH-field publisher fix `785e613`. Private Windows `512e247`
(0.0.2) adds the already trusted selected issuer only when absent; eight native
checks and unchanged current/legacy rendering passed. No private submodule or
new credential architecture was added.

Hactar implementation `7def85f`, documented at `3ff9247`, preserves all 168
encrypted task records and the verified 22-file offhost artifact restore record
in its existing download-evidence Vault. Other project references and HTTPS
submodule URLs are unchanged. This checkpoint changes references/documentation,
not platform resources or the remaining recovery acceptance requirements.

## Continue testing on the successor and retire only the old AAP — 2026-11-08

Implementation `c121133` advances AutoDeploy to `05f7353` (0.48.22). The owner
withdrew the earlier source-AAP restart and directed AAP-only retirement after
normal Windows cleanup verifies its original baseline. The other predecessor
guests, source images and production remain protected; remaining tests belong
on the successor. Hactar `1bc2557` preserves this decision and all 165 encrypted
task records with previous IDs and scope retained.

Source-only assessment confirms the current decommission job selects the whole
same-version environment. No safe AAP-only mode is implemented or selected here;
the implementation choice remains with the owner. Current Windows application
checks and later owned cleanup continue independently, with the old AAP off and
intact. This index update adds no retirement feature or live resource operation.

## Reference the demonstrated lock repair and staged Windows progress — 2026-11-08

Implementation `6cfbce7` advances AutoDeploy to `7710c03` (0.48.21) and Windows
to `c54d4d4` (1.1.14). AutoDeploy functional fix `e0a96b1` replaces immediate
failure on a busy native release lock with the existing bounded-wait pattern
and a fixed safe diagnostic. Thirty-seven focused checks and strict role lint
passed. The original failure's exception was not retained, so its precise cause
is unproved; caller updates and live consumption remain separate work.

Windows fix `d768210` reuses the full guarded evaluation-activation procedure
before the AD licensing gate. The successor then passed AD updates, promotion,
LDAPS and real login/RBAC checks, and managed Server 2022 passed its April update
check. These are staged continuation results, not a fresh unattended workflow
pass or completed cleanup/source restoration. Production remains pinned to its
tested source. Hactar `64cde82` retains all 164 encrypted recovery records, the
closed historical database follow-up and pending helper cleanup after functional
tests. Other submodule references and HTTPS URLs are preserved.

## Reference the first-opening correction and approved Windows window — 2026-11-08

Implementation `7a6ead2` advances AutoDeploy to `4a3310a` (source 0.48.19).
The user clarified that a fresh CCNG installation creates its password at first
browser opening, without a default or predeployment Vault password. Earlier
descriptions of a required Vault password were the worker's mistaken
interpretation and are superseded. Existing authentication stays preserved.
The application owner reports published 0.35.1 fixes password length but does
not implement first-opening setup, so the rollout waits on functionality,
not user input. The retained candidate and registered source are unchanged.

The user approved the existing bounded temporary source-AAP outage for successor
Windows testing and owned cleanup, followed by source restart and verification.
Production, other core guests, golden images and force shutdown stay excluded.
Hactar `bfa1822` preserves the decision and all 163 encrypted recovery records.
Approval is not evidence of successful execution. This index update changes
documentation and the AutoDeploy reference only.

## Reference completed successor software and metadata checks — 2026-11-08

Implementation `f3d2ef8` advances AutoDeploy to `8b71f4c` (source 0.48.18).
The overview distinguishes the completed model-free Assistant software test
on pinned `73a74ac` (1.11.8) and normal owned retirement from untested model
inference and other runtime workflows. All five original guests and golden
images were preserved. Assistant caller fix `1ee9e4b`, documented at `9d76402`
(1.11.11), is published in its own repository; actual new-guest consumption
remains pending. No unrelated submodule reference was changed.

Normal Automation Orchestrator and independent RHEL configuration setup passed
on `ead5a05` (0.48.17), including the standalone EE-only prerequisite path.
External OpenShift and patching workloads were not run. Hactar `1f2bb43`
preserves all 163 encrypted task records, prior IDs and export scope. The CCNG
candidate still needs protected password input and retains source 0.35.0's
compatible 12–1024-character range. This checkpoint changes documentation and
source references only; it performs no guest or service operation.

## Reconcile the chosen CCNG password policy — 2026-11-08

Implementation `403ee04` references AutoDeploy `ead5a05` (0.48.17) and reviewed
CCNG `e5e1232` (0.35.0). The owner withdrew the shared-default/access-choice
proposal: fresh setup requires a chosen protected password, while existing
user authentication is preserved. The published AAP password task enforces
this before service readiness, so the rollout no longer waits on that feature.

The retained private candidate matches the reviewed application source and
passes twelve native loader tasks and five policy checks. It remains unpublished
for the existing secure password input; actual app deployment is unperformed.
Hactar `e5b482c` preserves all 163 encrypted task records and the corrected
dependency/input state. Other project references and submodule URLs are
unchanged. These are documentation/reference updates, not runtime changes.

## Reference independent EE-only prerequisite support — 2026-11-08

Implementation `e4cfd45` advances AutoDeploy to `3783cae` (source 0.48.16).
Fix `7d8a59b` removes only the nonempty PAH repository assertion for reviewed
cases whose existing execution image supplies collections. Exact versions,
review status, repository uniqueness and execution-image readiness remain
validated. The real admission-task regression, selector tests, strict lint and
syntax checks passed; normal successor metadata setup is not inferred from
those source checks.

Hactar `5d9baa0` retains 163 full encrypted records, preserving prior IDs/scope
and the active disposable test, pending outage and deferred runtime boundaries.
Other project references and HTTPS submodule URLs are unchanged. This reference
update performs no live configuration or VM operation.

## Reference the website result and Linux registration correction — 2026-11-08

Implementation `25beff7` advances AutoDeploy to `e39202f` (source 0.48.14).
Its fix `785e613` publishes the verified Linux SSH user and port for the existing
AIOps consumer, retaining conflict refusal and Windows behavior. All 55 focused
checks passed; the caller pin and real new-guest consumer run remain pending.

The overview records successful successor website DNS/HTTPS verification and
private Assistant preparation `0157adc`, encrypted pair `1997664`, and normal
import. Earlier-instance data is retained, while the disposable software test
and owned retirement remain separate acceptance work. Hactar `8a5fd43` retains
162 full encrypted task records with all prior IDs/scope preserved. Other
submodule references and HTTPS URLs are unchanged; this index update performs
no live operation.

## Reference verified successor configuration setup — 2026-11-08

Implementation `790ec04` advances AutoDeploy to `f88d678` (source 0.48.11) and
Windows to `578636e` (source 1.1.12). AutoDeploy's runtime fix remains `2cd85c8`;
the later source documents successful remote/self configuration imports,
Windows and Assistant setup, and the AIOps saved-settings refresh. The Windows
fix `847f0b5` places guest release after verified evaluation activation and
temporary-network cleanup. Production retains its tested source pin.

The overview separates the earlier instance's successful functional tests from
the successor's completed configuration imports and pending fresh VM tests.
Hactar checkpoint `f0b4ec0` retains 160 encrypted task records and the pending
availability decision. Diff checks and the four version-tool tests passed;
other project references and HTTPS submodule URLs are unchanged. This update
does not deploy an application or alter live resources.

## Reference completed AAP-only successor acceptance — 2026-11-08

Implementation `b8b11502d9568bdb82e10804b40a08e67c81578c` advances AutoDeploy to
`0c9305b` (source 0.48.8). The executable tested remains `30629f7`; the newer
commit documents its completed four-stage acceptance and clarifies the installed
stage-template run procedure. Trusted API/token access, a valid license and
preservation of original guests/images were independently verified.

The overview retains the first-stage repair and continuation limitation and
separates AAP-only success from fresh unattended provisioning and additional
successor use-case tests. Hactar checkpoint `63f224e` retains 152 full encrypted
task records with all previous IDs and the original user handover preserved.
Other project references and live configuration are unchanged by this update.

## Align the project list and remote RHEL target description — 2026-11-07

Implementation `c35e88cdfa7ddb2e3fa30405f188a1186c195081` adds the already
registered Command Center importer to the existing CaC table and corrects its
count to seven, matching AutoDeploy's current catalog. It also clarifies the
owner's reminder that RHEL Sniperpatching operates against an existing remote
Satellite and its managed Test/Prod hosts. These are documentation corrections,
not additional deployment capabilities or a new local lab.

The table was checked against the common importer's supported IDs and operator
guide; diff checks passed. Project references and live configuration are unchanged.

## Reference the corrected guest SSH setup — 2026-11-07

Implementation `ecdc4b6fe86961965065366d6bcbe7e3ecb2ee7b` advances only the
AutoDeploy reference and its README version to `30629f7` (source 0.48.7).
The underlying fix `34b40d1` corrects hypervisor connection facts overriding
guest SSH settings, while retaining the pinned route and unsafe-override checks
and restoring the hypervisor settings afterward.

The native regression covers the actual fact precedence, connection restoration
and the existing start-at-task continuation. All 26 focused checks passed. The
partially completed live first stage then passed its normal remaining tasks;
this is a repaired run, not proof of a fresh unattended complete deployment.
All other project references, submodule URLs and live systems remain unchanged
by this umbrella update.

## Record completed reset and working Command Center access — 2026-11-07

Implementation `e19e13111c7f9618d5a388d2e92fe8fc522753fd` advances AutoDeploy to
`9cabe998` (source 0.48.5), Windows to `be5689e` (source 1.1.11), and Command
Center to `7693f05c` (source 0.34.0). Other references and HTTPS submodule URLs
remain unchanged.

The README now distinguishes the completed five-guest Windows teardown from
fresh unattended provisioning, which remains unverified. It records verified
backend HTTPS and strict nginx trust alongside the operator's confirmation of
external and localhost access. The separate AAP-driven Command Center test
deployment still depends on the first-login password feature; a working existing
installation does not establish that deployment acceptance.

The referenced publications were independently verified. This update changes
documentation and project references only, without changing any live service,
listener, password or production configuration.

## Reference the approved deployment and completed functional milestones — 2026-11-07

Implementation `aa499c6` advances AutoDeploy to `c7eddc7` (source 0.48.3) and
Windows to `b4305b5` (source 1.1.11), and registers Command Center at published
`428cc004` (source 0.31.3). Its public HTTPS submodule URL follows the existing
GitHub-link convention. All other project references and existing URLs remain
unchanged; the independent publication checkout preserves the original shared
workspace drafts.

The README removes the resolved package-access approval blocker and records the
passed Windows OS/application chain separately from unfinished final teardown.
It also separates Command Center preparation and CaC import from application
deployment, newer backend HTTPS support and browser acceptance. The owner
approved the four existing deployment choices; this checkpoint adds no new
architecture or live operation.

The referenced source publications were independently verified. Metadata and
diff checks passed, and Hactar checkpoint `3a768c2` preserves all 150 prior full
encrypted task records and the actual user answers without changing the user's
handover. This reference update does not claim complete successor recovery.

## Reference completed Windows OS work without closing package acceptance — 2026-11-06

Implementation `7207221` advances AutoDeploy to `cd38cf7` (source 0.47.10) and
Windows documentation to `0626bd5` (source 1.1.5). The executable actually tested
remains `2dfb9c0`; AIOps stays at `c69097e`. All unrelated project references and
HTTPS submodule URLs are preserved.

Both selected Windows OS patch jobs reached their exact April builds with zero
remaining approved updates or reboots, alongside the verified AD and WSUS work.
The Windows task is now blocked only on the existing Nexus package-access
approval. Its prepared rule is unapplied; the remaining package chain/combined
proof and full use-case/reset acceptance remain open.

Hactar checkpoint `ed5a152` retains all 147 complete encrypted task records,
including the final OS proof and handoff notes. Exporter/mirror checks passed and
the user's handover and unrelated evidence were preserved. AutoDeploy needed
one metadata-only status-change commit; no runtime or extra job read was used
for this checkpoint.

## Reference the verified Windows regression milestone — 2026-11-06

Implementation `ef05ba2` advances AutoDeploy to the already published `8f41761`
(source 0.47.9) and Windows to `2dfb9c0` (source 1.1.5). AIOps remains at
`c69097e`; all other references and HTTPS submodule URLs are preserved.

The selected Windows activation/cleanup, AD and WSUS stages passed, followed by
the six-suite native regression on both selected guests. Full results remain in
the existing encrypted task notes, refreshed in Hactar checkpoint `aee7ac0`
without losing any of the 147 current task IDs. The AutoDeploy public overview
was unchanged, so its version and source were left untouched.

Configuration-import completion, the unapplied Nexus ACL awaiting approval and
complete Windows demo/reset acceptance remain distinct. This reference update
performs no runtime operation or additional job inspection.

## Reference verified controlled agent recovery — 2026-11-06

Implementation `09496c8` advances only AutoDeploy to `e06122c` (source 0.47.7),
Windows to `50f687d` (source 1.1.2), and AIOps to `c69097e`. Independent SSH
reads verified all three publications. Every unrelated project reference,
including RHEL and ServiceNow, and every HTTPS submodule URL is preserved.

The controlled isolated service-outage chain passed on AIOps runtime `3da21af`:
one real monitoring event launched one bounded agent invocation and one successful
saved repair, with native target, service and fresh original-trigger recovery
checks. The scoped agent and website activations remain running. The production
tested-commit pin was untouched. Package removal, complete independent recovery
and formal code review are not inferred from this rehearsal.

The Windows reference includes successful selected evaluation activation,
temporary-network cleanup and focused baseline; the remaining functional/reset
and AD/AAP checks stay distinct. AutoDeploy's overview reflects closed acceptance.
Hactar checkpoint `3904f20` preserves the actual aggregate and all 146 complete
selected task records encrypted. The original shared worktree and its unrelated
working changes were left intact. This publication changes no live job, VM,
credential, firewall or DNS state.

## Reference the current portable demo publication checkpoint — 2026-11-06

Implementation `0cf80f0333d75c654c2cdc34bcac226c1aee490d` advances only
AutoDeploy to `d332ecc` (0.47.5), Windows to `a8951dc` (1.1.0), and AIOps to
`1632ab3`. All other project references, including RHEL and ServiceNow, and the
HTTPS submodule URLs are preserved.

The public task overview includes transferred integration work and the Windows
API-responsiveness follow-up. Hactar checkpoint `dabae0b` retains the existing
145-record encrypted recovery copy without another ciphertext rewrite. The
normal Claude installer verified private AAP MCP trust and Linux/Zabbix MCP
connections without inference. A controlled runner attempt stopped before a
model call and cleanup recovered service and fresh monitoring; complete agent
repair, Windows functional/reset acceptance and successor deployment remain
unfinished. This publication changes no live job, credential or VM state.

## Reference Windows runtime fixes and private MCP support — 2026-11-05

Implementation `76327e4` advances only AutoDeploy to `35bd88d` (0.46.1),
Windows to `e6027b2` (1.0.38), and AIOps to `0f16827`. Other project references
are preserved. All five Windows guest creation stages passed; AD update/reboot
handling and the complete functional/reset workflow remain unverified.

Private AAP MCP metadata and bounded agent repair use the existing jobs and
encrypted records. Their live installation and repair test are still pending.
The operator approved pinning the existing production AIOps project to its
previously tested commit before publishing the new code. That pin and its SCM
update passed; shared desired configuration for new instances retains `main`.
Hactar checkpoint `5449038` preserves the refreshed encrypted task records.

## Keep the demonstration repeatable — 2026-11-05

Umbrella implementation `3ed6571c6a20fb4323d7dcf38fc171522fcb3faf` advances only AutoDeploy to `0213d01`
(0.45.6) and Windows to `2ff2f50` (1.0.18), preserving all other references.
The operator prioritizes the existing deploy, demonstrate and reset sequence;
observed failures must be fixed in automation. The concise guide keeps target
and production safeguards, while longer run evidence stays in protected records.
Assistant installation/retirement and the private Claude/Linux/Zabbix read-only
model test passed; Windows functional/reset acceptance is still in progress.
OpenShift runtime verification is deferred. Hactar checkpoint `17ae678` preserves
the encrypted task records and current saved policy without changing user edits.

## Reference approved Windows infrastructure and recovery records — 2026-11-05

Umbrella implementation: `e777033b355c3ccd5f80a2d11a6921767be5db3d`. AutoDeploy advances to
`2c154de2628b7eb5c3cf76d59caef1d1f5e548d3` (documentation checkpoint 0.45.2,
code implementation `eb806b7`); Windows advances to
`fe96b38ef71f8bcc46c1d229a9c0e658794271c1`. The latest RHEL integration commits,
its existing project reference and every other submodule reference are preserved.

The owner approved the existing Windows infrastructure job preparing both the
selected AAP's isolated virtual NIC and persistent RHEL connection from the
private Windows runtime profile. Shared AAP ownership records retain the exact
verified interface so normal identity checks and complete cleanup remain strict.
CaC import remains API-only. Repeated native publisher calls now resolve their
current checkout while retaining source authentication and cleanup.

The shared merged tree passed 54 scoped checks; the coordinator independently
repeated the 17 supplemental-interface tests. Windows independently passed 38
checks. Published implementation remains separate from live NIC setup, functional
Windows checks and complete teardown. Five inherited Windows inventory rows were
adopted in place and the selected configuration import was in progress at this
checkpoint. The existing Assistant guest's approved bounded HTTP bootstrap passed;
its software continuation and full release remain separate acceptance. OpenShift
work remains on hold.

The maintained generators and check mode refreshed and verified 139 scoped task
records in the separate encrypted recovery export, published in Hactar
`207daf91b506ec3da515be654579a4ff19fc7ab8`. Public task metadata was already
current. The AutoDeploy README clarifies approved plans, published code and actual
runtime verification. Git references were checked through the existing SSH
remotes. This checkpoint launched no job and made no host or network change.

## Track the approved Windows demo policy and native Claude readiness — 2026-11-05

Umbrella implementation: `5fd3459`. AutoDeploy advances to `e0ebd1a`
(version 0.42.6, code implementation `276ad84`); Windows advances to `c06aa9e`
(version 1.0.12, code implementation `b0bf1af`). Every other project reference is
preserved.

The operator retained the Windows demo's HTTPS/NTLM certificate-validation
exception and skipped the additional predeployment inspection. The producer and
shared release transaction now record certificate validation truthfully as false;
authenticated Windows facts and native ownership checks remain required.
Fifty-one shared lifecycle/version checks and 141 Windows checks passed, along
with Windows syntax and scoped lint. Runtime import and functional testing are
still outstanding. The documented original AAP has a second interface on the
isolated Windows network; restoring that topology awaits the operator's decision.

The separately published native Claude installer passed its normal deployment,
actual-user binary checks and both private MCP diagnostics while preserving
existing client data. No model call or full isolation release occurred. These
results establish software readiness, not complete instance recovery. Source
references were verified over the existing SSH transport; no base image was
changed or rebuilt by this umbrella update.

## Track canonical Controller port validation — 2026-11-05

Umbrella implementation: `4545143`. AutoDeploy advances to `c1a7404`
(implementation `6de45e0`, version 0.42.3); Windows advances to `65b7024`
(implementation `12605b8`, version 1.0.10). Other project references remain
unchanged.

A real configuration continuation found the same SSH port serialized as text
by Controller while its independently registered pin held an integer. The
shared publisher now accepts only a valid integer or canonical positive ASCII
decimal text, then compares the exact port. It rejects booleans, floats, signs,
whitespace, leading zeroes, out-of-range values and different ports. Machine,
user, host-key, job, TLS and policy checks retain their existing behavior.

All 61 affected shared checks, the actual read-only planning replay, nine
Windows consumer tests and scoped production lint passed. The following live
Assistant continuation passed that guard and durably published only its
approved HTTPS bootstrap; software validation, full release and retirement are
still separate acceptance steps. Both consumers use the existing pinned role,
with existing credentials and port settings. Source references were verified
against their SSH remotes; whitespace checks passed.

## Reference the Windows baseline release hooks — 2026-11-05

Umbrella implementation: `3bcbf93`. Only the Windows project reference advances,
to `600bc64` (implementation `45f4692`, version 1.0.9). Its completed baseline
jobs now join authenticated Windows identity with exact native clone ownership
before invoking the existing shared release role in the same job. Partial or
check runs cannot release a guest.

The selected private configuration reuses existing credentials for the two
baseline jobs. Existing passwords, Vault identities, other Job Templates and
legacy targets remain unchanged. Native execution-environment checks verified
credential precedence, HTTPS/CA settings and both existing Vault keys without
network calls. All 136 tests, 35 playbook syntax checks and scoped production
lint passed. The reference was checked against the published SSH remote.

Actual Windows image inspection, certificate authentication, deployment and
teardown remain unverified. This umbrella change neither imports the selected
configuration nor launches a Windows job. The README preserves that acceptance
boundary; all other project references remain unchanged.

## Reference recovery lifecycle and use-case preparation — 2026-11-05

Umbrella implementation: `132df06`. Only the AutoDeploy, AIOps and Windows
references advance; other project references remain unchanged. The README
separates published implementation from outstanding live acceptance so the
recovery checkout records both the current code and its practical limits.

AutoDeploy `9ddb82f` includes shared typed guest release/retirement, AIOps
instance-settings preparation and the final normal-installation release hook.
The hook runs only after successful configuration, credential publication and
cleanup. Its implementation `75639c5` passed 75 regression/version checks and
production lint; a complete live AAP installation remains unverified.
A repeat import using the instance-settings preparation preserved existing
runtime ciphertext and event credentials.

AIOps `86d3cb5` provides the Claude installer with private Linux and Zabbix MCP
configuration. Windows `4754d98` includes the isolated test profile and guarded
directory/trust cleanup preparation. Their live functional tests and subsequent
decommissioning remain separate requirements. Referenced commits were verified
against the public repositories over the existing SSH transport; whitespace
checks passed. No VM or application job was launched by this umbrella update.

## Track bounded RHEL publications and configured stage surveys — 2026-11-04

The RHEL submodule now tracks `f57008d7b3de23696e58c44451cfe825ca13a894` (version 0.5.1).
Implementation `59e9e8c` adds optional issue-date caps and
verification in Library before exact Test promotion. Implementation
`17593e5` publishes the configured generic stage surveys.
The separate private companion stores whole-file encrypted AAP configuration;
public source retains automation and generic definitions.

Existing regression tests and eight new cutoff tests, seven syntax checks,
production lint and actual JT metadata/prerequisite readbacks passed. Live
patching validation remains separate. Unrelated submodule working changes
were preserved.

Umbrella implementation commit: `ea8732b458699f9989b22fadb3da716b6b988a4a`.

## Reference dynamic multiple-CVE survey input — 2026-11-04

Umbrella implementation: `50df934990518b26064550d707798d729fbab3e2`. The RHEL reference advances
to `384adc19520c18183baa218dea831c18282905f5`, including implementation
`01aa887` (version 0.4.0).

The user requested multiple CVEs in the JT survey and live Satellite mapping.
A required textarea accepts comma, space or newline separators. Each CVE is
resolved through live queries in the selected repositories, associations are
confirmed against full advisory details, and every requested CVE receives its
own installed-fix proof. Unknown IDs stop the run and shared RHSAs are deduplicated.
The public README catalog is never used for runtime resolution.

All 81 tests, seven syntax checks, production lint and legacy host-Python
grammar checks pass. Real Ansible fixture runs prove identical input follows
changed server metadata, and read-only live queries verified a two-CVE lookup
and rejection of an unmatched extra input. No actual preparation, Content View
update, patching, reboot or snapshot ran. Other references and changes remain
preserved.

## Reference the RHEL advisory and CVE catalog — 2026-11-04

Umbrella documentation implementation: `24a1f304299fd2926f14b38d5ced46d05483d022`.
The RHEL reference advances to `4d0c2cfdf73bebc128eef94cd848149edf054e63`,
including catalog documentation `8d4e255`. Runtime version remains 0.3.0.

The project README now contains fourteen public RHEL 7 advisory candidates
with issue dates, components, severity, CVEs and Red Hat advisory links.
It explains CVE resolution through Satellite, including a CVE that selects
two Python advisories, and RHSA input for selecting exactly one advisory.
The catalog also records how its earliest issue date determines the initial
cutoff. Only public advisory metadata is included; runtime behavior is unchanged.

Catalog completeness and CVE associations were reconciled against the captured
advisory metadata, the example lookup was verified with a read-only Satellite
query, and whitespace checks pass. No preparation or patching ran. Other project
references and working changes are preserved.

## Reference preparation before all selected security advisories — 2026-11-04

Umbrella implementation: `45093f2e4bb3c82dbf36fbcff7fdc0ecd712f9ec`. The RHEL source reference
advances to `9cb3d73592edc37463087430391eb48edebcf150`, including preparation
implementation `7a0a2fd` (version 0.3.0).

Preparation now derives a baseline cutoff before the earliest outstanding RHSA
on the explicit host pair, validates the selected repository metadata, and
publishes in Library before checking that the complete selected advisory set is
absent. Only then does it initialize Test/Prod and reassign the pair. Recovery
revalidates the recorded initial baseline, while established later versions are
preserved. This makes the full advisory set available for separate minor-update
demonstration stages without silently including the earliest fixes in baseline.

All 67 tests, including five simulated real Ansible prep runs, seven syntax
checks and production-profile lint pass. No remote preparation, content change,
host reassignment, patching or snapshot was executed. Other project references
and working changes are preserved.

## Reference the corrected RHEL advisory verification — 2026-11-04

Umbrella implementation: `177722711fc5dc9967bb94228dd56b01fa0085f8`. The RHEL reference advances
to `2dca2bdd381fca799fce14c7dc5962f98ffe19cc`, including epoch correction
`9199670f987932bcfec9179934da64625d3ec3e7` (version 0.2.2).

Advisory filenames omit epochs, so the project now resolves authoritative epochs
from exact packages in the selected repositories before native RPM comparison.
Missing or ambiguous metadata stops verification. Fifty-four tests, seven
syntax checks, production lint and direct read-only checks on the selected two
hosts pass. All fourteen inspected advisories remain outstanding; earlier
fixed results for nonzero-epoch packages were false positives.

No patching, reboot, Content View change or snapshot ran. Later AAP CaC and
live patching validation remain separate. Other project references and
working changes are preserved.

## Reference the verified AIOps deployment and repeat importer — 2026-11-04

Umbrella implementation `16216be` advances only the AIOps and AutoDeploy
references, retaining all other project references and working changes.
AIOps source `321341a` includes monitoring implementation `1172d8a` and its
deployment records; AutoDeploy source `295e5a3` records version 0.34.3 and
variable-preservation fix `8c0af1c`.

The normal monitoring job and independent readbacks passed. Both a controlled
fault and a real website button press produced successful automatic restore and
rearm. The scoped agent installation and passive ping passed separately. The
fixed normal configuration import also passed while preserving the running
website activation, Event Stream and existing template identities. Protected
resource and job evidence remains encrypted in the private companion repository.

These references make the tested deployment reproducible. Per-VM isolation
removal, copied testserver monitoring and model-directed remediation, the older
AutoDeploy template family and inventory naming remain separate unfinished work.
Private-only MCP exposure and the existing shared deployment playbook design are
retained.

## Validate the RHEL project using an existing Satellite EE — 2026-11-04

Umbrella implementation: `f0092187172315a4876d2af61723215fca8998be`. The RHEL reference advances to
`e27e14651560c4724f90ab688233bd7cf3aeb7ba`, including read-only diagnostic
`1c9c73e0b6c1e551abdfe37738a532873555419f` and existing-collection compatibility
fix `524f835` (version 0.2.1).

The user chose a trial with the existing EE, whose live diagnostic reported
Core 2.15.11, Python 3.9.19 and redhat.satellite 3.14.0 and read Satellite over
verified HTTPS with zero changes. The source now uses that collection's filter
argument and declares its version explicitly. The diagnostic also checks
module argument names, required module availability and all six stage syntaxes.
Forty-four offline tests, seven syntax checks and production-profile lint pass.

This records runtime inspection and compatibility work; actual Content View
publication, host reassignment, patching and reboots remain unrun. The separate
snapshot and rollback task stays on hold. All other project references and
working changes are preserved.

## Keep inventory examples separate from runnable RHEL stages — 2026-11-04

Umbrella implementation: `e67abab701fb0e0352c2a82917c21d9013ed290e`. The RHEL source pin advances
to `8ff8e509d845eda9db7ee77a28947b670af30495`, including inventory-format
fix `224a8b12c9ff9474567c3491b9439c8024237a40` (0.1.2).

AAP discovered the YAML inventory example as an extra playbook after source
synchronization. Its INI replacement keeps the project menu focused on the six
actual demonstration stages while preserving generic local inventory examples.
The playbooks, declared runtime collection, and later live-validation boundary
remain unchanged. Other project references and local working changes are
preserved.

## Separate RHEL source sync from runtime dependency installation — 2026-11-04

Umbrella implementation: `64b26b74564dcc508b44aca3127d8bc8834ef33d`. The project pin advances to
`5a01e8265986c29a3f9915dc9a01d460b98c7d31`, including source fix
`f528087bd55a7117eb2fee86860bb2888549ad9d` (0.1.1).

AAP also discovers a root requirements.yml during SCM updates. The collection
declaration now lives in dependencies/satellite.yml so runtime preparation is
intentional. The required certified collection and execution-environment
prerequisites are unchanged; no controller source settings or dependencies were
modified. Forty-two offline tests and production-profile lint pass. All other
project references and working changes remain preserved.

## Publish independently launched RHEL patching stages — 2026-11-04

Umbrella implementation: `976c50de2d522a6c3044e07e785b47174f9a7b51`. The RHEL-sniperpatching
submodule advances to `88425187e5ecbd83225a7aede03b8c3d403bf142`, including
implementation `ba33c694edd16334a29126b4684a4c3a2d26a624` (0.1.0).

The user requested gradual demonstration stages: isolated preparation, a genuine
minor Content View update, host patching with reboot and fix proof, full
publication, explicit production promotion and read-only checks. Production
receives the exact tested version. Supported Satellite operations use the
certified collection; incremental creation uses the documented API because the
collection does not expose it. All other submodule references are preserved.

Forty-one offline tests, six syntax checks and production-profile lint pass.
Source validation and SCM synchronization do not establish live host patching
or restore readiness. AAP configuration-as-code integration remains later work.
The project README describes required runtime inputs and execution prerequisites.

## Verify monitoring and both private MCP integrations — 2026-11-03

Public AIOps implementations `ef7af00`, `06f64ba` and `ef45ec7` have now been
verified through their normal deployment jobs and independent read-only checks.
Monitoring DNS, trusted HTTPS, authentication, quarantine and proxy backend pass.
Both TRA MCP integrations reach their matching new targets while preserving
private configuration and existing client settings. The overview records this
actual state separately from website and remediation-loop work still pending.
No public MCP endpoint, new workflow or credential architecture is added.

## Describe the verified shared importer and automatic base access — 2026-11-03

Umbrella implementation `a5b56b1` advances AutoDeploy to `3a29555` and replaces
the outdated manual-token description. Normal base deployment publishes
per-instance API/MCP authentication and configures the selected AAP guest's
exact connection to its own hypervisor. Source implementations `931edb8` and
`3a29555` document the management automation and its validation.

The current shared importer has successfully restored AIOps, Assistant Team,
Windows Patching and Orchestrator configuration on a fresh test instance with
independent object and preservation checks. AutoDeploy's own import remains
pending the owner's choice about older jobs' hypervisor settings. AIOps
application data is held by its private companion; Linux MCP has passed an
actual read-only query. These results are distinguished from earlier importers
and from application jobs still requiring their own deployment checks.

Existing unrelated submodule working changes are preserved. No deployment,
new credential design or application workflow is introduced by this overview.

## Add RHEL-sniperpatching as a project submodule — 2026-11-03

Umbrella implementation: `eb4f7ebe02dbd135bb48eefa503adf443c006cc3`. Project initialization:
`a3c7cdfa6ae10c97f2b637c75f5a44193248e457`, with decision documentation in `28decaff64affcb4fc4c2f6c3116ddd894cce2ef`.

The user requested the public `RHEL-sniperpatching` repository as a submodule
of AAP Advanced Features. Its initial documentation provides the commit needed
for a pinned submodule reference, and the umbrella README lists the project.
The committed submodule URL uses HTTPS for public cloning and GitHub linking;
agent-side Git operations use SSH. Patching scope and implementation remain
undecided.

## Use one Git-token schema with a separate VM-state writer — 2026-11-03

Implementation `42bd149` and naming update `2f90107` align the AutoDeploy source
pin and overview with the approved writer change. The dedicated credential is
named `VM allocation git Pseudo CMDB writer` and uses the existing
`Cac_git_token_type`; repository read credentials keep their own read-only tokens.
Encrypted base and saved templates use the same name and `inputs.token` field.
The source derives the fixed repository URL from encrypted runtime configuration,
so extraction also attaches its existing environment Vault.

Controller refuses changing the type of credentials used by job history. The
owner approved creating a production replacement, updating active assignments,
verifying it and then deleting the retired credential; no job record is deleted.
The unused writer on the existing test controller changes type/name in place.
The source's 173-test suite and production lint pass; private comparisons preserve
reader values, literal templates and allocator state. The temporary Git/YAML
registry still has a separate backlog item for replacement by a real CMDB.

This retrospective records significant decisions from Git history and available
session requirements. Implementation details belong in the individual projects.

## Consolidate registry reads on existing repository credentials — 2026-11-03

Umbrella implementation `5e79976` advances AutoDeploy to `540594b` (0.28.9).
Source implementation `328c982` follows the owner's approval to reuse the
existing AutoDeploy secrets repository read credential for the registry.
The action binds its repository to encrypted runtime configuration and ignores
launch namespace overrides. Preparation retains the saved repository pair and
adds only the pinned Machine credential.

Companion implementation `e94e312` aligns five saved consumers, removes the
redundant reader credential/type from base provisioning and updates extraction
dependencies. The existing token read the actual registry ciphertext, and the
protected runtime URL matches that same repository. All 171 tests and production
lint pass. Writer inputs, token permissions and registry ciphertext are unchanged.

The owner separately requested a real CMDB instead of the temporary Git/YAML
registry. Beads `bead-wd-sc8` and the source work plan record that requirement;
selection and migration require an agreed design. No CMDB implementation or
allocation-writer change is part of this reader migration.

## Reuse one AutoDeploy CaC Vault for registry state — 2026-11-03

Umbrella implementation `4db042d` advances AutoDeploy to `cafcc98` (0.28.7).
Source implementation `eb6b214` follows the owner's instruction to reuse the
existing AutoDeploy secrets repository CaC Vault for registry encryption and
decryption. Preparation retains that saved Vault and adds only the registry
reader and pinned Machine; no distinct registry Vault is selected.

Companion implementation `79ff338` removes the redundant Vault from desired
bootstrap, selector associations and extraction dependencies. The existing
registry decrypts with the maintained shared password, so its ciphertext and
reservation history remain unchanged. Forty-nine focused checks, selector
syntax and production lint pass. This change does not delete credential objects,
rotate keys or alter either custom Git credential type. The five direct project
imports and their fixed `aap_cac_project_id` Extra Variables remain unchanged.

## Call one importer directly and name configuration deployments explicitly — 2026-11-03

Umbrella implementation `ca095d4` advances AutoDeploy to `e2d4360` (0.28.5).
Source implementation `b5fb34b` removes all five unused per-project wrappers;
the five Job Templates call `deploy-cac-project.yml` directly with their fixed
`aap_cac_project_id` in saved Extra Variables, as required by the owner.

The owner also requires the Deploy prefix. An existing application deployment
already uses an otherwise matching name, so the owner explicitly chose
`Deploy <Project Name> CaC` for all five configuration imports. Companion
implementation `35e3bc8` aligns the encrypted names, selector keys, survey title
and extraction references. The naming helper and public overview use the same
rule. Existing IDs, credentials, permissions, schedules and workflow links are
preserved. Twenty-four focused checks and importer/selector syntax checks pass.
No configuration import or application job is launched by this change.

## Share project imports and derive their Job Template names — 2026-11-03

Umbrella implementation `ba477f2` advances AutoDeploy to `ab805f0` (0.28.3).
Source implementation `305b0cd` replaces the five import engines with one
`deploy-cac-project.yml`; `3028df4` derives readable deployment template names
from project IDs, preserving word order and the AIOps/AAP acronyms. The previous
playbook filenames remain thin aliases. This keeps one implementation while
each project retains its own saved repository Git and Vault credentials.

Each fixed project ID determines its private `<project-id>-secrets` repository
and `vaults/cac/<project-id>-cac-vault.yml`. All five encrypted companion captures
are migrated, including their metadata, extraction references and documentation.
Central implementation `0c3e1e0` aligns the final template names, selector keys,
inventory references and protected-debug descriptions. Original secret values,
all 43 literal template markers and unrelated encrypted files are preserved.
Companion correction `322e86a` also matches the destination-host survey help
text to production exactly, preserving all other configuration values.

The destination inventory host and a native AAP API credential are selected at
launch. Its verified HTTPS origin must match the stored `ansible_fqdn`; source
execution environments call the destination API directly. Project imports and
prerequisite preparation no longer read installer passwords over SSH. Existing
and self destinations are supported by the standalone importer; the optional
multi-project selector retains its separate fresh-target preparation checks.
No destination API credential is provisioned by this refactor.

Generic resource handling creates group skeletons before memberships, preserves
masked service credentials and existing activation states, and creates new
activations disabled. The full implementation suite passes 170 tests; focused
naming, extraction, real TLS and Ansible rendering checks cover the final
references. Actual cached collection versions match the tested modules.
Independent production readback preserves all 124 template IDs and all 37
credentials. The seven intended template configuration updates and final five
name changes preserve grants, schedules and all 76 workflow nodes.

No use-case import, application job, VM operation, production SSL change or
credential rotation is performed. The owner explicitly deferred review of the
existing custom allocation/registry credential types until after this work;
that discussion is tracked separately as `bead-wd-72f.6`.

## Analyse consolidation before replacing use-case importers — 2026-11-03

Umbrella update `1937e69` publishes the recommendation from AutoDeploy analysis
`96ce498`, documented in `5e4293a` (0.26.3). All five CaC importers share the same
basic mechanism. Their resource schemas, names and ordinary validation should
be data for one generic playbook. Existing Event Stream and workflow support
removes reasons for duplicate API passes. Pinned EDA project field omissions and
asynchronous inventory group ordering need reusable resource-level handling.

Durable target service credentials require explicit lifecycle handling or
equivalent prepared inputs. Content/server preparation and the selector's child
job orchestration remain distinct from configuration import. One shared playbook
does not decide how AAP binds repository and destination credentials before
launch; that contract remains open under `bead-wd-72f`.

The analysis checked source references, vendor role/module behavior and an
illustrative schema. A zero-API synthetic probe found a local EDA activation
compatibility issue, tracked in `bead-wd-72f.4`; no production behavior was
attested or changed. The proposal does not require a new planner and distinguishes
disabled schedule definitions from enabling automated execution. Only
documentation and version metadata changed; no import or deployment job ran.

## Give each CaC repository its own credential pair — 2026-11-03

Umbrella implementation `8ea60c1` advances AutoDeploy to `8865506` and documents
the repository-specific read-token and CaC Vault pairs. Source implementation
`7e5f672` provisions all five pairs through encrypted bootstrap inputs; companion
capture `4ab587f`, documented in `3dc217a`, updates template bindings, source pins
and extraction ownership references. Each importer receives its repository's
pair. Runtime environment and instance-registry credentials retain their roles.

The owner authorized changes on production and the existing fresh test instance.
Existing readers were renamed in place; the base Vault was retained and four
repository Vault entries were added on each controller. Independent readback
verified all 124 production templates, the fourteen affected assignments, both
controllers' named pairs and unchanged unrelated configuration. Existing access
boundaries and secret inputs are preserved. Protected before/after evidence is
stored in the encrypted companion migration record. A tracked-file scan covering
decrypted configuration found no active old-name references; historical evidence
remains factual. Paired-bootstrap fixtures, selector checks and the corrected
example validate the source changes without a deployment or use-case import.

Destination API credential selection and inventory-based launcher replacement
remain pending under `bead-wd-72f`. Future extractor credential routing before
repository rekeying is tracked in `bead-wd-72f.2`.

## Store AAP API DNS names in inventory — 2026-11-03

Umbrella update `5ae7136` advances AutoDeploy to `81c7a2b` and documents the
explicit `ansible_fqdn` contract. Companion implementation `720710d`, documented
in `e143ebf`, saves the same metadata in the encrypted shared inventory capture.
The owner confirmed the numbered instance was an example; only the existing
verified AAP inventory entry was updated. Live readback and a decrypted capture
comparison confirm preservation of other variables, groups and literal tags.

The intended lookup uses the launch-time instance name and its stored DNS name
to form a verified HTTPS origin. Credential selection and replacement launcher
implementation remain deferred under Beads `bead-wd-72f`. No use-case job ran,
and this umbrella update changes only AutoDeploy's submodule pointer.

## Implement placement and future TLS before deciding use-case credentials — 2026-11-03

AutoDeploy implementation `aaafed2`, documented in `ada63ca`, adds the inventory
placement contract and future upstream certificate verification. Companion
capture `e3a171b` preserves the shared inventory's existing variables and groups
while adding per-hypervisor VM placement. The target instance remains a required
launch-time input. This umbrella update advances only the AutoDeploy submodule.

The owner retained public API access for the UI, declined API delegation and
prohibited production SSL changes. Existing deployments remain unchanged. Real
TLS refusal cases, Ansible publication/rollback and nginx syntax checks validate
the future code; no new VM or use-case deployment was run. Credential management
is deliberately deferred in Beads `bead-wd-72f`, before workflow replacement.

## Review the number of Job Templates across projects — 2026-11-03

Planning update: `57412d1`; authoritative task: Beads `bead-wd-1kf`.

After the production label audit, the owner considered the number of Job
Templates excessive and requested a review in the umbrella overview. The README
and planning overview now reference a review of purpose, usage, duplication and
consolidation opportunities across projects. Recommendations must preserve
required functionality, workflow dependencies, access boundaries, recovery paths
and useful independently rerunnable stages. The review remains open; this
planning update changes no deployed templates or project implementations.

## Create a dedicated repository for agent-generated code review rules

Implementation commit: `330b0a6`.

The repository owner requested `Agent_generated_code_review` as another
independent repository and submodule, with its README reserved for rules for
reviewing AI agent-generated Ansible code. Keeping the guidance separate allows
it to evolve independently of the reviewed projects. The rules will be
formulated after repository creation; this change does not introduce review
tooling or modify any demo implementation.

The new repository matches the public umbrella's visibility. Its committed
submodule URL uses HTTPS for GitHub linking, while local Git access uses SSH.

## Complete the fresh Windows end-to-end test and post-run verification

Umbrella update: `fb41bad`, tracking Windows through `6c23d61`. Workflow ordering
and metadata-only teardown checks were implemented in `07e1200`; application
reboot completion and standalone assessment configuration were fixed in `95e29f1`.
The operator authorized destruction only of the four Windows demo clones and
their owned disks. A preservation baseline and independent verification proved
the other seven VM definitions/states and both base images unchanged before
and after the complete rebuild.

Fresh workflow 2303 passed all 21 stages in 3h48m50s, including evaluation
activation, both repository pipelines, the internal April ceiling, independent
managed OS patch jobs and application baseline-to-current deployment. Actual
Controller timestamps verify both imports converged before the ceiling and both
patch jobs completed before baseline applications. Both endnodes were created
with 4096 MiB, verified in libvirt and Windows. The fresh Server 2025 clone
activated from an initially unlicensed state and returned to its original
topology, closing the previous live-validation gap.

Follow-up inspection found missing credentials on the standalone assessment
template and a later Server 2025 reboot marker. Preserve the successful workflow,
repair the reproducible template configuration and shared application reboot
checks, then rerun only the affected stages. Corrected upgrade job 2346 passed
with one changed task, the required Server 2025 reboot. Final assessment 2349
confirmed both April builds and no pending reboot; Check job 2351 found zero
applicable updates on Server 2025 after that restart. Five additional tests
cover seven reboot-control scenarios, including clean skips and uncleared-marker
failure. Detailed stage timings and original/follow-up evidence are recorded in
the Windows test report. Only the Windows gitlink and umbrella documentation
change here.

## Complete Windows patching and verify per-clone activation automation

Umbrella update: `e98d98a`, tracking Windows documentation through `70ec181`.
The per-clone activation implementation `88b307b` and review fixes `f198c25`,
`62d501e`, `a99cf7a` add a separate deployment stage after Windows basics and
before repository preparation. Use existing encrypted credentials and approved
temporary connectivity while preserving permanent adapters and verifying the
original topology after cleanup. Licensed clones remain read-only. Inventory
selection accepts the actual host alias; libvirt comparison excludes generated
network port/bridge metadata while retaining network identity and other guards.

Native Ansible controller configuration created the activation template and
workflow handoff. Check job 2283 and normal job 2286 passed on all four existing
licensed clones with zero changes; twenty regression tests cover guard and
cleanup cases. Fresh unlicensed activation still needs a controlled full
deployment to prove it end to end. The earlier successful complete workflow
predates the new activation stage.

Both Windows endnodes now meet their April OS and .NET baselines with no
applicable updates or pending reboot. Both run with the requested 4 GiB memory,
applied through clean full VM restarts at safe servicing boundaries. Record
the download repair separately from actual update installation: Server 2025's
successful 1h38m52s job includes earlier HTTP retries. Detailed results, actual
restart counts and application-feed audits are in the Windows project. Only
that submodule and umbrella documentation are changed here.

## Increase Windows memory and repair modern WSUS payload delivery

Umbrella update: `d4fc3dc`. Windows changes: `7e206ce` raises managed-guest
memory to 4 GiB and documents a full clean VM stop/start for existing guests;
`f9883a8` adds the inherited IIS MSU/WIM mappings required by Microsoft for UUP.
Windows decision documentation is captured through `c6bb296`, including the
requested review of Microsoft reboot guidance.

The operator authorized restarting the complete VMs to apply memory changes.
Wait for each client's active servicing to finish before shutting it down.
Server 2022 reached the April baseline, passed its empty-update and reboot
checks, then restarted with 4 GiB confirmed by libvirt and Windows. Server 2025
was still downloading when the missing MIME mappings were diagnosed: the
exact payload existed with its expected length but IIS returned HTTP 404.
Apply the focused setup tag through the existing Job Template and verify HTTP
delivery and actual client progress separately. These findings do not establish
RAM as the cause of every long job.

## Recover evaluation activation and enable independent Windows patch jobs

Umbrella update: `3bc2044`. Windows fixes: `a47bd1c` for remote-compatible reboot
assessment, `ce142d4` for native action argument types and exact filtering, and
`476f4e8` for simultaneous host-limited jobs and measured runtime analysis.
Windows decision documentation is captured through `bb215c5`.

The operator authorized temporary connectivity for the existing Server 2025
evaluation. Windows activated automatically with 180 days remaining; removal
of the live-only adapter restored isolation, with internal WSUS policies still
correct. Subsequent live patch attempts exposed a remote-restricted WUA interface
and native-module argument/filter compatibility issues. Focused fixes preserve
existing access controls, exact observed updates and license guards. Eight
Python checks and fifty-one PowerShell assertions on each repository server
passed after the fixes.

The operator selected separate Job Template instances per managed host for
concurrent patching. The playbook retains sequential client processing within
each launch. Each limit also includes the internal WSUS group for shared
read-only readiness checks; managed targets must remain disjoint. Controller
settings and a targeted launch were independently verified through MCP. Client
installation is in progress and final build/reboot verification remains pending.

The ten most recent successful Windows jobs were analyzed from their AAP event
timings. Long synchronization, transfer and combined verification/import phases
dominate the historical sample; timings predate removal of redundant hashes.
The guide separates measured facts from resource hypotheses and records startup
costs without assigning an unsupported cause. Only the Windows submodule and
its umbrella documentation change here.

## Review automation for simplicity while preserving functionality

Planning updates: `b8b0bab`, `cd51d12` and `bb13308`.

The operator expanded the umbrella code review TODO to cover Ansible and its
supporting languages. Requested review criteria include APME, applicable CoP
guidance, readability, suitable certified collections, Ansible wherever possible
and minimal supporting code. Agent operations should prefer available MCP tools,
with a reason recorded for necessary direct API access.

The operator also requested strict Ansible linting across all Ansible content.
The review must fix findings and keep rule exclusions minimal, with each
exception explicitly justified. This records the review requirement; it does
not claim existing content has passed linting.

The review must also question overengineering, unnecessary steps and excessive
verification. Cleanup and simplification must preserve required functionality,
verified through focused checks. The operator also requested checking speed
optimization potential: use timings to identify slow steps and repeated work,
and prefer simple improvements that preserve functionality. These updates record
review work; they do not change project implementations or deployed systems.

## Publish monthly internal Windows baselines and guarded client patching

Umbrella update: `858ccb7`. Windows implementations: `eae5cbd` for named monthly
ceilings, `5e401ac` for managed update/reboot cycles, `63f4f1f` for removing
repeated payload hashes and `257f5bf` for internal-only policy reconciliation.
Evaluation prerequisites and subsequent client-source checks: `8f8539f`, with
decision documentation `abbafcc`.

The operator requested reproducible Ansible playbooks and Job Templates for a
named 2026 monthly cutoff on internal WSUS, followed by client installation of
the currently served baseline through any required reboots. Native Ansible
handles orchestration, installation and rebooting; WSUS API operations and
read-only guarded update searches use PowerShell through Ansible. External WSUS
retains newer content. Existing verified content skips external preparation and
transfer, and payload hashing stays at transfer boundaries instead of repeating
during policy checks.

Live publication verified the internal April 2026 ceiling and ready content.
The client Check run stopped on an unreachable Server 2025 endnode. A later
read-only WinRM audit confirmed both clients' internal WSUS settings and traced
Server 2025 shutdowns to expired evaluation activation grace. Activation and
network changes were not performed. Full client Check completion and actual OS
installation remain unverified. This umbrella update advances only the Windows
submodule reference and its documentation.

## Track recoverable MCP access for each deployed platform

Autodeploy planning: `e1aaed8` (0.10.4).

The operator requested future per-instance MCP token creation and recoverable
Vault-encrypted connection values in the private base repository. That work needs
a separately scoped Git write credential and protected client-side configuration
with CA trust. Existing import access remains read-only. Token creation is manual
for now; no persistent token provisioning, encrypted write-back or client trust
automation is implemented by this planning change. The umbrella advances only
the Autodeploy reference and related documentation.

## Verify Assistant Team configuration import and shared base prerequisites

Autodeploy documentation: `2858b56` (0.10.3), following verified administrator
password rollout documentation `b80a1f0` (0.10.2). Encrypted configuration fixes:
Assistant Team `094ee7f`, documented by `634f3ca`; shared base `63f08ff`.

The requested Assistant Team import succeeded after omitting empty credential
names from public code projects and making the generated platform CA available
to project-update execution environments. The remote Podman runtime resolves
volume sources on the host, so shared base declares the installer's host trust
directory as a read-only mount while preserving existing mounts and certificate
verification. The pinned certified collection was curated through local PAH and
the existing execution image was verified in the Controller runtime store.

Base job 2137 applied the trust setting, both project sync retries succeeded, and
import job 2139 restored 21 ordinary objects and six templates. Independent
trusted-TLS comparison passed 396 checks. Temporary tokens and workspaces were
removed. The earlier administrator-password rollout and configured-login rerun
also succeeded, with the installer inventory aligned. Runtime VM, recovery,
provider and optional maintenance automation remain separate and were not run.

The operator also requested a TODO for complete Intelligent Assistant/Lightspeed
CaC capture and independent rebuild, including service/installer settings, vaulted
credentials and passwords, and Gateway OAuth configuration. This is planning only.

## Define production replacement and encrypted seed credentials

Autodeploy: `c51aede` (0.10.1), including administrator-password implementation
`1216f38` and the existing-token importer correction `1926669`.

The operator clarified that the goal is an AAP capable of assuming production
tasks and deploying further AAP instances. A trusted seed needs independent
initial Git and Vault access. The operator requested encrypted copies of those
credential inputs in base for provisioning a trusted replacement. Actual target
credential and deployment-template restoration remains unimplemented; the plan
now tracks those gaps, complete production capture, job handoff, functional
tests and controlled takeover. Separate use-case ownership is preserved.

The Assistant Team importer and import template are prepared, with the provided
token encrypted and attached using the existing Git-token type. Token validity
does not establish private-repository permission: access verification still
fails. No import was launched. The initial administrator-password rollout also
stopped before target changes; its base Git credential was repaired, but live
password verification remains pending. This documentation does not resume
stopped jobs or establish takeover readiness.

## Verify Orchestrator configuration import

Import implementation: Autodeploy `bf12d01` and `de5b54c`, verified from
`d64e336` (0.8.3). Encrypted configuration: private capture `0fd3b53`.

The requested configuration import completed successfully. Independent read-only
API verification checked all eight owned objects against the encrypted intended
configuration, including project synchronization, inventory and execution
environment references, credential and label attachments, surveys, and extra
variables. Comparison accounts for Ansible rendering export wrappers and the
local Python interpreter variable. All 147 checks passed; TLS verification was
enabled and the temporary read-only token was revoked. The registry password
is present and API-masked; its exact value cannot be read back for comparison.

The imported deployment and cleanup templates have no job runs. This confirms
configuration delivery; OpenShift runtime deployment and functional testing
remain separate work. Verification output stays outside Git.

## Align Orchestrator and refresh Assistant Team configuration captures

Autodeploy documentation: `d64e336` (0.8.3). Private capture implementations:
Orchestrator `0fd3b53`; Assistant Team `2c3a825`, with history `fbd7afd`.

The operator selected `Orchestrator EE` consistently across its definition and
references. Assistant Team now follows current public code and external encrypted
configuration credentials. Its six deployment/recovery templates are separate
from optional authentication maintenance requiring authorization for the target
AAP. Existing encrypted authentication/configuration files were preserved.

Native export, owned references, strict rendering, missing-input guards and
private Vault round trips passed. The capture records PAH and image prerequisites;
its importer and target preparation remain outstanding. No configuration import,
runtime automation or provider authentication refresh was launched. This update
tracks only the Autodeploy submodule and related documentation.

## Roll out PAH base sources and prepare the Orchestrator import

Autodeploy implementations: `5fc2c98`, `40906b1`, `bf12d01`, and `de5b54c`;
verified rollout documentation: `0777bec` (0.8.2). Encrypted base update: private
configuration commit `82643da`.

The base rollout succeeded with protected logging after correcting an API
summary-field assumption and omitting upstream authentication fields until a
Red Hat token is supplied. Independent checks verified ordered local PAH sources,
unchanged collection versions, no collection sync, persistent read-token reuse,
and temporary-token cleanup. Direct public Galaxy is no longer an organization
source. This completes base repository setup, while collection preparation
remains a use-case task.

The user separately requested an Orchestrator CaC import playbook and Job
Template. The entry point loads its existing encrypted capture, checks readiness,
and imports definitions without launching deployment or cleanup. Tests and
syntax passed, the managing AAP project synchronized, and the new template's
Git and Vault attachments were verified. Its last job remains empty; neither
configuration import nor OpenShift runtime deployment was launched.

## Define PAH responsibilities and verify Windows configuration import

Autodeploy implementation: `d2e6988`; decision documentation: `66152f6` (0.6.5).

Base owns PAH repository and Controller content-source setup without collection
synchronization. Each use case declares its collection needs. A complete
step-by-step CaC guide and the remaining PAH setup are explicit project TODOs.
Bootstrap Git credentials must be available before downloading a private vault;
they are distinct from the target AAP's project Source Control credentials.

With repository access supplied, the Windows import completed after a retry.
Independent API verification found all 35 expected objects, the 17-node/16-link
workflow, and the expected group memberships. No imported Windows automation
ran. A regression reproduces the clean-target parent/child group race; the
importer now creates all groups before linking them. That ordering fix has
offline validation, while the successful live import used the preceding source.
The target's default public Galaxy attachment still needs replacing as part
of PAH base setup. Only the Autodeploy submodule reference changes here.

## Plan recoverable backups of public and private Git repositories

Planning update: `841fc29`.

The user requested Git backups as important, non-urgent recovery work. TODO
task 11 now includes automatic backups of the umbrella, project repositories,
and private secrets repositories, preserving complete history and all refs
outside the primary Git host. Backup verification and restore tests are part
of the requirement so that a successful copy alone does not imply recoverability.
Access credentials and Vault decryption material remain encrypted and separate
from repository backups. This records future work; no backup implementation or
schedule was created.

## Deploy each demo's AAP configuration separately with explicit target inputs

Autodeploy implementations: `a64e16c`, `a84bf09`, and `5ccb0ca`; referenced source
documentation: `feab2eb`. Orchestrator implementation: `e3d32ba`; decision history:
`69fe8fa`. Private capture updates: `d8c6aa1` for Orchestrator and `9d35857` for
Windows.

The AIOps import needed an explicit exclusion for the CoP Event Stream role,
whose item schema differs from the dedicated module definitions. Its corrected
import succeeded; independent API checks verified all 29 expected objects and
both activations running. This verifies configuration import, with functional
remediation tests still separate.

The user then authorized Windows configuration import after its missing machine
password was validated and saved in its encrypted capture. A dedicated playbook
and Job Template load only that private capture, reject job-launch and schedule
definitions, protect credential inputs during diagnostics, and clean temporary
access afterward. Each private repository requires its own allowed read access;
sanitized Git error categories make access failures visible without logging
secrets. Importing definitions does not launch their Windows automation.

The user also requested portable Orchestrator target inputs and cleanup. Source
playbooks no longer load the old AAP vault implicitly; source template surveys
and encrypted definitions now accept the intended target explicitly. Cleanup
uses exact requested application names and a temporary Gateway token. The now
unused playbook Vault attachment was removed from those two templates, retaining
the shared credential for its other users. No Orchestrator deployment or cleanup
was run. Only the Autodeploy and Orchestrator submodule references change here.

## Recover installer monitoring before configuring the new platform

Autodeploy implementation: `64aec45`; verified-deployment documentation:
`94705fa` (source version `0.5.10`).

A Controller timeout stopped monitoring while the remote installer was still
running. Starting another installer would have risked overlap, so Stage 03 now
accepts the original async job identifier and observes it without host preparation,
inventory edits, or another installer launch. The template time budget allows
for host preparation as well as the installer's own async limit.

Live recovery confirmed the original installer's successful exit and Controller
health. Stage 04 then imported the subscription and applied only the platform
organization and setting, with token and workspace cleanup verified. All four
stages have therefore been verified as individually launched jobs; automatic
handoff remains planned, and no use-case deployment was launched. This umbrella
update changes only the Autodeploy reference and related documentation.

## Keep deployment fixes and encrypted demo captures independently reviewable

Umbrella update: `e9ce160`; Autodeploy implementations: `97e3236`, `33f2575`,
and `91b5fc6` (included through its `85b6cb0` reference).

The Autodeploy reference now includes the declared DNS lookup collection,
AIOps Event Stream-before-activation ordering, and a consistent CoP credential
schema. Private configuration captures remain separate from reusable playbooks.
The user requested additional private encrypted captures for Orchestrator,
disconnected Windows, and Assistant Team. Plaintext captures, export output,
and ownership inventories stay outside Git; capture work does not authorize
deployment of those demos.

Source validation is documented in the individual project. The DNS retry passed;
the fresh AAP installation and platform-only configuration are tracked separately
from the unlaunched AIOps entry point. No unrelated submodule references changed.

## Review Ansible readability and collection suitability together

Planning update: `ea6953788ee24baead8ae251a6cb22e99257634c`.

The user expanded the existing readability review to cover all Ansible playbook
content, including roles and included tasks, and to consider reliable collection
modules and roles where appropriate. TODO task 10 now asks reviewers to prefer
certified, validated, or maintained community collections while checking their
maintenance, version compatibility, dependencies, PAH availability, and actual
behavior. Collection use alone does not justify a replacement; improvements and
validation remain owned by each project. This records future review work and
does not claim that the content review has already been performed.

## Track independent Autodeploy versions and shared agent rules

Autodeploy implementation: `f3efca9`; decision-history follow-up: `423bda5`.

The user adopted per-commit versioning for the Autodeploy project alone and
requested its `0.0.1` release. Feature commits increment minor and reset patch;
other commits, including documentation, increment patch. The project provides
generic empty CaC templates separately from its encrypted environment
configuration. The subsequent documentation commit advances its branch version
to `0.0.2` while the published source baseline remains tagged `v0.0.1`.

The user also requested a future umbrella task to define general development
rules for agents, using versioning as an example. TODO task 7 tracks that work;
it does not impose a shared version number or new rules on other projects.

## Separate projects and reproducible references

Commits `69b1fb0`, `ce277b1`, `708f380`, `c1d89db`, `a740487` and `2321b60`
converted projects to submodules, allowing independent histories while keeping
explicit versions in the umbrella repository. `9831b6b` documented this layout.
`7a74751` retained HTTPS URLs for anonymous cloning and GitHub linking; agent-side
Git operations use SSH, while AAP source synchronization uses HTTPS.

## Encrypted runtime configuration

`0655913` made encrypted configuration available to AAP at runtime without
committing plaintext secrets. `a9c30e9` added an encrypted network inventory and
a central inventory/CMDB follow-up, so environment-specific addressing remains
protected while a more durable source of truth is considered.

## Modular disconnected Windows demo

`e9b63cd` introduced the Windows project. `4d0c32d` tracked separate Windows
basics, WSUS and Chocolatey setup stages for independent execution and recovery.
`c8bf8cf` added parallel service setup after preparation and explicit WSUS
synchronization/export/import. `9beea27` tracked the equivalent application
content pipeline and baseline-to-current upgrades.

## Guarded lifecycle and focused recovery

`0112532` tracked Windows-only clone destruction guards. `9344954` added
independent teardown verification and a reliable scheduled network launcher.
`06e3d83` tracked bounded WinRM reconnection during network changes. These
decisions support repeated demo deployment while protecting unrelated VMs.

## Approved repository onboarding

`13dc9e8` tracked version-scoped, idempotent Nexus EULA acceptance after explicit
approval. The Windows project's decision history records the implementation
commits and subsequent validation fixes in greater detail.

The updated Windows reference includes `95cbd03` for Windows package-array
validation and `cb629a0` for the verified application pipeline and retrospective
history. Targeted recovery retained the successful VM and WSUS stages while
verifying both internal release feeds and endnode upgrades.

`06474a4` records the subsequent successful fresh-environment workflow 1252,
which verified all 17 stages together after guarded Windows-only teardown and
preservation checks. No design change was needed for that complete rerun.

## Snow demo plan review

Commit `6509b3020c06d040a35fe3d0bb91d44a4daa6b4d` updates the Snow submodule reference to `f27d3d6`
and describes its current planning status in the project index. The referenced
project incorporates the user's approved corrections for repeatable setup,
persistent incident correlation, verified integration permissions, Spoke setup
feasibility, and standalone project dependencies. Its own decision history records
the review rationale and plan-update commit `8feca9e`.

The umbrella update was prepared in an isolated checkout with submodules left
uninitialized, preserving the other project's concurrent working copies and
their recorded references.

## Publish the AIOps hostname revision on main — 2026-10-30

The user prefers main and approved completing the website-hostname revision
there. The submodule now points to source commit `094d427`, which includes
implementation `89e113f` and the verified Vault-association rollout record.
The project index describes the environment-selectable website checks. Other
submodule references were left untouched; their working copies were already
modified by separate work.

Three local source tests pass. The existing restore and rearm templates received
their existing project Vault credential before main was advanced, with machine
credentials preserved and API readback verified. No lifecycle job was launched.
The original hostname feature branch is merged and removed, so its completed
progress is available through main.

Submodule-reference and README implementation commit: `c58b1d5`.

## Link durable task records and clarify deployment destinations

The operator requires tasks and decisions to remain available from Git after
reinstalling the original host. Implementation `f77b43b` links the current
AutoDeploy task/decision/restart documents and Hactar recovery records, preserving
unrelated submodule changes. The AutoDeploy reference includes the public task
overview and encrypted full-record export tooling.

The overview now describes instance-selected API/MCP authentication, retaining
the older four production stages while excluding them from future installations,
and verifying newer stages against their own or selected remote hypervisors.
It distinguishes current private runtime Vault locations from AutoDeploy's
existing encrypted runtime file. CaC installation and actual use-case behavior
remain separately verified; these documentation changes authorize no live rebuild
or original-host modification. Relative links, privacy patterns and diff checks
passed.

## Verify the selected guest release through normal automation

The AutoDeploy reference advances to `d5ddc2a`, including shared verifier fix
`d2d7254` and normal source job 3282 acceptance. Assistant revision `6098490`
ran the configuration-only path without provisioning or package updates.
Independent live/saved-policy, guest-connectivity and VM/service preservation
checks passed; production access remained blocked. The three encrypted captures
and source inventory match the intended transition, with tokens, allocation
history and existing literal template tags preserved. Hactar evidence update
`9d7e835` also refreshes the full encrypted task recovery copy.

This verifies the generic deployment hook for the selected guest. Other guest
restrictions and complete recovery/version-to-version acceptance remain open.
The four older production stage templates and the older destroy template were
preserved; unrelated working submodule changes remain separate.

## Verify portable AutoDeploy configuration and monitoring — 2026-11-04

The AutoDeploy reference advances to `ce2ab03`, documenting implementation
`a522e7b`, native-rule/group correction `1e89880` and trusted self-targeting fix
`2ef4d42`. Normal remote imports installed fourteen templates while preserving
fifty-five existing templates. The receiving AAP then completed selector 84,
prerequisite job 86 and importer 88 on `8c5a05c`, preserving all sixty-nine
template IDs and bindings. The older production-only family remains on its
original controller and outside future bundles. A complete successor VM cycle
and independent recovery remain separate acceptance requirements.

The AIOps reference advances to `55bf093`. Normal monitoring jobs enabled the
selected minimal guest's Linux/ICMP checks, with fresh data, and disabled copied
Apache checks in place. Problem guard `ba7785d` rejects recovery and unknown
events. General AI repair remains disabled pending the concrete private-runtime
prerequisites in `bead-wd-72f.33`; website recovery stays active and verified.

The inventory display rename preserves physical VM, DNS, allocation and token
identities. Its normal AIOps refresh retained runtime ciphertext and activation
state. Future shared-capture cleanup removes fourteen project-runtime fields;
older live production consumers still retain their required variables. Hactar
publication `26ea548` preserves the exact verified permissions, independent
deployment evidence and full encrypted task recovery records. Unrelated working
submodule references are preserved.

## 2026-11-05 — Track verified RHEL patching and configuration deployment

The umbrella now tracks RHEL `9383e56bef6b8c3366077f357f8a5b7bec5f8838` (0.5.6) and
AutoDeploy `0442d43c2790ec5f8b51868334b5c4999f540637` (0.44.2). Other project references are preserved.

The first RHSA interval verified baseline exclusion, one-advisory minor updates,
native RPM fix checks on Test and Prod, and reuse of the exact tested minor.
The midpoint cutoff was published and verified before Test promotion, preserving
the earlier fix and excluding the next RHSA. No automatic midpoint calculation
is claimed. The RHEL CaC import, seven-template readback and receiving-runtime
diagnostic also passed through the shared importer and protected companion.
The original five bootstrap pairs remain required; RHEL inputs are optional
together. No additional package upgrade is available in the first interval,
so handling that full-host no-update case remains a separate decision.

Umbrella implementation commit: `3e0fc2a4ab7e93b0b3e8c9faa3f0a0f38ff58c55`.

## 2026-11-05 — Complete the lean RHEL workflow

The RHEL reference advances to0.5.7 with the witness framework removed and
observed-failure protections retained. One complete RHSA then cutoff full-update
cycle passed on Test and Prod, including already-current runs and exact version
promotion. Other project references are unchanged. Implementation: `cf1b0f374fc16cc4ce01fd76c3375d4be8b0bf4f`.

## 2026-11-09 — Add the public RHEL Server CaC project

The owner requested public RHEL-ConfigAsCode and its separate private
RHEL-ConfigAsCode-secrets companion. Only the public project is a submodule;
actual host configuration belongs as whole-file Vault ciphertext outside this
umbrella. The committed submodule URL uses HTTPS for GitHub linking, while
agent-side Git operations use SSH.

Implementation commit: `665565e`. The initial pin is source
`976ab35fdad31c1b7d49b6619d2746bf12aef814`, version0.0.1. It records the
RHEL9/x86_64 modular configuration scope, role catalogue and template proposal;
no executable scanner, apply playbook, host capture or runtime acceptance is claimed.
Unrelated project pointers are preserved. Submodule URL/pin, documentation and
whitespace checks passed; no other submodule was initialized or changed.

## 2026-11-09 — Refresh the RHEL encryption-input documentation reference

Implementation commit: `3242dd1`. The RHEL public source pin advances to
`10309e62d0c39d8a292126c56b8ca497a94bb705`, still version0.0.1, to record
the owner's selection of an existing protected external encryption password file.
No credential name, path or value is stored in the public source or this umbrella.
The private companion remains outside the submodules. Module policy is still
an unapproved proposal, and executable scanner/apply behavior is not implemented.
No unrelated project pointer was changed by this commit.

## 2026-11-09 — Reference the incremental RHEL template draft

Implementation commit: `2c6db71`. Only the public RHEL-ConfigAsCode pointer
advances, to `8d92983ad94539dd97b9a455376782a04a6f4089`, version0.0.1.
The owner requested one-module-at-a-time template work in the original order.
The source starts with a commented root-password hash proposal awaiting scope
agreement; later areas stay unexpanded. No scanner/apply implementation or
runtime verification is implied. The existing README description remains
accurate. The private companion and unrelated submodule pointers are unchanged.

## 2026-11-10 — Reference the first RHEL deployment patch

Implementation commit: `4701ab5` advances only the public RHEL-ConfigAsCode pin
to source `b206bd3` (deployment implementation `9e64c7c`), version0.0.2, and
updates its README description. The source implements optional root hash,
declared accounts/public keys, wheel sudo and SSH password authentication.
The companion contains actual defaults and generated keypairs only as whole-file
Vault ciphertext and remains outside the umbrella. Local input tests, syntax and
strict lint passed; root-source authentication, AAP functional verification and
the subsequent minor scanner release remain pending. No unrelated project pin
was changed by this implementation commit.

## 2026-11-10 — Reference verified RHEL capture and replay

Implementation commit: `f383c4822036bf4139830881eb29ec6ef7ec6d80` advances
only the public RHEL-ConfigAsCode pin and its README summary to **0.1.0**,
source `7f979d8687c7b560017812f9fd16d66dcba2f21b` (scanner implementation
`19ead369c53b675815de5b6b78f8f835499cfde3`). Deployment patch **0.0.3** was
completed first. The four supported modules now have bounded encrypted capture
and stored-config replay. Repeatable command-line tests passed on both
authorized disposable guests, including fresh key/sudo access and no guest
changes on repeated apply or stored replay. All capture publication changes
were controller-local. Eight scanner fixture tests, syntax and offline strict
production lint also passed. Actual configuration, captures and evidence remain
encrypted in the private companion outside this umbrella. AAP acceptance and
snapshot restoration remain unperformed, and Job Template creation remains on
hold. Unrelated project pins and the committed HTTPS submodule URL are preserved.

Documentation-reference commit: `9c3d778b2f6e57c6bf74d9bb802aac463c276c33`
advances the same source pin to `34f4c774c72bab129ad520436a95b8a980229032`.
That source change only corrects an obsolete README sentence so the documented
stored-config test route matches the already verified scanner workflow; version
and executable code are unchanged.


## 2026-11-14 — Own the shared RHEL VM creator in the umbrella

Implementation commit: `052ce3c0d9f9d7fb78115101fdafaa5945cc01d7` adds the
canonical `playbooks/deploy_generic_linux_vm.yml`, focused roles/tests and
operator documentation. This first executable umbrella component is version
0.0.1 in VERSION; application submodules keep independent versions.

The owner selected one maintained creator for general original RHEL9.8 images,
Sniper RHEL9.4 patch-test images with updates disabled, and prepared AAP images
that retain their installer. AAP keeps resource reservation before creation and
registration/infrastructure/installation/base CaC afterward. Zabbix appliance
cloning remains unchanged. Actual image paths, checksums, access and host pins
stay in protected configuration. The approved minimal VM-only credential reuses
the existing Vault mechanism and private CaC repository.

Creation refuses existing domains/disks and unsafe image/target identities.
Prepared mode preserves installed content and accounts. Explicit no-creation
performs no remote work and supplies no existing-VM proof; its resource owner
must independently verify reuse. Partial task selection is rejected before host
work after an independent review identified a bypass through guest-only tags.
The corrected source passed25 fixture tests and syntax on actual Core2.20.10;
separate strict development-host lint passed with zero failures/warnings.
The operator guide records the exact runtime and the lint baseline difference.

This additive source publication does not switch existing callers. The shared
AAP base binding, five-step AutoDeploy integration, complete review/APME and
final relocated AAP end-to-end acceptance remain unfinished. Retain the Assistant
copy until its consumers qualify against the shared replacement. No VM, live
AAP workflow, credential value, environment configuration or submodule pointer
was changed by this implementation.


## 2026-11-14 — Preserve existing prepared-image escalation credentials

Implementation `543a32ed486e9ec94a8969a60ac2b82e706e010b` advances shared source to0.0.2. The
prepared AAP bootstrap file has no separate escalation password because its
existing native Machine credential supplies one. The shared creator now omits
an absent override and preserves that credential or an existing inventory value.
Explicit protected values stay exact; raw upstream bootstrap still requires
its existing matching login/sudo password contract. No passwordless assumption,
credential inference, login change or new secret source is introduced.

All27 focused tests and syntax passed on the same actual Core2.20.10 EE;
separate strict development-host lint passed without failures or warnings.
The new cases exercise real protected loading/preflight/add_host behavior,
including preserved inventory escalation, an explicit separate password and
rejected upstream omission. Final AAP and full review/APME acceptance remain
unfinished. Existing live consumers and guests were not changed.


## 2026-11-14 — Match native inventory host-pattern behavior

Implementation `d91c48db6c0752f396560095c2c8328b5b0e045e` advances shared source to 0.0.3. The
first native AAP test failed at local validation: its existing inventory had one
host named `hypervisor`, while the relocated guard incorrectly required a group
with that name. No hypervisor or guest play ran, and all existing guests and
source-image metadata were preserved.

Resolve the fixed `hypervisor` pattern with Ansible's native inventory_hostnames
lookup, then require exactly one match and verify that selected host against the
protected pin. Named hosts and single-member groups now share the same contract
as the execution play. No inventory, SSH policy, target scope or overwrite guard
is changed. New real-entrypoint fixtures cover both valid forms and refusal of
zero/multiple matches before SSH.

All 29 focused tests and syntax passed on actual Core 2.20.10. Separate strict
development-host lint passed without failures or warnings. Independent bounded
review found no significant issue in this correction. The failed native run
remains historical evidence; a successful full VM run on the corrected pin and
complete review/APME acceptance remain pending.


## 2026-11-14 — Preserve the existing-owner no-creation contract

Implementation `d0d6e6918d15695ec94d7bd85e40184bbec399e5` advances shared source
to 0.0.4. A paired AAP candidate supplied a verified existing-owner artifact and
false creation, but the shared loader still required a fresh image route from
its minimal encrypted bootstrap credential. That stopped a legitimate skip at
local validation. Do not invent a legacy image checksum to satisfy this input.

The existing owner now passes a distinct, exact six-field non-image route.
The shared loader accepts it only for strict false creation, retains protected
credentials and validates the selected name, resources and hypervisor pin.
Image path/checksum remain mandatory for fresh creation. Mixed maps, unknown
keys and credential/image overrides are refused. False creation still performs
no remote/image action and publishes only its skip marker; independent existing
VM verification belongs to the AAP resource owner. Original source-image
provenance stays null/unknown when historical evidence is absent.

All 29 existing shared methods, seven affected AAP methods and three actual
producer-to-entrypoint contract methods passed on Core 2.20.10, with both syntax
checks. Separate development-host strict production lint passed with no failures
or warnings. Independent bounded review found the prior contract defect resolved;
reviewed file hashes stayed exact. The AAP producer/test repair is implementation
`203c0999b8c8cdb15b7f2dea056cfd6535870906` on its separate candidate branch.

A general-image native creation completed on earlier source 0.0.3. Its independent
final verification and cleanup remain unfinished. Existing live source pins,
AAP deployment main, consumers and guests are not changed by this publication.
Complete formal review/APME, caller migration and live five-step acceptance
remain pending; this is not a completed acceptance report.

## 2026-12-07 CET — Sniper patching submodule renamed to RHEL-sniperpatching-rhel9

Implementation `5a79788`. User decisions of 2026-12-07 (recorded in the project
repository): the public repository `kvegh/RHEL-sniperpatching` was renamed to
`kvegh/RHEL-sniperpatching-rhel9` and its lean rewrite integrated as 1.0.0 (user
go-ahead 2026-12-07). The submodule follows: path and name
`RHEL-sniperpatching-rhel9`, HTTPS URL `https://github.com/kvegh/RHEL-sniperpatching-rhel9.git`
in `.gitmodules` (agent-side Git uses SSH), pinned to its main `8a89c38`. The README
table row describes the new scope; a row lists `kvegh/RHEL-sniperpatching-rhel7`
(workshop version, on hold, empty repository, not a submodule yet).

Agent choice: `VERSION` stays 0.0.4, because it versions only the umbrella's shared
source and submodules keep independent versions (README); earlier submodule pointer
commits did not bump it either. Not changed: the README section on the archived
AutoDeploy importer still lists the project ID `RHEL-sniperpatching` and its old
workshop results; it documents the archived submodule.
