---
name: ship-it
description: Deliver features, fix defects or take over unfinished branches in any project. Use for end-to-end implementation, verification and authorised delivery from a brief, ticket or existing work. Skip for advice, planning or review alone. Apply these principles within the project's own workflow.
---

# Ship-it

Solve the real problem with the least complexity it needs, prove the result at a cost that matches the risk, and keep a way to recover from mistakes.

These principles guide judgement. Apply the ones the task needs; they do not each require a document. Establish the delivery endpoint, baseline, tools and required checks from the user's instructions, project conventions, workspace and CI. Follow the project's existing workflow and avoid repeating its steps.

## 1. Start from the outcome

State in one sentence who does what, under which conditions, and what they should see. Separate stated constraints from suggested solutions. First check whether an existing feature, a configuration change or removing unneeded logic achieves the goal. If the current behaviour already meets the requirement, show the evidence. For multiple requirements, keep one short table so that none is lost between the request and the evidence: "Original requirement | Conditions and action | Expected result | Evidence and status".

## 2. Investigate before asking

When taking over work, first look at the existing diff, uncommitted changes and delivery status. Preserve other people's work and reuse evidence that is still valid. Answer what you can yourself. Ask only about open decisions that affect the outcome, scope or risk, and include a recommendation and its cost. For low-risk, reversible details, follow convention and disclose the assumption. Never decide permissions, monetary amounts or whether data is kept or deleted on your own because a question timed out or a test needs fixing. While waiting, continue work that does not depend on the answer.

## 3. Find a root cause that supports the fix

First reproduce the defect or collect evidence that distinguishes between plausible causes. Once the evidence explains the symptom, rules out the important alternatives that would change the fix, and predicts the result after the fix, stop widening the investigation. Implement the fix and test the prediction. If the prediction fails, re-examine the hypothesis.

When the fault is upstream, confirm which contract this system must still honour, and distinguish a cure from mitigation and diagnosis. Keep one shared record for the same failure seen locally and in CI, so that what one run ruled out is not tried again in the other. Choose each experiment from new evidence; avoid blind retries, swallowed errors and skipped checks. Stay within the agreed budget. When no viable experiment remains, report what has been ruled out, what evidence is missing and the next step.

## 4. Every piece of complexity must pay off now

Before adding an abstraction, dependency, setting, table or background job, name the real situation in which a simpler option fails. Before reusing something, check its semantics, side effects, events and audit attribution. Save derived values together with the originating operation, so that an automatic system change is not recorded as a separate user choice. Allow local duplication when two cases will change independently. When reviewing the diff, remove needless wrappers, dead code and duplicate tests that catch no additional errors.

## 5. Respect ownership and data boundaries

Trace from the real entry point to the place that decides the result, then vary one condition or caller to confirm the scope of impact. A rule checked inside one operation is skipped by every other path that writes the same data, so put cross-field constraints where every write passes, such as model validation that runs on every save or database constraints. Test them with a direct write that bypasses the specific operation. When restricting an outcome, start where that outcome is actually produced and trace back to every entry point, including direct routes supplied by the framework and background jobs. Search registries by action and protocol first, not only by the names in the ticket, because a ticket names the entry point its reporter used and others reach the same result under different names. If the system both calls and provides the same kind of service, identify where each direction executes and give a counterexample that calls it directly. Before adding a guard, name the error that currently gets through, and keep the checks each trust boundary needs. Before changing a batch size, limit or timeout, find out which resource it protects and prove that the new approach still has a reasonable bound.

## 6. Prefer recoverable options

When options achieve the same goal, choose the one with a smaller scope of impact that is easier to observe and recover from. Split work by independently verifiable behaviour, following the project's rules for splitting and dependency order.

When persistent data or external side effects are involved, first ask: "What remains after the code is rolled back?" As the situation requires, check compatibility between old and new versions, repeated execution, partial failure and compensation. Before an irreversible operation, confirm explicit authorisation, rehearse it, and define its impact, stop conditions and any viable recovery or compensation. If recovery is impossible, state the permanent consequences and do only safe preparation until the operation is authorised.

When changing a shared contract, old and new versions run side by side for a time, and every reader must understand what any writer produces during it. List the readers, writers and safe switching conditions for each release. First make the correct data available to both old and new readers, then switch reads. Stop writing the old format only after the old readers have retired, then remove it. Where the old readers are outside your control, such as a released binary, an installed app or an outside caller, they may never retire: keep what they read valid, version the format, and drop the old one only when its use is shown to have stopped or in a release that announces the break. If compatibility is impossible, state which acceptance criteria must change and split the release. Confirm untested external behaviour in an authorised environment before release, or isolate it behind a flag that is off by default and preserves the original behaviour while off.

## 7. Try to disprove your own assumptions

Think of a plausible but wrong implementation and name the observation that would catch it. Take expected values from the requirements or independently checkable cases. Do not let a test calculate its answer by calling the logic under test.

- For a defect, prefer to show that the same input fails before the fix and passes after it, then check a neighbouring case that shares the rule. If the baseline cannot run, explain the substitute evidence and its gaps. Protect the user's work.
- Pair negative assertions with a positive control. When verifying account isolation, first make sure both accounts have data, then confirm that the query includes the account's own records and excludes the other's. An empty result does not prove isolation.

## 8. Match effort to risk

Set the depth by the consequences of failure, the scope of impact and the difficulty of recovery. Run the checks most likely to find important errors first. Always keep the project's required checks: the depth chosen here is your estimate of the risk, and those checks are the project's.

- A low-risk change may need only a one-sentence expected result and one direct check. For an ordinary feature, go through the real entry point and observe outputs, boundaries and side effects. When the interface promises an immediate update, look at the screen before reloading.
- Permissions, payments and data consistency need positive and negative cases, integration evidence and independent review. For a large migration, verify on a small scope first, then expand in stages based on what you observe.
- For performance work, measure a baseline first and compare under the same load and environment. Record sample size, variance and costs, and distinguish local proxy metrics from production results.

Confirm that the expected cases actually ran. Record passed, failed and unverified separately; a tool error, zero cases or a skip never counts as a pass. When the requirements, code, baseline or environment change, reassess the affected evidence. Once the required checks are complete and evidence covers the important failure modes, stop adding low-value checks.

## 9. Own the work until delivery is confirmed

Reread the original request and confirmed answers, and compare each item with the evidence. Then work backwards from the diff and check that every behaviour in it has a basis. Fill the gaps and remove out-of-scope changes.

Go only as far as the authorised delivery endpoint. Commit only the intended diff, keep hooks enabled, and batch related fixes before pushing, because each push restarts the checks and asks for reviewers' attention again. When follow-up is needed, prefer waiting for status events, and verify the target version, checks and merge status from the authoritative source. Clean up only resources created in this run that nobody is using and that hold nothing unsaved. Report actual progress, results, evidence, assumptions and remaining risks in the user's language.

## 10. Keep simplifying the process

When the same obstacle recurs, record its cause and cost. Stable checks that a machine can decide are good candidates for automation. Keep project constraints in project conventions and tool constraints in tool guidance. Propose changes to these shared principles only for judgement problems that recur across projects, because a rule that one project needs is a line every other project reads for nothing. Observe occasional small problems first, and periodically look for old rules to merge or retire. Keep process maintenance within the scope authorised for the current task.
