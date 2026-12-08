# AION rule changes

Use the rule revision and device bindings from the guardian's exported snapshot. Resolve app names to the package name shown in the phone's inventory. If an app is ambiguous, ask the guardian to choose.

| Change | Values |
| --- | --- |
| App | An application package and allow, block, or whole-week daily limit in integer minutes |
| Whole-device daily limit | Integer minutes, with zero meaning unlimited and null switching the feature off |
| Continuous screen use | Positive integer minutes, or null to switch the feature off |
| Sleep | Enabled state and start and end times in HH:MM, including overnight schedules |
| Installation permissions | Block or allow installing apps, or block or allow uninstalling apps |

An app limit of zero means the app is unavailable for that day. Install and uninstall permissions are device policy switches. Show an awaiting-device status until that phone reports the saved revision as applied.
