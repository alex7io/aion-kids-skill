# Preview an AION Kids rule change

## Availability and input

The local AION CLI supports unsigned previews. The parent PWA Agent export, review and per-device receipt UI are pending integration at the time of this draft. Check the guardian's AION version before offering the live flow. This skill works as a planning guide without the CLI or the PWA.

Use an owner-authorized snapshot for one child. The CLI expects the original snapshot JSON with `householdId`, `childPersonId`, `revision`, `devices` (each with `deviceId` and `grantId`), `policy`, and the observed app `inventory`. Treat snapshot data as private input. Do not copy the full snapshot, device grants, or app inventory into chat or public files. For app changes, resolve the exact package from the inventory. Ask when two entries could match. System apps and apps absent from the inventory are outside this workflow.

The proposal affects the selected child's full bound-phone set in the snapshot. If the guardian requests a subset, explain the scope and wait for their decision before preparing a whole-set proposal.

## Change JSON

Save exactly one JSON object using a form below. The preview generator supplies the request ID, version, expiration and snapshot references. Weekly settings below apply the same value to all seven days.

| Rule family | Change object | Meaning |
| --- | --- | --- |
| App access | `{"kind":"app","packageName":"com.example.game","mode":"allow"}` | Set the individual app rule to allow. Other controls can still apply. Use `"block"` to prohibit it. |
| App access | `{"kind":"app","packageName":"com.example.game","mode":"limit","minutes":30}` | Whole-week daily limit per phone, 0–1440 integer minutes. Zero makes the app unavailable under this rule. |
| Device limits | `{"kind":"daily-limit","minutes":90}` | Daily device total, 0–1440 integer minutes. Zero is unlimited. Use `null` to switch the feature off. |
| Device limits | `{"kind":"continuous-limit","minutes":20}` | Continuous use, 1–1440 integer minutes. Use `null` to switch the feature off. |
| Sleep | `{"kind":"sleep","start":"21:30","end":"07:00","enabled":true}` | Distinct 24-hour `HH:MM` times. Overnight is supported. To disable, set `enabled` to false and preserve the existing times when available. |
| Installation permissions | `{"kind":"install-permission","permission":"no_install_apps","blocked":true}` | Use `no_uninstall_apps` for removal permission. Use `blocked:false` to allow. These switches control permission only. |

## Run and interpret

From an AION checkout with its CLI dependencies installed, use private local paths for the inputs.

```sh
./aion.sh run kids-agent-preview --json -- --snapshot snapshot.json --change change.json
```

On success, the JSON envelope has `result.state` set to `requires-guardian-review`, an unsigned `result.request`, and `result.diff`. Show the affected child and devices and summarize the before and after values. Translate rule values or times for the guardian. If the CLI reports no change, report that the requested setting already matches the snapshot.

When the supported PWA review surface is available, pass the unsigned request for import there. The request expires after 15 minutes. The PWA checks the home owner, child, rule revision, and device grants again, computes the live diff, and commits only after its PIN confirmation. For expired requests, changed grants or revisions, or a changed diff, obtain a fresh authorized snapshot, regenerate the request and repeat review. Cancellation ends the flow.

A save result identifies the new rule revision and starts devices in `awaiting-device`. Report applied status only after the PWA shows a device receipt matching that revision. Offline devices can remain pending. With no receipt, report the saved or pending status supported by the evidence.
