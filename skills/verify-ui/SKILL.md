---
name: verify-ui
description: Prove a user-visible change in the real running app, with claims written first and a before/after pair. Use to verify a UI fix or feature, exercise a full submit flow, or collect evidence for a pull request. Skip for changes with no visible or user-triggered behaviour, where a focused test is the better proof. Apply these principles with the project's own browser tooling.
---

# Verify UI

Show that the change does what it claims in the real app, that the old code did not, and that nothing nearby broke.

These ten principles guide judgement and work with any browser driver. Apply the ones the task needs. Take the start command, login method, test data and required checks from the project.

## 1. Choose the proof from the symptom

Start from what the reporter saw, not from which files the diff touches. A wrong number, a missing card or an error message needs proof in the browser, even when the fix is in a model. A write needs the successful response and the saved record. A change meant to send fewer or earlier requests needs a request count and timings, because the screen looks the same. A change that nobody can see or trigger from a screen needs a test instead.

## 2. Write the claims before opening the browser

List what must be true, one observable result per claim, with the user, the state and the action. Tie each claim to the step that proves it. Report each one as confirmed, refuted or unchecked. A claim whose step never ran is unchecked, never confirmed. Claims written after seeing the screen tend to describe whatever the screen shows.

## 3. Start from what is already known

Before exploring, read the route definitions, the selectors and labels in the changed files, the exact names of the requests they send, and any existing browser test that reaches the screen. Reuse its route, login and data setup. Explore the page only for what the code cannot answer. A guessed selector or request name usually costs a full timeout before it tells you anything.

## 4. Show the old code failing the same claim

A screenshot of the new code proves only that the screen renders. Run the new code first, because a failure there already settles the verdict. Then revert only the changed logic to the commit the branch started from, and show the old behaviour with the same data, viewport and path. Restore the change and confirm that it is back. If the old code does not show the problem, the claim about the bug is wrong; investigate that before going further.

## 5. Prove which code was running

Before trusting either result, confirm that the app served the version you meant to test. Compare bundle hashes or another build marker, and make sure the changed code is in a part this flow loads. If the marker does not change between before and after, there is no proof. Wait for the rebuild signal instead of sleeping for a fixed time, which can capture whichever version happens to be loaded.

## 6. Create the state you need

Set up records, permissions and flags with a repeatable script, and have it return the identifiers and login that later steps use. Assert only values the setup wrote or captured. A name or amount already on the page holds only on your machine. Never prepare data or submit forms against production to get evidence. Protect uncommitted work before reverting anything, and let only one verification run change a working tree at a time.

## 7. Follow a write to the saved result

A success message shows what the interface believes. For a submit flow, check the response for errors, then check the stored record, then reload and look again. When the interface promises an immediate update, capture the screen before the reload as well. Cover at least one refused or failed path, and confirm that nothing was saved.

## 8. Make the evidence show the claim

A still proves a value only when that value is legible in the frame. Check that the relevant elements are inside the captured area, and capture after requests and animations have settled. Use video for motion and sequences, and stills for values. Pair "this does not appear" with a control that shows the check can find it when it exists. Keep private customer data and credentials out of every capture.

## 9. Look for damage outside the claims

Compare the same screens before and after for text that now wraps, elements that now scroll sideways, and shared components used elsewhere. List changed styles that no captured screen rendered as uncovered. Report each side effect separately from the verdict, then fix it or ask whether it was intended.

## 10. Report the verdict as it stands

Lead with pass or fail, then one line per claim with the evidence that supports it, then side effects and anything uncovered. When a step fails, read the failure frame before changing the step. Fix a wrong selector, but never loosen a claim to make the run pass. A failed claim is a result, not something to retry around. Keep the path to the screen and its setup for the next run, and leave out details that belong only to this change.
