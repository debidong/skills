---
name: install-bpc-on-arc
description: Safely install a locally downloaded Bypass Paywalls Clean unpacked extension in Arc and verify it on a user-chosen supported article. Use when the user asks Codex to install, sideload, configure, troubleshoot, or test Bypass Paywalls Clean in Arc from a local extension directory.
---

# Install BPC on Arc

Install the root Manifest V3 directory through Arc's extension page. Keep permissions narrow, obtain the required confirmation at installation time, and report verification limits honestly.

## Establish the installation target

1. Resolve the exact local directory supplied by the user. Prefer a folder named like `bypass-paywalls-chrome-clean-master` containing the root `manifest.json`.
2. Read the root manifest before opening Arc. Confirm the extension name, version, Manifest V3, permissions, optional host permissions, and update URL.
3. Do not select `custom/manifest.json`, `custom/mv2/`, a ZIP file, or the parent Downloads directory unless the user explicitly requests that variant.
4. Warn before installation that the extension can read or delete cookies, inject scripts, modify requests on its declared sites, and may offer optional all-site access.

## Observe the confirmation boundary

Treat sideloading this extension as installing software from an unrecognized source. Follow the active Computer Use confirmation policy and obtain confirmation immediately before the action that selects the directory and installs it. A prior general request does not replace an action-time confirmation when the policy requires one.

Do not accept additional all-site, custom-site, enterprise-policy, VPN, certificate, or browser-security changes unless the user separately authorizes the specific expansion.

## Install with Computer Use

1. Read and use the available Computer Use skill. Control Arc through its prescribed UI tool only.
2. Open a new Arc tab and navigate to `chrome://extensions`. Arc may display this as `arc://extensions/`.
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. In the macOS directory picker, use `Command+Shift+G`, enter the absolute extension directory, press Return, wait for the picker to enter the folder, then press Return again to select the current directory.
6. Re-query the Arc state after every transition. Never reuse stale accessibility element indexes.
7. Confirm success from the extension card or the automatically opened `Bypass Paywalls Clean Options` page.

If Arc cannot be addressed by display name, retry with bundle identifier `company.thebrowser.Browser`.

## Keep initial permissions narrow

The extension may automatically open an opt-in page after installation. Do not enable custom sites, all-site permissions, online rule updates, or an allowlist/force-install policy unless the user specifically asks and confirms the resulting access.

Never run bundled `.reg`, `.ps1`, or `.mobileconfig` allowlist files as part of the normal unpacked installation.

## Verify on a supported site

1. Open the supported site or exact article requested by the user. Reuse the article tab when continuing the same verification task.
2. Confirm these states separately:
   - the extension installed and is enabled;
   - the requested article loaded;
   - the extension rule is enabled for that domain;
   - the subscription overlay disappeared and full article content is visible.
3. Scroll to the article end when page inspection is available. Look for a remaining subscribe prompt, truncated body, redirect loop, blank body, or broken layout.
4. Do not log in, start a trial, subscribe, enter payment data, or accept new permissions just to verify the extension.
5. If Computer Use exposes only the page title and not the body or screenshot, report installation and navigation as verified but mark paywall removal as unverified. Leave the article visible for the user to inspect.

## Recover from common failures

### Failed to load extension from Downloads

If the error reports `~/Downloads` or says it could not load the manifest, the parent directory was selected instead of the extension folder.

1. Cancel the error.
2. Reopen **Load unpacked**.
3. Use `Command+Shift+G` with the full extension-folder path.
4. Press Return once to enter the folder, wait for the window title to return to **Open**, then press Return again to select it.

### Blank or stale Arc accessibility state

Allow file-picker transitions to finish before issuing the next action. Fetch a fresh app state with diffs disabled. If a nested macOS picker remains open and Arc reports an empty window title, press Escape only as needed to unwind the nested sheet, then reopen the picker. Avoid guessing coordinates when an accessibility element or keyboard path is available.

### Extra permission prompt

Stop before accepting an unexpected permission. Explain the exact permission and why it appeared, then request the confirmation required by the active policy.

## Report the result

State:

- the installed local directory and extension version;
- whether installation and enablement succeeded;
- which optional permissions were declined or granted;
- the exact article used for verification;
- whether full content was actually observed;
- whether Developer mode remains enabled;
- any unresolved risk or manual check the user must perform.
