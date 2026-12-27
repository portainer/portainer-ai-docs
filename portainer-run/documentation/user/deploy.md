# Deploy

Deploy is how applications get onto Kubernetes in Portainer-Run. Drop in the files Claude, Cursor, or any other AI coding tool generated, and Portainer-Run handles runtime detection, dependency installation, Git commit, and Kubernetes deployment automatically. No Dockerfile, no CI pipeline, no container registry, and no platform engineering ticket.

## Two ways to provide source

**File upload**: upload or drag in the files your AI tool produced. Portainer-Run commits those files to your configured Git target before deploying. If your administrator has turned on code scanning, the files are scanned first (see [Code scan](deploy.md#code-scan)).

Images, fonts and other binary files are committed unchanged, byte for byte. If two uploaded files would be saved at the same path (a `\` in a path, as in some zips made on Windows, is read as `/`), the upload is refused with a message naming the path. Rename or remove one of them and try again.

{% hint style="warning" %}
Portainer-Run 1.6.0 and earlier corrupted binary files in uploads. Upgrading doesn't repair files already in Git. To fix an affected app, upload the original images, fonts or other binary files again from its [Edit](applications.md#edit) screen.
{% endhint %}

<figure><img src="../.gitbook/assets/deploy-upload-files.png" alt=""><figcaption></figcaption></figure>

**Existing Git repository**: instead of uploading files, select a configured [Git target](admin/git-targets.md), branch, and optional subfolder. Portainer-Run fetches the file listing from that repository, detects the runtime, and clones directly from the source repository on every pod start. In this mode, no source files are additionally committed to the manifests repository; only the manifest itself is.

<figure><img src="../.gitbook/assets/deploy-git-repo.png" alt=""><figcaption></figcaption></figure>

## Runtime detection

The runtime is detected from the file structure. Detection runs in priority order; the first match wins.

| Signal                                                     | Runtime               |
| ---------------------------------------------------------- | --------------------- |
| `package.json` or `server.js` present                      | Node.js 24            |
| `requirements.txt` present, or any `.py` file              | Python 3.13           |
| Any `.php` file                                            | PHP 8.4 (Apache)      |
| `Gemfile` present, or any `.rb` file                       | Ruby 3.4              |
| All files are static assets (HTML, CSS, JS, images, fonts) | nginx                 |
| No match                                                   | nginx (safe fallback) |

### Start command for Node.js apps

For a Node.js app, Portainer-Run works out the start command from the files, in this order:

1. `npm start`, if `package.json` has a `start` script.
2. Otherwise `node` on the `main` file named in `package.json` (trying `<main>`, `<main>.js` and `<main>/index.js`).
3. Otherwise `node` on the first of these that exists: `server.js`, `index.js`, `app.js`, `src/server.js`, `src/index.js`.

If none of these is found, Deploy shows "No start command found. Add a start script to package.json.", with the list of what Portainer-Run looked for, and the app isn't deployed. Once a start command is found, Deploy shows the runtime and the command it will use.

### Port

Each runtime has a default port: 3000 for Node.js, 8000 for Python, 80 for PHP, 9292 for Ruby and 8080 for nginx. Portainer-Run sets the `PORT` environment variable to the app's port, and the app isn't treated as ready until it accepts connections on that port. Make the app listen on `0.0.0.0` and the port in `PORT`. If it doesn't, its status says, for example, "Your app isn't listening on port 3000 yet."

### Environment variables

If your uploaded files include a `.env.example`, Portainer-Run detects it and presents an editable list of keys before deploying. Keys whose names look like secrets (for example those containing `PASSWORD`, `SECRET`, `TOKEN`, `API_KEY`, `PRIVATE_KEY` or `AUTH`) are masked in the form. Masking only affects how the value is displayed: every environment variable value is stored in a Kubernetes Secret (`<appname>-app-secrets`) rather than committed to Git, so the manifest in your repository never contains a value.

If the app is an nginx site and your upload contains exactly one HTML file and no `index.html`, Portainer-Run renames that file to `index.html` so nginx serves it at `/`.

## Size

Each application is given a T-shirt size, which sets its CPU and memory. **Small** is the default and fits most apps. The table shows the default sizes; administrators can change what each size gets in [Settings](admin/settings.md#app-sizes), and the Deploy page shows the current values.

| Size   | CPU requested / limit | Memory requested / limit |
| ------ | --------------------- | ------------------------ |
| Small  | 0.1 / 1               | 1 GiB / 4 GiB            |
| Medium | 0.2 / 2               | 2 GiB / 8 GiB            |
| Large  | 0.4 / 4               | 4 GiB / 16 GiB           |

Choosing Medium or Large requires a reason, between 10 and 500 characters, explaining why the app needs more than Small. The reason is saved with the app in Git and shown to anyone who views it.

## Lifetime

An app can be given a **Lifetime**: how long it runs before Portainer-Run stops it. Choose 1 day, 1 week, 1 month or Never. When the lifetime runs out, Portainer-Run stops the app (scales it to 0), and deletes it, with its files in Git, when the grace period is over, unless someone extends it. The form shows what will happen, and the longest lifetime your administrator allows in that environment.

The default lifetime, the maximum lifetime and the grace period are set by your administrator in [Settings](admin/settings.md#app-lifetimes). By default there's no default lifetime and no maximum, so apps run until someone deletes them. See [Applications](applications.md#lifetime) to extend a lifetime or keep an app forever, and for when an expired app is actually stopped and deleted.

## Code scan

{% hint style="info" %}
Code scanning is a preview (proof of concept), and is off by default.
{% endhint %}

If your administrator has turned on [code scanning](admin/settings.md#code-scanning), Portainer-Run checks uploaded files with the Assistant's AI model before it commits them, looking for hardcoded secrets, backdoors, obfuscated code, unexpected outbound calls and other dangerous patterns. This applies to file uploads on Deploy, to **Files** on an app's Edit screen, and to deploys over [MCP](mcp.md). Apps deployed from an existing Git repository aren't scanned.

The scan runs on the Files step, and **Next** waits until it finishes. Each finding shows its severity (critical, high, medium or low), what the problem is, where it is, and why. **Copy for your AI agent** copies the findings so your AI coding tool can fix them, and **Scan again** rescans the files.

* When the administrator chose **Warn about findings**, you can commit anyway after ticking "I've checked these and want to commit anyway."
* When the administrator chose **Block on findings**, critical and high findings must be fixed before you can continue. Medium and low findings need the same confirmation as above.
* Binary files, source maps and dependency folders such as `node_modules` aren't sent to the model, but they are still committed. They're listed as **Not scanned**, and you must confirm that you know what's in them before continuing. Lockfiles are also left out, without needing confirmation.
* If the scan can't run, the administrator's setting decides whether you can commit without a scan or must wait for a scan that works.

Portainer-Run records each time someone commits after confirming.

## What happens on deploy

Up to four init containers run in sequence before the application starts, each conditional on what's needed:

1. **vibe-web-guard**: present for PHP and nginx only. Configures the web server to refuse requests for dotfiles and dot directories (such as `.env` and `.git`), so they are never served from the web root. `/.well-known/` stays reachable.
2. **vibe-sync**: always present. Clones the source files from Git into a PersistentVolume. The repository's `.git` directory is removed from the application's directory after the clone.
3. **vibe-install**: present for Node.js, Python, Ruby, and PHP. Runs the runtime's dependency installer (`npm install --omit=dev`, `pip install`, `bundle install`, or `composer install`) against the PVC. Skipped entirely for nginx and static deployments. If the install fails, the app's status says so (for example "Installing dependencies failed (2 restarts)") and its log is shown on the Logs tab.
4. **vibe-env**: always present. Writes a `.env` file to the PVC from the application's Kubernetes Secret, so the application works whether or not it uses a dotenv library itself. The values are also supplied to the application as environment variables. For nginx deployments no `.env` file is written, and any `.env` left by an earlier version is removed.

None of this requires a build step. Once the init containers finish, the main application container starts against the pre-populated PVC using a stock public runtime image, with resources set by the app's [size](deploy.md#size). See [Applications](applications.md) for how to change the size afterward.

The manifest and (for file-upload deployments) the source files are committed to your Git target, and Portainer reconciles the change onto the cluster the same way it does for every deployment. See [Architecture](https://app.gitbook.com/s/GwxJJZcdHkdw08WBsjrl/architecture) for the full flow, and [Git Targets](admin/git-targets.md) for where things land in the repository.

## Updating a deployed app

Any update follows the same path as the initial deploy, and is also available directly from an application's **Edit** screen: drop new or changed files into **Files** and click **Commit & Restart** to commit the change to Git and redeploy. Uploaded files are scanned first if code scanning is on. If Portainer can't apply a saved change straight away, Portainer-Run tells you the change is saved in Git and that it applies the next time Portainer checks the app's stack for changes. Alternatively, push new commits to the source repository directly if you're using Git-source mode; Portainer's GitOps engine picks up the change on its next reconciliation pass. The PersistentVolume retains its state across pod restarts, so anything the application wrote to disk, including uploaded files and user data, persists through the update. See [Applications](applications.md#edit) for the full Edit screen reference.

To pull a fresh runtime image, for example after a runtime security release, use **Redeploy** (see [Applications](applications.md#redeploy)). Administrators can redeploy many apps at once from [Runtime updates](admin/runtime-updates.md).

## Current limitations

* **Single-container only.** There's no support for multi-service architectures such as sidecars, databases, or message queues.
* **No compiled languages.** Go, Java, Rust, .NET, and anything else requiring a build step before running are out of scope. The init containers install runtime dependencies; they don't compile source code.
* **An Ingress controller is required** for Ingress exposure to actually work. Portainer-Run can create the Ingress resource regardless, but it doesn't install or configure a controller.
* **A default StorageClass is required.** Deploy creates a PVC for every application to hold source files and state. Without a default StorageClass, the PVC stays unbound and the application won't start.

### Deploying without the UI: MCP

Deploying from uploaded files is also available through Portainer-Run's [MCP endpoint](mcp.md), so an AI coding tool can deploy an application it just generated without a human ever opening Portainer-Run at all. Deploying from an existing Git repository is only available in the browser.
