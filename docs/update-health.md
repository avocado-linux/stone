# Update health and fallback

Two optional keys in the manifest's `update` section decide when a freshly
booted slot counts as good, and say what happens when it does not boot at all.

## `update.health`

The conditions the device checks before it commits a new slot. `stone bundle`
copies this section into `bundle.json` under `update.health`, with defaults
filled in.

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `units` | list of strings | `[]` | systemd units that must be active |
| `commands` | list of argv lists | `[]` | commands that must exit 0 |
| `network` | `"none"` or `"default-route"` | `"none"` | `default-route` requires a default route |
| `settle_seconds` | integer | `10` | wait before the first check |
| `deadline_seconds` | integer | `300` | give up and reject the slot after this long |

Bounds, enforced by `stone validate` and `stone bundle`:

- At least one of `units`, `commands` or `network` must declare a condition.
  A `health` that declares none is refused with `health declares no condition`.
- `deadline_seconds` must be between 30 and 3600.
- `settle_seconds` must be less than `deadline_seconds`.
- Each unit name may use only letters, digits and `: - _ . @`.
- Each command must start with a non-empty program.
- Unknown keys are rejected.

## `update.fallback`

States that the board has no loader-level recovery from a slot that does not
boot, and why. The only mode is `none`, and `reason` is required.

`fallback` is a statement for the person building the bundle. It is not carried
to the device: `bundle.json` never contains a `fallback` key. When it is set,
`stone bundle` prints a warning:

```text
[WARNING] no automatic recovery from a slot that does not boot: <reason>
```

## Worked example

```json
{
  "update": {
    "slot_detection": {"type": "command", "command": ["avocado-slot"]},
    "os_artifacts": {
      "rootfs": {"image_key": "rootfs", "slot_partitions": ["rootfs_a", "rootfs_b"]}
    },
    "activate": [],
    "health": {
      "units": ["avocadoctl.service"],
      "commands": [["/usr/bin/true"]],
      "network": "default-route",
      "deadline_seconds": 120
    },
    "fallback": {
      "mode": "none",
      "reason": "bootloader has no retry counter"
    }
  }
}
```

The resulting `bundle.json` carries `update.health` with `settle_seconds` set
to its default of `10`, and no `fallback`.

## Compatibility: the first gated update is ungated

The health gate runs on the device, in avocadoctl. A device whose avocadoctl
predates the gate ignores `health`, so the first update that delivers a gated
avocadoctl is itself ungated. The gate protects the update after that one.
