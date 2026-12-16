# Swissphone

[Swissphone Wireless AG](https://www.swissphone.com/) builds MIOTY devices and evaluation hardware and
publishes their protocol definitions, blueprint included, on GitHub. Each `spec` below is Swissphone's
own file, unchanged apart from re-indentation and the corrections listed under
[Corrections to the published files](#corrections-to-the-published-files).

Retrieved 2026-08-27.

| Model | Type EUI | Source blueprint | Upstream SHA-256 |
|---|---|---|---|
| m.BUTTON | `5C335CF96D627001` | [mbutton_payload_blueprint.json](https://github.com/swionrdhw/mbutton-payload-description/blob/main/mbutton_payload_blueprint.json) | `4b666744ebf1934ef52119ebadf8fea8812da63607ce0270e6616f3d7d24aeac` |
| m3b Demo Board | `5C335CF96D336200` | [m3b_demo_blueprint.txt](https://github.com/swionrdhw/m3b-examples/blob/master/m3b_demo_blueprint.txt) | `36b07052e9f1c883a3752b2283e26a7040069af83fa21ac24c690dc85a01ee47` |

m.BUTTON is the MIOTY button; its blueprint defines seven uplink formats and three downlink formats,
and the repository above also carries the equivalent ASN.1 UPER definition. The m3b demo blueprint
covers the demo applications shipped for the LZE magnolinq M3B maker board.

## Corrections to the published files

The entries differ from Swissphone's upstream files where those files break a rule of the MIOTY
Application Layer Specification v1.1.0 (ALS). The corrected and the upstream `spec` were decoded side
by side on random payloads; apart from the renamed values below, the only difference is that the
fields Swissphone marked as hidden are now hidden. The upstream SHA-256 above still identifies the file
each entry was derived from.

| Entry | Change | Why (ALS v1.1.0) |
|---|---|---|
| both | `typeEui` in upper case (`5C335CF96D627001`, `5C335CF96D336200`) | The Type EUI is 16 upper-case hex digits (2.2.3, Table 3) |
| both | `"littleEndian": false` removed from every component definition | Endianness is a key of the format object only, not a component attribute (2.2.10, Tables 6, 8 and 13). All formats are big-endian, so the byte order is unchanged |
| both | units `dbm` → `dBm`, `db` → `dB` | Unit symbols are case-sensitive (2.2.9.1) |
| m3b-demo | empty `"func": ""` and `"unit": ""` removed from `timestamp` | An empty string is neither an expression nor a unit symbol (2.2.11, 2.2.9.1) |
| m-button | 17 payload entries referenced a component and also set `"hidden": true`; they now reference new hidden definitions (`hiddenBit`, `hiddenUint2` … `hiddenUint6`) | A component reference carries only `name`, `component`, `condition`, `label` and `description`; `hidden` is an attribute of the component (2.2.7, Tables 10 and 13). A decoder that follows Table 10 ignored `hidden` here and output the padding and flag fields |
| m-button | `padding` was used two or four times in uplink formats 225 and 228 and downlink format 225; now `padding1`, `padding2`, … | Names are unique within a format description, also across exclusive conditions (2.2.7). The fields are hidden, so the output does not change |
| m-button | `S/N` → `SN`, with `"label": "S/N"` | A component name matches `[a-zA-Z][a-zA-Z0-9_]*`; display names go into `label` (2.2.7.1, Table 10) |
| m3b-demo | `Manual msg nr`, `Acc X`, `Acc Y`, `Acc Z`, `msg nr`, `Periodic msg nr` → the same with `_` for each space, the original text kept as `label` | Same rule (2.2.7.1). Integrations that read these output names need the new names |

Open points for Swissphone (left unchanged):

- **m-button**: `version` is `"0.1.0"`, the blueprint revision. `version` holds the version of the
  specification, `1.0.0` (2.2.3, Table 3); the registry file name follows `version`, so this change is
  left to the maintainers and Swissphone.
- **m-button**: acceleration unit `mg` (milligram) and **m3b-demo** `mG` (milligauss) most likely mean
  thousandths of standard gravity. The ALS asks for SI symbols (2.2.9.1); `m/s²` needs a `func` change
  (× 0.00980665), which is Swissphone's call.
- **m-button**: uplink formats 225, 227 and 228 and downlink format 225 declare bit counts that are not a
  whole number of bytes in some branches. This may be intended (the payload is ASN.1 UPER, which pads
  at the end), but a decoder cannot tell a short payload from padding.
