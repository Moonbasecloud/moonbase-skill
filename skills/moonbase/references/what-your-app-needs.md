# What the app needs from outside itself

A project runs the app's own code, and moonbase provides its database: up to
one managed PostgreSQL database per project, on every plan, Free included,
created when the project's `moonbase.json` asks for one. It
does not supply the other things that code
*talks to* — another service's API, a mail or payments provider —
and it does not carry over anything that only existed on the machine the app
was built on. When one of those is missing the deploy still succeeds, the
address still answers, and the app is still broken: the page loads and the
sign-up form returns an error nobody can explain.

That is the one failure that matters most here, because it arrives *after* the
moment the person thought they had won. Everything below exists to move that
discovery earlier — to before the upload, where it is a five-minute
conversation, instead of after, where it looks like moonvers broke their app.

Say the honest sentence early: **going online and working are two different
things, and here is what yours needs so it does both.** Said first it's a plan.
Said afterwards it's an excuse.

## 1. Read the project for what it depends on

Don't ask the person what the app needs — they very likely don't know, and
asking puts the work on the one person who can't do it. The answers are in the
code:

- **Every environment variable it reads** (`process.env.X`, `os.environ["X"]`,
  `import.meta.env.X`), plus whatever `.env.example` or a local `.env` lists.
  That's the main list.
- **Client constructors and connection strings** — a database client, an SDK
  being initialised, a `fetch` to a URL that isn't the app's own.
- **Dependencies in `package.json` / `requirements.txt`** that only make sense
  with an account behind them: a database driver, an email SDK, a payments SDK,
  a model provider's client.
- **Addresses baked in from the machine it was built on.** This is the single
  most common reason an AI-built app goes live and nothing loads: the code
  carries `http://localhost:3000` or `127.0.0.1` — a database URL, an API base
  URL, a redirect target — and none of it exists on the project. moonvers does
  flag these: `check_project` reports them (`hardcoded_localhost`) before a
  deploy, but the deploy itself reports them only afterwards and only as a
  medium-severity note, so a person who stopped reading at "live" never sees
  it. Find them yourself
  and replace them with a relative path or a configured variable. The same goes
  for absolute file paths from someone's own computer.

Then sort what you found into three piles, because each needs a different
conversation:

| Pile | Example | What it needs |
|---|---|---|
| **Must exist and be reachable** | a database, an API the app calls on every request | the project's managed database, declared in `moonbase.json`; for an API, a real, internet-reachable service and its address |
| **Must have a credential** | an API key, a token, a mail provider's key | the person's own key, set as a project environment variable |
| **Optional** | a feature flag, a label, a tuning number with a sane default | nothing; set it or leave it |

A missing optional value is fine. A missing one from either of the first two
piles means the app goes online broken. Treat those as blocking and settle them
before you upload.

## 2. Tell the person, in their own terms

One short list, in plain words, about what the app *does* — never a table of
variable names:

> Two things your app needs that aren't inside it: it saves sign-ups to a
> database (right now it's pointing at one on your own computer, which the live
> version can't reach), and it sends the confirmation email through an email
> service, which needs a key from that service. Let's sort both out, then put
> it online.

Then handle each one with them. Don't deploy "to see what happens" and come
back with the problem.

## 3. The database is moonvers's; for any other service, say so and let them choose
<a id="3-the-database-is-moonbases-for-any-other-service-say-so-and-let-them-choose"></a>

**The database: moonvers provides it, and you create it, ideally at the start
of building.** Opening the project with `create_project` (name alone) creates
its managed PostgreSQL database at once; a project created later gets one the
same way. When the app keeps
data, declare the managed PostgreSQL database in the project's `moonbase.json`
and deploy; moonvers creates it and sets `DATABASE_URL` (how, in
`references/building-for-moonbase.md`, *Data and storage*). The person signs
up nowhere and types no connection string. Say it plainly:

> Your app saves sign-ups to a database. moonvers gives your project its own
> database, and it's ready as soon as the project is open. Your app uses it
> once it runs on moonvers.

For anything else the app talks to, such as email or payments:

The rule is the same every time: **name the need, never the vendor.** You tell
them the app needs an email service set up; *they* decide which one. We never
tell anyone they have to open an account with a particular company.

If they ask for options, name several in no particular order and leave the
choice with them: for email, Mailgun, Resend, Amazon SES, Postmark and
SendGrid all work. moonvers has no preference and no partner and does not
benefit from their pick. **Never choose for them, and never imply moonvers
requires a particular provider.** If they already have something, use it.

**A created database is not yet a working one.** Its tables have to exist.
An app pointed at an empty database loads fine and shows nothing, which to the
person who built it looks exactly like a broken app. So make the `migrate`
command in `moonbase.json` create the project's tables (its own migrations or
schema setup), and confirm the
tables are really there, before you call the deploy done. If the project seeds
example data, decide with them whether the live version should have it.

**If the app has "sign in with Google" or any other hosted sign-in**, the
redirect URI is configured at *that provider*, not in moonvers, and it still
points at the old address. Until someone adds the project's live address to the
provider's allowed redirect list, every person who clicks sign in gets an error
page. The app's own callback path doesn't change; the host in front of it does.
Add the live address at the provider — and remember the person may be the only
one who can sign in there to do it, so tell them exactly what to add and where.

