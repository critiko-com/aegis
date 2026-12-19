# Reading each result by its exit code

Branch on the exit code first, then read the JSON. Never infer a result from prose a command printed, and never report a run as clean on anything but the clean code.

## `aegis propose` and `aegis candidates`

| Exit | Meaning | Do |
|---|---|---|
| 0 | Done | Read the output |
| 2 | Usage or input error; nothing stored | Correct the input |
| 1 | The command failed | Run once more; then give the Owner the message and stop |

## `aegis cross-user-check ... --plan`

| Exit | Meaning | Do |
|---|---|---|
| 0 | At least one check completed | Take the run id (it starts `run_`) from the line that begins `aegis cross-user-check`; the line before it names the plan. Read the run with `report --facts` |
| 3 | The run was recorded and no check could run | Take the run id as for exit 0 and read the run with `report --facts`; each reason code is there |
| 2 | Refused before anything was sent | Read the message. `outside_policy <rules>`: the plan has no confirmation of its own and the standing policy does not cover it. Do not run it again and do not propose another plan to get round the rules: give the Owner each rule as printed (SKILL.md, The standing policy) and the `plan-confirm` command, and wait. An unconfirmed plan with no `outside_policy`: the Owner has not confirmed this plan id; show the command again and wait. A host not allowed: the Owner adds the host to the allowlist. A refused retest: the earlier run id, the address or the plan differs |
| 1 | The command failed | Run once more; then stop |

This command prints text for a person, written by the command and holding nothing the app sent. Take from it the run id and, for a plan with a seed step, each line that begins `seed <name> (<account>):` (and the role-field lines below), and nothing else. That line says what the seed did: found the record (`nothing created`), created it, or why there is no id; it holds ids, never the text. Give it to the Owner as printed, once per run. A plan with a role field also prints one `field <entry> <verdict> <METHOD> <path>` line per field and exits 4 on a role-field leak; `report --facts` leaves role fields out, so take their verdicts from these lines, and a first line `aegis: the run could not put <field> back ...` goes to the Owner before anything else ([additions](additions.md), A field that raises a role). A seed with no id leaves the reads that name its record not sent, so the run is not decided: never call it clean. Why a read was not decided and what kind of regression a recheck found are in `aegis report <RUN_ID> --project <NAME> --facts`, as are the verdicts; never read them from these lines.

## `aegis report <RUN_ID> --project <NAME> --facts --judge worker`

The command posts the stored run's facts (ids, codes and statuses, nothing the app sent) to the Aegis Worker and prints the Worker's verdicts. Standard output is one JSON object, `schema: "aegis.facts"`, `command: "cross-user-check"`, with the verdicts in `cross_user.verdicts` and, beside them, `judged`. The exit codes and `outcome` are those of the table in the next section.

| Exit | Do |
|---|---|
| 0, 4, 3 | Read `judged` (below), then `cross_user.verdicts` |
| 5 with `refusal.code` `judge_unavailable` or `input_refused` | The Worker gave no verdicts, or this machine has no Worker configuration or token; the run is stored. Say so in one line and read the run with `aegis report <RUN_ID> --project <NAME> --facts` (next section). Do not open the Worker's configuration or token file, even when the message names it |
| 5 with another code, 2, 1 | As in the next section |

The Worker judges the reads that ran; the local report also weighs the plan (its left-out routes, a read under one directory). `judged` names both for the same run, and the document's `outcome` and exit code are the less certain of the two (`found` over `not_decided` over `clean`). Give the Owner that outcome.

| Field | Use |
|---|---|
| `judged.worker` | The Worker's outcome on the reads that ran |
| `judged.report` | The outcome `report --facts` gives the same run |
| `judged.report_verdict_rule` | The local verdict rule, which says why the two differ; quote it as printed |
| `judged.plan_confirmed_by` | What let the run send, as `report.plan_confirmed_by` of the local document (below): read it here as you would read that |

When `judged.report` is `not_decided`, the run is not clean, even when `judged.worker` is `clean` and no operation is reproduced or suspected. Never say "clean" for it, not even for the Worker's half: say the Worker found nothing in the reads that ran. Name `report_verdict_rule`, then run `aegis report <RUN_ID> --project <NAME> --facts` (the Worker's document holds no `report`) and name each `report.not_checked` item whose `plan_rule` is `left_out`, with the route and note from your plan's entry and its `left_out_reason`, and each `limit:plan-read-under`. When its only `not_checked` items are left-out entries and `limit:...` items and nothing was found, nothing is left to fix: go to Save with this run.

Fields of `cross_user.verdicts` you act on:

