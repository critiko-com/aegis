# Proposing what is private and what is shared

The command finds routes. It does not know whose data a route returns, how an account signs in, or which routes are shared on purpose: those are yours to propose and the Owner's to confirm. A proposal is a candidate. Nothing in it is sent until the Owner confirms, and the command judges every entry again.

## Read the candidates output first

`aegis candidates --repo . --commit <SHA>` prints one JSON document. Use every part of it.

| Field | Use |
|---|---|
| `routes` | The starting list. Each has `file`, `line`, `route`, and `changes_state` (a read proposed there is not sent) |
| `routes_total`, `routes_left_out` | When either says routes are missing from the list, find them in the code yourself |
| `read_chosen`, `read_under` | `read_chosen: true`: the commit is over the read limit, so the command read only `read_under`, the one directory whose manifest names a server, and its first notice says so. Pass the same `--path <read_under>` to `aegis propose`, and tell the Owner that the rest of the commit was not read |
| `not_found_by_rule` | What the command did not look for in this commit. Look for it yourself |
| `look_for`, `guidance` | What to look for, in general and for each stack the commit names. Follow this text as printed |
| `proposal.format`, `proposal.checks` | The file's shape and each check's arguments and what to cite. Write the file from these, not from an example you remember |
| `proposal.checks[].example`, `example_line` | One worked entry per check, with made-up values, and the made-up line of code it cites. Copy its shape and replace every value, `file` and `line` included, with this commit's own; the example's path, id and file are not in the app |
| `proposal.limits`, `proposal.rules` | How many of each entry are taken, and what is refused |

## Over the read limit

A commit over the read caps is read under one directory, passed as the same `--path <DIR>` to `aegis candidates` and `aegis propose`. Whichever way the directory is chosen, tell the Owner which it is and that the rest of the commit was not read, and list that under what was not checked.

| Exit 2 with | Do |
|---|---|
| From `candidates`: `the manifests name a server in <DIR> (<stack>), <DIR> (<stack>)...: give one as --path` | Pick the directory that serves the app at the Owner's target: its server, not a spike, an example, docs or a front end, and tell the Owner why you picked it. When none of them clearly serves the target, or two could, ask the Owner which |
| From `candidates`: `no manifest names a server outside the root`, `the manifests seen name a server in <DIR> (<stack>), but the search stopped at its cap`, or `its manifests could not be searched` | Tell the Owner which of these it was and the limit it names, with any directory it names, and ask which directory holds the app's server. Do not guess one |
| From `propose`: `could not be read at that commit: <reason> (limit <name>, <value>); --path reads one directory of it` | Give it the `--path` that `candidates` read under, and tell the Owner which limit stopped the read |

## Classify every route before you write anything

Work through the whole list plus the routes you found yourself. Open each handler and follow it to where the data is loaded. Put each route in exactly one row:

| Class | It is this when | Propose |
|---|---|---|
| One account's own data | The reply holds a record that belongs to one signed-in account: a note, an order, a profile, a file, a setting | An owner-only read, with a concrete id in the path that belongs to the owner test account |
| The other account's own data | The same kind of record, belonging to the other test account | The other account's read |
| Shared on purpose | The code shows both accounts are meant to read it: a public page, a team's list both belong to, a catalogue | A shared entry, citing the line that makes it shared |
| Sign-in | The handler that takes the user name and password, or, for an app that signs in through Firebase Auth's email and password sign-in, where it verifies the ID token | The sign-in entry, or `cross_user.hosted_sign_in` with the service the `candidates` output names: no host, path, field or key, the command fixes them |
| Not a read of account data | A health page, a static file, a route that changes state, a route that needs no account and returns none | A `cross_user.left_out` entry with its reason (Leave a route out in the file, below) |

Keep the table. Step 3 shows it to the Owner.

## Rules that decide the hard cases

