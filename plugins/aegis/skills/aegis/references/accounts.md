# Preparing the two test accounts

A run signs in as two test accounts. For a seeded read it also looks for a text that only one account's record holds. The accounts file carries all of these, and you never write it, open it, or read the files its values come from. You write a setup script in the app's repository, the Owner runs it, and `aegis accounts-check` reports, by rule name only, whether the file is ready for the plan. No `aegis` command creates an account; the one write a run sends is a seed step of a plan the Owner confirmed ([proposing](proposing.md), A seed step).

## What the file needs, and when to write the script

| The plan has | The file holds | The script |
|---|---|---|
| A sign-in on the app's own origin, and reads whose text is cited in source | `owner` and `other`, each with `username` and `password` | Signs both in and writes the file |
| `cross_user.hosted_sign_in` | Also `sign_in_key` | Signs both in through the hosted service and writes the key too |
| A `cross_user.seed` or a `cross_user.seeded_read` for an account | Also that account's `private_text` | Also writes a fresh random text as the `private_text` of each account a seed names. It creates no record: the run's seed step makes it with that text |

Run step 2 first, then the check below. Write the script only when the check names a rule the script fixes, such as `file_regular` for a file that does not exist yet or `owner_private_text` for an account a seed names. When the Owner's file is `ready`, there is no script. A seed step covers a record an earlier set-up made too ([proposing](proposing.md), A seed step); only when none can does a seeded read take the id that set-up printed, whose text is already in the file.

Write only the fields the table names: the run refuses any other field, a null, and a `sign_in_key` the plan does not use.

## Look for an earlier set-up first

An earlier check of this app may have left a setup script and a saved check anywhere in the repository, outside the directory a `--path` reads too. Before you write a script, list them by name, without opening anything yet:

```bash
git ls-files -- '*aegis*' '*setup-accounts*'
ls -a .aegis
```

| Found | Use it |
|---|---|
| A setup script | Its test accounts already exist: they are the ones to use, and nobody makes new ones. When it also creates records, propose a seed step for each kind it makes that a seed step can cover ([proposing](proposing.md), A seed step): the run finds the record it made by its text when the list shows it, and creates none. A script may hold a credential in its text, so do not open it yet: ask the Owner, in the one message that asks for missing inputs, whether it does. On their no, read it as code, never the files it reads from; on a yes, leave it closed, ask them to move the credential out of it, and write a script as below. When it does what this reference asks (only the fields the plan needs, the file at mode 600 outside the repository, no record created, nothing printed but `written`), give the Owner its command instead of writing a script. Otherwise write `.aegis/setup-accounts.<ext>` from its sign-in requests, changing only what does not fit |
| An `aegis-regression.json` | The reads an earlier check saved, the Owner's yes behind them. It holds paths and field names, never a value, so you may open it. Propose its reads again, as [proposing](proposing.md) says, and save the new test into its directory at step 8 |
| Nothing | Write the script as below |

Put the script at `.aegis/setup-accounts.<ext>`, in a language the repository already runs (`.mjs` for Node, `.py` for Python), using the standard library only so that it needs no install. `.aegis/` is ignored, so the working tree stays clean and the commit under check does not move. Do not run the script yourself.

## What the script does, in order

1. Holds the target origin the Owner gave for the check as a constant, and sends to that origin and to the hosted sign-in service only. It takes no origin from an argument or the environment.
2. Takes every credential from the environment variables below, and asks on the terminal for each one that is not set, as the section on credentials says, before it sends anything.
3. Sends `User-Agent: aegis-setup-accounts/1` on every request. A language's default agent (Python's `urllib`, for one) is what a CDN or a bot rule in front of the app often refuses.
4. Signs each account in. When an account is refused, it prints `<role>: sign-in refused (<status>)` and exits 1 having written nothing. When a request gets no reply at all (the connection fails or times out), it prints `<role>: no reply from the target` and exits 1 having written nothing.
5. For each account a seed step names, it makes a fresh random text, such as `aegis-` followed by 24 random hex characters, as that account's `private_text`. It sends no create: the run's seed step puts the text into the record.
6. Writes the accounts file to the path given as its only argument. It refuses a path inside the repository. It creates the file's directory with mode 700 when it is missing, and the file with mode 600 from the start, not with a `chmod` afterwards.
7. Prints only `written`.

Running the script again writes new texts, so the next run finds no record holding them and its seed step creates one more; the earlier records stay. Ask the Owner to run it again only when a rule below needs it.

## What the script never does

