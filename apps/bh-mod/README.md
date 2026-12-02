# bh-mod

Read and modify Blackhole firmware configuration without recompiling
firmware.

Writes go to the `ccfgovr` override banks: two 4 KiB SPI partitions
(`ccfgovra`, `ccfgovrb`) the firmware merges on top of `cmfwcfg` at boot.
The original `cmfwcfg` partition is never touched, so reverting an
override is just a matter of removing it. The firmware only reads the
override banks at boot, so after any write you must reset the device with
`tt-smi` for the new config to take effect. `bh-mod` does not reset
the chip itself.

## Build

From the workspace root:

```sh
cargo build --release -p bh-mod
```

The binary lands at `target/release/bh-mod`. Requires the `tenstorrent`
kernel driver loaded, at least one Blackhole device present, and firmware
that supports the `ccfgovr` override mechanism.

## Commands

```
bh-mod [-d <PATH>]... <COMMAND>

  get [-t <TABLE>] [-f pretty|json] [--delta] [FIELDS...]
       print fw-table as `Field | Default | Override`, with Default
       from cmfwcfg and Override from the active ccfgovr bank.
       --delta filters to rows whose Override is set.
       -t read-only / -t flash-info read boardcfg / flshinfo.

  set [-n] FIELD=VALUE...
       merge fields into the override and write to the inactive bank.

  res [-n] [-a] [FIELDS...]
       remove fields from the override (cmfwcfg values re-emerge) and
       write to the inactive bank.
       -a, --all clears the entire override.
```

Aliases: `set` → `s`, `res` → `r` / `reset`.

- `-d, --dev <PATH>`: target a specific device under `/dev/tenstorrent`.
  Repeatable. Omit to target all detected Blackhole chips.
- `-n, --dry-run`: show what would change without touching flash.

After `set` or `res`, run `tt-smi -r` to reset the device and load the
new override.

Fields use dot-notation matching the proto layout. The output of
`bh-mod get` is self-documenting: any path it prints is a valid input to
`set` or `res`.

## Checked fields

`dram_table.soft_harvest_dram_mask` accepts values the schema allows but
the chip cannot use — at most one DRAM bank may be harvested, and a chip
reporting more stops being detectable by `tt-smi`, `tt-flash` and
`tt-metal`. `set` accepts only `0` or one of `1 2 4 8 16 32 64 128`.

It is also checked against the chip in front of you:
parts that left test with a GDDR instance already harvested cannot take
another, so `set` reads the harvested instances from telemetry and refuses
values that would add a second one. Naming the instance that is already
harvested is allowed and warns that the override has no effect. That read
happens only when this field is assigned, so other `set` commands do not
depend on telemetry.

`pci0_property_table.max_pcie_speed` and
`pci1_property_table.max_pcie_speed` accept `{0, 1, 2, 3, 4, 5}`. `0` is
unconstrained (Gen 5 default). Set the instance whose
`pcie_mode` is `EP` (`bh-mod get` prints this from cmfwcfg): typically
pci0 on P150, pci1 on Galaxy, and swapped left/right on P300.

`chip_limits.tdp_limit` accepts 50 to 200 W, the range the firmware keeps.
The firmware also drops a `tdp_limit` above `max_tdp_limit` when that is set.
`chip_limits.max_tdp_limit` accepts 50 to 200 W.

Rejections happen before any flash write or chip reset, so a refused `set`
leaves the override exactly as it was. Values are decimal.

## How `ccfgovr` works

Two 4 KiB banks (`ccfgovra` at `0x1F5000`, `ccfgovrb` at `0x1F6000`) each
store a 20-byte header followed by a `FwTableOverride` protobuf body. The
firmware decodes the bank with the newer plausible sequence number as a
`FwTable` on top of the `cmfwcfg`-loaded one, so each field present in the
bank replaces its `cmfwcfg` value. The other bank is the fallback if a write to
the active bank tears.

`bh-mod set` and `bh-mod res` always write to the **inactive** bank,
leaving the active one intact as the rollback target. The new bank then
becomes active on the next boot.

The set of modifiable fields is defined by `fw_table_override.proto` —
only fields explicitly exposed there can be set via `bh-mod`. From firmware
19.18 on, the firmware accepts any `FwTable` field, so exposing a new field
only needs a proto edit here. Older firmware applies only the fields on its
own list and silently ignores the rest.

The firmware still has the final say: it ignores `fw_bundle_version`, and
drops an override of any numeric field outside its hard range, keeping the
`cmfwcfg` value.

## Examples

```sh
# fw-table view: all fields with their cmfwcfg defaults and active overrides
bh-mod get

# Only fields with an active override set
bh-mod get --delta

# One field, default + override side-by-side
bh-mod get chip_limits.tdp_limit

# As JSON
bh-mod get -f json chip_limits.tdp_limit

# Board config for a specific device
bh-mod -d /dev/tenstorrent/0 get -t read-only

# Set a field (dry-run first), then reset to apply
bh-mod set -n chip_limits.asic_fmax=1350
bh-mod set chip_limits.asic_fmax=1350
tt-smi -r

# Stack a second override; both apply on next boot (when more fields
# are exposed in fw_table_override.proto)
bh-mod set chip_limits.tdp_limit=160
tt-smi -r

# Raise the ETH link speed above what cmfwcfg pins it to. bh-mod validates
# against the speeds the ERISC firmware implements (0, 40, 100, 200, 330,
# 350, 370, 400), so a typo fails here rather than after a reset. 0 is a
# real value that asks the ETH firmware to auto-train.
bh-mod set eth_property_table.eth_speed_override=400

# Go back to the cmfwcfg speed
bh-mod res eth_property_table.eth_speed_override

# Cap the endpoint at Gen 4. Use the instance whose pcie_mode is EP
# (`bh-mod get` shows this). 0 is unconstrained (Gen 5 default).
bh-mod set pci0_property_table.max_pcie_speed=4

# Go back to the cmfwcfg generation
bh-mod res pci0_property_table.max_pcie_speed

# Skip the boot-time cable fault check, so a 0 W 12V-2x6 power limit from
# the DMC no longer puts the chip into low-power cable fault mode. For
# bring-up and debug only; the board runs without that protection until
# the override is cleared.
bh-mod set feature_enable.bypass_cable_fault_detection=true

# Re-arm cable fault detection
bh-mod res feature_enable.bypass_cable_fault_detection

# Remove one override (cmfwcfg value re-emerges)
bh-mod res chip_limits.tdp_limit
tt-smi -r

# Clear the entire override
bh-mod res --all
tt-smi -r
```

## Multi-chip output

When multiple devices are targeted, `get` and the diff tables in
`set`/`res` show one column per chip and collapse columns whose values
agree:

```
+----------------------+----------+----------+
| Field                | chip 0   | chip 1   |
+----------------------+----------+----------+
| chip_limits.asic_fmax| 1350     | 1200     |
+----------------------+----------+----------+
```

If every chip agrees, the columns collapse to a single `Value` column.

## Known limitations

- **Only fields in `fw_table_override.proto` are modifiable.** Setting
  any other field (including `fw_bundle_version`, anything in
  `feature_enable`, etc.) is rejected at the CLI level. The override
  surface area is intentionally narrow and grows only by deliberate
  edits to the proto.
- **Override body size is capped at 512 bytes** (firmware decode limit).
  A handful of fields fits comfortably; setting nearly every exposed
  field will eventually hit the cap.
