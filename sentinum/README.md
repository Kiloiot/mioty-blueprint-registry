# Sentinum

[Sentinum GmbH](https://sentinum.de/) builds MIOTY, LoRaWAN and cellular sensors in Germany. The
entries below mirror the MIOTY blueprint files Sentinum publishes on its documentation site; each
`spec` is Sentinum's own file, unchanged apart from re-indentation and the corrections listed under
[Corrections to the published files](#corrections-to-the-published-files).

Retrieved 2026-08-27.

| Model | Type EUI | Source blueprint | Upstream SHA-256 |
|---|---|---|---|
| [Apollon-Q](https://docs.sentinum.de/en/apollon-q-t/r/tr-general-description) | `FCA84A0100000000` | [Apollon_Q_mioty_blueprint_V2.json](https://docs.sentinum.de/hubfs/blueprint%20test%202026/Apollon_Q_mioty_blueprint_V2.json) | `0d2fdd6c23b3786d0873a82d6c30e7e1da79c301dd46d3696c679121755a9f2d` |
| [Febris CO2](https://docs.sentinum.de/en/febris-co2-general-description) | `FCA84A0300000001` | [Febris_CO2_mioty_blueprint_V2.json](https://docs.sentinum.de/hubfs/blueprint%20test%202026/Febris_CO2_mioty_blueprint_V2.json) | `16572eecded94f6cacca9dddbce3cea9bee344ac826e86c090d5bc3fe580a4a1` |
| [Febris TH](https://docs.sentinum.de/en/febris-th-general-description) | `FCA84A0300000000` | [Febris_TH_mioty_blueprint_V2.json](https://docs.sentinum.de/hubfs/blueprint%20test%202026/Febris_TH_mioty_blueprint_V2.json) | `8cdff213facf3e47de3659cc18bde48128f57b8a2491a6e863a1d9c95472d3cf` |
| [Hyperion](https://docs.sentinum.de/en/would-you-like-to-find-out-more-about-the-hyperion-sensor) | `FCA84A0000000007` | [Hyperion_mioty_blueprint_V2.json](https://docs.sentinum.de/hubfs/blueprint%20test%202026/Hyperion_mioty_blueprint_V2.json) | `0532eb201359ac892eb699d90ec7588266bea6ca6a84fac65ef5caa2ecb25ea3` |
| [Juno TH TILT](https://docs.sentinum.de/en/juno-tilit-general-description) | `FCA84A0900000002` | [Juno_TH_TILT_mioty_blueprint_V2.json](https://docs.sentinum.de/hubfs/blueprint%20test%202026/Juno_TH_TILT_mioty_blueprint_V2.json) | `6cb5151baf4f50ed1aea7da0979a26333e57c928baa6618b1f82fd8b665fade7` |
| [Nyx](https://docs.sentinum.de/en/nyx-genral-description) | `FCA84A0700000000` | [Nyx_mioty_blueprint_V2.json](https://docs.sentinum.de/hubfs/blueprint%20test%202026/Nyx_mioty_blueprint_V2.json) | `422a7dfa84b317f18a96406765b8b6cff2cde2cdfadec181ec94f9fa9aea660a` |

The Hyperion blueprint declares `meta.name` as "Hyperion v3" and the Juno TH TILT blueprint declares
`meta.name` as "Juno"; the directory names follow the product names Sentinum markets.

## Corrections to the published files

The entries differ from Sentinum's upstream files where those files break a rule of the MIOTY
Application Layer Specification v1.1.0 (ALS). Each change keeps the decoded output identical: the
corrected and the upstream `spec` were decoded side by side on random payloads and gave the same
values. The upstream SHA-256 above still identifies the file each entry was derived from.

| Entry | Change | Why (ALS v1.1.0) |
|---|---|---|
| all six | `littleEndian` removed from component definitions where it equalled the format's byte order or the value is a single byte | Endianness is a key of the format object only, not a component attribute (2.2.10, Tables 6, 8 and 13) |
| all six | empty `"unit": ""` removed | A value without a unit has no `unit` key; an empty string is not an SI symbol (2.2.9.1, Table 13) |
| juno-th-tilt, nyx | empty `"func": ""` removed | An empty string is not an expression; without `func` the input value is used (2.2.11) |
| nyx | `typeEui` `fca84a0700000000` → `FCA84A0700000000` | The Type EUI is 16 upper-case hex digits (2.2.3, Table 3) |
| apollon-q | `TOF_Hist_Status`, `Tof_Hist_Distance`, `TOF_Peaks_Idx`, `Tof_Peaks_Num` were each described twice, once per `Histo_Type` branch; now described once, after the two type-1-only values, with condition `Histo_Type == 0 or 1` | Names are unique within a format description (2.2.7, 2.2.9). Bit positions and output are unchanged |
| apollon-q | the histogram conditions repeat the presence condition of `Histo_Type` | A condition reads only components that are present in the same telegram (2.2.12) |

Open points for Sentinum (left unchanged):

- **hyperion**: eight definitions used by profile 4 (`uint16_t_le`, `uint32_t_le`, `uint64_t_le`,
  `sint32_t_le`, `voltage_l1_le`, `voltage_l2_le`, `voltage_l3_le`, `frequency_le`) and the unused
  `sint16_t_le` set `"littleEndian": true` inside a big-endian format. The ALS sets
  byte order per format only (2.2.10), so profile 4 cannot be decoded as intended by a conforming
  decoder. It needs its own format or a different payload layout.
- **hyperion**: `u_l1`, `i_l1`, `p_l1_a`, `pf_l1`, `f` and others are each described up to four times,
  once per `profile`, at different positions (2.2.7). Unique names per profile, or one description per
  position, need Sentinum's choice of output names.
- **apollon-q**: `version` is `"2.0"`, the blueprint revision. `version` holds the version of the
  specification, `1.0.0` (2.2.3, Table 3); the registry file name follows `version`, so this change is
  left to the maintainers and Sentinum.

## MIOTY products without a published blueprint

Aion IO-Link MIOTY Adapter, Apollon-ZETA, Febris SCW and Neptun are MIOTY products for which Sentinum
publishes a payload description but no blueprint file. They are absent here rather than transcribed by
hand, because a transcription cannot supply a verified Type EUI.
