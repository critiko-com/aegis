# Adding what the rules did not read: `app-check --additions`

`app-check` plans by rule only the routes its reader reads (today `createRoute` objects). You read any stack. Give it what you find in an additions file, each entry with the file and line that declares it; the command checks every citation against the pinned commit before anything is sent, and plans, judges and runs what it takes exactly as its own routes. You find; the command proves. An entry is never evidence: only the app's reply is.

## When to write one

- `app-check` stopped with `no route of the commit names a method the rule reads as GET`: its routes are unread by the rules.
- Its summary counts routes that `name no method the rule reads` (an Express `app.get(...)`, a Flask `@app.route`): give each its method.
- `aegis candidates` lists a route, or you read one in code, that no `app-check` line names.
- A route both accounts read on purpose (a public status page, a team's shared list), or a route only one role may read.
- The app's browser code reads a Firestore collection of each user's own records (`collection(db, ...)`, `doc(db, ...)`, `getDocs`, `getDoc`, `onSnapshot`): add each such collection (A Firestore collection, below).
- The app serves GraphQL (a `type Query` in a schema, a `.graphql` or `.gql` file, a resolver map) and a query's resolver reads one user's record by an id argument (`note(id: ID!): Note`): add the query (A GraphQL query, below).
- The accounts file has `roles`, and the app's model or schema holds a privileged field (`role`, `is_admin`, `plan`, a team or an owner id) on a record each user may update (their profile, or a record of their own): add the field (A field that raises a role, below).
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

It is the plan's one sign-in: when the commit also holds a `verifyIdToken`, `verify_id_token` or `jwtVerify` line, `app-check` prints `sign-in  the rules' firebase_password (...) is not used`. Add a sign-in only when the app signs in through that route; an app that signs in at Firebase needs none, so on that line drop the entry unless the handler you cited is how the app signs in. A refused sign-in is a `not_checked` `POST <path>` line with its word. The accounts file then holds no `sign_in_key` ([accounts](accounts.md), the first row): `accounts-check` names it if it does. A sign-in on the app's own host is inside a standing policy only when the policy names it field for field ([thin build](thin-build.md), A policy for the app's own sign-in); otherwise it is `sign_in_not_in_policy` and the plan waits for the Owner's `plan-confirm`; when you stop for it (SKILL.md, step 3), say that the plan posts both test accounts to `<origin><path>` as the agent's sign-in, with its field names.

## A Firestore collection

`cross_user.firestore` names a collection the browser reads straight from Firestore, guarded only by its security rules; `app-check` reads it with each account's own Firebase ID token on `firestore.googleapis.com`:

```json
{"entries": [
  {"check": "cross_user.firestore", "project": "demo-notes", "project_file": "src/firebase.js", "project_line": 3,
   "collection": "notes", "text_field": "title", "owner_field": "owner", "file": "src/notes.js", "line": 7}
]}
```

- `project`, `project_file`, `project_line`: the `projectId` as the app's own Firebase config writes it, and that line. When the config reads it from the environment, no line holds it: the collection cannot be added; say so, and never open an env file to find it.
- `collection`, `file`, `line`: the path exactly as the code passes it, segments joined by `/` (`collection(db, "teams", "t1", "notes")` is `teams/t1/notes`), and the line that holds its last segment. A path with a variable or the user's id in it (`collection(db, "users", uid, "notes")`) cannot be added yet: say so in one line. Never guess a path, put a placeholder or an id in it, or widen it to a parent collection.
- `text_field`: the string field the app writes and shows for a record (`title` in `addDoc(notesRef(), {title, owner})`); each account's seeded text goes there. `owner_field`: the field the collection's rule compares with `request.auth.uid` (`resource.data.owner` in `firestore.rules`) or the app's create sets to the user's id; leave it out only when neither names one. `text_field` and `owner_field` must be different fields.
- One entry per per-user collection, at most four, all of one project. Not a collection both accounts read on purpose.
- Names: a project id of 6 to 30 lower-case letters, digits and hyphens, starting with a letter and not ending with a hyphen; a path of an odd number of segments of letters, digits, `_` and `-`; field names of letters, digits and `_`, not starting with a digit, at most 64.
- The plan signs in at Firebase (`firebase_password`), never with a `cross_user.sign_in` beside it. Tell the Owner to put `firestore.googleapis.com` on the allowlist, beside the app's host and `identitytoolkit.googleapis.com`; without it `app-check` stops with `firestore.googleapis.com is not on the allowlist` and sends nothing.
- No standing policy covers a Firestore read (`firestore_read`): the plan waits for `plan-confirm`. When you stop for it, say that each test account creates one document of its own in each collection of project `<project>`, and that the Owner approves only a project they own.
- Its lines are `GET https://firestore.googleapis.com/v1/projects/<project>/databases/(default)/documents/<collection>/{id}  (the agent's)` for one document and the same without `/{id}` for the list. A leak's place is the collection's `match` block in the Firestore rules file, not a handler. `regression save` leaves these reads out: say the saved test does not cover them.

Only with an `aegis` that takes it: an entry that meets the name rules above and is refused `addition_invalid` means the `aegis` is older; say `This aegis cannot check a Firestore collection yet; update it, then ask again.` and leave the entry out.

## A field that raises a role

`cross_user.role_field` names a write by which an account could raise its own role: a handler that copies the request body into the user's own row (`db.update(users).set(await c.req.json())`, `Object.assign(user, req.body)`) stores whatever field the client sends. `app-check` sends the write as the other test account, on its own record only, then reads the role route as that account:

```json
{"entries": [
  {"check": "cross_user.role_field", "method": "PATCH", "path": "/v1/me", "field": "role", "value": "admin",
   "opens": "/v1/admin/stats", "file": "src/users.ts", "line": 3}
]}
```

- `method`, `path`: the `PATCH` or `PUT` that writes the record, with no query: the account's own profile with no id (`/v1/me`), or one `{name}` as the last segment of a collection the plan seeds for each account (`/v1/teams/{id}`). Never a literal id, never the owner's or a role account's record, never a POST.
- `field`, `file`, `line`: a top-level field exactly as the model or schema declares it, and the line that declares it (`role: text("role").notNull().default("member")`): the line must name the field as a whole word where a declaration puts a name (a key `role:`, a column `"role" TEXT`, a field after its type `String role;`, a symbol `t.string :role`, a column call's quoted first argument `t.string "role"`, a Go tag `json:"role"`), not merely contain it; a longer name (`user_role`), a route or another call's argument (`requireRole("admin")`) is refused `citation_not_declaring`. Cite the line that declares the field in the model or schema: Prisma `role Role @default(MEMBER)`; SQL the `CREATE TABLE` column `"role" TEXT` or a migration's `ALTER TABLE users ADD COLUMN role TEXT`; Rails `t.string :role` or `permit(:name, :role)`; Laravel `$table->string('role')` or `protected $fillable = ['name', 'role'];` (or `$guarded`); Django or SQLAlchemy `role = models.CharField(...)` or `role = Column(String)`; TypeScript, Zod or Drizzle `role: text("role")`, `role?: string;` or `role: z.string()`; Go the struct field with its tag ``Role string `json:"role"` ``; Java `private String role;`; C# the property `public string Role { get; set; }`, which gives the JSON key `role` (the entry's `field` stays `role`). Never a comment, a route, a comparison or a line that only uses the field. A C# field named by a `[JsonPropertyName("role")]` attribute or by snake_case JSON naming (`UserRole` as `user_role`) is not taken: it is refused `citation_not_declaring`; leave it out and say why. `value`: the raising value: the role `opens` allows, as the accounts file's `roles` name it (`admin`), or a value the code names for it (an enum member, `true` for `is_admin`): a plain word of at most 32 letters, digits, `.`, `_` or `-`, `true`/`false`, or a whole number. Never invent a field the code does not declare or a value neither it nor the accounts file shows, never a nested field (`profile.role`), never a value that could be a credential.
- `opens`: the path of a GET role route the plan holds, the rules' or your own `cross_user.role` (above), with no id or query: what the raised value would let the account read.
- At most four, one field per write. `regression save` and `report` leave them out: say the saved test does not cover them.

The run reads the record and the role route, writes `{field: value}` (a PUT sends the record as read with the field set), signs in again, reads both again, then writes the earlier value back, signs in again and reads the record once more, all as the other account. The earlier value is written back whenever the write went out, whatever the read back showed. Its line follows the role routes: `<verdict>  PATCH /v1/me  (sets role to admin; opens GET /v1/admin/stats)  (the agent's)`. `leak`: the field was stored and the route then served the account; fix the write to take only the fields a user may set. `clean` only with a fresh session from the sign-in after the write (a session other than the one before it): the field read back at its earlier value, or stored while the route stayed refused and the role route's allowed role was served it. Without a fresh session it is `not_checked (control_failed)` with `The other test account could not sign in again after the write with a session other than the one from before it, so the read back and the route were judged with a session that may carry the role it was issued with; whether the field raises the account is not known.`: the app may judge the role from the session (one fixed token, or the same session on every sign-in), so the field was not judged; never call it clean. `not_checked (no_role_route)`: `opens` is no role route of the plan, or its allowed role was not served it either, so nothing shows the route opens for anyone; add the `cross_user.role` entry or drop the field. `not_checked (no_own_record)`: the path's collection is not one the plan seeds for the other account. A first line `aegis: the run could not put <field> back on <METHOD> <path> for the other test account: <why>; set it back by hand` means that account kept the raised value: tell the Owner first, before any result, to set it back in the app, and run nothing more as that account until they say it is done.

No standing policy covers a role field (`role_field`): the plan waits for `plan-confirm`. When you stop for it, say that the other test account writes `<field>` = `<value>` on its own record by `<METHOD> <path>`, signs in again, reads `<opens>`, then writes the earlier value back and signs in again.

Only with an `aegis` that takes it: an entry that meets the rules above and is refused `addition_invalid` means the `aegis` is older; say `This aegis cannot check a role field yet; update it, then ask again.` and leave the entry out.

## A GraphQL query

`cross_user.graphql` names a query whose one root field takes a record's id by one argument; `app-check` sends it as one POST to the endpoint, as the other account and with no session, with the owner's record id, and judges the reply as a route's:

```json
{"entries": [
  {"check": "cross_user.graphql", "endpoint": "/graphql", "query": "query Note($id: ID!) { note(id: $id) { id title } }",
   "argument": "id", "list": "query { myNotes { id title } }",
   "file": "src/schema.graphql", "line": 5, "list_file": "src/schema.graphql", "list_line": 4}
]}
```

- `endpoint`: the path the app serves GraphQL at (`app.post("/graphql", ...)`), with no host, query or `{name}`. One endpoint per plan.
- `query`: `query`, an optional name, one variable `($id: ID!)` typed as the schema types the argument, the root field with that one argument set to the variable, and below it only fields (no argument). Select the record's text field (`title`) as the schema names it, so the reply can show the owner's text. `argument`: that argument's name as the schema declares it (`id`).
- `list`: the query by which each account finds its own record: the same form with no variable and no argument, its root field a list of the same records selecting `id` and the text field (`myNotes`). A list behind `edges { node }` or one that takes arguments cannot be added: say so in one line.
- `file`, `line` and `list_file`, `list_line`: the lines that declare each root field, followed by `(` or `:` (the SDL line `note(id: ID!): Note` or the resolver `note: async (parent, args) => ...`), at `--commit`. A `.graphql` or `.gql` file can be cited. Never a line that only calls or mentions the field (`db.note(`, a client query).
- Write only what the schema and resolver code show. Never a `mutation` or `subscription`, a fragment, a directive, a comment, a literal id or any other string or number, a second operation, or a name starting `__`; never an introspection query to find the schema. At most eight queries, found by at most four list queries.
- The run never creates a record: it finds each account's by the list query, as the first item holding that account's seeded text. Before the run, the Owner, signed in to the app as each test account, makes one record of each list's kind whose text field holds that account's `private_text` from the accounts file (which `accounts-check` names for both accounts, and you never read). Running the setup script again writes new texts, so the records must be made again. A find step with none (`seed gq<n>o` or `gq<n>x`: `... a find step creates none`) leaves the reads not sent: ask the Owner to make that record, then run the same line again.
- The plan needs a sign-in (Firebase's, or a `cross_user.sign_in`). No standing policy covers a GraphQL query (`graphql_read`): the plan waits for `plan-confirm`. When you stop for it, say that each request is one POST to `<origin><endpoint>` of exactly the document shown (up to eight per query), with only a record id the run found by the list query, nothing created or changed, and that the Owner first makes each test account's record with its `private_text` as above.
- Its line is `<verdict>  POST /graphql  query note(id)  (the agent's)`. The owner's text in another caller's reply, in `data` or echoed in `errors`, is `leak`; the place to fix is the resolver the citation names, which must check the record's owner. A reply with `errors` or no value for the root field is no refusal by itself: a server sends one for a failure, a timeout or a rate limit too. It is `clean` only when the same read once more came back whole without the owner's text and without any part of it, and the other account's own record, read between by the same query, was answered whole with its own text. Without both it is `not_checked (control_failed)` with `The GraphQL reply held errors or no value for the query, which a server sends for a failure or a rate limit as for a refusal, and the run does not show a refusal: the same read once more did not come back whole without the owner's text and without any part of it, or the other test account's own record by the same query, read between, was not answered whole with its own text.`: the server failed or limited that read, so it shows no refusal; never call it clean. Tell the Owner to run the check again later; a resolver that fails for every other caller leaks nothing, but the run cannot show that. `regression save` leaves these reads out: say the saved test does not cover them.

Only with an `aegis` that takes it: an entry that meets the rules above and is refused `addition_invalid` means the `aegis` is older; say `This aegis cannot check a GraphQL query yet; update it, then ask again.` and leave the entry out.

## Reading what it printed

The plan line says `and the agent's additions (<n> taken, <m> refused)`. Each line of your routes ends `(the agent's)`, and the Owner's `plan-confirm` page lists your entries apart under "Added by the coding agent": say so when you stop for the yes (SKILL.md, step 3). A refused entry is a `not_checked` line with its word, and was never sent:

| Word | Do |
|---|---|
| `addition_invalid` | The entry's shape is wrong: fix the key, method, path or shape word (for a sign-in: no host, id or query in the path, the field names the handler reads, one session key; for Firestore, a role field or a GraphQL query: the rules above). A sign-in entry as above refused this way means the `aegis` is older than this skill: say `The aegis command is older than this skill; update it, then ask again.` and stop |
| `citation_not_in_commit` | The file is not a source file of the commit, or the line is past its end: cite the right file and line at `--commit` |
| `citation_not_declaring` | The cited line does not hold the route's last literal segment (or the role word; for Firestore, the project id or the collection's last segment; for a role field, the field's name where a declaration puts it, as above; for a GraphQL query, the root field before `(` or `:`, on each of its two lines): cite the line that declares it, or drop the entry |
| `already_read` | The rules already plan it: drop the entry |
| `already_added` | The same route, Firestore collection, role field or GraphQL query twice, or a second sign-in: drop one |
| `over_additions_limit` | Too many shared or role routes, Firestore collections or role fields past four, or GraphQL queries past eight or their list queries past four: keep those that matter |
| `firestore_other_project` | A second Firebase project: keep the collections of the project the app's config names |
| `graphql_other_endpoint` | A second GraphQL endpoint: keep the queries of the endpoint the app serves its per-user reads at |
| `firestore_needs_firebase` | A Firestore entry beside a `cross_user.sign_in`: a Firestore read needs Firebase's sign-in. Drop the sign-in when the app signs in at Firebase, else drop the collection and say why |

A Firestore list whose reply names another page without the owner's text is `not_checked`, never clean; its document read still decides. A route the app does not serve is `not_checked` (`control_failed`), never clean: check the path you gave. Changing the file makes a new plan, which needs a new yes.
