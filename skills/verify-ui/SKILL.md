---
name: verify-ui
description: Prove a user-visible change in the real running app, with claims written first and a before/after pair. Use to verify a UI fix or feature, exercise a full submit flow, or collect evidence for a pull request. Skip for changes with no visible or user-triggered behaviour, where a focused test is the better proof. Apply these principles with the project's own browser tooling.
---

# Verify UI

Show that the change does what it claims in the real app, and that the old code did not.

Take the start command, login method, test data and required checks from the project.

## 1. Choose the proof from the symptom

Start from what the reporter saw, not from which files the diff touches. A wrong number or an error message needs proof in the browser, even when the fix is in a model. A write needs the saved record. A change meant to send fewer or earlier requests needs a request count and timings, because the screen looks the same. If nobody can see or trigger the change from a screen, write a test instead.

## 2. Write the claims before opening the browser

List one observable result per claim, with the user, the state and the action, and tie each claim to the step that proves it. Claims written after seeing the screen tend to describe whatever the screen shows.

## 3. Show the old code failing the same claim

A screenshot of the new code proves only that the screen renders. Run the new code first, because a failure there already settles the verdict. Then revert only the changed logic to the commit the branch started from, and repeat with equivalent data, the same viewport and the same path. If the old code does not show the problem, first rule out a difference in data, account or environment from the report. When none explains it, the claim about the bug is wrong. When one cannot be ruled out, the claim is unchecked.

Prove which version each run used with a bundle hash or another build marker. If the marker does not change, or this flow never loads the changed code, there is no proof. Wait for the rebuild signal, not a fixed time. Protect uncommitted work before reverting, let only one run change the working tree at a time, and confirm that the change is back afterwards.

## 4. Read the code first, then create the state

Take the route, selectors and request names from the code and existing browser tests. Explore the page only for what they cannot answer. Set up records, permissions and flags with a repeatable script that returns the login and identifiers later steps use. Assert only values that script wrote or captured, because a name already on the page holds only on your machine. Never create evidence by writing to production.

## 5. Follow the result to where it is saved and seen

A success message shows only what the interface believes. Check the response for errors, then the stored record, then the screen after a reload. Where the store is out of reach, read the record back by a path other than the screen that wrote it, such as the API or a second session, and mark the claim unchecked when no such path exists. If the interface promises an immediate update, capture it before the reload too. For a refused action, confirm that nothing was saved.

A still proves a value only when that value is legible in the frame. Use video for motion. Pair "this does not appear" with a control that shows the check can find it when it exists. Keep customer data and credentials out of every capture.

## 6. Report the verdict as it stands

Mark each claim confirmed, refuted or unchecked, with its evidence. A claim whose step never ran is unchecked. When a step fails, read the failure frame first. Fix a wrong selector, but never loosen a claim to make the run pass. Compare the before and after screens for damage outside the claims, such as wrapped text or new sideways scrolling, and list changed parts that no capture covered.
