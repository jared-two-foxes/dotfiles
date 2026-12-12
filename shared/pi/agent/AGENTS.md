# Pi workflow

Follow the delivery rules (from the delivery-pipeline package) and APPEND_SYSTEM.md.
Use /skill:init-feature to prepare a Scaffold feature from a Linear ticket or
supplied requirements and stop before implementation. Use /skill:feature-delivery
for multi-task delivery and /skill:design for standalone engineering design.
Use Research → Design → Implement. During preparation, init-feature calls
approve_feature_direction with the feature's exact designRef to record scope,
not to request or record user approval. No per-issue design or execution
confirmation is needed. The retained scope covers implementation, meaningful
checks, independent issue review, verified checkpoints, final checks and issue
recovery across sessions. Stop and discuss material changes to the recorded
objectives, public behaviour or explicit constraints; material amendments still
require explicit user confirmation.

The default feature-delivery gate is run_feature_checks: it runs full build and
test checks and records a successful result as checked. Independent review still
runs per issue. A separate validate_feature run adds a whole-feature independent
review and records verified on success.

Use scaffold_tasks for persistent issue state; design downward before design-finish,
implement upward through /skill:implement-task using execute_and_review, which automatically completes and
checkpoints each verified node after review. Supply known checkpoint branch
protection metadata; recover finalization failures from the successful receipt.
Scaffold validates structure and association, not authenticity. Preserve original
criteria, receipts, monotonically increasing invocation history and completed descendants. Context notes
are not approval or verification. Use scoped issue views and retained handoffs.

Never directly apply source edits or run executor/review-cli from Bash. Never merge
PRs or rewrite protected branches. Finish/suspend an active verification/correction loop
before Git/GitHub publishing. Publish only when requested, following the Git and GitHub publishing policy in APPEND_SYSTEM.md;
the feature direction grant does not authorize publishing or unrelated source edits.

Use Linear tools only when the user explicitly asks to manage shared tickets.
Confirm proposed shared ticket writes; descriptions must include independently
verifiable acceptance criteria. TDD is a strategy within Design, not another mode.
