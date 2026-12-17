# Release Notes

## Release 1.6.0

December 17, 2026

### Known issues

* On Portainer 2.44, stacks created through the API don't check Git for changes on their own. An Edit-tab change saved by someone other than the app's owner waits until the owner saves a change.
* Reinstalling Portainer-Run removes its saved Git targets.
* Portainer-Run accepts some app names that Kubernetes later rejects, such as names starting with a hyphen or longer than 63 characters.
* Runtime updates shows "Node.js 24" for Node apps deployed before 1.6.0 that still run Node 22. The Image column shows the version the app really runs.

### Before you upgrade

* **Some older apps can no longer be edited or removed from Portainer-Run.** This only affects apps deployed without a Portainer stack. If such an app was deployed before Portainer-Run 1.5.0 and stored under the environment's numeric id folder (`<prefix>/<id>/...`) rather than its name folder, Portainer-Run now refuses to edit or remove it. It shows the same "environment was renamed" message you get after renaming an environment. The app keeps running. To manage it again, redeploy it from Portainer-Run, or edit or remove its files in Git directly.
* **The same applies to apps without a stack after a path prefix change.** If you change a Git target's path prefix, apps without a stack that were deployed under the old prefix can no longer be read, edited or removed from Git through Portainer-Run.
* **Apps with a Portainer stack now follow the same rule.** After an environment is renamed or a Git target's path prefix changes, Portainer-Run shows the "environment was renamed" message for stack-backed apps too, instead of editing them in place. The apps keep running; redeploy them from Portainer-Run to manage them again.
* **Environments whose names reduce to the same folder share it.** Portainer-Run names each environment's app folder after its name, lower-cased with punctuation and spaces turned into `-`, so `Prod`, `prod!` and `PROD` all use `prod`. A name with no ASCII letters or digits (such as `本番`) gets no folder, so its apps sit directly under the path prefix. Give environments that share a Git target names that stay distinct, or give them separate Git targets or path prefixes.
* **The MCP server's tools changed, and agents set up against 1.5 need updating.** Portainer-Run 1.5.0 had nine tools and 1.6.0 has eight. `list_environments`, `list_namespaces`, `list_git_targets`, `list_ingress_classes` and `request_upload_session` are gone: `get_deploy_options` gives an agent what a deploy needs, and `create_artifact` replaces the upload session. `get_app_status` is now `get_app`. `deploy_app` no longer takes files or an upload: it takes an artifact from `create_artifact` once `check_artifact` passes it. `list_apps`, `update_app`, `create_artifact` and `check_artifact` are new, and `redeploy_app` is unchanged. After upgrading, start a new chat so the assistant reads the tool list again, and update any saved prompt or project instruction that names an old tool.
* **Users with edit but not delete rights can no longer set a lifetime or shorten one.** They can still lengthen one.
* **Portainer-Run refuses to delete a stack that doesn't deploy the app being deleted.** Stacks Portainer-Run didn't create for that app are left alone; remove them in Portainer.
* **Reload Portainer-Run pages that were open during the upgrade.** A page loaded before the upgrade can't delete an app until it's reloaded.
* **Code scan needs an AI provider key** and is off until an administrator turns it on in Settings. What it doesn't cover is listed in the code scan spec's Known gaps.

### New in this release

#### New features

* **Ask your assistant which apps you have.** The MCP server has a new list\_apps tool, so an AI assistant connected to Portainer-Run can answer "what apps do I have running?". It lists each app you can see, with its status, web address and when it was last deployed, and can be narrowed to one environment or namespace. It only shows apps your Portainer access already lets you see.
* **See which build is running.** The sidebar footer shows the Portainer-Run version (for example `Portainer-Run v1.6.0`), and administrators can read the version and commit from `/addon-api/version`.
* **App lifetimes.** An app can be given a lifetime of 1 day, 1 week, 1 month or Never when it's deployed, from the Deploy page or an AI assistant. When it runs out, the app is stopped and can still be brought back. After a grace period it's deleted. The stop and the delete happen the next time someone allowed to change or delete the app has Portainer-Run open, so an expired app nobody opens keeps running until then. Under Settings > App lifetimes, administrators set a default and a maximum lifetime, with their own values for any environment that needs them, and the grace period (30 days to start with).
* **Code scan (proof of concept, off by default).** Before Portainer-Run commits uploaded code, it can ask the AI model the Assistant uses to look for hardcoded secrets, backdoors and calls home, and shows the findings on the Files step or the Edit screen. "Copy for your AI agent" copies them as a fix request. An administrator turns it on under Settings > Code scanning, in Warn or Block mode, and can add the organization's own checks in plain words. Portainer-Run records every scan, override and stopped commit in an audit log that administrators can read from the API. Each scan is a paid call to your AI provider.
* **Portainer-Run in your language.** Portainer-Run follows the browser's language, and the account menu has a Language picker. Portainer-Run ships English, Spanish and Simplified Chinese, and anything a translation lacks shows in English.
* **Administrators set what each app size gets.** Settings > App sizes sets the CPU and memory behind each size. Values that would break a deploy are refused before they're saved.
* **App network sandbox.** One switch under Settings > App network puts every Portainer-Run app in a network sandbox. Apps can then reach only cluster DNS, their own namespace, and the domains and IP ranges an administrator allows, through an egress proxy. Cloud metadata addresses are never reachable. A new installation's allow list holds the package registries and common Git hosts that builds need. It's off by default and limits outbound traffic only.

