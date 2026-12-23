# Configuring StormSim

StormSim is configured by a single YAML file. The container reads `/app/config/config.yml` by default.

## Running with a config

Three reference configs ship in `config/`:

| File | Purpose |
|------|---------|
| `config.yml` | Minimal single-UE example |
| `free5gc.yml` | Multi-gNB scale test against free5GC |
| `open5gs.yml` | Multi-gNB scale test against Open5GS |

To use a file other than `config.yml`, pass the command explicitly:

```bash
docker run --rm -it --privileged --network host \
  -v "$(pwd)/config:/app/config:ro" \
  lvdund/stormsim:latest \
  emulator -c /app/config/free5gc.yml
```

To capture N2 signalling (including N1 NAS) to a PCAP file, mount a writable directory and add `--pcap`:

```bash
mkdir -p out
docker run --rm -it --privileged --network host \
  -v "$(pwd)/config:/app/config:ro" \
  -v "$(pwd)/out:/app/out" \
  lvdund/stormsim:latest \
  emulator -c /app/config/config.yml --pcap /app/out/capture.pcap
```

For built-in configuration help:

```bash
docker run --rm lvdund/stormsim:latest emulator --config-help
```

## Top-level blocks

| Block | Required | Purpose |
|-------|----------|---------|
| `gnodeb` | yes | gNB interfaces and identities |
| `defaultUe` | yes | Baseline UE subscription and security profile |
| `amfif` | yes | AMF endpoints |
| `scenarios` | yes | UE groups and their event sequences |
| `rlink` | no | Radio-link delay and loss |
| `remote` | no | OAM HTTP server |
| `logging` | no | Buffered per-UE / per-gNB logs |
| `loglevel` | no | Log verbosity |

Loading rules:

- Parsing is strict: an unknown field or a wrong type (such as a quoted number) stops startup.
- Hostnames in `amfif`, `gnodeb.controlif.ip`, and `gnodeb.dataif.ip` are resolved at startup. Only IPv4 is accepted.
- The log level is `info` during startup and switches to `loglevel` just before scenarios run.

## `gnodeb`

```yaml
gnodeb:
  controlif: { ip: "192.168.1.10", port: 9487 }   # N2
  dataif:    { ip: "192.168.1.10", port: 2152 }   # N3
  listGnbs:
    - gnbid: "000001"
      tac: "000001"
      plmn: { mcc: "208", mnc: "93" }
      slicesupportlist:
        - { sst: "01", sd: "010203" }
```

| Field | Meaning |
|-------|---------|
| `controlif.ip`, `controlif.port` | Base N2 endpoint |
| `dataif.ip`, `dataif.port` | Base N3 GTP-U endpoint |
| `listGnbs[].gnbid` | 6-digit gNB ID, referenced by `scenarios[].gnbs` |
| `listGnbs[].tac` | Tracking Area Code, 6 digits |
| `listGnbs[].plmn` | `mcc` and `mnc` |
| `listGnbs[].slicesupportlist[]` | `sst` and optional `sd` |

Ports increase by one per gNB: gNB number `i` (starting at 0) uses `port + i` on both N2 and N3. Make sure the whole range is free and reachable from the core.

Handover events need at least two gNBs.

## `defaultUe`

```yaml
defaultUe:
  msin: "0000000000"
  key:  "8baf473f2f8fd09487cccbd7097c6862"
  op:   "8e27b6af0e692e750f32667a3b14605d"
  amf:  "8000"
  sqn:  "00000000"
  dnn:  "internet"
  routingindicator: "0000"
  hplmn:  { mcc: "208", mnc: "93" }
  snssai: { sst: 01, sd: "010203" }
  integrity: { nia0: false, nia1: false, nia2: true, nia3: false }
  ciphering: { nea0: true,  nea1: false, nea2: true, nea3: false }
  timers:
    t3510: false
    t3512: false
  delay: 100
```

These values must match the subscribers provisioned in your core, or authentication fails.

| Field | Meaning |
|-------|---------|
| `msin` | 10-digit MSIN of the first UE; incremented for each further UE |
| `key` | Permanent key K (32 hex characters) |
| `op` / `opc` | Set one of the two; `opc` wins if both are present |
| `amf` | Authentication Management Field, usually `"8000"` |
| `sqn` | Initial sequence number |
| `dnn` | DNN requested for PDU sessions |
| `routingindicator` | 4-digit routing indicator |
| `hplmn` | Home PLMN (`mcc`, `mnc`) |
| `snssai` | Requested slice (`sst`, optional `sd`) |
| `integrity` | Advertised algorithms `nia0`–`nia3` |
| `ciphering` | Advertised algorithms `nea0`–`nea3` |
| `delay` | Milliseconds between consecutive UEs in a group; `0` starts all at once |

SUCI concealment is not active yet: the Null-Scheme is used even if `protectionScheme`, `homeNetworkPublicKey`, or `homeNetworkPublicKeyID` are set.