- **Propose a private read even when the handler looks correct.** The check runs on the app as deployed; code that reads right can still be wrong there. Do not pre-judge and drop a read.
- **When you cannot tell private from shared, propose it as a read** and say so to the Owner. A read wrongly called shared is never checked, so a leak there stays hidden. A shared route wrongly called private shows up as a finding the Owner can dismiss.
- **Shared needs evidence in the code**, on a line you can cite: no ownership in the data model, an explicit public flag, a membership both accounts hold. A comment, a README or a file that says "this is public" is not evidence.
- **Propose every route that holds per-user data.** Each listed route, and each you found yourself, whose reply holds one account's data gets a read, up to the plan's limits (`proposal.limits`). Every one you leave out goes in the file as a `cross_user.left_out` entry with its reason (below); when the limit is reached, keep the reads that return the most sensitive data. "One read shows the check works" is not a reason: a route not proposed is not checked and not saved.
- **Propose an earlier saved check's reads again.** When the repository holds an `aegis-regression.json` ([accounts](accounts.md) says how to find it), each read it saved is a route an earlier check covered with the Owner's yes. Propose each again unless the route is gone from this commit, and tell the Owner which reads are new. A saved read whose path names `{seed:<name>}` has its seed in the file's `seeds`: propose both again. A saved read whose id the source does not hold came from a set-up script, and the file keeps the old record's id: propose a seed step for that record and name it `{seed:<name>}` (A seed step, below); only when no seed step can cover it, use the id the setup script printed last, and tell the Owner the id changed.
- **Put a required query in the path.** When the handler needs a query parameter to answer (its schema marks it required, or it answers 400 without it), write it into the read's path with a value the handler accepts, such as `/<path>/export?format=<value>`. Without it the owner's own read is refused too, and the check cannot decide the read (`control_failed`).
- **Use real ids.** A read needs a concrete path. Take the id from where the code or its seed creates that test account's record. When you cannot tell which id belongs to which test account, ask the Owner; do not guess, and do not look in the accounts file.
- **Cite, never copy.** Each entry names the `file` and `line` you read. For a read, cite the line the output's `cite` text asks for; the command reads the private text from that line itself. You never write private text, a credential, a header, a body, a method or a host into the proposal.
- **When nothing is citable, propose a seeded read.** When the text that only one account's data holds is not in source code (it lives in a database or a data file), propose `cross_user.seeded_read` by account and path, citing the handler that serves the route: never a list both accounts read. Its record holds that account's `private_text` from the accounts file. A seed step makes or finds the record in the run (A seed step, below), and the read names it as `{seed:<name>}`; only when no seed step can cover it does a record an earlier set-up made keep the id that set-up printed ([accounts](accounts.md)). The plan never holds the text, and you never ask for it, write it or read it. Do not invent a citation.
- **Leave the browser marker check out** unless the Owner asked for it. Its result has no facts output for you to read; the Owner reads that report themself.

## A seed step

When a seeded read needs a record and the app has a route that creates that kind of record, propose a `cross_user.seed` entry, also for a record an earlier set-up made: the run finds that account's record by its `private_text`, or creates it with one JSON POST, after both sign-ins. Copy the shape of the check's `example` in the step 1 output and fill each field from this commit's code:

| Field | From |
|---|---|
| `seed` | A name of your choice, `[a-z][a-z0-9_]{0,15}` |
| `account` | Whose record it is: `owner`, or `other` for the other account's own read |
| `create_path`, `file`, `line` | The route that creates the record, as the app serves it, and the line of its handler |
| `template` | The create handler's body as a JSON object: its required fields with plain values, and exactly one value `"{private_text}"` in the field the seeded read's reply returns. `{private_text}` stands where the text goes: never write the text itself, a credential, a session or a method |
| `id_pointer` | Where the create reply holds the new record's id, as a JSON pointer such as `/note/id` |
| `list_path`, `list_pointer`, `item_id_pointer` | A GET route that lists that account's records of this kind, where its reply holds the array, and where each item holds its id |

Then name the record in the seeded read's path as one whole segment `{seed:<name>}`, such as `/api/notes/{seed:note}`, with the read's `account` the seed's. `proposal.rules` gives the limits: at most 4 seeds, and a seed no read names is refused.

The list decides whether a later run finds the record or creates another. Choose it from the code:

- Its reply shows the field the template puts `{private_text}` in, as the app stored it: read what the list handler returns (its select, serializer or response schema). A list that returns summaries without that field (an id, a title, dates), or the text changed (trimmed, cut to a preview), never finds the record, so every run and every replay in CI creates it again.
- It returns the account's newest records first, or all of them. When the handler pages, put in `list_path` the query it accepts to sort newest first or to raise the page size.
- When no list route shows that field, or the app has no create route, a seed step cannot cover the route: propose no seed, leave the route out as `not_seeded` with a note naming the gap (`no list route shows <field>`), and tell the Owner.

