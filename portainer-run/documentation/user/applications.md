# Applications

Applications is the primary operational view in Portainer-Run, and the page you land on after logging in. There is no separate Dashboard; Applications serves that role.

## What it shows

Applications lists every deployment tagged `managed-by=portainer-run` across all Kubernetes environments your token can reach. Workloads deployed through Portainer's own UI or `kubectl` directly won't appear here. See [Notes on scope](applications.md#notes-on-scope) below.

Each row shows:

| Column            | What it shows                                                                                                                                                                                                                                                                                                                                 |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Name**          | The application's name, with a line underneath showing who deployed it and when (for example "Deployed by alex • 3 days ago"). |
| **Environment**   | Which Kubernetes environment (cluster) the application runs in.                                                                                                                                                                                                                                                                               |
| **Project Space** | The Kubernetes namespace the application is deployed into.                                                                                                                                                                                                                                                                                    |
| **Health**        | A plain-English status: for example "Your app is live and running," or a reason when something's wrong, such as "App keeps crashing (4 restarts)," "Can't download the image," "No node has enough resources," "Installing dependencies failed (2 restarts)," or "Your app isn't listening on port 3000 yet." When a setup step such as the dependency install fails, an info icon next to the status shows the error from its log. Transient pod recycling (OOMKilled) is suppressed until three or more restarts, so a single blip doesn't read as a problem. |
| **Access**        | A **Launch** link for reaching the application at its Ingress address. |
| **Logs**          | A button opening the application's logs directly.                                                                                                                                                                                                                                                                                             |
| **Restart**       | A button triggering a rolling restart.                                                                                                                                                                                                                                                                                                        |

## Deploying from here

A **+ Deploy** button in the page header takes you straight to [Deploy](deploy.md): drop in the files an AI coding tool produced and Portainer-Run handles the rest.

## Application detail panel

Clicking any application opens a detail panel. An application with a lifetime shows a badge with its expiry here and in the Applications list (see [Lifetime](applications.md#lifetime)). By default, the panel is kept simple, showing only the tabs most people need day to day:

| Tab          | What it shows                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Overview** | The application's status, its address, its size, its lifetime, and its environment variables. See [Overview](applications.md#overview) below.                                                                                                                                                                                                                                                                                                               |
| **Metrics**  | CPU and memory sparklines, polled periodically via `metrics.k8s.io`. Requires metrics-server on the cluster.                                                                                                                                                                                                                                                                                                                        |
| **Logs**     | Streamed or fetched pod logs with severity filtering and text search. The **Analyse with AI** button gathers logs, pod conditions, and Kubernetes events and sends them to the configured AI provider for triage. This covers failure modes where no application logs exist yet, such as scheduling failures, image pull errors, or resource constraints, because it reads from events rather than relying solely on application output. If a setup step (such as the dependency install) failed, its log is listed as `<step> (setup)` and opens first. |

An **Edit** button in the page header opens the application's Edit screen. See [Edit](applications.md#edit) below.

A **Show technical details** button reveals two further tabs for anyone who needs a deeper level of control:

| Tab               | What it shows                                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------------------------------- |
| **App internals** | Per-container configuration: image, ports, pull policy, resource limits, environment variables, volume mounts. |
| **Revisions**     | ReplicaSet history, most recent first, each with a **Rollback** button.                                        |

### Overview

The Overview tab is deliberately simple:

* **Status**: a plain-English summary, for example "Your app is live and running."
* **Address**: an **Open your app** button (the same action as the Access link on the Applications list) alongside a text link to the application.
* **Size**: the application's [size](deploy.md#size) and, for Medium or Large, the reason given. If an administrator has changed what that size gets since the application was deployed, it says so: the application keeps what it has until it's resized on its Edit screen.
* **Lifetime**: when the application stops and is deleted, if it has a lifetime. See [Lifetime](applications.md#lifetime) below.
* **Environment variables**: every configured variable and its value. Anything that looks like a password, key, or other secret is masked by default, with a **Reveal** button to show it.

### Edit

The **Edit** button in the application's header opens a separate Edit screen. Change any part of the application, then commit the change and restart the application in one step with **Commit & Restart**. The screen has three sections:

* **Files**: drop in new or changed files from your AI coding tool. They replace the files with the same path, and files you leave out stay as they are. If [code scanning](admin/settings.md#code-scanning) is on, the files are scanned first, and **Commit & Restart** waits for the scan (see [Code scan](deploy.md#code-scan)). This isn't available for applications deployed from an existing Git repository: change the files in that repository and restart the application instead.
* **App settings**: add, update, or remove environment variables. Values are stored in the application's Kubernetes Secret. You need permission to read and write Secrets in the application's namespace.
* **Details**: where the application runs, its address and its size. The application's name, environment and project space can't be changed; to move it, deploy it again there and delete this one. Read-only details of what's running are also shown: the runtime image, the start command, the source path, and the branch it was deployed from.
  * **Hostname** and **Ingress class**: the hostname must be a full hostname such as `myapp.example.com`, with no scheme, port, or path, using lowercase letters, numbers, and hyphens.
  * **Size**: the application's [size](deploy.md#size). Choosing Medium or Large requires a reason. If an administrator has changed what the application's size gets since it was deployed, choose **Keep what it has** or **Switch to the new** size.

**Commit & Restart** saves every section you changed and restarts the application. If a section can't be saved, the screen says which parts were saved and which weren't.

### Redeploy

**Redeploy** restarts the application on a freshly pulled image of its runtime, for example after a runtime security release. Unlike **Restart**, which reuses the image already cached on the node, Redeploy commits a change to the application's manifest in Git so the new pods pull the image again. It appears in the page header after you select **Show technical details**.

Redeploy needs edit access to the application, and is only available for applications deployed through Portainer-Run. If you are the person who last deployed or updated the application, Portainer applies the change straight away. Otherwise it's applied the next time Portainer applies the application's stack from Git. Administrators can redeploy many applications at once from [Runtime updates](admin/runtime-updates.md).

Redeploy pulls the same image tag the application already uses. It doesn't move an application to a newer runtime version: for example, a Node.js application deployed before 1.6.0 stays on `node:22`.

### Lifetime

An application can be given a lifetime when it's deployed (see [Lifetime](deploy.md#lifetime)). When the lifetime runs out, Portainer-Run stops the application (scales it to 0), so it can still be extended. When the grace period set by your administrator is over, the application is deleted, with its files in Git.

Portainer-Run doesn't stop or delete an expired application on its own schedule. Each step runs in the browser of the next person who has Portainer-Run open in a visible tab and has the rights for that step: edit access to stop the application, and permission to delete it once the grace period is over. This can be its owner, a teammate, or an administrator. Until someone like that opens Portainer-Run, an expired application keeps running, and an application past its grace period isn't deleted.

The **Lifetime** panel on the Overview tab shows when the application stops, when it's deleted, and its owner, with a **Lifetime log** of what has happened to it. From the panel you can:

* **Extend** the lifetime by 1 day, 1 week or 1 month from now. Extending an expired application starts it again.
* **Keep forever**, so the application no longer expires. This isn't available where your administrator sets a maximum lifetime.
* **Set a lifetime** on an application that doesn't have one.

Extending a lifetime needs edit access to the application. Giving an application a lifetime, or making it expire sooner, needs permission to delete applications in its project space.

When one of your applications is about to expire or has expired, a banner on Applications lists it.

## Resource allocation

Every application receives a resource request and limit based on its [size](deploy.md#size). By default, **Small** requests 0.1 CPU / 1 GiB memory with a limit of 1 CPU / 4 GiB memory, and Medium and Large are two and four times that. Administrators can change what each size gets in [Settings](admin/settings.md#app-sizes). The size can be changed afterward from the **Edit** screen.

## Supported application types

No additional infrastructure is required, but it's worth knowing what can and can't run before you plan your rollout:

| Detected from                                 | Runtime          |
| --------------------------------------------- | ---------------- |
| `package.json` or `server.js`                 | Node.js 24       |
| `requirements.txt` or any `.py` file          | Python 3.13      |
| Any `.php` file                               | PHP 8.4 (Apache) |
| `Gemfile` or any `.rb` file                   | Ruby 3.4         |
| Static assets only (HTML/CSS/JS/images/fonts) | nginx            |

Deploy supports single-container applications only, with no build or compile step. Go, Java, Rust, .NET, and any other language requiring compilation are out of scope.

## Notes on scope

Portainer-Run only surfaces deployments it created itself, filtered by the `managed-by=portainer-run` label. Anything deployed through Portainer's own UI or `kubectl` won't show up on this page.

Persistent storage volumes can't be modified after deployment. PVCs are created at deploy time and are untouched by the Edit screen. If you need to resize or reconfigure storage, that has to happen outside Portainer-Run.
