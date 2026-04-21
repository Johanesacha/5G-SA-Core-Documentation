# 📡 5G Standalone Core – Deployment Documentation

*Architecture reference & lessons learned from a hands-on Open5GS deployment (2025)*

## 🎯 Objective
Deploy a functional 5G SA core (AMF/SMF/UPF) to understand next-gen mobile infrastructure in resource-constrained environments.

## 🧱 Architecture Overview
```
[UE] ←→ [gNB/srsRAN] ←→ [Open5GS Core: AMF/SMF/UPF] ←→ [Internet]
```
- **Core Functions**: AMF (registration), SMF (session mgmt), UPF (data plane)
- **Subscriber DB**: MongoDB with test IMSI/KEY pairs
- **Validation**: Wireshark packet capture, ping tests, throughput analysis

## ⚙️ Key Commands (Reference)
```bash
# Install Open5GS dependencies
sudo apt install meson ninja-build git...

# Build & run core
meson build open5gs
ninja -C build
./build/src/mme/open5gs-mmed -c ./configs/mme.yaml
```

## 🐛 Troubleshooting Log
| Issue | Root Cause | Solution |
|-------|-----------|----------|
| UPF routing failed | GTP-U tunnel config | Added correct `dev` binding in `upf.yaml` |
| UE registration timeout | MongoDB URI format | Switched to `mongodb://localhost/open5gs` |

## 📚 Resources
- [Open5GS Docs](https://open5gs.org)
- [3GPP TS 23.501 Summary](link)
- Wireshark filter cheat sheet for 5G NGAP

> *Note: Original deployment files were lost due to hardware failure. This repo preserves architectural decisions, commands, and lessons for educational reuse.*
