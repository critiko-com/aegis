# Fixing a finding and rechecking

A finding says a read that should have been refused returned one account's data. The fix is in the app's code. The recheck is the same check, run again by the command on the fixed revision; only its result says the fix worked.

## Find the place

1. Run `aegis link` on the finding's observation ([reading results](reading-results.md)) and read the candidates.
2. Open the handler and follow the request to where the record is loaded. The place to fix is where the app decides which record to return, which is often below the handler.
3. Ask the command for what to look for in this stack: the `guidance` of `aegis candidates` for the commit. Do not rely on what you remember about the framework.

## Fix by kind

| What the finding shows | Fix |
|---|---|
| The other account read the owner's record | Load the record by its id **and** the signed-in account, in the query or data call itself, so a record of another account is never fetched |
| A read with no session returned the record | Require a signed-in account on that route before anything is loaded, then apply the row above |
| Both | Both, in that order |
| The data comes straight from a database or storage rule, not a handler | Change the rule so a row is readable by its owner only; say which rule you changed |

Rules for every fix:

- **Refuse the same way the app refuses a record that does not exist.** A different status for "exists but not yours" tells a caller which ids exist.
- **Keep the owner's read working.** A fix that refuses everyone reads `regressed` on the recheck. Check the owner's path in the code before you commit.
- **Fix the pattern once.** When several handlers load records the same way, put the ownership check in the shared function they call and say which routes it now covers. Do not fix only the path the check happened to name.
- **Change nothing else.** Do not rename routes, change the sign-in, edit test accounts or test data, or loosen another check to make this one pass: the recheck compares the same reads.
- **Add a test in the app's own suite** when it has one, for the other account being refused and the owner still reading. Run the suite.
- **Ask when the fix is a product decision.** When the record may be meant for more than its owner (a member of the same team), ask the Owner who may read it. Do not decide it in code.

## Put the fix where the target runs it

1. Commit the fix. The recheck names a revision, and a later check reads the commit.
2. Get the target onto that commit. A local copy you may restart: restart it the way the repository documents. A deployed staging app: use only a deploy the repository documents for you to run; otherwise ask the Owner to deploy `<NEW_SHA>` and wait.
3. Do not test the fix against the target yourself. The recheck is the test.

## Recheck

Run the check again with `--retest-of <RUN_ID> --revision <NEW_SHA>`, where `<RUN_ID>` is the run that found the problem, then read the new run as step 5 says (the Worker's verdicts, or the local ones when it gives none).

| Result | Do |
|---|---|
| Every item `fixed`, `still_fine` or `still_works` | Save the regression test from this run |
| `still_open` | First check the target really runs `<NEW_SHA>`; then fix again. After two fixes that leave it open, stop and show the Owner both |
| `regressed` | Read the item's `regression`. `owner_sign_in_refused`, `owner_read_refused`, `other_sign_in_refused` or `other_read_refused`: access that worked is now refused, so your fix refuses too much; narrow it. `opened`: a read that kept others out now gives them the owner's data, so your change opened it; fix that. Recheck against the original run again |
| `not_checked` or exit 3 | Not a pass. Name the item's `reason_code`; a restart during the run is the common cause, so wait until the target runs the new revision and run the recheck once more |

A recheck replays the confirmed plan. It asks no one, so the Owner does not confirm again.

## Save the passing check

Choose a directory inside the repository where its tests live (`tests/aegis` when nothing else fits), then run `aegis regression save` on the passing run. Commit `aegis-regression.json` and `aegis-regression.sh` as written; do not edit either. The saved test compares statuses for the two accounts and holds no secret, so it is safe in the repository. It covers the reads of this plan only: a private read the app adds later needs a new check.
