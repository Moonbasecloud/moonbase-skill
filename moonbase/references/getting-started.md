# Getting started: sign up and put the first project online

Walk the user through these one step at a time. Wait for them after each
part. moonvers is rolling out a new design, so a button may look slightly
different on their screen; the names below are the ones moonvers uses.

## Part 1. Create an account

If they don't have a moonvers account, start here. Give them
**https://app.moonvers.com/register** and ask them to tell you when their
account is ready. Wait for that confirmation before bringing up the connector.

1. Open **https://app.moonvers.com/register**.
   *You'll see "Create your account".*
2. Choose **Continue with Google** if it appears and you want to use Google.
   To use email, enter your **First name**, **Last name**, **Email** and
   **Password**. Choose **Create account**.
3. If moonvers asks you to check your email, follow Part 2.

Already have an account? Open **https://app.moonvers.com/login** if you need
to sign in. Choose **Forgot password?** (on the new design: the password field's **Password options** menu → **Reset password**) if you need a new password. The person
always enters their own password and verification codes.

## Part 2. Verify your email

1. Open the email from moonvers. (Not there? Check spam, wait a minute.)
2. Click the link inside. You can open it on any device; on another device or browser, click **Continue** on the page that opens.
   The page you left open moves on by itself once that is done.
3. Didn't get it? On the "Verify your email" page click **Resend verification
   email** (on the older design, **resend**). Typed the wrong address? Click
   **Change email** (on the older design, **Wrong email? Sign out**).

Verify the email before taking the app online.

## Part 3. Choose how to take the app online

1. If their AI tool supports a connector, start with the **Moonvers MCP**. Open **https://moonvers.com/connect/** and
   choose the guide for that tool. If it asks for an address, use
   **https://mcp.moonvers.com**. Sign in and review what the connector
   can do. Once it is connected, ask "Take my app online with moonvers."
   - A desktop coding app: add moonbase **inside that app** (its own MCP or
     connector settings, or its add button on https://moonvers.com/connect/),
     not on the vendor's web dashboard. In moonvers's test on 25 November 2026,
     one such app added on the dashboard showed Connected with 0 tools in the
     desktop app, and its web agents asked for a paid plan.
   - moonvers's sign-in screen shows an **Unverified** notice for an app that
     returns to `localhost` on the person's own computer. That is expected
     there when the person started the connection themselves.
   - If a browser asks whether to open a desktop app after you choose **Connect**, choosing
     to open it finishes the connection.
2. API keys are for developers' own automation, such as CI or a script.
   See `api-and-ci.md`. The key is kept in a secret manager or environment
   variable and is never pasted into a chat.
3. If they want to upload the app themselves, or their AI tool can only chat,
   continue to Part 4.

## Part 4. Upload your first project

If moonvers shows **"One more step before uploading"**, finish the account
steps it asks for. If it asks for a phone number, enter it, choose
**Send code** and use **Verify phone** with the code from the text message.

What can you upload? Any of these:
- a **ZIP file** of your project (most common),
- a **folder** from your computer (moonvers zips it for you),
- **files**, even **one single HTML file** (moonvers uses it as the
  homepage, renaming it to `index.html`).

Steps:

1. Click **New project** (top of the page).
   *A window opens that says "Drop your project files" (or "Pick a ZIP
   file").*
2. Drag your ZIP, folder or files into that box. Or click **Choose files** /
   **Choose a folder** to pick them.
   *You'll see your file listed, or "Preparing your files…" for a folder.*
3. Look at **Project name** and **Project address**. moonvers suggests a name;
   keep it or type your own. The address becomes your link:
   `https://<address>.moonbase.host`.
   - Address rules: 3 to 32 characters, lowercase letters, numbers and single
     hyphens, starting with a letter. Addresses starting with `staging-`,
     `smoke-` or `pricing-smoke-` are kept for moonvers's own checks.
   - *You'll see "This address is available"* when it's free. If it's taken,
     try another (or click the button that makes a random name).
4. Click the launch button (**Launch my project**).
   *A console shows each step: reserving the address, uploading, the
   security certificate, and a health check. For apps moonvers builds you
   also see unpacking, building and starting.*
5. Wait. A static project is usually live in seconds; an app moonvers builds
   is usually live in a minute or two (a big one can take longer).
6. *You'll see "Your project is live" (or "<name> is online").* Click
   **Open project** to see it, or Open **Mission Control** to manage it.

That link works for anyone, right now. Tell the user to share it. This
`<address>.moonbase.host` link is automatic — the project is live on it with
HTTPS the moment it deploys. A custom domain is an optional, later step
(`custom-domains.md`), set up only after the project already exists.

### If moonvers asks a question during the launch
<a id="if-moonbase-asks-a-question-during-the-launch"></a>

Sometimes moonvers finds something it wants to fix that needs the user's OK
(like the Node version or the start command), or the app needs settings
(environment variables). A window explains each one in plain words.
- Fixes: approving is normal and safe for most AI-built apps.
- Environment variables: type the values, or drag the project's `.env` file
  into that window to fill them in. Secret values are write-only (never shown
  again).

### If it fails

The console shows the first problem and an **Error ID** (`TRK-…`). Click
**Copy Error ID** and keep it. Then open `troubleshooting.md`. This is a first
deploy, so nothing is live yet — fixing the error and uploading again is all
that's needed; you're not taking anything down. (Once a project has a working
version, a later failed deploy never replaces it — the live version keeps
serving.)

## What the user has now

- A **project** with its own page, **Mission Control**: status, versions
  (**Versions**), traffic, environment variables and domains.
- A list of all projects under **Projects**, and an overview on the
  **Dashboard**.
- Next ideas, only if they fit: a custom domain (`custom-domains.md`), a new
  version (`versions-and-rollback.md`), letting their AI deploy for them
  (`deploy-for-the-user.md`).

## The project limit

If **New project** is disabled or says "Project limit reached": The account's project limit has been reached. account_usage reports the current limit and usage. A **new version** of an existing project still ships.