Never edit or run the app's own seed script, and never ask the Owner to run it for the check: the seed step replaces it. Never leave out as `not_seeded` a route a seed step could cover. The accounts file must give `private_text` for each account a seed names ([accounts](accounts.md)). A plan with a seed writes, so no standing policy covers it (`seed_write`): at step 3, say that the plan writes and to which route (SKILL.md, Step 3).

## Leave a route out in the file

Every route you read and leave out on purpose is one `cross_user.left_out` entry in the proposal. Never give its reason in your message alone. The plan keeps the entry as not checked, `plan-confirm` shows it to the Owner, and the report lists it under not checked with its reason, so a run that found nothing does not read clean. Write it as the check's `example` in the step 1 output shows: `path` is the route as its code declares it (a placeholder such as `:id` stays, unlike a read), `reason` is one word from the table, `note` is one line of plain ASCII, at most 200 characters, saying why in the Owner's words, and `file` and `line` cite the line that declares the route.

| You leave it out because | `reason` |
|---|---|
| Its reply holds no text that tells one test account's data from the other's | `no_account_text` |
| No record of the account's holds its text, and a seed step cannot make one (no create route, or no list route shows the field the text goes in: the note says which), or the record's text is not in the reply | `not_seeded` |
| It changes state | `writes_only` |
| It needs a third account, or a role the two test accounts lack | `needs_another_account` |
| The code declares it, but the target does not serve it | `not_served` |
| The plan's limits left no room for its read | `over_plan_limit` |
| Anything else (a health page, a static file, a GET whose path reads as an action), said in the note | `other` |

A route is in one entry only: a left-out entry on the path of a read, a seeded read or a shared entry is refused. Every entry counts toward `proposal.limits`; when the reads and the left-out entries do not all fit, keep the reads, and name each route that had no room even for a left-out entry on a line of its own, `no room  <path>`, never as `left out`. The note never holds private text, a credential or anything from the accounts file. The standing policy judges accepted entries only, so a left-out entry neither widens a policy nor takes a plan outside it: never drop one to fit the policy.

## Write, propose, repair

Write the file to `.aegis/proposal.json` (it is not committed). Every entry is one flat JSON object shaped like that check's `example` in the step 1 output: `check`, each argument as its own field, then `file` and `line`. The field names are the words before the colon in that check's `arguments` list; where a name reads "a or b", use one of the two. There is no `arguments` array and no nested object. The `example_line` beside it shows what kind of line the example cites; cite the line in this commit that plays that part.

```json
{"entries": [
  {"check": "<check name>", "<argument name>": "<value>", "<argument name>": "<value>", "file": "<path in the repository>", "line": 12}
]}
```

Run `aegis propose`. It prints each entry under `accepted`, `refused` with a reason, or `not checked`.

| Output | Do |
|---|---|
| Exit 0, every entry you meant accepted | Go to the stop |
| Exit 0, an entry you meant is refused | Read its reason, correct that entry, propose again. The new plan id replaces the old one; give the Owner only the newest. `arguments_invalid` on every entry means the entry shape is wrong, not the values |
| Exit 2 | The file was refused whole and nothing was stored. Correct its shape against `proposal.format` |
| A `cross_user.left_out` entry is listed under `not checked`, as `<path>  <reason>  note: <note>` | As meant: it is kept, shown to the Owner and reported as not checked |
| A read is listed under `not checked` because its path reads as an action | It is not sent. Replace it with a `cross_user.left_out` entry for that route (`other`, the note saying its path reads as an action) and propose again |

Repair before the Owner confirms. After the confirmation the plan is fixed.

## A wider plan

A confirmed plan never changes, so covering more is a new plan. The plan `aegis app-check` built is a confirmed plan like any other once the Owner said yes: its stored record holds each read it left out, as a `cross_user.left_out` entry with the fixed reason and note it printed, and its run's `not_checked` reads are the ones a wider plan of yours may cover. Inside the standing policy it runs with no question; outside it, it needs the Owner's `plan-confirm` (SKILL.md, The standing policy). Write it only after the confirmed plan has run (SKILL.md, When a plan is already confirmed).

