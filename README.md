# Windows 11 bloatware list

The list that the **Update Bloatware List** button of the Win11 Post-Install Customizer (Pro Tech Guy) downloads. It adds apps to the tool's Bloatware tab.

Nothing is removed by this list alone. The tool asks before it adds the entries, they start unticked, and an app is removed only when someone ticks it and applies.

## Format

`bloatware.json` is one list. Each entry has three fields:

```json
{ "id": "chkRemoveExample", "name": "Example App", "packageName": "Publisher.ExampleApp" }
```

| Field | Rules |
|---|---|
| `id` | `chkRemove` followed by letters and numbers. Must be unique. Do not change it later: saved profiles use it. |
| `name` | What the technician sees. Up to 100 characters. |
| `packageName` | The app's package name, as `Get-AppxPackage` shows it under `Name`. Letters, numbers, dots, hyphens and underscores. |

## Before you add an app

- **Names are matched loosely.** The tool removes every app whose package name *contains* `packageName`. Use the full name. `king.com` would also match a package with `Booking.com` in its name.
- **One mistake blocks the whole list.** The tool refuses the list if any entry breaks a rule above, or uses an `id` that is already taken in the list or in the tool. An app that the tool already has under the same package name is skipped.
- **Leave out apps that can hold a person's own data,** such as Sticky Notes or OneNote.
- **Leave out parts that Windows needs,** such as the Store, App Installer and WebView.
