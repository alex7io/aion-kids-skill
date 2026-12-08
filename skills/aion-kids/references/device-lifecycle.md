# KSP local controls and optional family binding

These are the agreed product behaviors. Some releases use a different PIN flow or lack parts of the rule and usage handover. If the installed version and its settings are unknown, explicitly present the PIN defaults, recovery code, rule handover, usage carryover and unbinding behavior as planned. Give version-specific instructions only when the feature is available on that phone.

| Stage | Agreed behavior |
| --- | --- |
| Activated, unbound | KSP local controls are available without a family binding. Local access is PIN-free by default. A guardian can enable local protection with an independent guardian PIN and an offline recovery code. The Agent can explain the settings. |
| Bind to a child with existing PWA rules | Show the rule conflict for guardian confirmation. After confirmation, the PWA rules take effect. |
| Bind to a child without existing PWA rules | Show the current local rules for guardian confirmation. After confirmation, use those rules to initialize the child's policy. |
| Usage on the binding day | Continue the device's count from the usage already accumulated that day. Prior usage records stay on the phone. Do not promise a pre-binding history in the PWA. |
| Bound | The home owner can manage rules in the parent PWA. Agent requests require existing bindings and separate guardian review. |
| Unbound again | Revoke remote access through the former binding and continue enforcing the currently effective rules on the phone. |