## 4. What the runtime decides (check these facts before you promise anything)

Some of what an app needs is shaped by how a project runs. These are facts
about the platform, not preferences, and each has one practical consequence:

- **The app reaches its managed database with a standard driver.** moonvers
  sets `DATABASE_URL`; the connection needs verified TLS and a small pool
  (`references/mission-control.md`, *Managed database*). A project can also
  connect out to any public service on any port, such as an HTTPS API on 443.
  Only private, internal and cloud-metadata addresses are blocked (`10/8`,
  `172.16/12`, `192.168/16`, loopback, CGNAT, and the `169.254` range), so a
  service reachable only on a private network, or an internal DNS resolver,
  won't work.
- **Mail goes through a provider, not a mail server.** Direct SMTP on port 25
  is blocked permanently as anti-spam. An email provider's HTTPS API works, and
  so does authenticated submission on 465 or 587 — use either.
- **Uploaded files don't survive.** The container's filesystem is rebuilt on
  every deploy and can be read-only (only a small `/tmp` is reliably
  writable), so anything the app writes to disk — uploaded images, generated
  PDFs, an SQLite file — fails or is gone next time. Files people upload belong in
  object storage over HTTPS.
- **Nothing scheduled runs by itself.** There is no cron and no background
  worker: one web process, and on the free plan it sleeps when idle, so
  in-process timers stop with it. A nightly job has to be an HTTPS endpoint on
  the project that an outside scheduler calls.
- **A request is cut off at sixty seconds.** A big export, a slow model call or
  a bulk import has to return quickly and continue elsewhere, or be broken into
  pieces. Holding one request open for minutes fails.
- **A request body is capped at about sixteen megabytes**, uploads included.
  For anything larger, send it from the browser straight to object storage
  rather than through the app.
- **Resources are small and fixed** — about half a gigabyte of memory and half
  a CPU core. In-process image or video processing, or a large dataset held in
  memory, will be killed. Keep the working set small or do that work elsewhere.
- **No WebSockets.** The connection is never upgraded, so a chat, a live
  dashboard or anything built on `socket.io` will not connect. Plain
  request/response works; polling works, bounded by the sixty-second limit.
- **Free projects sleep after about thirty minutes idle** and wake themselves
  on the next request, so the first visit after a quiet spell takes a few
  seconds. Paid projects stay warm, and static projects never sleep. That is
  the answer to "why was the first load slow?" — not a fault.

If the app genuinely needs something this list rules out, say so before the
upload, not after. A person told honestly that their chat app needs a different
host is better served than one whose deploy "worked".

## 5. Real values go in the project, never in the code

- A value that is the same for everyone and isn't secret — a public URL, a
  display name, a feature flag — can live in the code.
- A value that is **theirs** — a connection string, an API key, a token, a
  password — belongs in the project's environment variables. Never paste one
  into a source file or a config file, never commit it, and never ask them to
  paste it into the chat. moonvers blocks an upload that looks like it carries
  a hardcoded credential (`hardcoded_secret_detected`), and a key that reached
  a repository is a key someone has to go and revoke.
- Set them with `set_env` over the connector (remove one with `delete_env`), through the env API, or in
  **Mission Control → Environment Variables**. `set_env` on a name that is
  already saved replaces its value. A person can also type or replace a value
  themselves: the `env_page` link that `list_env`, `set_env` and `delete_env`
  return opens that screen for this project. For a secret value, such as an
  API key, password or connection string, the person types it on that screen
  through `env_page` rather than in chat. The mechanics, the reserved
  names and the `NEXT_PUBLIC_` warning are in
  `references/building-for-moonbase.md`.
- Ship a `.env.example` with placeholders so the next person — or the next
  agent — can see what the app reads.

## 6. Open the live link yourself before you say it's done

A deploy reporting `done` means files are being served. It does not mean the
app works, and you are the one who can tell the difference, so don't hand that
job to the person who can't.

- **Ask moonvers what's missing instead of guessing.** `list_env` returns the
  keys already set *and* the keys the uploaded code reads but hasn't got.
  Anything in that second list from pile 1 or 2 is a live, broken project.
  A key in the first list with source `engine` is one moonvers sets by
  itself: for a project with a managed database, `DATABASE_URL` and the two
  names that carry its certificate file and server name. Nothing is missing
  there and there is nothing to set. Before a new version, `check_project`
  with the project's `project_id` or `slug` does the same: with a ready
  managed database, those names are in `env_vars_provided_by_moonbase`, not
  in `env_vars_needed`.
- **Open the live address and use the app.** Not the home page — the feature
  that depends on the database or the API. Submit the form, load the list,
  trigger the email, click sign in. Check the data really landed.
- **If something fails, name the dependency and the fix.** "The sign-up form
  can't reach the database yet — the project doesn't declare one in `moonbase.json`" is useful.
  "Something went wrong" is not, and it reads as moonvers's fault when it isn't.
- **Only then tell them it's live**, with the link, and say what you checked.

Deploying a half-configured app is not a faster route to the finish. The person
you're helping gets one first impression of their own work being online; make
it one where it works.
