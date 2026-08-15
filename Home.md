# TableCache

TableCache is a configurable FPGA L2 cache with AXI4 interfaces, cache maintenance, width adaptation, multiple replacement policies, and FPGA deployment flows. The [main repository](https://github.com/atmughrabi/TableCache) is the source of truth.

## Engineering references

| Topic | Document |
|---|---|
| FPGA integration | [FPGA_INTEGRATION.md](https://github.com/atmughrabi/TableCache/blob/main/doc/FPGA_INTEGRATION.md) |
| AXI and parameter contract | [INTERFACING.md](https://github.com/atmughrabi/TableCache/blob/main/doc/INTERFACING.md) |
| Internal architecture | [ARCHITECTURE.md](https://github.com/atmughrabi/TableCache/blob/main/doc/ARCHITECTURE.md) |
| Verification | [VERIFICATION.md](https://github.com/atmughrabi/TableCache/blob/main/doc/VERIFICATION.md) |
| Vivado AXI VIP | [AXI_VIP.md](https://github.com/atmughrabi/TableCache/blob/main/doc/AXI_VIP.md) |
| Deployment references | [deployment/README.md](https://github.com/atmughrabi/TableCache/blob/main/doc/deployment/README.md) |

## Wiki pages

- [[GRASP Policy]]
- [[UltraRAM Mode]]
- [[Resolved Issues]]

## Supported configuration envelope

| Parameter | Constraint |
|---|---|
| `LINES` | power of two, 2-65,536 |
| `WAYS` | at least 1 |
| `LINE_W` | 2, 4, 8, or 16 |
| `BLOCK_W` | 8-1024 bits; power-of-two bytes |
| `DB_LATENCY` | 1 or 2 |
| Read/write ID widths | equal, 1-15 |
| Address width | 32-64 bits |
| Address range | naturally aligned power of two |
| Victim entries | at least 2 |
| SDP banks | power of two dividing `LINES` |
| Cascade depth | 1-8 |

Invalid configurations fail during elaboration.