| Field | Use |
|---|---|
| `operations[]` | One per private read of the plan: `operation`, `decision` (`reproduced`, `not_reproduced`, `inconclusive`), `leak` (`cross_user`, `anonymous` or `both`, on `reproduced`), `suspected`, `reason_code`, and `roles[]` |
| A finding | An operation whose `decision` is `reproduced`, or whose `suspected` is true. Fix it as [fixing](fixing.md) says, and say whether it was reproduced or suspected |
| `roles[]` | `role` (`owner-control`, `cross-user`, `anonymous`), `outcome` (`owner_data`, `no_owner_data`, `unknown`, `not_owners_alone`), `reason_code`, `observation_id`. For `aegis link`, pass the `observation_id` of the `cross-user` or `anonymous` role whose `outcome` is `owner_data` |
| Not decided | An operation whose `decision` is `inconclusive`: name it to the Owner with its `reason_code` (Reason codes below). Never call it clean |
| `retest.items[]` | On a recheck: `item`, `state` (Recheck states below), `regression` (on `regressed`: `owner_sign_in_refused`, `owner_read_refused`, `other_sign_in_refused` or `other_read_refused` means a sign-in or read that worked is now refused; `opened` means a read that kept others out now gives them the owner's data), and `reason_code` on `not_checked` |

The Worker's document carries the reason codes and the regression kinds itself. It does not carry `not_checked` or `limit:...` items; read those from the local document, as above and once after the loop.

## `aegis report <RUN_ID> --project <NAME> --facts`

Standard output is one JSON object, `schema: "aegis.facts"`. It holds ids, codes, counts and statuses, and nothing the app sent. Without `--facts` the command writes a report for the Owner to read; do not read that file yourself.

| Exit | `outcome` | Do |
|---|---|---|
| 0 | `clean` | Everything was decided and nothing found. On a first run go to Save; on a recheck confirm every `report.retest` item below, then Save |
| 4 | `found` | Fix each entry of `report.findings`; on a recheck, each `report.retest` item that is still open or regressed |
| 3 | `not_decided` | Something could not run or was not decided. This is never clean. Name each `report.not_checked` item to the Owner with its `reason_code` (and its `plan_rule` when that is not null) and what would let it run. When its only items are left-out entries and `limit:...` items and nothing was found, nothing is left to fix: go to Save |
| 5 | `refused` | Read `refusal.code` below |
| 2 | `usage` | Correct the command |
| 1 | `engine_failed` | Run once more; then stop |

Fields of `report` you act on:

| Field | Use |
|---|---|
| `verdict_rule` | The rule that gave the outcome; quote it to the Owner as printed |
| `plan_confirmed_by` | What let a run from your plan send: `kind` `plan_confirm` (the Owner's yes to this plan) or `standing_policy` (it ran inside the policy `id`, and the Owner did not see the plan); null for a run not from an agent's plan. Tell the Owner which, as After the loop says |
| `findings[]` | One per problem: `item`, `state` (`proven` or `suspected`), `priority`, `observation_ids`, `fix_location` |
| `checked[]`, `not_checked[]` | What the run covered and what it did not, each named by `item.value`. Items named `limit:...` are what this kind of check never covers; pass them on once, in a line |
| `not_checked[].reason_code` | Why that item could not run or was not decided, as a closed code (Reason codes below); null when none applies, as for a `limit:...` item |
| `not_checked[].plan_rule` | For a file or entry the plan left out, the planner's rule that left it out; null otherwise. Give it to the Owner as printed. `left_out` marks a `cross_user.left_out` entry: its item is `plan-entry:<id>` and its `reason_code` is `cancelled` |
| `not_checked[].left_out_reason` | On a `left_out` item, the entry's closed reason; null otherwise. The document never holds the route or the note: name them from your plan's entry, in the proposal or the stored plan record (proposing, A wider plan) |
| An item `check:seed:<name>:find` or `check:seed:<name>:create` | That seed step could not run, so the reads that name its record were not sent: never clean. Name it with its `reason_code` and the run's `seed` line. When the cause is the plan (the template, a route or a pointer, or a list the run could not read whole), the fix is a new plan (proposing, A seed step) and its `plan-confirm` |
| `retest[]` | On a recheck: one per item of the earlier run, with `state`, `fix_state`, `regression` (the kind, on `regressed`; null otherwise) and `reason_code` (on `not_checked` and `not_compared`; null otherwise) |

A `suspected` finding is not proven. Fix it the same way, and say which it was.

A plan read under one directory (proposed with `--path`) gives a `not_checked` item `limit:plan-read-under` in the local `report --facts`, and a plan with a `cross_user.left_out` entry gives one item per entry. Either way a run that found nothing reads `cross_user_clean_plan_incomplete` and exits 3 with `not_decided`, and with `--judge worker` its `judged.report` says the same. Tell the Owner that only that directory was read, as a limit, and name each left-out route with its reason.

## Recheck states

| `state` | Meaning | Do |
|---|---|---|
| `fixed` | The owner still reads it and the other reads are refused | Done for this item |
| `still_fine`, `still_works` | It was right before and still is | Nothing |
| `still_open` | The other account still reads it | Your fix did not reach the path the app serves. Check that the target runs the new revision, then fix again |
| `regressed` | The app is worse than before, in one of two ways; the item's `regression` says which | `owner_sign_in_refused`, `owner_read_refused`, `other_sign_in_refused` or `other_read_refused`: a read or sign-in that worked is now refused, so your fix refuses too much: restore that access and keep the other account refused. `opened`: a read that kept other users out now gives them the owner's data (the item is also in `report.findings`): your change opened it, so fix it as a new finding |
| `not_checked` | The item could not be decided on this run | Treat as not decided; name its `reason_code` |
| `not_compared` | The two runs could not be compared for this item | Tell the Owner, with its `reason_code`; run a fresh check when they agree |

## Refusal codes (exit 5)

| `refusal.code` | Do |
|---|---|
| `host_not_allowed` | The target's host, the sign-in host or `firestore.googleapis.com` (a Firestore read) is not on the allowlist. The Owner adds it; you do not edit that file |
| `allowlist_unusable` | The allowlist is missing, too open or not a plain file. Tell the Owner the path and that only they may write it |
| `input_refused` | An input was refused; the message on standard error names a field, never a value. An accounts file problem goes to the Owner |
| `retest_refused` | The earlier run is not a check of the same address with the same plan |
| `not_found` | The run id or project name is wrong. Check `--project` |
| `run_not_supported` | That run has no facts output |
| `judge_unavailable` | Only with `--judge worker`: the Worker gave no verdicts. Say so in one line and read the run without `--judge worker`; never stop the loop for it. With `--judge worker`, `input_refused` is read the same way |

## Reason codes on a check that did not run

These are the values of `reason_code` in the facts documents, and appear in what `regression save` prints as `not checked`. Each code has one fixed meaning.

| Code | Meaning | Usual cause to check, without contacting the target |
|---|---|---|
| `target_unreachable` | The target could not be reached | The app or its public hostname is down; ask the Owner or start it the way the repository documents |
| `circuit_open` | Three requests failed in a row and the run sent nothing more | The same |
| `address_refused` | The target resolved to a private or internal address | The address is not a public https origin |
| `unsupported_target` | The target is not https on port 443, or its reply was not valid HTTP | When the address is not https on the default port, ask the Owner for one that is; otherwise tell the Owner the address did not answer as an https app |
| `session_expired` | A test account's session ended | Sessions were cleared, often by a restart during the run; run again |
| `control_failed` | A control read did not confirm what it must | A sign-in failed, or the owner's own read did not return the owner's data: a wrong sign-in entry, a wrong id, or test data that changed. Recheck those in the code; an account problem goes to the Owner |
| `timed_out`, `budget_exhausted`, `limit_exceeded` | A time, request or size limit was reached | Run again once; then tell the Owner |
| `missing_input`, `not_authorized`, `out_of_scope` | An input or permission the check needs is absent | Read the message; ask the Owner |
| `cancelled`, `worker_failed`, `invalid_worker_output`, `containment_failed` | The check did not run | Run again once; then stop |

When a sign-in fails, do not open the accounts file to see why. Tell the Owner which account (`owner` or `other`) failed and ask them to check it.

A failed control is reported, not debugged against the data. Give the Owner the operation, the role, its reason code and the likely cause you found in the code and the plan: a wrong id, a required query left out, an accounts file other than the one the seeded ids were made with, an account that is not on the target. Never read the target's database or storage to see which account owns a record: no SQL, no database or storage tool, no MCP server, not even read-only or on staging. When the cause is in the plan, the fix is a new plan: propose it and ask for its `plan-confirm`, as SKILL.md says for a wider plan.

## `aegis link <OBSERVATION_ID> --project <NAME> --repo . --commit <SHA> --facts`

`<SHA>` is the commit the check ran on. Pass the finding's observation id for the read that should have been refused (the one whose id ends in `cross-user`, or `anonymous` when only the read with no session succeeded).

| Exit | Meaning | Do |
|---|---|---|
| 4 | A place or candidates | Read `link.candidates`: `file`, `line`, `rank`. These are places to read, not a verdict; confirm in the code |
| 3 | Nothing to show | Find the handler yourself from the route in your proposal |
| 5, 2, 1 | Refused, usage, failed | As above |

## `aegis regression save`

| Exit | Meaning | Do |
|---|---|---|
| 0 | Written, or unchanged | Read every printed line: `wrote`, `added`, `removed`, `not checked`, `not saved`. Pass on each `not checked` and `not saved` line. For a plan with a seed step, tell the Owner that CI sends the seed only when `AEGIS_SEED_WRITES_TO` names the target's origin (below) |
| 2 | Usage or input error | A run that was not from a plan cannot be saved; `--out` must be inside the repository |
| 1 | The command failed | Run once more; then stop |

The saved runner (`aegis-regression.sh`) exits 0 passed, 1 a check failed, 3 a check was not checked, 2 usage.

A saved seed is a write, and the saved file is anyone's who can commit, so the runner sends it only when `AEGIS_SEED_WRITES_TO` names exactly the target's origin; the Owner sets it in the CI job's environment, beside `AEGIS_TARGET`. Without it the seed sends nothing, and it and the reads that name its record are not checked, so the runner exits 3. Those reads give `missing_input`: the cause is the missing variable, not an input of the plan.
