# telecom-synthetic-data-generator

Seeded, labelled synthetic data for a domain. It is built from two inputs:

- **the domain's vocabularies** in samyama-ontologies (term builds are vendored under `tests/fixtures/ontology-build/`), so the data uses standard terms;
- **the domain's knowledge graph**, which supplies the real part to build on and the schema to emit.

The first pack is **telecom network operations**, for alarm correlation and root-cause analysis (RCA).

```
uv run sdg generate configs/telecom/small.yaml --out out/telecom-small     # ~2 s
uv run sdg validate out/telecom-small                                      # writes realism.json
```

## Principles

- **Seeded and reproducible.**
  - Output is a function of (pack version, config, seed). The same seed gives byte-identical files (tested).
  - Each stage draws from its own named random stream. Changing the alarm settings leaves the inventory untouched (tested).
- **Ground truth travels with the data.**
  - Every fault records its root resource, onset, any triggering change, and the alarms it caused (`CAUSED` edges, `ground_truth.jsonl`).
  - RCA methods are scored against it without a human.
- **Real where we can, synthetic where we must, labelled.**
  - Only the backbone is real: Internet Topology Zoo PoPs and links (CC BY 4.0).
  - Everything else carries `synthetic: true`. On GÉANT 2012 the synthetic share is 99.5%.
- **Standard vocabularies, checked.** Labels and enumerations bind to samyama-ontologies builds:
  - NORIA-O classes and probable causes;
  - RFC 8632 severities;
  - TMF642 / X.733 alarm types.
  - A term the vocabularies lack stops the run. `binding.json` records the build files used, with sha256.

## Telecom pack

**Inventory.** A Topology Zoo backbone is expanded:
- per PoP: two core routers, aggregation routers dual-homed to both, and access and radio (RAN) sites homed to aggregation;
- devices from fictional vendors, then cards and ports, then cabling.
- Backbone links land on core-router ports.

**Services and customers.** Mobile data per RAN site, broadband per access site, and enterprise VPNs across PoPs with primary and backup paths.

**Faults.** Card, device, port, software crash, config change (always preceded by a failed `Change`), fibre cut, and site power loss.

**Network state follows from the topology, not from a script:**
- down ports;
- loss of signal at the far ends;
- devices with no path to the NOC become unreachable;
- services whose ends are unreachable go out.

**Alarms come from those states, on the resource that would report them:**
- the root alarm, when the root can still speak;
- loss of signal;
- unreachable device;
- service alarms;
- neighbour-cell link failures on live radio sites near a dead one;
- reroute congestion.

**Noise:**
- missing alarms;
- flapping;
- duplicates;
- clock skew per device;
- background alarms.

**Incidents.** The NOC's grouping is imperfect: alarms are mis-grouped, duplicate incidents appear, and background alarms get attached.
- History incidents carry their resolution and notes; they are the retrieval corpus.
- Eval incidents carry only the opening note, never the cause.

**Runbooks.** One per alarm type and resource kind.

**Splits.**
- `history`: past incidents, resolved.
- `eval`: held out for scoring. Scenario kinds are `single`, `storm` (one fault, many alarms) and `overlap` (two faults in one region within 10 minutes).

Output (schema in telecom-kg `schema/telecom_noc.cypher`):

| File | What |
|---|---|
| `nodes.jsonl`, `edges.jsonl` | The NOC layer on the real backbone, in the samyama-research-kit / samyama-ontologies shape |
| `alarms.stream.jsonl` | Raise and clear events in time order, for replay into a live graph |
| `ground_truth.jsonl` | Per fault: type, root resources, onset, repair, change, alarms caused, window |
| `binding.json` | The ontology terms used and the builds they came from |
| `manifest.json` | Seed, config, input and output sha256, counts, synthetic share |
| `realism.json` | From `sdg validate`: conformance, realism figures, baseline scores |

## Measured on `configs/telecom/small.yaml` (GÉANT 2012, seed 20261019)

```
nodes 11,701 · edges 14,883 · 530 devices · 7,308 ports · 218 services
70 faults (30 history, 40 eval) · 1,617 alarms · 79 incidents · conformance errors 0
alarms per fault: median 3, p90 41, max 111 · peak 73 alarms/minute · background 47%
faults whose root raised an alarm: 47 of 70
```

**Baselines on the 38 eval incidents** (a hit is the root device, or the PoP for a site power loss):

| Method | top-1 | top-3 |
|---|---:|---:|
| earliest critical alarm | 0.632 | 0.711 |
| most-alarmed device | 0.368 | 0.579 |
| random alarmed device | 0.263 | 0.579 |
| most recent change | 0.237 | 0.237 |

- **Earliest critical alarm is strong here,** because a card failure or software crash usually reports itself.
- It fails where the root is silent: device failure, power loss, and overlapping faults.
- That is where a graph method has to earn its place. telecom-kg's RCA benchmark scores the engine's methods against these baselines.

## Calibration: assumed, not measured

No openly licensed real telecom alarm log was found. TeleLogs is gated and asks not to be redistributed; the AIOps Challenge 2020 data is non-commercial and not telecom.

- Every rate, delay and probability in `configs/telecom/*.yaml` is an **assumption**:
  - alarm emission per mechanism;
  - loss-of-signal and polling delays;
  - flapping, duplicates and clock skew;
  - background rate;
  - repair time;
  - redundancy.
- They are in config so a partner's data can replace them.
- Storm sizes are bounded by the topology. A fibre cut on GÉANT's redundant backbone raises only a few alarms. The largest storms come from a site power loss or a failure that cuts off many radio sites.

## Licences

- **Code:** Apache-2.0 (to be confirmed with the repo owner).
- **Topology:** Internet Topology Zoo, CC BY 4.0.
- **Vocabulary terms in the output:**
  - NORIA-O, BSD-4-Clause, © Orange: "This product includes software developed by Orange." Review of the advertising clause is pending (samyama-ontologies#9).
  - RFC 8632 / 8345, Simplified BSD.
  - TMF642, Apache-2.0.

## Issues

#1 tracking · #2 core · #3 network · #4 faults and alarms · #5 incidents, changes, runbooks (LLM text pending) · #6 validation.

## Third-party vocabularies

The ontology build under `tests/fixtures/ontology-build/` is derived from third-party
vocabularies and is **not our work**:

| Directory | Source | Licence |
|---|---|---|
| `noria-o/` | NORIA-O 0.3, Orange | BSD-4-Clause — carries `LICENSE.txt` and `NOTICE.md`; the advertising clause applies, see `telecom-kg/LICENCE-REVIEW-NORIA-O.md` |
| `ietf-alarms/` | RFC 8632 (alarm management YANG) | Simplified BSD (IETF Trust) |
| `ietf-network-topology/` | RFC 8345 (network topology YANG) | Simplified BSD (IETF Trust) |
| `tmf642/` | TM Forum TMF642 Alarm Management API | Apache-2.0 |

A derived redistribution of NORIA-O must retain its copyright notice, conditions and
disclaimer. It did not until 2026-10-21; `tests/fixtures/ontology-build/noria-o/NOTICE.md`
records that.


## Citing this

This generator is the artifact of *Every Alarm Has a Cause: An Open Generator of Telecom
Alarm Storms with Exact Root Causes, Bound to NORIA-O, RFC 8632 and TMF642*
(Mandarapu and Kunkunuru, 2026). The paper reports the benchmark, the baselines and the
realism study; this repository is the generator those numbers were produced from.
