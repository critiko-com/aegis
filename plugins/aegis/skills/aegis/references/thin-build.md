# On the thin build

`aegis --help` tells the build: when it names no `propose`, this is the thin build, the one the install line gives. It reads the commit and sends every request on this machine and asks the Worker to build and judge the plan. Tell the build only from `aegis --help`, never from the version. Where SKILL.md or another reference and this page differ, this page wins on the thin build; everything else stands.

| SKILL.md | On the thin build |
|---|---|
| Start with `aegis app-check` | The same line, with `--allowlist` and `--additions` as [app-check](app-check.md) says. The Owner's yes is `plan-confirm`, given on the Worker's approval page in a browser; the Owner runs it, never you |
| A confirmed plan id: run it from step 4 | Run the same `app-check` line at the same commit: it finds the confirmed plan and runs it |
| Steps 4 and 5: `cross-user-check --plan`, `report --facts --judge worker` | Neither exists here. `app-check`'s printed lines are the result: each read as `leak`, `clean` or `not_checked`, then the run id. To read a stored run again, `aegis verdicts <RUN_ID> --project <NAME>`; when the Worker could not judge it (exit 5), `aegis report <RUN_ID> --project <NAME>` asks again |
| Step 6, find the place ([fixing](fixing.md)) | There is no `aegis link`: start at its step 2, from the handler of the leaking route, found by the route's path in the code; when `app-check` printed a handler for the leak, start there. The rest of [fixing](fixing.md) stands, but its recheck is the one above, which the Owner confirms again |
| Step 7, the recheck | `app-check` at the fixed commit, with a clean tree and the target running it. It builds a new plan, so before you run it tell the Owner in one line that the recheck needs their yes on the approval page again. Compare each read with the run before: a `leak` that now reads `clean` is fixed; one that still reads `leak` is still open |
| Step 8, save | As written: `aegis regression save <RUN_ID> --project <NAME> --repo . --out <DIR>` on the passing run |
| The hand-written loop (`propose`, a wider plan) | Not on this build. When `app-check` builds no plan, or leaves reads `not_checked` that a hand-written plan would cover, say in one line that this build has no hand-written loop, list those reads as not checked with their reasons, and stop there |
| The standing policy (`policy-confirm`, the `standing policy:` line) | Not on this build: every plan waits for the Owner's yes. Where SKILL.md would offer the policy line, say in one line that this build has no standing policy |
| After the loop: `report <RUN_ID> --facts` | Tell the Owner from `app-check`'s output and `aegis verdicts` of the last run, in SKILL.md's order; name every `not_checked` read with its reason and never call it clean |

Most commands here ask the Worker with this machine's key. One that stops with `the Worker's token file could not be read` has no key yet: do as [install](install.md), When a command cannot read the key, says, and do not read that exit 5 as a Worker that could not judge.
