# Using the OAM Client

The client inspects a running emulator and triggers events while it runs. It connects to `localhost:4000`, so the emulator needs `remote.enable: true` and both containers need `--network host`.

## Starting the client

Interactive:

```bash
docker run --rm -it --network host --entrypoint client lvdund/stormsim:latest
```

Single command:

```bash
docker run --rm -it --network host --entrypoint client lvdund/stormsim:latest list-ue
```

To keep CSV exports on the host, mount a directory and use it as the working directory:

```bash
mkdir -p out
docker run --rm -it --network host \
  -v "$(pwd)/out:/app/out" -w /app/out \
  --entrypoint client lvdund/stormsim:latest
```

## Contexts

| Context | Prompt | Enter with |
|---------|--------|------------|
| Root | `stormsim>` | default |
| UE | `stormsim:<msin>>` | `select-ue --msin <msin>` |
| gNB | `stormsim:<gnbId>>` | `select-gnb --gnbId <gnbId>` |

`help` lists the commands of the current context, `clear` clears the screen, and `exit` or `quit` goes back to root (or leaves the client from root).

## Output options

- **Tables** are the default.
- **CSV:** `--file <path>` (also `-f` on some root commands). At root, `--file auto` generates a timestamped name.
- **Watch:** `-w` / `--watch` refreshes every second; change the interval with `-n 500ms` or `--interval 2s`. Stop with Ctrl+C. It cannot be combined with `--file`.

## Root commands

| Command | Description | Flags |
|---------|-------------|-------|
| `list-ue` | List UE MSINs | `--state`, `--not-state`, `--last N`, `--level` |
| `list-gnb` | List gNB IDs | |
| `select-ue` | Enter a UE context | `--msin` |
| `select-gnb` | Enter a gNB context | `--gnbId` |
| `delay` | State-transition delay statistics across all UEs | `--domain MM\|SM`, `-f`, `--file` |
| `ho-delay` | Handover count and Path Switch delay | `-f`, `--f <path>` |
| `states` | UE state histogram per second (CSV only) | `--f <path>` |

`--state` and `--not-state` match substrings of the MM state: `Deregistered`, `DeregistrationInitiated`, `AuthenticationInitiated`, `RegisteredInitiated`, `Registered`.

```
stormsim> list-ue --state Registered
msin: - 0000000000
 - 0000000001
```

### `delay`

Columns: `Domain, From, To, Event, Count, MeanMs, StdDevMs, P1Ms, P5Ms, P25Ms, P50Ms, P75Ms, P95Ms, P99Ms, MinMs, MaxMs`. The `RegistrationE2E` row is the end-to-end registration time.

```
stormsim> delay
=== Global State Delay Statistics ===
Domain  From                    To                   Event             Count  MeanMs  StdDevMs  ...
------  ----                    --                   -----             -----  ------  --------
MM      Deregistered            RegisteredInitiated  InitRegistration  10000  12      4         ...
MM      RegistrationProcedure   Completed            RegistrationE2E   9987   145     22        ...
```

The CSV export adds a `timestamp` column.

### `ho-delay`

Without `-f`, shows the latest snapshot:

```
stormsim> ho-delay
=== Handover Delay (PathSwitch Req→Ack) ===
Metric                     Value
------                     -----
Total Completed Handovers  8420
Overall Mean Delay         47 ms
```

CSV columns: `timestamp, ho_count, delay_mean`.

### `states`

Writes `states-tracker-YYYYMMDD-HHMMSS.csv` unless a path is given.

```csv
Timestamp,Deregistered,Registered,PduSessionInactive,PduSessionActive
10:30:45,0,10000,0,9987
```

## UE commands

| Command | Description | Flags |
|---------|-------------|-------|
| `info` | `Name, Gnb, Hplmn, Snssai, RanNgapId, AmfNgapId, MMstate, ActiveSessions` | `--file` |
| `ssinfo` | PDU sessions: `Id, Dnn, Snssai, State, Address` | `--file` |
| `stats` | MM and SM transition counts | `--file`, `-w`, `-n` |
| `logs` | Buffered log, newest first: `Time, Level, Message` | `--last N` (default 50, `0` = all), `--level`, `--file` |
| `delay` | Individual transition delays: `Domain, From, To, Event, Count, DelayMs` | `--last N` (default 50), `--domain MM\|SM`, `--file` |
| `ps-create` | Establish a new PDU session | `--dnn`, `--sst`, `--sd` (all required) |

`logs` requires `logging.bufferlog: true`.

```
stormsim:0000000000> ssinfo
=== UE Sessions Info ===
Id  Dnn       Snssai     State                   Address
--  ---       ------     -----                   -------
1   internet  01/010203  PDUSessionActive State  10.60.0.1

stormsim:0000000000> ps-create --dnn internet --sst 1 --sd 010203
Session estalishment triggered
```

## gNB commands

| Command | Description | Flags |
|---------|-------------|-------|
| `info` | `Name, Plmn, Snssai, NgapAddr, GtpAddr` | `--file` |
| `logs` | Buffered gNB log | `--last N`, `--level`, `--file` |
| `list-amf` | Connected AMFs: `Name, Address, State, PLMNs, Slices` | `--file` |
| `count-ue` | Number of UEs on this gNB | `--file`, `-w`, `-n` |
| `list-ue` | MSINs on this gNB | `--file` |
| `release-ue` | Trigger a UE context release | `--msin` (required) |

```
stormsim:000001> list-amf
=== AMF Contexts ===
Name     Address              State      PLMNs   Slices
----     -------              -----      -----   ------
amf-001  192.168.1.110:38412  Connected  208/93  01/010203
```

`ps-create` and `release-ue` change the running emulation. All other commands are read-only.

## Common tasks

| Goal | Command |
|------|---------|
| Median registration time | `delay`, row `RegistrationE2E`, column `P50Ms` |
| Tail latency | `delay`, columns `P95Ms` / `P99Ms` |
| Registration progress | `list-ue --state Registered`, or `count-ue -w` on a gNB |
| Data for plotting | `delay -f`, `states`, `ho-delay -f` |
| Debug one UE | `logs --level debug --last 200` |