#### Improved

* **Failed dependency installs are now visible.** When an app's dependency install or file download fails, the app shows "Installing dependencies failed" or "Downloading your app files failed" with the restart count, instead of "PodInitializing". An info icon next to the reason shows the key error line (for example the npm error code and message). Apps that can't start on their own read "Not running" rather than "Starting up", and the Deploy page stops waiting and shows the failure.
* **Setup step logs in the Logs tab.** The Logs tab lists the setup steps (such as `vibe-install (setup)`) after the app container, and opens on the failing step while setup hasn't finished, instead of showing "Stream ended: HTTP 400".
* **A crash stays in the part of the page that failed.** If a Deploy step or an app tab fails to draw, only that part shows an error with "Try again", and the rest of the page keeps working.
* **Lighter status polling.** Portainer-Run reads a failed setup step's log once and reuses it for a few minutes, and reads only a few new logs per refresh, so a namespace with many failing apps doesn't flood Portainer with log requests. Apps over the limit show their reason right away and the error detail on a later refresh.

#### Security

* **App files always go under the Git target's own path prefix.** A deploy could previously name its own path prefix and write files into another team's app folder on a shared Git target. Portainer-Run now always uses the prefix configured on the Git target.
* **Stricter folder check for apps without a Portainer stack.** Editing or removing such an app now requires its manifest to sit exactly in the folder Portainer-Run deploys to for that environment, so a hand-crafted request can't reach another environment's or another app's files.
* **Stack-backed apps get the same folder check.** Editing or removing an app through its Portainer stack now also requires the stack's manifest to sit in the folder Portainer-Run deploys to for that environment, and the stack's Git source to match the Git target.
* **Only people who can delete an app can give it a lifetime or bring its expiry closer.** Lengthening a lifetime still only needs edit rights.
* **Deleting an app only removes the Portainer stack that deploys that app.**
* **Turning on Skip TLS verification for a Git target needs its token entered again.**
* **Base image on Node 26.15.0 and Alpine 3.25.** The image moves to `node:26.15.0-alpine3.25`, which clears four high-severity Node.js CVEs (CVE-2026-143941, CVE-2026-143942, CVE-2026-143943 and CVE-2026-143948), along with the musl (CVE-2026-107891) and busybox (CVE-2026-140044) fixes.

#### Bug Fixes

* Apps now get a `PORT` variable that matches their Service port, and Portainer-Run waits for the app to answer on it before calling it ready. An app that doesn't listen shows "isn't listening on port N" instead of looking healthy while being unreachable.
* Node apps whose prebuilt binaries need a newer glibc (such as `sqlite3` 6) no longer crash on start: Node apps now run on `node:24-trixie`. Prebuilt binaries are unpacked properly, and a failed install retries from clean.
* Node apps without a start script no longer crash-loop with `Missing script: "start"`. Portainer-Run now finds the entry point from package.json's `main` or common file names, including in `src/`, and refuses the deploy with a clear message when it can't find one.
* Adding environment variables on the Deploy page works when Portainer is served over plain HTTP.
* Saving an edit to a Git target without retyping its token now keeps the stored token, as long as the server is the same.
* The Delete and Restart confirmations name the app's project space, instead of "shell", and long app names stay readable.
* Assistant answers on newer OpenAI models no longer fail: Portainer-Run sends max\_completion\_tokens.
* MCP `deploy_app` and `update_app` answers now include the code scan summary.
* The MCP server now reports the real Portainer-Run version to AI clients, instead of always `1.0.0`.
* The app detail header no longer shows rounded top corners when it sticks under the navigation bar while scrolling.

## Release 1.5.0

November 6, 2026

### Known Issues <a href="#id-1e9b55d1-128e-49da-85f3-e7a9ae7c0948" id="id-1e9b55d1-128e-49da-85f3-e7a9ae7c0948"></a>

* On Portainer 2.44, stacks created through the API don't check Git for changes on their own. An Edit-tab change saved by someone other than the app's owner waits until the owner saves a change.
* Reinstalling Run removes its saved Git targets.
* Run accepts some app names that Kubernetes later rejects, such as names starting with a hyphen or longer than 63 characters.

### Before you upgrade <a href="#id-6c1f4ffb-ce0a-4793-9eaf-c47ce7882581" id="id-6c1f4ffb-ce0a-4793-9eaf-c47ce7882581"></a>

