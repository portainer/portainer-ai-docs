# Settings

This section contains the Portainer-Run configuration settings, and is only available to administrators. Settings is organized into cards: **General**, **Code scanning**, **App sizes**, **App network**, **App lifetimes** and **App lifetime log**.

## General

The following options are available:

| Field/Option      | Overview                                                                                                                                                                                |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Encryption key    | The encryption key that was added during initial setup of Portainer-Run, used to encrypt credentials used by Portainer-Run. This cannot be changed.                                     |
| Anthropic API key | An Anthropic API key for use with the [Assistant](../assistant.md) functionality. Either this or the OpenAI API key option must be set to enable the Assistant.                         |
| OpenAI API key    | An OpenAI API key for use with the [Assistant](../assistant.md) functionality. Either this or the Anthropic API key option must be set to enable the Assistant.                         |
| Base domain       | The base domain to apply to applications deployed in Portainer-Run.                                                                                                                     |
| Gateway URL       | The URL to the Portainer-Run gateway. This gateway lets AI coding tools send application files directly to Portainer-Run, avoiding file size limitations that may otherwise be applied. |
| OpenAI model      | Specifies the OpenAI model to use when using OpenAI for the [Assistant](../assistant.md) and for code scanning. This field is ignored when using Anthropic as the AI provider.          |

<figure><img src="../../.gitbook/assets/portainer-run-admin-settings.png" alt=""><figcaption></figcaption></figure>

## Code scanning

{% hint style="info" %}
Code scanning is a preview (proof of concept), and is off by default.
{% endhint %}

Code scanning checks code that people upload, on [Deploy](../deploy.md#code-scan), on an app's Edit screen, or over [MCP](../mcp.md), with the Assistant's AI model before Portainer-Run commits it. It looks for hardcoded secrets, backdoors, hidden code and calls home. It uses the Anthropic or OpenAI key under General, and sends the uploaded code, secrets included, to that provider. Until a key is set, the card says "No AI key is set" and scanning can't be turned on. Apps deployed from an existing Git repository aren't scanned.

| Field/Option              | Overview                                                                                                                                                                                                  |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| When someone uploads code | **Scanning off** (the default): uploaded code is committed without a scan. **Warn about findings**: people see what the scan found, and can commit anyway after confirming. **Block on findings**: critical and high findings stop the commit, and medium and low findings need confirming. |
| If the scan can't run     | What happens when the model times out, is rate limited or gives an answer Portainer-Run can't read. **Let them commit**: people can commit after a warning. **Hold the commit**: commits of uploaded code wait until a scan works. If you don't choose, Block on findings holds the commit and Warn about findings lets them commit. |
| Your own checks           | Checks of your own, in plain words, added to the built-in instructions for every scan, up to 4,000 characters. They can add to what the scan looks for, not switch any of it off. **Preview the AI instructions** shows what a scan sends the model. |

Portainer-Run records each time someone commits after confirming findings or without a scan.

## App sizes

Sets the CPU and memory that **Small**, **Medium** and **Large** apps get. For each size, set **CPU reserved**, **CPU limit**, **Memory reserved** and **Memory limit**. Write CPU as CPUs (`0.5`) or millicores (`250m`), and memory in `Mi` or `Gi`.

* CPU can be from 10m to 64 CPUs, and memory from 32Mi to 256Gi.
* Each limit must be at least its reserved value, and Medium must be at least Small, and Large at least Medium, on every value.
* **Save sizes** saves the values, and **Reset to defaults** goes back to the [default sizes](../deploy.md#size).

New sizes apply to apps deployed or resized from now on. Apps already running keep what they have until someone resizes them on the app's Edit screen.

## App network

The app network sandbox controls what Portainer-Run apps can reach on the network. It's off by default. Turn on **Run apps in a network sandbox**, and every Portainer-Run app, new or already running, can reach only cluster DNS, apps in its own project space, Portainer-Run's shared Git targets, and the domains and IP ranges you allow. Domains go through an egress proxy Portainer-Run runs in each environment, so they work for apps that honour `HTTPS_PROXY`, as package managers, Git and most HTTP libraries do. The sandbox doesn't change who can reach an app.

| Field/Option      | Overview                                                                                                                                                                                                        |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Allowed domains   | One per line: `example.com`, `*.example.com` for every name under it, or `example.com:8443` for another port. Without a port, 443 and 80 are allowed. The list starts with the package registries and Git hosts the runtimes' dependency installs use: `registry.npmjs.org`, `nodejs.org`, `pypi.org`, `files.pythonhosted.org`, `rubygems.org`, `index.rubygems.org`, `repo.packagist.org`, `github.com`, `api.github.com`, `codeload.github.com`, `objects.githubusercontent.com` and `gitlab.com`. |
| Allowed IP ranges | IPv4 ranges such as `10.20.0.0/16`, or single addresses, one per line, on any port. Link-local addresses, cloud metadata included, are never reachable.                                                        |

Each list takes at most 500 entries. **Save and apply** saves the lists and applies them to every environment. Switching the sandbox on or off restarts every Portainer-Run app once; list changes reach running apps without a restart. **Apply again** reapplies the sandbox, for example to put back a missing egress proxy or update one an earlier version of Portainer-Run created.

An app can still send data to any allowed domain, and through DNS queries. The sandbox relies on Kubernetes NetworkPolicy, so a cluster whose network plugin ignores NetworkPolicy applies none of it. [Cluster Readiness](cluster-readiness.md#app-network-sandbox) shows, for each environment, whether policies are enforced, the egress proxy's state, and which apps aren't in step yet.

## App lifetimes

Sets how long apps run before Portainer-Run stops and deletes them. When an app's [lifetime](../applications.md#lifetime) runs out, Portainer-Run stops it (scales it to 0) so it can still be extended, and deletes it, with its files in Git, when the grace period is over.

| Field/Option        | Overview                                                                                                                                         |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Default lifetime    | The lifetime new apps get unless the person deploying chooses another. By default, apps have no lifetime.                                        |
| Maximum lifetime    | The longest lifetime anyone may choose. With a maximum set, apps can't be kept forever. By default there's no maximum.                          |
| Grace period (days) | How long an expired app stays stopped before it is deleted, from 0 to 365 days. The default is 30. A change applies to apps that expire after it. |
| Per environment     | A default and a maximum for each environment, overriding the ones above.                                                                         |

The stop and the delete run in the browser of the next person with the rights for that step who has Portainer-Run open in a visible tab, so an expired app keeps running until someone like that opens Portainer-Run. See [Applications](../applications.md#lifetime).

Select **Save app lifetimes** to save. The changes apply to new deploys and extensions. Apps that are already running keep no lifetime until someone gives them one.

The **App lifetime log** card lists what has happened to every app's lifetime: lifetimes set, extended or kept forever, owners warned, apps stopped at expiry, revived and deleted. Select **Refresh** to reload it.
