# Open work

What is not done yet, for contributors. The [limitations](../reference/limitations.md) describe
the same gaps from a user's point of view; the [design decisions](decisions.md) list the open
questions that real captures should answer.

## Real captures and hardware

- Validate the analysis, the ENI reader and direction inference on captures from several
  masters (TwinCAT, EtherCrab, SOEM/IgH) and from a tap, and answer the open questions in the
  [design decisions](decisions.md).
- Run the lab inputs (`flowlab pdi-fit`, `flowlab policy`) on the Verdin/LAN9252 rig and a real
  master, then commit a calibrated bulk-transfer report next to the placeholder one.
- Run live capture (`flowlab capture`, the Live view) on Linux and Windows; on macOS it has
  captured an EK1100 and the emulated slave behind it.
- Run the lab master on Linux and then Windows, and answer its open questions in the
  [design decisions](decisions.md). From macOS it has run against an EK1100 (scan, a cyclic
  run), against the [emulated slave](../guide/slave.md) on a cable and behind the EK1100 (scan,
  a cyclic run, FoE, CoE and EoE both ways), and against a LAN9252 slave behind an EK1100 and
  EK1122 (scan, CoE, EoE both ways, the gateway); EtherCrab's Linux socket has not
  run yet, and no Windows run is recorded here.
- That LAN9252 slave does not reach SAFE-OP under EtherCrab (`run`, `transfer --op`: state
  transition timeout). Read its AL status code after the attempt and EtherCrab's PDO mapping
  over CoE, then run `run` and `transfer --op` there.
- Emulated slave: several slaves on one port (a line of ESC models, each incrementing ADP and
  adding to the working counter), distributed clocks, the three-buffer mode, a configurable
  processing delay, and a Windows build (Npcap).
- Lab master: load a `MeasuredTransfer` into the UI's Compare view next to a simulated run;
  several slaves and transfers at once (the policies' multi-slave behaviour); distributed
  clocks in `run`.
- Gateway: a host network interface (utun on macOS, tap on Linux, needs root) next to the port
  forwards, so the master's host's own TCP/IP stack talks to the slave; UDP forwards. (On the
  slave's side, `pdi-slave --eoe-bridge` already hands EoE to the host's stack.)
- FlowLab VoE in a slave stack (SOES on the LAN9252), so its fewer acknowledgements are
  measured against a real PDI; VoE conversations in `flowlab-synth`; VoE goodput in the
  Compare view.
- Lab master: more than one mailbox frame in flight. On a host whose round trip is hundreds of
  microseconds (a USB adapter, a userspace slave), the round trip per message, not the link,
  limits every protocol.
- PDI slave: the SyncManager repeat request, process data (SAFE-OP, OP), interrupt-driven
  polling (the LAN9252's IRQ pin). A full "mailbox out" message is read in two FIFO commands
  (the first 64 bytes, then the rest); reading the whole buffer when the last message was long
  would save one. Each spidev transfer costs about 40 µs on the Verdin iMX8MP, more than its
  bytes at 20 MHz: a kernel driver (or ESC access from the M7 core) would remove most of it,
  and is the next lever for TCP over EoE beyond about 400 kB/s.
- Run `flowlab pdi-bench` with all sizes on the Verdin/LAN9252 (`--allow-writes`, both
  `--spi-tuning stack` and `fast`) and store the fits in a `lab.json`.
- `pdi-phy` on a carrier whose firmware forces the PHYs: confirm that `--autoneg` lets a USB
  adapter link on both ports, and whether the slave's application sets the PHYs again on start.
- PDI profiling of the real stack: a converter from kernel SPI trace events (ftrace/`trace-cmd`
  `spi:spi_transfer_start`/`stop`) of the running slave application to PDI timing samples for
  `flowlab pdi-fit`, grouping the transfers of one ESC access.
- Live capture: NIC hardware timestamps (`tcpdump -j`), ring files for long captures.

## Analysis

- `flowlab policy` reads `flowlab master transfer --policy fixed-quota:2` from its capture as
  "opportunistic 47 %": the master sends the write and the read of a cycle in two frames, which
  the fixed-quota signature (one frame) does not match. Make the two agree.
- `flowlab policy` on a transfer in PRE-OP: without process data there is no cyclic stream to
  count cycles by, so it finds no pattern. Use the master's cycle grid from the mailbox frames.

- Tell a master's start-up register polling from cyclic streams. On a capture of `flowlab
  master run`, EtherCrab's EEPROM reads (FPRD/FPWR of the SII registers `0x0502` and `0x0508`)
  form three short "streams" with missed-cycle and jitter warnings.
- SDO Information and SoE transactions; AoE beyond the header.
- Mailbox status polled through a logically mapped SyncManager status bit.
- Distributed clocks: propagation delay, drift, sync error.
- Capture probes with their own headers and hardware timestamps (ET2000-style).

## Simulator and studies

- TCP over EoE (acknowledgements, windows, retransmission) and VoE, with the slave stack's
  time per mailbox message and per Ethernet frame as parameters; the
  [measured TCP results](../studies/bulk-transfer/lab-results.md#tcp-over-eoe) give both for
  FlowLab's slave application.
- Priority and weighted mailbox policies.
- The bulk-transfer study's application session protocol.
- A `SimSpec` of an existing segment in one step: from the planner, an ENI, a `master scan` or a
  capture's stations and mailbox sizes.
- Local optimisation beyond grid and Latin hypercube sampling for large sweeps.

## UI

- Upstream `HexView` and `StateTimeline` to lab-ui.
- An item editor for arrays of objects in `@vitavision/forms`.