**Self-signed Git servers need Skip TLS verification ticked.**\
Apps now clone their source with the Git target's own TLS setting. Before, certificate checks were always skipped. If a Git target points at a server with a self-signed or private-CA certificate, open it under [Git targets](user/admin/git-targets.md) and tick **Skip TLS verification** before you deploy or update apps with it.

**Operator roles can no longer deploy or edit apps.**\
Run now checks, with your own [Portainer access](architecture/roles.md), that you can work in the target project space before every deploy, edit, delete and settings read. Users with the Operator or Namespace Operator role can now only restart and scale apps; they can't deploy or edit them. Give each user who deploys apps the Standard user role on their own project space.

**MCP deploys need a Gateway URL.**\
`deploy_app` sends source files through the file gateway, so set **Gateway URL** in Run's [settings](user/admin/settings.md) before agents deploy. Without it, `deploy_app` returns a clear error asking for it.

**Runtime images are pulled on every pod start.**\
New and redeployed apps pull their runtime image (`node:22`, `php:8.4-apache` and so on) each time a pod starts, so runtime security updates reach them. On an air-gapped cluster, make sure the runtime images are available from a registry mirror the cluster can reach, or new pods fail with `ImagePullBackOff`.

**Environment variable values move out of Git.**\
Every value now lives in a Kubernetes Secret named `<app>-app-secrets`, and the committed manifest holds none. An app deployed by an earlier version moves its values the first time you save its settings. Values committed by earlier versions stay in your repository's history, so rotate any secrets that were stored that way.

**A changed encryption key keeps unreadable Git targets aside.**\
When you continue with a new encryption key, Git targets that the new key can't decrypt are copied into a `connections_orphaned` table before they're removed. To get them back, [restore the key that encrypted them and copy the rows back](user/admin/git-targets.md#recovering-targets-after-a-key-change).

### New in this release

#### New features <a href="#fcef0c09-97db-402f-8e2f-bd9a8c7d080b" id="fcef0c09-97db-402f-8e2f-bd9a8c7d080b"></a>

* **App sizes.** Deploy an app at Small, Medium (twice Small) or Large (four times Small), and change its size later on the Edit tab. Sizes above Small need a short reason, which is recorded with the app.
* **Redeploy and Runtime updates.** A Redeploy action restarts an app on the latest release of its runtime image. Administrators get a Runtime updates page listing every app by runtime, from which they can redeploy apps across environments.
* **Connect your agent.** A new page sets up MCP clients such as Claude Desktop and Claude Code for your account. It creates a Portainer access token for the agent, shows it once, and lists and revokes the ones you've made. The token has your full Portainer rights and doesn't expire, so revoke it when it's no longer needed.
* **Claude Desktop extension.** Connect your agent offers a one-click `.mcpb` extension for Claude Desktop, so you don't need Node.js installed to connect it.
* **Business-friendly MCP.** MCP no longer asks for a cluster, namespace or hostname. It fills them in from what you can access, says what it picked, asks in plain language when there's a real choice, and reports results in plain language. A new `get_deploy_options` tool shows the choices.
* **Detail page header.** The app detail page has a sticky header that stays in view as you scroll.

#### Security updates <a href="#id-88a30779-7d6d-4df7-bebf-fa209ae0cf5e" id="id-88a30779-7d6d-4df7-bebf-fa209ae0cf5e"></a>

* Run checks that you can work in an app's project space before every deploy, edit, delete and settings read, and refuses paths outside the app's folder. One user can no longer overwrite another user's app in a shared Git target.
* Environment variable values, secret or not, are kept in a Kubernetes Secret and never committed to Git.
* Apps deployed before 1.4.0 get the web server rule that hides `.env` and other dotfiles the first time their settings are saved, and when they are redeployed with Run's Redeploy.
* An Edit-tab change applies at once only when the person saving it is the one the app's stack runs as. Anyone else's change, an administrator's included, is saved in Git and applies at the stack's next Git check, so a stack never starts running with another person's rights.
* Every request to Run is checked against your Portainer session, request bodies have a size limit, and slow Git hosts and Portainer calls time out instead of hanging the server.
* The source clone quotes every value, keeps the Git target's scheme, and skips certificate checks only when the target asks for it.

#### Bug Fixes <a href="#eb20de61-8412-40ee-8762-b16e2a667830" id="eb20de61-8412-40ee-8762-b16e2a667830"></a>

* Edit-tab changes to an app's address or size are applied to the running app, not only saved in Git. When Portainer can't apply a change, the tab says it is saved and when it applies.
* Secret environment variables are no longer dropped when you edit an app.
* Saving on the Edit tab can no longer overwrite an app's environment variables or port, or remove its Ingress. An invalid hostname or port is refused with a clear message.&#x20;
* Updating a single-file HTML app now serves the new page instead of the old one.&#x20;
* A failed request no longer crashes or hangs the Run server, and errors are shown in plain language.
* The source clone no longer breaks on branch names with special characters.
* MCP's `deploy_app` reports deploy errors clearly.
