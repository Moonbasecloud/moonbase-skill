# Error codes

The codes moonvers can return, with what each means and what to do. Symptoms without a code are in `references/troubleshooting.md`.

## Every error moonvers can show at deploy time
<a id="every-error-moonbase-can-show-at-deploy-time"></a>

An `error_code` of null (in deploy_status, last_failed_attempt or a queued deploy's receipt) means moonvers couldn't classify the failure. Follow the guidance and `next_tool` that come with it; never guess a code.

Title = what moonvers shows in the browser. Code = what the API returns (in
`error` before the stream, or in the `error` event's `code`). Retry ✓ =
safe to try again after waiting.

### Your account

| Code | Title | What it means → what to do |
|---|---|---|
| `auth_required` | Sign in required | Not signed in (API: no `Authorization` header). Sign in, or send `Authorization: Bearer mb_live_…`. |
| `email_not_verified` | Verify your email first | The person's email address isn't verified yet, so nothing was deployed. Send the person to the verification screen (the /verify-email page). Its link is in deep_link; an API refusal also carries it as action_url. Then try again. |
| `identity_required` | Finish setting up your account | One step is left before the first deploy. Send the person to the account setup screen (the /missions/upload/identity page). Its link is in deep_link; an API refusal also carries it as action_url. Then ask again. |
| `terms_reconsent_required` | Terms not accepted | The account hasn't accepted Moonvers’ current terms, so nothing was deployed. Send the person to the terms screen (the /reconsent page) to accept them. Its link is in deep_link; an API refusal also carries it as action_url. Then try again. |
| `user_not_found` | Account not found | moonvers couldn't find the account this request belongs to. Ask the person to reconnect Moonvers MCP with their current account (in the assistant's connector settings, or with a new API key or create_upload link), then try again. If the person deleted the account themselves recently, they can reactivate it from the moonvers sign-in page (a one-time link goes to the account's email); otherwise they need to sign up again. |
| `forbidden` | | Signed in as someone the project is shared with as View. Ask the owner or an admin for Edit access. |
| `confirmation_required` (from `invite_member` or `set_member_role`) | Waiting for a confirmation in moonvers | Not an error: nothing was sent or changed yet. A person signed in to moonvers confirms it in the Share window at `confirm_url`; the link expires at `confirm_expires_at`, within 30 minutes of the call. Open that link for them. If it has expired, call the tool again for a new link. See `sharing.md`. |
| `forbidden` (a connector team tool error) | Not allowed for this role | This account's role on the project doesn't allow this change (for example, managing people needs the owner or Can manage access, and the owner's own access can't be changed); the message says which. list_members shows this account's role and the people on the project. |

A payment problem on the account shows as a banner across the signed-in app,
and with the connector `account_usage` and `platform_status` return it as
`payment`: its `state` (`ok`, `payment_failed` or `past_due`), for
`past_due` the `grace_ends_at` when its grace period ends. When the state
isn't `ok`, its `guidance` reads: "There is a payment issue with your existing
subscription." It's their own account only, and it has no card or amount in
it.

### API keys

| Code | Title | What it means → what to do |
|---|---|---|
| `invalid_key` | API key not accepted | Wrong, revoked or no deploy scope. A password reset, a password change or an email change on the account can turn off all its API keys as a precaution. Ask the person to create a new key in **API keys** (https://app.moonvers.com/api-keys), open that link for them, and have them put the key in the CI secret store, not in the chat. |
| `key_expired` | API key expired | Ask the person to create a new key in **API keys** (https://app.moonvers.com/api-keys) and use it. |
| `no_key` | | Status endpoint called without a key. Send `Authorization: Bearer mb_live_…`. |
| `not_found` | | Status endpoint: no project with this address on the key's account. Check the address and the account. |
| `insufficient_scope` | Permission not granted | This connection wasn't granted the permission the tool needs (`required_scope` names it). The person disconnects the Moonvers MCP in their AI tool's connector settings and connects it again, allowing the requested permissions. `get_build_guide` works without any permission. |

### Environment variables (`set_env`, `delete_env`, the API's env endpoint)

| Code | Title | What it means → what to do |
|---|---|---|
| `no_vars` | No variables sent | No variables in the request. Send at least one `KEY: value` pair. |
| `key_invalid_format` | Name isn't valid | A name is missing or isn't a valid variable name (a letter or underscore, then letters, digits or underscores, no surrounding spaces). Fix the name in `key` and send again. |
| `platform_var_managed` | Set by moonvers | moonvers sets this variable itself (a name starting with `MOONBASE_` or `MOONSERVER_`, a name ending in `_LIVE_URL`, or a managed database's `DATABASE_URL`), so it can't be set, replaced or deleted. Leave it out. |
| `value_required` | Value is empty | A value is empty. Send a non-empty value, or delete the variable instead. |
| `value_too_long` | Value too long | A value is longer than 32,000 characters. Shorten it. |
| `value_has_newline` | Value has a line break | A value contains a line break; values use a single line. Send it on one line (for example, base64-encode a multi-line key and decode it in the app). |
| `env_vars_limit` | Variable limit reached | The project already has the most environment variables it can have (the API's answer has `max`). Delete ones it no longer needs, then send again. |
| `key_normalization_collision` | Name already saved | A new name, once moonvers cleans it up, matches a name that's already saved. Nothing was written. Use the saved name exactly to replace its value. |
| `duplicate_env_key` | Name sent twice | Two names in the request are the same name. Nothing was written. Send each name once. |
| `mission_cap_unavailable` | Couldn't check the limit | moonvers couldn't check the variable limit just now. Nothing was written. Try again in a few minutes. |
| `env_write_failed` | Write not confirmed | The write's outcome couldn't be confirmed (listing shows names only, so it can't verify a value). Send the same write again only if nothing else changes these variables; a repeat overwrites any newer value. |

### The upload itself

| Code | Title | What it means → what to do |
|---|---|---|
| `no_file` | No file selected | The upload request had no file in its file field, so nothing was uploaded. Send the ZIP as a multipart/form-data field named file; with an upload link, get a new one from create_upload first. |
| `invalid_body` | Upload didn't come through | Usually a network hiccup. Upload again. |
| `not_zip` | We couldn't turn this into a project | Not a ZIP or a single HTML file. Zip the project with `index.html` or `package.json` at the root. |
| `too_large` | File too large | Over the biggest size moonvers accepts. Leave out `node_modules`, build output, unused assets. |
| `too_large_for_now` | Too large for now | Over the size we can take for now while large-upload support is finished, even if your plan allows more. Make the ZIP smaller and try again. |
| `too_many_files` | Too many files | Too many files to package (browser). Remove `node_modules` and build output. |
| `empty_selection` | Nothing to upload | Shown only in the moonvers web app; tools never receive it. |
| `drop_without_file` | That was a link, not a file | Shown only in the moonvers web app; tools never receive it. |
| `file_read_failed` | Couldn't read that file | Shown only in the moonvers web app; tools never receive it. |
| `zip_unsafe` | Upload rejected for safety | This upload's structure tripped one of Moonvers’ safety checks (an unusual file count, size or path), so it was rejected before any of its files were unpacked. Check that the ZIP holds only your project's files, then upload again. If it holds only the project's files and is still refused, the person can contact moonvers support with the error ID from the failed deploy's result (trace_id, or trkId in an upload link's response; the app shows it as Error ID), or a queued deploy's attempt_id; if no ID is shown, contact moonvers support. |
| `no_html_or_package_json_found` | We couldn't find anything to launch | No `index.html` or `package.json` anywhere. Add one. |
| `no_html_found` | No HTML found | Looks static but has no `.html` file. Include one. |
| `referenced_files_missing` | Some files your pages use weren't uploaded | A page a visitor can reach names styles, scripts, images or fonts that aren't in the upload; `paths` lists them (the message names up to 10). A project of plain files is stopped before going live; a Node app whose code may serve the files another way gets the same words as a warning and goes live. Names are case-sensitive (`Styles.css` is not `styles.css`), and a `../` path that leaves the project counts as missing. Add them and upload again. `check_project` reports the same before a deploy. |
| `conflicting_project_manifests` | Two project manifests that don't match | The upload has both `moonvers.json` and `moonbase.json` at the project's root, and they say different things (for example a different database migrate command), so nothing was deployed. moonvers reads either moonbase.json or moonvers.json; keep only one. Keep one of the two files, or make them the same, then upload again. `check_project` reports the same before a deploy. |
| `static_folder_missing` | A folder your app serves wasn't uploaded | A warning: the start file serves a folder with `express.static` that isn't in the upload or is empty. The app still goes live; add the folder if its pages or files belong in it. |
| `classification_error` | We couldn't read this upload | Something about this upload's structure confused our inspector. The person can contact moonvers support with the error ID from the failed deploy's result (trace_id, or trkId in an upload link's response; the app shows it as Error ID), or a queued deploy's attempt_id; if no ID is shown, contact moonvers support. |
| `go_not_supported` | Go apps can't run on moonvers yet | moonvers doesn't run Go. If the project has a web frontend, build it and upload those files. |
| `python_entrypoint_not_detected` | We couldn't find where your Python app starts | This is a Python project. moonvers runs Python web apps, but couldn't find one here it knows how to start: it looks for a Flask, FastAPI or Django app. Add a top-level `app = Flask(__name__)` or `app = FastAPI()` in a root `app.py`, `main.py` or `server.py`, or a Django `manage.py` and `wsgi.py`, then deploy again. |
| `python_runtime_not_supported` | We couldn't find where your Python app starts | Legacy code with the same meaning as `python_entrypoint_not_detected`; a current upload won't return it. Add a top-level `app = Flask(__name__)` or `app = FastAPI()` in a root `app.py`, `main.py` or `server.py`, or a Django `manage.py` and `wsgi.py`, then deploy again. |
| `framework_unsupported:<framework>` | Framework not supported yet | A recognised framework moonvers can't build yet (a backend language, or a framework not on the supported list). Deploy a static build. |
| `astro_ssr_not_supported` | Astro SSR isn't supported yet | Astro deploys its **static** output in v1. Remove the SSR adapter / set `output: 'static'` so `astro build` produces `dist/`, then re-upload. |
| `sveltekit_adapter_node_required` | SvelteKit needs the Node adapter | moonvers runs SvelteKit with `@sveltejs/adapter-node`. Switch `svelte.config.js` to that adapter and re-upload. |
| `conflicting_project_identifiers` | Conflicting project identifiers | project_id and slug must identify the same accessible project. Send one identifier, or a matching pair. |
| `duplicate_path` | Duplicate file path | Two files resolve to the same path. Send each file path once. |
| `invalid_path` | File path refused | A file path was refused. Paths must be relative, use forward slashes and contain no '..' segment. A tool error names the path and reason; deploy_status may have only the code. Fix the path and send the files again. |
| `conflicting_source_modes` | Conflicting project sources | Provide exactly one source: files, zip_base64, source_url, or file. No source was fetched, prepared or published. |
| `fetch_failed` | Couldn't download the source | moonvers could not download the source from the given URL: it failed or took over 30 seconds, answered with an error or a redirect (moonvers doesn't follow redirects), or was empty. Check that the URL is public and links straight to the ZIP, or attach the file again, then deploy again. |
| `url_not_allowed` | Address not allowed | moonvers doesn't download from that address. Use a public https URL, or upload the files instead. |
| `invalid_input` | Invalid request | A value in the request was missing or invalid (for a deploy, often the source: files, zip_base64, or a source_url, which must be https). A tool error's message names it; a deploy_status result has the code only, so check the source. Fix it and try again. |
| `payload_too_large` | Project too large to send this way | The project is larger than this way of sending it allows. For files or zip_base64 (8 MiB inline limit), use create_upload. A source_url or file download over the size limit per deploy needs a smaller project; account_usage shows the limit. |
| `base_version_stale` | Changes were based on an older version | The changes were made on a version that is no longer live, so nothing was published. The error's live_version is the version live now. Apply the changes on top of it (download_source returns its files), then deploy again with base_version set to live_version, or leave base_version out. |
| `base_archive_missing` | No stored copy to apply changes to | moonvers has no usable stored copy of the live version (it is older than stored copies, its copy could not be read, or nothing is live yet), so only-what-changed can't be applied and nothing was published. Deploy the whole project once (files, zip_base64, upload_files and commit_upload, or create_upload); later deploys can send only what changed. |
| `patch_path_invalid` | A changed or deleted path was refused | A path in changes or deleted was absolute, contained '..', appeared twice, would make a file and a folder share a name, or (in deleted) is not a file in the live version; the message names it. Nothing was published. Paths are relative to the project's stored tree, as download_source returns it. Fix the path and deploy again. |
| `patch_empty` | Nothing to change | The deploy had no changes and no deleted paths, so nothing was published. Send at least one changed file in changes or one path in deleted. redeploy rebuilds the live version as it is. |
| `files_listed_not_sent` | Files in the project weren't sent | all_files listed files that were not in the deploy (not in files, or for changes, neither in changes nor in the live version), so nothing was published; the message and the error's missing list name them. Add those files to files (or changes), keep all_files as the directory listing shows it, and deploy again. |
| `source_digest_mismatch` | Upload didn't match its checksum | The ZIP moonvers received or downloaded for this queued deploy didn't match the expected_sha256 given, so it was not published. Check that expected_sha256 is the SHA-256 of that exact ZIP (for a source_url, that the file hasn't changed), or leave it out when sending files. Then deploy again with a new idempotency_key. |
| `hardcoded_secret_detected` | Possible secret found in your upload | A possible key or credential was found in the files and the upload was stopped. The refusal names up to five places by file, line and kind of key, never the value, and says when a file's name cannot be displayed. A queued deploy and deploy_status give the code only; check_project on the same files names the places. Remove the credential from the uploaded files, use environment variables, and upload again. If the credential is real, rotate it with its provider. This check also matches names beginning with `sk-`: if this is a service name rather than a credential, rename it consistently in the configuration and upload again. If it is only a placeholder, replace the whole value with `your-key-here`. When all matches are in test or fixture files, the refusal suggests leaving them out of the ZIP or source after confirming that the app builds and runs without them. A Firebase web config's `apiKey` (in an object with `authDomain` and `projectId`) is not refused; any other `AIza` Google key is, so move it to an environment variable read by server code. |
| `malware_detected` | Upload blocked — malware detected | Our malware scanner found something harmful in this upload and blocked it before deploying. If the person believes this is a false positive, they can contact moonvers support with the error ID from the failed deploy's result (trace_id, or trkId in an upload link's response; the app shows it as Error ID), or a queued deploy's attempt_id; if no ID is shown, contact moonvers support. |
| `deploy_held_for_review` | Launch held for review | A page has a password field and names another company in its title or a heading, so a person at moonvers reviews it before anything goes live. Nothing was published; the live version, if any, is unchanged. Don't retry, and don't change the files to get past it: the same files stay held. The owner is emailed the outcome; once cleared, deploying the same files again publishes them. If it is the person's own company's sign-in page, contact moonvers support with the error ID. |
| `scanner_unavailable` | Upload paused — scanner temporarily unavailable | Retry ✓ in a few minutes. |
| `scan_incomplete` | Upload paused — scan didn't finish | Retry ✓ in a few minutes. |
| `scan_too_large` | Upload blocked — too large to check for viruses | The upload is too large or complex for the virus check; the same files are refused again. Remove large files, or files packed inside other ZIPs, then upload again. If the project needs them, contact support. |
| `scan_password_protected` | Upload blocked — password-protected file | The upload contains a password-protected or encrypted file, so it can't be checked for viruses; the same files are refused again. Remove the file, or save it without a password or encryption, then upload again. |

### Names and projects

| Code | Title | What it means → what to do |
|---|---|---|
| `invalid_name` | Project name isn't valid | Use 3–32 lowercase letters, numbers and single hyphens, starting with a letter. Names starting with `staging-`, `smoke-` or `pricing-smoke-` are kept for moonvers's own checks; pick another. |
| `name_taken` | Name already taken | Pick another name. To update **your own** project at that address, ship a new version (API: `redeployProjectId`). A name-only `create_project` retried minutes after the call that created your project returns it with `existing: true` instead. |
| `name_recently_used` | Name recently used | Belonged to a recently deleted project and is on hold. Pick another. |
| `mission_slug_unusable` | | This project's address is too short to deploy to now. Contact support to rename it. |
| `mission_slug_unusable` (a connector tool error or `deploy_status` result code) | Project address can't be used | This project's current address is too short for moonvers to publish to anymore, so this version was not published and the live version is unchanged. Nothing in the code needs changing. The person can contact moonvers support to get the project renamed, then deploy again. |
| `mission_paused` | This project is paused | This project is paused, so it can't be published right now. If you paused it, resume it first. Otherwise contact support. |
| `managed_database_restore_in_progress` | This project's database is being restored | Nothing was published. The code is not the cause and needs no change. Deploy again after the restore ends. Retry ✓ |
| `resume_superseded_by_pause` (a connector tool error or the resume endpoint's 409) | Project stays paused | This project was paused while it was being resumed, so it stays paused. Resume it again if you want it online. Ask the user before calling resume_project again; don't retry on your own. |
| `project_not_found` | Project not found | The project you're updating isn't found or isn't yours. Pick the right project (API: look up the id with the status endpoint). |
| `upload_token_slug_mismatch` | | Internal upload token used for another project. API users: use the API key. |
| `upload_token_slug_mismatch` (an upload link's response) | Upload link is for another project | This upload link belongs to a different project. Get a new link from create_upload for this project. |
| `not_found` (a connector tool error or `deploy_status` result code) | Not found | The project, version, domain, deploy attempt or person asked for doesn't exist or isn't this account's; a tool error's message says which. list_projects shows this account's projects, and list_versions a project's versions. |
| `no_database` | No database to export | `export_database`: this project has no managed database to export. |
| `no_import` | No database import started | `import_status` was called without an `import_id`, and this account has no database import for this project. `import_database` starts one. |
| `local_access_unavailable` | Local database access not turned on | Connecting to this project's database from a computer is not turned on for this account. Nothing is wrong with the project. |

### Plan limits

| Code | Title | What it means → what to do |
|---|---|---|
| `plan_limit_exceeded` (`reason`: `max_deploy_size`) | Deploy size limit reached | Over the plan's per-upload size. Each upload can be up to your plan's per-deploy size. Make the ZIP smaller and check your plan's current per-deploy size. |
| `plan_limit_exceeded` (`reason`: `max_sites`) | Project limit reached | The account limit was reached. account_usage reports current usage and limits. |
| `plan_limit_exceeded` (`reason`: `max_storage`) | Storage limit reached | The account limit was reached. account_usage reports current usage and limits. |
| `plan_limit_exceeded` (a connector tool error or `deploy_status` result code) | Plan limit reached | The deployment exceeded an account limit. account_usage reports current usage and limits. For an upload, its reason field names the limit; a tool error's message names it too. |
| `plan_limit_reached` | Plan limit reached | A plan limit stopped this action; the message says which one (number of projects, deploy size, storage, or a feature the plan doesn't include) and, where known, the usage against the limit. `account_usage` shows current usage and limits (`next_tool`). The structured fields `limit_reached`, `what_happened`, `your_plan` and `next_step` carry the same facts. You cannot buy or change a plan from chat; the person does that in moonvers. |
| `weight_overage` | Storage limit reached | The account limit was reached. account_usage reports current usage and limits. |
| `upgrade_required` | Not included in the current plan | This feature is not included in your current plan. |

`plan_limit_reached` is the connector's code for the same limits as the `plan_limit_exceeded` rows above.

Show the exact limit from the **structured fields** (`reason`, and
`limit`/`current`/`max` where present), not by quoting the raw `message` (see
`api-and-ci.md`, "Build logs and build failures").

### Timing and approvals

| Code | Title | What it means → what to do |
|---|---|---|
| `deploy_in_progress` | A deploy is already running | One build per project at a time. Retry ✓ after `retry_after_sec` seconds. |
| `superseded_by_newer_version` (a `deploy_status` result code) | Replaced by a newer version | Not an error. A newer deploy or upload of the same project replaced this one; deploy_status with the newer queued deploy's attempt_id, or the project's slug, shows its progress. |
| `source_unavailable` (a `deploy_status` result code) | Stored upload could not be read | moonvers could not read back the stored upload after maintenance, so this version was not published. The current live version is unchanged. Upload this version again. |
| `expired_during_maintenance` (a `deploy_status` result code) | Waited past its maintenance deadline | This version was still waiting at its expires_at and was not published. The live version is unchanged. Deploy again: for a queued deploy, with a new idempotency_key; for an upload link, with a new link from create_upload. |
| `auth_required` (a `deploy_status` result code) | Deploy's access was not accepted | This deploy's access was missing or not accepted: the upload token was absent, mistyped, already used or expired, or the connection's access had expired or was revoked. It was not published, and the live version is unchanged. Deploy again (for a queued deploy, with a new idempotency_key); with a create_upload link, get a new one from create_upload if the token was already used or expired, and send its x-upload-token header exactly as given; if moonvers asks for approval, reconnect it in the assistant's connector settings. |
| `async_deploy_unavailable` (a `deploy_status` result code) | Queued deploy couldn't run | moonvers couldn't run this queued deploy safely just now, so it was not published. The live version is unchanged. Deploy again shortly: for a queued deploy, with a new idempotency_key, or start a regular deploy (without wait:false or idempotency_key); for an upload link, with a new link from create_upload. |
| `deploy_history_pending` (a `deploy_status` result code) | Published, still being recorded | This version was published, but moonvers is still recording it in the project's history, and a new deploy of this project is refused, or waits in the queue until that finishes or the queued deploy expires. Check deploy_status with the attempt_id; it is not necessary to deploy again. If it then reports the history entry missing, contact moonvers support with the attempt ID. |
| `deploy_interrupted_before_dispatch` (a `deploy_status` result code) | Deploy stopped before publishing | This deploy was interrupted before publishing began and was not published. The live version is unchanged. Deploy again: for a queued deploy, with a new idempotency_key; for an upload link, with a new link from create_upload. |
| `project_not_found` (a `deploy_status` result code) | Project not available | The project this version was for was deleted, archived or renamed, or is not this account's, so it was not published. list_projects shows the projects this account can deploy to. |
| `deploy_failed` | Deploy failed | This deploy did not finish normally, and the new version may or may not be live. Check deploy_status before deploying again (with the attempt ID if the deploy returned one); deploy_logs for the project lists recent failed attempts. |
| `queue_expired` | Queued deploy never started | This deploy waited in the queue for 15 minutes without starting and was not published. The live version is unchanged. Deploy again with a new idempotency_key; if it keeps happening, check platform_status. |
| `deploy_queue_full` | Too many deploys waiting | This account, or moonvers as a whole, already has as many deploys waiting as moonvers holds at once. Wait a few minutes, then try again; deploy_status for a project shows its waiting deploy. |
| `large_upload_busy` (a `deploy_status` result code of a queued deploy) | Large upload didn't start | moonvers runs uploads over 100 MB one at a time, and this one did not start. Nothing was deployed, and the live version is unchanged. Nothing in the code needs changing. Check deploy_status, then deploy again in a few minutes with a new idempotency_key; for an upload link, with a new link from create_upload if this one was used up. |
| `mission_downgrade_locked` | Action unavailable under the current plan entitlement | This action is unavailable because this project is restricted under the account's current plan entitlement. account_usage reports current account usage and limits. (`downgrade_state` reports the project's restriction state when available.) Retrying the same action without a change to the account entitlement or project state will not clear this restriction. This error does not identify a problem in the project's code. |
| `deploy_reconciliation_pending` | moonvers is still verifying an earlier deploy | moonvers is verifying an earlier deploy attempt of this project, and says its attempt ID. Wait for it to finish before trying again, or contact support with that attempt ID (and the `trace_id`, where one is returned). |
| `redeploy_outcome_unknown` | Redeploy result not confirmed | The `redeploy` call answered, but moonvers could not confirm its outcome. Check `deploy_status` before trying again. |
| `retry_cooldown` | Domain check on cooldown | `verify_domain`: this domain failed its certificate setup less than a minute ago. Nothing was checked or changed. Call `verify_domain` again after `retry_after_sec` seconds (`retry_after` is the older name of the same field, kept for now); the domain's state is also on the Domains page in moonvers (`dashboard_url`). |
| `archive_not_found` | Stored copy missing | `download_source`: the stored archive of this version is missing or empty, so no source was returned. The person can look at the project in the moonvers dashboard. |
| `archive_parity_pending` | Version has no stored copy | No source was saved for this version (it was created before moonvers stored archives, or recorded without its source), so there is no stored copy to download (`download_source`), rebuild (`redeploy`) or roll back to (`rollback`). Upload the project again as a new deploy to get a version that has one. |
| `source_too_large` | Source exceeds safe download limits | No source was returned. The owner can download the full source while signed in to moonvers from versions_page. |
| `source_unreadable` | Source couldn't be read here | `download_source` couldn't read this version's archive here, so it returned nothing. The person downloads the full source from the project's page in the moonvers dashboard. |
| `not_available` (from `launch_check`) | Launch check not turned on | The Launch check is not turned on for this project. moonvers turns it on project by project, so nothing is wrong with the project, and waiting or deploying again doesn't change it. The project's live state is in `deploy_status`, and the live address can be opened and read directly. |
| `checked_recently` | Address checked too often just now | This address was checked too often in the last few minutes (the limit counts checks from all accounts, so it can be reached without this person's own checks). `retry_after_sec` says how long to wait. Try again after that; don't loop. |
| `upload_check_busy` | Couldn't check this upload just now | moonvers is busy and couldn't check this upload just now. Nothing was published. Try again in a minute. |
| `rate_limited` | Too many requests in a row | moonvers limits how often the same request can be made in a short time, and this one went over that limit. Nothing was published or changed. Wait the time the message gives (a few minutes if it gives none), then try again. Don't loop. Over the HTTP API, when moonvers knows the wait, the Retry-After header gives it in seconds; a deploy or redeploy refusal also sends it as `retry_after_sec`. Without it, wait a few minutes before trying again. Over the connector, the error carries `retry_after_sec` when the limit gives a wait. For a deploy: with an upload link, `upload_link` says what happened to it: `kept` means the same command works after the wait (while the link's 10 minutes last); `spent` means get a new link from create_upload. Over the connector, `create_upload` states the budget up front in `launch_budget`: `launches_remaining`, `next_launch_frees_at` and how many failed builds or failed starts still give their launch back (`failed_deploy_refunds_remaining`). A deploy that fails in the project's own build or start (`container_exited_on_start`, for example) gives its launch back, within that small budget. |
| `upload_link_used` (an upload link's response) | This upload link was already used | An upload link works for one upload, and this one has already been used. Nothing was uploaded by this request. Get a new link with create_upload, then send the upload with the new link. Signing in does not help. |
| `upload_link_expired` (an upload link's response) | This upload link has expired | An upload link is valid for 10 minutes, and this one is older. Nothing was uploaded. Get a new link with create_upload, then send the upload with the new link. |
| `upload_link_invalid` (an upload link's response) | This upload link isn't valid | moonvers doesn't know this upload link. Nothing was uploaded. Send the command exactly as create_upload returned it, or get a new link with create_upload. |
| `upload_stopped_account_changed` (an upload link's response, or a queued upload's result) | This upload was stopped | Sign-in on this account changed after the upload started (for example a new password, two-step setting, or sign-out everywhere), so nothing was published. Get a new link with create_upload and upload again. |
| `container_exited_on_start` | Your app stopped while it was starting | The app built, but its process exited before it answered a request. Read `start_log_tail` on the failure, fix the line it names, then deploy again. See "When the app exits while starting" in `references/troubleshooting.md`. |
| `consent_required` | This deploy needs your OK in moonvers | moonvers suggested changes to this project that need the person's approval before it can deploy. Give the person the consent_url from this result; they deploy this project once from the browser and review the changes. After that, deploys from tools work again. |
| `consent_invalid_json` | Something went wrong with your confirmation | The confirmation for the suggested fixes was not in the expected format, so nothing changed. Send the upload again with the consent field fixed; with an upload link, get a new one from create_upload first. Leaving consent out applies Moonvers’ suggested fixes, so leave it out only if the person agrees. |

### Password at deploy time

A visitor password can be given only with a new project's first launch: the
`password` form field, or `password` / `generate_password` on create_project
and create_upload. A new version can't carry one. A project with no password
gets it from set_password; change a saved password with set_password and
`replace: true`, after the person confirms. Replacement keeps protection on or off
as it was. `password_changed: true` confirms the change without reporting the
current protection state. Mission Control → **Password protection** also changes it
(`mission-control.md`).

| Code | Title | What it means → what to do |
|---|---|---|
| `password_protection_coming_soon` | Set the password in Mission Control | A visitor password can be given only with a project's first launch, not with a new version. Deploy the new version without a password, then use set_password if the project has no password yet. To change a saved password, ask the person to confirm and call set_password with replace: true; this keeps protection on or off as it was. |
| `password_protection_disabled` | Password protection is switched off right now | moonvers has switched off new password protection for the moment, so a launch with a password, a create_upload with a password and set_password without replace: true are refused, and nothing was published or changed. Existing passwords keep working and can still be changed or removed. Try again later; launch without a password only if the person agrees the project need not be protected from its first version. |
| `password_protection_unavailable` | We couldn't protect the project | The password couldn't be turned on before launch, so nothing was published. If moonvers couldn't confirm the password is off the address again, the address stays reserved to your account as a failed project until it is checked. Tell the person the version isn't live and the password isn't on. Deploy again in a minute. If the address now shows as a failed project in your account, it keeps its password: ship a new version to that project (deploy with its slug; API: redeployProjectId), without a password, and it goes live protected. A new launch with the same name is refused as name_taken. Otherwise, if the person agrees the first version may be public for a moment, deploy without a password, then use set_password. If it keeps failing, they can contact moonvers support with the error ID from this result (trace_id; the app shows it as Error ID). |
| `invalid_password` | Password isn't valid | A visitor password is at least Moonvers’ minimum length (4 characters today) and at most 128 characters, after spaces at the ends are removed, and create_upload also needs it on one line. A create_upload link made with a password gives this code too when the request sends no valid password. Choose a password in that range, or launch without one if the person agrees; for a link made with a password, send the same password, or get a new link without one from create_upload. |

### Guide and lookup tools

| Code | Title | What it means → what to do |
|---|---|---|
| `unknown_tool` | Tool name not recognised | The tool name in the call isn't one the connector has. |
| `unknown_code` | Error code not in the catalogue | `explain_error` was given a code that isn't in Moonvers’ deploy-error catalogue. Call `explain_error` with no code to list every code. |
| `unknown_section` | Guide section not found | `get_build_guide` was asked for a section that doesn't exist. The message lists every valid section id; call again with one of them. |
| `guide_unavailable` | Build guide unavailable | `get_build_guide` couldn't load the moonvers build guide just now. The same guide is also at https://app.moonvers.com/api/skill. |

### Project files

| Code | Title | What to do |
|---|---|---|
| `files_network_unavailable` | Files network unavailable | Follow the recovery action in the response. For an older network, contact moonvers support with the project name. If it says the undo is unconfirmed, wait a minute, then turn Files off (`set_files` with `action: disable`). Otherwise retry once in a few minutes. Contact support if the connection still fails. |

### Public paths

| Code | Title | What it means → what to do |
|---|---|---|
| `public_paths_unavailable` | Public paths unavailable | `list_public_paths` or `replace_public_paths` was called while public paths are unavailable. Nothing was read or changed. |
| `public_paths_owner_approval_required` | The owner must approve new public paths | `replace_public_paths` can only remove rules, not add them: new public endpoints are reviewed and saved by the owner in Mission Control, under Password protection. Nothing was changed. Give the person the `review_url`. |

### moonvers's side
<a id="moonbases-side"></a>

| Code | Title | What it means → what to do |
|---|---|---|
| `internal` | Something went wrong | Something went wrong on the moonvers side, and this version is not live. Try again; if it keeps happening, the person can contact moonvers support with the error ID from the failed deploy's result (trace_id, or trkId in an upload link's response; the app shows it as Error ID), or a queued deploy's attempt_id; if no ID is shown, contact moonvers support. |
| `status_unavailable` | moonvers's status can't be read | `platform_status` couldn't read moonvers's status just now, so it is unknown: don't assume the problem is on either side. Read the actual error (its catalogue entry, `deploy_status`, `deploy_logs`) and go by it. moonvers's status page is at `/status`. |
| `migration_disk_low` | We couldn't run your database migration | Moonvers’ build server didn't have enough free disk space to run the migration, so it didn't start and made no changes to the database's tables or data. This is on the moonvers side, not the migration. Deploy again in a few minutes; if it keeps happening, the person can contact moonvers support with the error ID from the failed deploy's result (trace_id; the app shows it as Error ID), or a queued deploy's attempt_id; if no ID is shown, contact moonvers support. |
| `docker_build_limits_unavailable` | We couldn't start your build | moonvers couldn't confirm the safety limits on its build machine, so the build didn't start and nothing was deployed; a version that was already live is still live. This is on the moonvers side. Deploy again in a few minutes; if it keeps happening, the person can contact moonvers support with the error ID from the failed deploy's result (trace_id; the app shows it as Error ID), or a queued deploy's attempt_id; if no ID is shown, contact moonvers support. |
| `deployment_maintenance` (a connector tool error, a `deploy_status` result code, or HTTP 503 from a deploy) | Deploys paused for maintenance | moonvers is in a maintenance window and new deploys are paused; this one was not published, and the live version keeps serving. Try again in a few minutes. |
| `waiting_for_maintenance` (a `deploy` result phase, status `in_progress`) | | Not an error. moonvers is in a maintenance window and accepted this version instead of refusing it; it starts publishing it automatically when maintenance ends, and the current live version keeps serving until then. Tell the person it is waiting. Poll `deploy_status` with this queued deploy's `attempt_id` about once a minute; do not start duplicate deploys. A newer deploy of the same project replaces the waiting one. Past `expires_at` it is not published (`expired_during_maintenance`): deploy again. Only new versions of an existing project wait this way: a `deploy` with `files` or `zip_base64`, and, where moonvers has it switched on, a ZIP sent to a `create_upload` link or the app's upload screen (the upload answers HTTP 202 with this receipt). Other sources and new projects still get `deployment_maintenance`. |
| `service_draining` | | moonvers is restarting. Retry ✓ under the same bounded policy (wait the server's delay first). |
| `service_draining` (a connector tool error or `deploy_status` result code) | Service restarting | moonvers is restarting this service and isn't accepting new deploys for a moment. Deploy again in a minute. |
| `http_<status>` | Request failed (HTTP <status>) | The request failed with HTTP <status> and nothing was published. After a 408, 425, 429 or 5xx, deploy again; after any other status, change the request first. If it repeats, check platform_status. |

moonvers may also publish a service notice to its customers, such as planned
maintenance or a known incident. It shows as a banner across the signed-in
app until the time moonvers set, and with the connector `platform_status`
returns it as `service_notice` (its `message` and `expires_at`). When there is
one, tell the person what it says, as moonvers's words. Its `expires_at` is
when the notice comes down, not a promise of when any work ends. The notice
alone does not stop deploys; a refusal still says why in its own code.
During a maintenance window, call `platform_status` to read the notice.
While deploys are paused, do not start duplicate deploys or change database settings; deploy once again when the window ends.

| Code | Meaning |
|---|---|
| `source_download_invalid` | The source download link could not be prepared, or it is invalid, already used or expired. Call download_source again for a new link. If it keeps happening, reconnect MoonBase. |
| `source_download_unavailable` | The source download could not be completed. Call download_source for a new credential. |

source_download_invalid: The source download link could not be prepared, or it is invalid, already used or expired. Call download_source again for a new link. If it keeps happening, reconnect MoonBase. source_download_unavailable: the download could not be completed. Call download_source with the same project and version and delivery: download for a new credential; do not replay the earlier one automatically.