### Timers

Set a timer to `false` to disable it. A timer that is omitted is enabled.

| Timer | Default duration | Purpose |
|-------|------------------|---------|
| `t3510` | 15 s | Registration request guard |
| `t3511` | 10 s | Registration retry |
| `t3502` | 12 min | Backoff after repeated registration failures |
| `t3512` | 54 min | Periodic registration update |
| `t3516` | 30 s | RAND / RES* storage |
| `t3519` | 60 s | SUCI freshness |
| `t3520` | 15 s | Authentication failure guard |
| `t3580` | 16 s | PDU session establishment retry |
| `t3582` | 16 s | PDU session release retry |

For large tests, consider disabling timers to avoid retransmission storms when the core is slow.

## `amfif`

```yaml
amfif:
  - { ip: "192.168.1.110", port: 38412 }
```

A list of AMF N2 (SCTP) endpoints. The standard port is `38412`. Every gNB connects to every listed AMF.

## `scenarios`

Each entry is a UE group. Groups run concurrently, and each UE in a group goes through `ueEvents` in order.

```yaml
scenarios:
  - nUEs: 100
    gnbs: ["000001"]
    ueEvents:
      - event: "RegisterInit Event"
      - event: "PduSessionInit Event"
        delay: 2
```

| Field | Meaning |
|-------|---------|
| `nUEs` | Number of UEs in the group |
| `gnbs` | gNB IDs the group may use; at least one must exist |
| `ueEvents` | Ordered list of events |

MSINs are assigned consecutively across groups. With two groups of 100 UEs starting at `0000000000`, the second group begins at `0000000100`.

### Event fields

| Field | Applies to | Meaning |
|-------|------------|---------|
| `event` | all | Event name (required) |
| `delay` | all | Seconds to wait after the previous step |
| `register_type` | `RegisterInit` | `0` initial, `1` emergency |
| `deregister_type` | `DeregistraterInit` | `0` normal, `1` switch-off |
| `pdu_session_type` | `PduSessionInit` | `0` initial, `1` emergency |
| `number_pdu_sessions` | `PduSessionInit` | Sessions to create, 1–16 |
| `params` | all | Optional list of integer parameters |

### Events

Names must match exactly, including the ` Event` suffix and the spelling `DeregistraterInit`.

| Event | Effect |
|-------|--------|
| `RegisterInit Event` | Register |
| `DeregistraterInit Event` | Deregister |
| `ServiceRequestInit Event` | Service request |
| `PduSessionInit Event` | Establish PDU sessions |
| `DestroyPduSession Event` | Release PDU sessions |
| `XnHandover Event` | Xn handover |
| `N2Handover Event` | N2 handover |
| `IdleInit Event` | Move to idle |
| `Terminate Event` | Graceful teardown |
| `Kill Event` | Forced teardown |

Handover events apply only to UEs in the `Registered` state, and move them among the group's `gnbs`.

## `rlink`

```yaml
rlink:
  delay_ms: 50       # random 0–50 ms per NAS message; 0 disables
  loss_ratio: 0.05   # 5 % drop probability; 0.0 disables
```

Impairment is currently **not applied during the initial scenario phase**, so do not rely on this block to degrade a `ueEvents` run.

## `remote`

```yaml
remote:
  enable: true
  ip: "0.0.0.0"
  port: 4000
```

Starts the HTTP server used by the [OAM client](how-to-use-oam-client.md). The client connects to `localhost:4000`. The API can trigger events, so on untrusted networks bind it to `127.0.0.1`.

## `logging` and `loglevel`

```yaml
logging:
  bufferlog: true
  ueLogBufferSize: 256
  gnbLogBufferSize: 256
loglevel: info
```

| Field | Meaning |
|-------|---------|
| `bufferlog` | Keep in-memory logs readable through the client's `logs` command |
| `ueLogBufferSize` | Entries per UE; `0` means 50 |
| `gnbLogBufferSize` | Entries per gNB; `0` means 100 |
| `loglevel` | `trace`, `debug`, `info`, `warn`, `error`, `fatal`, `panic` |

## Recipes

### Large scale test

- Use many gNBs and one scenario group per gNB, for example 20 groups × 500 UEs.
- Disable timers, set `bufferlog: false`, and set `loglevel: warn` or `error`.
- Keep `defaultUe.delay` around 50–100 ms to avoid a registration burst.

### Handover test

```yaml
scenarios:
  - nUEs: 50
    gnbs: ["000001", "000002"]
    ueEvents:
      - event: "RegisterInit Event"
      - event: "PduSessionInit Event"
        delay: 3
      - event: "XnHandover Event"     # or "N2Handover Event"
        delay: 10
```

### Readable NAS in a PCAP

Advertise only null ciphering while keeping integrity protection, then run with `--pcap`. The core must allow `NEA0`.

```yaml
defaultUe:
  ciphering: { nea0: true }
  integrity: { nia2: true }
```