| Never | Why |
|---|---|
| Print or log a user name, a password, the key, a session or token, or a seeded text, including in an error message | The terminal and your transcript keep what is printed. A seeded text that is printed is no longer private |
| Send to production, or to any origin but the target and the hosted sign-in service | The check is on a copy the Owner owns |
| Create, delete, overwrite or change a record, an account or a file, other than writing the accounts file | Preparing a check must not cost the Owner data, and a record is the seed step's to make, inside the plan the Owner confirmed. A refusal is the Owner's to resolve |
| Create an account, or reach the database or a service key instead of the app's own routes | Accounts are the Owner's, and the record must exist as the app itself stores it |
| Read back the accounts file it wrote, or anything from the app's real users | |

## Where the script takes the credentials from

It reads `AEGIS_SETUP_OWNER_USERNAME`, `AEGIS_SETUP_OWNER_PASSWORD`, `AEGIS_SETUP_OTHER_USERNAME` and `AEGIS_SETUP_OTHER_PASSWORD`, plus `AEGIS_SETUP_SIGN_IN_KEY` for a hosted sign-in, from the environment. For each one that is not set, it asks on the terminal, naming the role and the field (`owner email: `), with the input hidden for a password and the key: Python's `getpass.getpass`, or in Node `process.stdin.setRawMode(true)` with nothing echoed. It asks for every missing value before it sends anything. It asks only when standard input is a terminal (`sys.stdin.isatty()`, `process.stdin.isTTY`); otherwise it exits naming the first missing variable (the name only), because a prompt with no terminal behind it would echo or hang.

So the Owner runs it as one command and types the values at its prompts, from wherever they keep the test accounts. Nothing has to be exported first, which matters in Claude Code: a variable exported in one `!` command is gone in the next. Do not ask where the accounts are kept, and do not open such a file. Put no value and no default in the script, not even the hosted service's key when it sits in the repository's client configuration.

When the Owner's only copy of the accounts is an accounts file they already have (one the check found not ready, say), give them this one line instead, with that file's path in place of `<OLD_FILE>`. It reads the file's `owner` and `other` fields, the same shape the script writes, into the four variables, prints nothing, and runs the script in the same shell. You never run it and never open the file:

```bash
eval "$(python3 -c 'import json,shlex,sys; a=json.load(open(sys.argv[1])); print("\n".join("export AEGIS_SETUP_%s_%s=%s" % (r.upper(), f.upper(), shlex.quote(a[r][f])) for r in ("owner","other") for f in ("username","password")))' <OLD_FILE>)" && node .aegis/setup-accounts.mjs <FILE>
```

The line does not set `AEGIS_SETUP_SIGN_IN_KEY`; for a hosted sign-in the script asks for it. When `<FILE>` is `<OLD_FILE>`, the line still works: the variables hold the old values before the script replaces the file.

The script signs in on the target, so the target must be up when the Owner runs it. You send no request to find out whether it is. When the repository does not say that the target is always up (a staging copy that runs only during a check, or a tunnel), ask the Owner to start it, in the same message as the command.

Then tell the Owner what the script does and give them the command:

```text
I wrote .aegis/setup-accounts.mjs. It signs both test accounts in on <target>, writes the accounts file with mode 600 (with a random text for each account a seed step names), and prints only `written`. It creates and deletes nothing, and sends nothing to production.
Start <target> first if it is not running: the script signs in there, and I have not checked whether it is up.
Run it yourself, from <repository root>, in a terminal tab or here as a `!` command. It asks for each test account's email and password (the password hidden) unless AEGIS_SETUP_OWNER_USERNAME and the others are already set:
  node .aegis/setup-accounts.mjs <FILE>
When it says a variable is missing without asking, this place gives it no terminal to ask on: run it in a terminal tab instead. Tell me what it prints.
```

## Outline: an app that signs in on its own host

1. From the sign-in handler you will cite in the proposal, take the sign-in path, the fields that hold the user name and the password, and where the session comes back: a cookie's name, or a field of the JSON reply.
2. For each account, send the sign-in POST to the target with those fields and the named `User-Agent`. A reply that is not 2xx, or that carries no session, is a refused sign-in.
3. Write the file: `owner` and `other` with `username`, `password`, and `private_text` for each account a seed names. Then print `written`.

## Outline: Firebase Auth's email and password sign-in

The app verifies a Firebase ID token, and the account signs in at Firebase, not on the target.

1. For each account, send Firebase Auth's password sign-in (the REST method `accounts:signInWithPassword` on `identitytoolkit.googleapis.com`), with `AEGIS_SETUP_SIGN_IN_KEY` as its `key`, the named `User-Agent`, and the email, the password and `returnSecureToken: true` in the JSON body. A reply with no `idToken` is a refused sign-in: print the role, the status, and Firebase's error code (such as `EMAIL_NOT_FOUND`) only.
2. Write the file with `sign_in_key` beside the two accounts, and `private_text` for each account a seed names. Then print `written`.

## Check the file against the plan

