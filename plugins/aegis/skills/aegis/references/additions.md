# Adding what the rules did not read: `app-check --additions`

`app-check` plans by rule only the routes its reader reads (today `createRoute` objects). You read any stack. Give it what you find in an additions file, each entry with the file and line that declares it; the command checks every citation against the pinned commit before anything is sent, and plans, judges and runs what it takes exactly as its own routes. You find; the command proves. An entry is never evidence: only the app's reply is.

## When to write one

- `app-check` stopped with `no route of the commit names a method the rule reads as GET`: its routes are unread by the rules.
- Its summary counts routes that `name no method the rule reads` (an Express `app.get(...)`, a Flask `@app.route`): give each its method.
- `aegis candidates` lists a route, or you read one in code, that no `app-check` line names.
- A route both accounts read on purpose (a public status page, a team's shared list), or a route only one role may read.
- `app-check` stopped with `no line of the commit verifies a hosted sign-in's token ... and no sign-in was added`, or the app signs in through its own route (a POST that takes the user name and password and sets a session cookie or returns a token): add the sign-in (The sign-in, below).

Only with an `aegis` whose `app-check` usage names `--additions`. A sign-in with a second factor, an OAuth or SSO redirect or a CAPTCHA, or a hosted service other than Firebase's password sign-in, cannot be added: run SKILL.md's hand-written loop from step 1; on the thin build, which has none, stop as [thin build](thin-build.md) says.

## The file

Write it outside the repository, beside the accounts file, then run the same `app-check` line with `--additions <FILE>`:

```json
{"entries": [
  {"check": "cross_user.sign_in", "path": "/v1/session", "format": "form", "username_field": "email",
   "password_field": "password", "session_cookie": "sid", "file": "src/server.js", "line": 4},
  {"check": "cross_user.route", "method": "POST", "path": "/v1/notes", "file": "src/server.js", "line": 7,
   "body": {"title": "text", "pinned?": "flag"}, "reply": {"id": "text", "title": "text"}},
  {"check": "cross_user.route", "method": "GET", "path": "/v1/notes", "file": "src/server.js", "line": 6,
   "reply": {"items": [{"id": "text", "title": "text"}]}},
  {"check": "cross_user.route", "method": "GET", "path": "/v1/notes/{id}", "file": "src/server.js", "line": 8},
  {"check": "cross_user.shared", "path": "/v1/status", "file": "src/server.js", "line": 5},
  {"check": "cross_user.role", "path": "/v1/admin/stats", "role": "admin", "refused": ["member"], "file": "src/server.js", "line": 12}
]}
```

- `cross_user.route`: `method` is `GET`, `POST`, `PUT`, `PATCH` or `DELETE`; `path` is the route as the app serves it, each id written `{name}` (never `:id` or `<id>`), at most 200 plain characters, no host. `body` (a POST, PUT or PATCH only) and `reply` describe the record it writes or reads, in shape words: `"text"`, `"number"`, `"flag"`, `"=<literal>"`, an object (a key ending in `?` is optional) and a one-item array.
- For a collection to be seeded, add both its create (`POST` at the collection, with `body` and a `reply` showing `id`) and its list (`GET` at the collection, with a `reply` that is an array, or an object with one array key, of records showing `id` and the text key). Then each `GET`, `PUT`, `PATCH` or `DELETE` of `/collection/{id}` is checked on the record the seed makes. Without them a read is left out, with the reason printed.
- `cross_user.shared` and `cross_user.role` are `propose`'s own shapes. Mark a route shared only when the code shows both accounts are meant to read it; a wrong one hides a leak.
- `file` and `line`: the line that declares the route, as the commit holds it (the pinned `--commit`, not your working tree). It must hold the path's last literal segment (`notes` for `/v1/notes/{id}`) and, for a role, the role word. Never cite a nearby line to pass the check.

At most 100 entries, 10 shared and 16 role routes, one sign-in, 64 KiB.

## The sign-in

`cross_user.sign_in` is `propose`'s sign-in: the plan posts both test accounts to the app's own origin at `path`, and nowhere else. Read it from the sign-in handler, not from a client or a test:

- `path`: the route the handler serves, with no id, query or host (`/v1/session`, never `https://...`).
- `format`: `form` when the handler reads a URL-encoded form (`URLSearchParams`, `request.form`, `express.urlencoded`), `json` when it reads a JSON body.
- `username_field` and `password_field`: the two keys the handler reads, as written. The password field's last word must be a password word (`password`, `passwd`, `pass`, `pwd`, `passphrase`).
- The session: `session_cookie` with the cookie's name when the reply sets one (`Set-Cookie: sid=...` gives `"sid"`), or `session_json_pointer` with a pointer to the token in a JSON reply (`/token`, `/data/accessToken`), which the run then sends as a bearer token. One of the two, never both.
- `file` and `line`: the line that declares the sign-in route, which must hold its last segment (`session`).

It is the plan's one sign-in: when the commit also holds a `verifyIdToken`, `verify_id_token` or `jwtVerify` line, `app-check` prints `sign-in  the rules' firebase_password (...) is not used`. Add a sign-in only when the app signs in through that route; an app that signs in at Firebase needs none, so on that line drop the entry unless the handler you cited is how the app signs in. A refused sign-in is a `not_checked` `POST <path>` line with its word. The accounts file then holds no `sign_in_key` ([accounts](accounts.md), the first row): `accounts-check` names it if it does. A sign-in on the app's own host is never inside a standing policy (`sign_in_not_in_policy`), so the plan always waits for the Owner's `plan-confirm`; when you stop for it (SKILL.md, step 3), say that the plan posts both test accounts to `<origin><path>` as the agent's sign-in, with its field names.

## Reading what it printed

The plan line says `and the agent's additions (<n> taken, <m> refused)`. Each line of your routes ends `(the agent's)`, and the Owner's `plan-confirm` page lists your entries apart under "Added by the coding agent": say so when you stop for the yes (SKILL.md, step 3). A refused entry is a `not_checked` line with its word, and was never sent:

| Word | Do |
|---|---|
| `addition_invalid` | The entry's shape is wrong: fix the key, method, path or shape word (for a sign-in: no host, id or query in the path, the field names the handler reads, one session key). A sign-in entry as above refused this way means the `aegis` is older than this skill: say `The aegis command is older than this skill; update it, then ask again.` and stop |
| `citation_not_in_commit` | The file is not a source file of the commit, or the line is past its end: cite the right file and line at `--commit` |
| `citation_not_declaring` | The cited line does not hold the route's last literal segment (or the role word): cite the line that declares it, or drop the entry |
| `already_read` | The rules already plan it: drop the entry |
| `already_added` | The same route twice, or a second sign-in: drop one |
| `over_additions_limit` | Too many shared or role routes: keep those that matter |

A route the app does not serve is `not_checked` (`control_failed`), never clean: check the path you gave. Changing the file makes a new plan, which needs a new yes.