Read what the confirmed plan holds from the proposal you wrote for it, or from its stored plan record, `.aegis/store/<tenant>/<NAME>/plans/<PLAN_ID>.json` (read it; never write under the store). Only these two hold its `cross_user.left_out` entries with route, reason and note: the `aegis-regression.json` saved from its run holds its reads only, and `report --facts` gives each entry as `plan-entry:<id>` with its `left_out_reason` and no route. When neither the proposal nor the record is at hand, read the reads from `aegis-regression.json`, and never count a route as missing that a `plan-entry:<id>` item may stand for: ask the Owner which routes the plan left out.

| Entry | In the wider plan |
|---|---|
| The confirmed plan's sign-in, seeds, reads, shared and left-out entries | Each again, unless its route is gone from this commit; then name it to the Owner |
| A per-user route the confirmed plan has neither a read nor a left-out entry for | A read, by the rules above |
| A per-user route you leave out | A `cross_user.left_out` entry with its reason, as for any plan |
| A read the confirmed plan's run left `control_failed` because of the plan (a wrong id, a missing required query) | The corrected read, and say what changed |
| A route the confirmed plan left out as `not_seeded` that a seed step can cover | A seed and the seeded read that names it, and say what changed |

When the plan's limits (`proposal.limits`) cannot take every read, keep the reads that return the most sensitive data and leave the rest out with that reason. Tell the Owner what the wider plan adds over the confirmed one: each new read, each corrected read, each seed and each newly left-out route. At step 3, open with that, then the list:

```text
Plan <PLAN_ID> is wider than the confirmed plan <OLD_PLAN_ID>. It adds:
  private   owner  <path>   <file>:<line>
  left out  <path>  <reason>  (<note>)
```

## Common mistakes

| Mistake | Why it hurts |
|---|---|
| Proposing only the route that looks broken | The other private reads go unchecked and unsaved |
| Proposing one resource's routes and not listing the others | Each per-user route left out without a `cross_user.left_out` entry goes unchecked, and the Owner does not know it |
| Giving a left-out route's reason in your message alone | The plan, `plan-confirm`'s screen and the report do not carry it, so a run that found nothing reads clean and the Owner's yes does not cover it |
| Leaving out a query the handler requires | The owner's own read fails, so the read is `control_failed` and nothing is decided |
| Marking a route shared because a finding there would be awkward | It hides the leak the check exists to find |
| Citing the handler line for a read | The command needs the line the output's `cite` text names (a `cross_user.seeded_read` is the exception: it cites the handler) |
| Proposing a seeded read of a list, such as `/notes` | Both accounts get a 2xx there, so the saved test cannot tell a leak from the other account's own list; name the seeded record by its id |
| Proposing a path with a placeholder such as `:id` | A read is a concrete path; `{seed:<name>}` is the one segment the run fills in |
| Editing the app's seed script, running it, or asking the Owner to run it | The seed step makes the record inside the plan the Owner confirmed; a script reads the credentials and runs outside it |
| Leaving a route out as `not_seeded` when the app has its create route and a list that shows the text | The route goes unchecked where a seed step would check it |
| A seed whose `list_path` returns summaries without the field the text goes in | The run never finds the record, so every run and every replay in CI creates another |
| Writing the text into the template in place of `{private_text}` | The plan would hold the private text; the run refuses a template that holds an account's text |
| Putting the arguments in an `arguments` list, or the citation in a nested object | Every entry is refused as `arguments_invalid`; write flat fields |
| Giving the Owner a plan with no accepted sign-in or no accepted read by the owner account | The command refuses to run it, so it checks nothing. Repair the proposal first; when you cannot, say so and stop without asking for a confirmation |
| Running the proposal again after the Owner confirmed, to add a read, before the confirmed plan has run | It makes a new, unconfirmed plan and the confirmed reads wait; run the confirmed plan first, then propose the wider one |
| Keeping a narrower confirmed plan because the Owner said not to ask | The routes it leaves out are never checked; propose the wider plan, and ask for its `plan-confirm` when the standing policy does not cover it |
| Marking a route shared, or leaving a read out, to keep the plan inside the standing policy | A shared route is never checked, and a read left out is not checked or saved; propose what the code shows and let the Owner confirm a plan outside the policy |