After step 2 has printed a plan id, and before you give the Owner `plan-confirm`, pass the file's path. Never open the file:

```bash
aegis accounts-check <FILE> --plan <PLAN_ID> --project <NAME>
```

The command prints no value and no path. Each line names one rule as `met`, `not_met` with a fixed message, or `not_checked` with the rule it waits on. The last lines are `ready` or `not ready: ...`, then `next: ...`.

| Exit | Do |
|---|---|
| 0, `ready` | When the `next:` line says `inside standing policy`, go on to step 4 with no stop; otherwise go to the stop |
| 3, `not ready` | Find each `not_met` rule in the table below, act on it, and run the check again. A `not_checked` rule waits on the rule in its brackets, so act on that rule first |
| 2 | The plan id or project is wrong, or the plan has no cross-user check. Use the plan id that `propose` printed last |
| 1 | The store could not be opened. Treat it as any exit 1 |

| Rule not met | What it means | Who acts |
|---|---|---|
| `file_regular`, `file_private`, `file_size` | The file is missing, is a link, can be read by others, or is too large | The Owner runs the script again (it writes mode 600), or runs `chmod 600 <FILE>` |
| `file_shape`, `owner_private_text_shape`, `other_private_text_shape`, `sign_in_key` | The script wrote a field it should not, missed one, or wrote one in the wrong shape | You correct the script, and the Owner runs it again |
| `owner_private_text`, `other_private_text` | A seed or a seeded read names that account, but the file has no text for it | You correct the script so it writes that account's text, and the Owner runs it again |
| `owner_username`, `other_username`, `owner_password_length`, `other_password_length`, `accounts_different` | The account itself does not fit, as the message says. A script cannot fix that | The Owner gives another test account and runs the script again. A seed step makes that account's record in the run; a seeded read on an earlier set-up's record needs a new record, so run step 2 again with a seed for it and check the new plan |
| `plan_runnable`, `credentials_not_in_plan` | The plan cannot run with this file, as the message says | You correct the proposal and run step 2 again for a new plan id, then check again |

When the same rule is still not met after the Owner has run the script twice, stop and tell the Owner the rule names. A confirmed plan is never changed: when the accounts change after the confirmation, a new plan goes back through step 2 and the Owner's yes.

## When an account does not exist

A sign-in that the app itself refused for one role usually means that the account is not on the target, or that its password is wrong. On the app's own host, a 401 or 403 may not come from the app at all, so follow the next section's 401 or 403 row first; for a hosted sign-in, follow its hosted sign-in row. When that row leads here, tell the Owner which role was refused and on which target. You, the script and `aegis` never create an account. The Owner creates a test account on the target, through the app's sign-up or the identity service's console (never a real person's account), and then runs the script again. Do not send a sign-up request yourself.

For Firebase's password sign-in, give the Owner these steps, in the Firebase console of the project the target uses:

1. Security, Authentication, the Sign-in method tab: Email/Password is enabled.
2. The Users tab, Add user: an email and a password, once for each test account. The emails are addresses of the Owner's, not a real user's.
3. Project settings, General: the Web API key, the same value as `apiKey` in the app's Firebase web configuration. The script asks for it as the key.

Then the Owner runs the script. `accounts-check` names a password too short for the run (`owner_password_length`, `other_password_length`). You do not make the accounts by any route: not the console, the Admin SDK, the Firebase command line or the REST sign-up method.

## When sign-in is refused

`no reply from the target` means the target is not up, or not reachable at that origin. Ask the Owner to start it, then to run the script again. Do not send a request to find out.

| Status | Do |
|---|---|
| Any status, at a hosted sign-in | Read the error code the script printed, not the app's log: the request never went to the app. An account code (such as `EMAIL_NOT_FOUND`, `INVALID_PASSWORD` or `INVALID_LOGIN_CREDENTIALS`) goes to the section above. A 403 or a code about the key means the key's restrictions refused the script; they are the Owner's to change. Tell the Owner the role and the code |
| 401 or 403, at a sign-in on the app's own host | A refusal may come from an edge in front of the app (a CDN or a bot rule) and not from the app. The script cannot tell them apart. Ask the Owner to look in the app's own log for that request. When it never reached the app, check that the script sends the named `User-Agent`, and tell the Owner the edge refused it: an edge rule is theirs to change. When the app refused the sign-in, see the section above. Nobody creates an account before the log shows the app refused the sign-in |
| Another status, at a sign-in on the app's own host (not 5xx) | Go to the section above |
| 5xx | The target failed. Tell the Owner. After a second failure, stop |

A seed step that gives no id is the run's, not the script's: [reading results](reading-results.md) says how to read it.

Never work round a refusal by writing to the database, using a service key, creating a record with a script, seeding as the other account, or proposing a record whose text you do not hold.
