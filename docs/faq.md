---
layout: default
title: FAQ | SF Flow Utility Toolkit
meta-description: Answers to common questions about SF Flow Utility Toolkit, including data, security, permissions and the AI Assistant.
---

# Frequently Asked Questions

Short answers to the questions we're asked most often. For full details on data handling, see the [Privacy Policy]({{ '/privacy-policy.html' | relative_url }}).

- [Security and data](#security-and-data)
- [Using the toolkit](#using-the-toolkit)

---

## Security and data

### Does the extension send my data anywhere?

Only to your own Salesforce org. The extension makes requests to your org's APIs so it can read Flow metadata and, when you ask it to, deploy or delete Flow versions. It doesn't send any data to the developer, to analytics or advertising services, or to any other third party.

### Does the AI Assistant use an AI service?

No. The AI Assistant reads the metadata of the Flow you have open and builds a prompt from it in your browser. You can then copy that prompt or download it as a file, and paste it into whichever AI tool you choose. The extension doesn't connect to any AI service or provider, and it doesn't store or keep the data.

When you paste a prompt into an AI tool, that tool's terms and your organisation's policies for it apply.

### What data does the AI Assistant use?

Only the definition of the Flow that's currently open: its elements, variables, formulas, decisions and similar, plus its name and status. It doesn't read any Salesforce records.

Bear in mind that a Flow definition can contain values hard-coded into the Flow by whoever built it, such as record IDs or text in formulas. Check the prompt before pasting it anywhere.

### Can I turn off the AI Assistant, or any other feature?

Yes. Every feature has its own toggle in the extension's Settings. When you switch a feature off, it doesn't run, its menu entry is hidden and it retrieves no data. All other features keep working as normal.

### Can admins turn features off for everyone in our organisation?

Not at the moment. Each user sets their own feature toggles. If centrally managed settings would help your organisation, please [raise a feature request]({{ '/feature-requests.html' | relative_url }}).

### What browser permissions does the extension need, and why?

| Permission | Why it's needed |
| --- | --- |
| Access to Salesforce domains | To run on Salesforce pages and call your org's APIs. The extension has no access to any other website. |
| Cookies | To read your existing Salesforce session, so the extension can call your org's APIs as you. |
| Scripting | To load the extension's bundled libraries (used for spreadsheet and ZIP exports) and to run helper code on Salesforce pages, such as starting a file download. |
| Storage | To save your settings and preferences in your browser. |
| Clipboard write | To copy content, such as AI prompts, to your clipboard when you click a Copy button. The extension can't read your clipboard. |

### Can the extension change anything in my Salesforce org?

Only two features can make changes, and only when you confirm:

- **Import / Export Flows** deploys a Flow as a new version when you confirm an import.
- **Flow Version Manager** deletes Flow versions you've selected for deletion.

Nothing is changed automatically or in the background. All other features are read-only.

### What Salesforce permissions do I need?

The extension works within your existing Salesforce permissions. It can only see and do what your user can already see and do. Features that read Flow metadata use Salesforce's APIs, so your user needs API access.

### What does the extension store, and how do I clear it?

It stores your settings, preferences and custom AI prompts in your browser, plus a small amount of cached metadata that some features use. None of this is sent anywhere. Uninstalling the extension removes all of it.

### Can we review the code?

Yes. The extension is open source under the MIT Licence, and the full source code is on [GitHub](https://github.com/ThisIsMarkJones/SF-Flow-Utility-Toolkit).

---

## Using the toolkit

### Which browsers are supported?

Google Chrome, Microsoft Edge and Mozilla Firefox. Chrome updates are usually available within the hour. Edge and Firefox can take several business days because each store reviews updates before releasing them.

### Is there a keyboard shortcut?

Yes. **Cmd+Shift+U** (Mac) or **Ctrl+Shift+U** (Windows) opens and closes the toolkit menu on any supported page. See [Keyboard Shortcuts]({{ '/features/keyboard-shortcuts.html' | relative_url }}) for more.

### Why can't I see a feature?

Check these in order:

1. **The feature is switched off.** Check its toggle in Settings.
2. **You're on a different page.** Features only appear where they apply. Some only show in Flow Builder, and others only on Setup or Flow detail pages.
3. **Your browser has an older version.** Edge and Firefox can be a few days behind Chrome.

If none of these explains it, please [report a bug]({{ '/report-a-bug.html' | relative_url }}).

### Does it work in sandboxes and developer orgs?

Yes. The extension runs on Salesforce's standard domains (`*.salesforce.com`, `*.salesforce-setup.com`, `*.lightning.force.com` and `*.my.salesforce.com`), which include sandbox and developer org addresses.

### Is it free?

Yes. The extension is free to use and open source under the MIT Licence.

### I have a question that isn't answered here.

Please [open an issue on GitHub](https://github.com/ThisIsMarkJones/SF-Flow-Utility-Toolkit/issues).
