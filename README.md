# StormSim

A **UE** and **gNodeB** emulator for testing, validating, and benchmarking **5G Core** control planes. StormSim establishes real NAS/NGAP signalling with a 5G Core such as [free5GC](https://github.com/free5gc/free5gc) or [Open5GS](https://github.com/open5gs/open5gs), and has been tested with up to 10,000 UEs + gNodeBs in a single run.

> **Release phase:** StormSim is currently being prepared for release, so it is **distributed as a Docker image only**. The source code in this repository is not yet complete and cannot be built from here.

<img width="2128" height="952" alt="image" src="https://github.com/user-attachments/assets/e5ff4a64-0239-4f0b-82db-077966381612" />

## Requirements

- A Linux host with Docker
- Linux kernel `5.4` – `6.1`, with the [gtp5g](https://github.com/free5gc/gtp5g) module built and loaded on the host
- A running 5G Core, with the test subscribers provisioned

## Run with Docker

```bash
docker pull lvdund/stormsim:latest
```

Edit `config/config.yml` to match your host IP, AMF address, and subscriber data, then start the emulator from the directory that contains `config/`:

```bash
docker run --rm -it \
  --privileged \
  --network host \
  -v "$(pwd)/config:/app/config:ro" \
  lvdund/stormsim:latest
```

While it is running, open the interactive client in a second terminal:

```bash
docker run --rm -it \
  --network host \
  --entrypoint client \
  lvdund/stormsim:latest
```

## Documentation

| Document | Contents |
| --- | --- |
| [Configuration](docs/how-to-config.md) | `config.yml` reference, scenarios, PCAP capture, recipes |
| [OAM client](docs/how-to-use-oam-client.md) | Commands, metrics, CSV export |
| [Fuzz test results](docs/fuzz-results.md) | Structure-aware NAS fuzzing against free5GC and Open5GS |

## Fuzz test results

Results of structure-aware NAS fuzzing against free5GC and Open5GS are now available: see the [summary](docs/fuzz-results.md) or download the raw data, [`FUZZ_TEST_RESULT.tar.xz`](FUZZ_TEST_RESULT.tar.xz).

## Contributors

- [lvdund](https://github.com/lvdund)
- [Phùng Kiều Hà](mailto:ha.phungthikieu@hust.edu.vn)
- [Thái Quang Tùng](https://github.com/reogac)

## License

[Apache License 2.0](LICENSE). StormSim uses free5GC's `gtp5g` for GTP tunnels and draws on the designs of UERANSIM and PacketRusher.
