# canforge

This is my CAN bus toolkit, written in C++17 with no dependencies. It reads the database
files that say what a car's CAN messages mean, decodes and encodes them bit for bit,
simulates a bus full of ECUs, speaks the diagnostic protocols a workshop uses, flashes
firmware, and generates C code for microcontrollers. I wrote and tested all of it
without touching a single piece of CAN hardware.

[![ci](https://github.com/TheModelStudent/canforge/actions/workflows/ci.yml/badge.svg)](https://github.com/TheModelStudent/canforge/actions/workflows/ci.yml)
![C++17](https://img.shields.io/badge/C%2B%2B-17-blue)
![tests 434](https://img.shields.io/badge/tests-434%20passing-brightgreen)
![licence MIT](https://img.shields.io/badge/licence-MIT-blue)

## What this is

If you've never looked inside one, a car is thirty to a hundred small computers, called
ECUs (electronic control units), that have to agree with each other. The engine
controller knows the crankshaft speed, the dashboard needs to draw it, and the
transmission needs it to decide when to shift. CAN (Controller Area Network) is the wire
they share: two wires, invented at Bosch in the 80s, in every vehicle built since the
mid-90s and in a lot of industrial and agricultural machinery besides.

The catch is that CAN messages don't describe themselves. A frame is an identifier plus
up to eight bytes of data (64 with CAN FD), and what those bytes mean lives in a
separate database file: which signal starts at which bit, how wide it is, which byte
order it uses, what to multiply the raw number by, and what unit comes out the other
end. That format is DBC, which Vector Informatik defined and never fully published.

Getting the bit extraction right is more or less the whole job. Little-endian signals
are easy. Big-endian is where people get it wrong, because the start bit is the most
significant bit and the signal grows toward lower bit numbers, so it isn't one
continuous run in the obvious numbering. I wanted to write that properly, from the spec,
and then prove it was right instead of assuming so.

That turned into everything else here: something to generate realistic traffic to
decode, then the diagnostic protocols that ride on top, then a way to watch it all
happen, and finally the tools an ECU project needs.

## Where it fits: the CAN half of btms-ecu

I built version 0.1.0 as a toolkit on its own. Everything after it, versions 0.2.0 to
0.6.0, grew next to [btms-ecu](https://github.com/TheModelStudent/btms-ecu), my battery
thermal management ECU (STM32H743, FreeRTOS) that runs in Renode inside a simulated
electric car on a virtual CAN bus. Every part of canforge has a job there:

| canforge | In btms-ecu |
| --- | --- |
| `gen-c` | `services/com/btms_com.c`, the ECU's whole CAN layer, from `dbc/btms.dbc`; `gen-c --raw` the sensor node's (an ATmega328P with no floating point). CI regenerates both and fails on any difference |
| `sim` | plays the vehicle controller (`sim/canforge/vcu.cfg`), and loads the bus in scenario S08 |
| `dash` | the dashboard pane of `sim/run_vehicle.sh --tmux` and of btms-ecu's demo recording |
| `diag` | trouble codes, data identifiers and runtime statistics, with the ECU's DID file `dbc/btms_dids.json` |
| `flash` | every firmware update the ECU's tests make: a good release, a corrupt or unsigned one refused, a hanging one rolled back, an update while parked (`--vcu-standby`) |
| the libraries | the second, independent implementation the ECU's host tests check its own ISO-TP, UDS and signal packing against |

The other tool behind btms-ecu is [avrcore](https://github.com/TheModelStudent/avrcore),
my ATmega328P emulator, which runs the car's cell sensor node.

You can see `canforge dash` at work in btms-ecu's demo. It's the top-left pane, decoding
the car's CAN traffic live, while the other panes show the ECU's log, the battery model,
and a tester breaking a sensor and updating the ECU's firmware:

![canforge dash in the btms-ecu demo](https://raw.githubusercontent.com/TheModelStudent/btms-ecu/main/docs/img/demo.gif)

## Try it

If you want to follow along, build it first:

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo && cmake --build build
```

I'd start by looking inside a database. Each signal line reads `start bit|length @byte
order sign (factor,offset) [min|max] unit`, where `@1` means Intel (little-endian) and
`@0` means Motorola (big-endian):

```console
$ ./build/cli/canforge info --database dbc/tests/data/powertrain.dbc
version   1.0 canforge powertrain example
nodes     4
messages  4
signals   16

100  EngineData                8 bytes  ECM
    EngineSpeed                  0|16@1+  (0.125,0) [0|8031.88] rpm
    EngineCoolantTemp           16|8 @1+  (1,-40) [-40|215] degC
    ThrottlePosition            24|8 @1+  (0.4,0) [0|100] %
    ...
200  TransmissionData          8 bytes  TCM
    GearActual                   7|4 @0+  (1,0) [0|15]
    GearTarget                   3|4 @0+  (1,0) [0|15]
    OutputShaftSpeed            15|16@0+  (0.25,0) [0|16383.8] rpm
    ...
```

Then you can drive a simulated car for eight seconds, log every frame, and decode the
log:

```console
$ ./build/cli/canforge sim --config sim/tests/data/vehicle.cfg \
      --database dbc/tests/data/powertrain.dbc --virtual --duration 8 --quiet --log run.log
canforge sim: 3 nodes on the virtual bus at 500000 bit/s
canforge sim: 2002 frames in 8.0 s, bus load 7.3%

$ ./build/cli/canforge dump --log run.log --database dbc/tests/data/powertrain.dbc
    ...
      7.993000  vcan0  100  [8]  EngineData
      EngineSpeed                 5772.0000 rpm
      EngineCoolantTemp             27.0000 degC
      ThrottlePosition              60.0000 %
      EngineTorque                  51.3000 Nm
      IdleActive                     0.0000
      FuelRate                       0.6000 l/h
      7.995000  vcan0  200  [8]  TransmissionData
      GearActual                     1.0000
      GearTarget                     1.0000
      OutputShaftSpeed             428.7500 rpm
      OilTemperature                25.0000 degC
      TorqueRequest                 51.3000 Nm
2002 frames
```

You can also watch the same car live, or flash firmware onto a simulated ECU over UDS:

```sh
./build/cli/canforge dash --config sim/tests/data/vehicle.cfg \
    --database dbc/tests/data/powertrain.dbc --virtual

head -c 2048 /dev/urandom > firmware.bin
./build/cli/canforge uds --virtual --download firmware.bin
```

```
ReadDataByIdentifier VIN           ok
  VIN                              CANFORGE0SIM00001
ReadDTCInformation                 ok
  DTC                              P0103-01  testFailed, confirmedDTC
  DTC                              P0117-16  pendingDTC
  DTC                              U000A-00  confirmedDTC, warningIndicatorRequested

flashing 2048 bytes from firmware.bin
DiagnosticSessionControl prog      ok
SecurityAccess requestSeed         ok
SecurityAccess sendKey             ok
RoutineControl eraseMemory         ok (after responsePending)
RequestDownload                    ok
TransferData 2048 / 2048 bytes
RequestTransferExit                ok
RoutineControl checksum            ok
checksum from ECU 0x00040A4D, expected 0x00040A4D: match
```

I made `--virtual` use the in-process bus, so you don't need `sudo`, the `vcan` kernel
module or a CAN interface for any of that. If you'd rather use a real Linux interface:

```sh
sudo modprobe vcan && sudo ip link add dev vcan0 type vcan && sudo ip link set up vcan0
./build/cli/canforge sim --config sim/tests/data/vehicle.cfg \
    --database dbc/tests/data/powertrain.dbc --bus vcan0

# in a second terminal: the dashboard as a passive listener on the same interface
./build/cli/canforge dash --config sim/tests/data/vehicle.cfg \
    --database dbc/tests/data/powertrain.dbc --bus vcan0
```

Without `--virtual` the dashboard doesn't run the config's nodes itself. It just shows
whatever is on the wire, decoded with the config's database, so you can use it as a bus
monitor next to real or simulated ECUs it knows nothing else about.

## How a signal sits in a frame

This is the problem I started the whole project from. Take the two bytes `01 23` and
read a 12-bit signal out of them, once in each byte order. The numbers in the grids say
which bit of the signal's value lives in each bit of the frame, where 0 is the least
significant bit and 11 the most significant:

Intel, `4|12@1+` (start bit 4):

| | bit 7 | bit 6 | bit 5 | bit 4 | bit 3 | bit 2 | bit 1 | bit 0 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| byte 0 = `01` | 3 | 2 | 1 | **0** (start) | · | · | · | · |
| byte 1 = `23` | **11** | 10 | 9 | 8 | 7 | 6 | 5 | 4 |

Motorola, `3|12@0+` (start bit 3):

| | bit 7 | bit 6 | bit 5 | bit 4 | bit 3 | bit 2 | bit 1 | bit 0 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| byte 0 = `01` | · | · | · | · | **11** (start) | 10 | 9 | 8 |
| byte 1 = `23` | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |

The Intel signal reads `0x230` and the Motorola one reads `0x123`. In Intel the start
bit is the least significant bit, and the signal climbs up through byte 0 and on into
byte 1. In Motorola the start bit is the most significant bit. The signal walks down to
bit 0 and then jumps to bit 7 of the next byte, so its bits in DBC numbering are 3, 2,
1, 0, 15, 14 and so on down to 8, which is the zig-zag people trip over.

I got rid of the zig-zag by renumbering. A Motorola bit at byte b, bit n gets the
position b × 8 + (7 − n), and in that numbering every Motorola signal is one straight
run, just as every Intel signal already is. From there both byte orders go through the
same extraction code, a word at a time. Both grids above are cases I worked out by hand
in `core/tests/test_signal_golden.cpp`.

## How it fits together

I split the code into small libraries. A lower layer never knows about a higher one, and
the CMake link graph enforces that, instead of a comment asking politely.

```mermaid
graph BT
    core["<b>core/</b><br/>Frame · CanId · signal codec<br/>Message · Database<br/><i>no dependencies</i>"]
    text["<b>text/</b><br/>Source · Lexer<br/>Diagnostics"]
    transport["<b>transport/</b><br/>IBus · SocketCAN · VirtualBus<br/>candump · ASC · BLF · inflate"]
    isotp["<b>isotp/</b><br/>ISO 15765-2"]
    dbc["<b>dbc/</b><br/>DBC parser and writer"]
    codegen["<b>codegen/</b><br/>DBC to C: gen-c"]
    uds["<b>uds/</b><br/>ISO 14229 client"]
    sim["<b>sim/</b><br/>sources · plant · ECUs<br/>faults · UDS server"]
    tuimodel["<b>tui/ViewModel</b><br/>headless, testable"]
    tui["<b>tui/Dashboard</b><br/>ftxui"]
    cli["<b>cli/</b><br/>canforge"]

    text --> core
    transport --> core
    isotp --> core
    dbc --> core
    dbc --> text
    codegen --> core
    uds --> isotp
    uds --> transport
    tuimodel --> core
    tuimodel --> transport
    sim --> core
    sim --> text
    sim --> transport
    sim --> isotp
    sim --> uds
    tui --> tuimodel
    cli --> dbc
    cli --> codegen
    cli --> sim
    cli --> uds
    cli --> tui

    classDef nodep fill:#14532d,stroke:#22c55e,color:#fff
    classDef dep fill:#1e3a5f,stroke:#3b82f6,color:#fff
    classDef ui fill:#5c3317,stroke:#f59e0b,color:#fff
    class core nodep
    class text,transport,isotp,dbc,codegen,uds,sim dep
    class tuimodel,tui,cli ui
```

Two parts of that picture are worth explaining. `isotp` depends only on `core` because
it's a pure state machine, driven by `on_frame()` and `poll(now)`, that never touches a
bus at all. That is also why every one of its timeouts can be tested to the microsecond
against a fake clock. And `text/` exists because the simulator's config parser wanted
the same scanner the DBC parser uses. Making `sim/` link a whole DBC parser just to read
its own config file seemed silly, so I moved the shared parts down a layer.

None of the library layers has a dependency. GoogleTest and ftxui (the terminal UI
library) are fetched by CMake, and only the tests and the dashboard ever see them.

## What's in it

### Signals and frames

The codec handles classic CAN and CAN FD, 11- and 29-bit identifiers, both byte orders,
1 to 64 bits at any offset, signed and unsigned, IEEE floats via `SIG_VALTYPE_`, scaling
and offsets, and value tables. An out-of-range identifier won't compile if it's a
constant and won't construct if it isn't. The codec never allocates memory, and I have a
test that proves it by replacing the global `operator new` with one that aborts.

### DBC

I wrote a parser and a writer, with simple and extended (`SG_MUL_VAL_`) multiplexing,
attributes, comments and value tables. I made the errors come out looking like compiler
errors, with a line, a column, the offending token and a caret under it, because a
40,000-line database from a supplier is impossible to debug otherwise:

```console
$ ./build/cli/canforge info --database dbc/tests/data/bad_byte_order.dbc
dbc/tests/data/bad_byte_order.dbc:40:14: error: byte order must be 0 (Motorola) or 1 (Intel) (found '7')
 40 |  SG_ S : 0|8@7+ (1,0) [0|255] "" A
    |              ^

1 error, 0 warnings
```

It also tolerates the things real files do (byte order marks, Windows line endings,
Latin-1, missing semicolons, `3PMS` as a node name), and I commented each tolerance
where it's handled, naming the tool that produces it.

### A bus that behaves like a bus

My virtual bus models bit timing and arbitration. A frame occupies the bus for as many
microseconds as its length and worst-case bit stuffing say it should: 135 bits for a
standard 8-byte frame, which is 270 µs at 500 kbit/s. When two nodes start transmitting
at the same moment, the lower identifier wins, and the loser keeps its frame and tries
again, the way a real CAN controller does:

```mermaid
sequenceDiagram
    participant A as Node A (sends 0x200)
    participant Bus as virtual bus
    participant B as Node B (sends 0x100)
    Note over A,B: both start a frame at the same moment
    B->>Bus: 0x100 wins arbitration (lower identifier)
    A--xBus: 0x200 loses, keeps its frame at the head of its queue
    Note over Bus: busy for 270 µs (135 bits at 500 kbit/s)
    A->>Bus: 0x200 goes out next
```

That's enough to reproduce priority starvation on demand, which is the whole reason I
modelled it: a node with a high identifier that keeps losing to busier, lower ones. Time
on the virtual bus is simulated, so the tests are deterministic and take no wall-clock
time.

### Logs

canforge reads and writes candump and Vector ASC logs, and reads BLF. BLF meant writing
a DEFLATE decompressor from scratch, since I don't allow the library layers a zlib
dependency, and BLF is the format real automotive logs arrive in.

### Diagnostics

A UDS message (Unified Diagnostic Services, ISO 14229, the protocol a workshop tester
uses) is often longer than the 8 bytes a CAN frame holds. ISO-TP (ISO 15765-2) is the
transport layer that splits it into numbered frames and joins them again. This is what
reading the vehicle ID from my btms-ecu looks like on the wire:

```mermaid
sequenceDiagram
    participant T as tester (sends on 0x7E0)
    participant E as ECU (answers on 0x7E8)
    T->>E: 03 22 F1 90 (Single Frame: 3 bytes, "read DID F190")
    E->>T: 10 14 62 F1 90 57 42 54 (First Frame: 0x014 = 20 bytes in total)
    T->>E: 30 00 00 (Flow Control: go on, no block limit, no gap)
    E->>T: 21 4D 53 44 45 53 4B 30 (Consecutive Frame 1)
    E->>T: 22 30 30 30 30 30 30 31 (Consecutive Frame 2)
    Note over T: reassembled: 62 F1 90 + "WBTMSDESK00000001"
```

My ISO-TP covers segmentation, flow control, the `FF_DL = 0` escape for transfers over
4095 bytes, and STmin (the minimum gap between frames) down to 100 µs. On top of it I
built a UDS client covering ten services, including a complete firmware download
verified byte by byte against a simulated ECU. `BusLink` runs that client on any bus
behind `IBus`, which is what lets `canforge diag` talk to a real ECU over SocketCAN. A
small JSON reader I wrote, with no dependency like everything else, loads the DID
descriptions it decodes responses with.

Point `diag` at an ECU that speaks UDS and it becomes a workshop tester. It carries out
your actions in the order you give them, and every exchange goes through the same
poll-driven client my tests use:

```sh
./build/cli/canforge diag --bus vcan0 --read-did F190 --read-dtc
./build/cli/canforge diag --bus vcan0 --session extended --unlock --write-did 0200=3C
./build/cli/canforge diag --bus vcan0 --read-did 0100 --did-file dids.json
```

```
read 0100 Temperatures
  coolant                  25.2 degC
  cell 1                   26.0 degC
read-dtc mask FF           1 DTC
  P1A23-00  0x2F  testFailed, testFailedThisOperationCycle, pendingDTC, confirmedDTC, testFailedSinceLastClear
```

What the bytes of a data identifier mean is the ECU's business, so I didn't compile it
in. You pass `--did-file` with a JSON file that lists each identifier's fields (offset,
size, factor, offset, unit, named values), and one generic decoder prints them. Without
the file you get the bytes in hex. I described the format at the top of
[`uds/include/canforge/uds/DidFile.hpp`](uds/include/canforge/uds/DidFile.hpp).

### Flashing an ECU

If your ECU has an A/B bootloader (two firmware slots, so one can run while the other is
written), `flash` runs a whole update for you. It reads a release package, a folder with
`manifest.json` and one image per slot, asks the ECU which slot it runs from, and sends
the image built for the other one:

```mermaid
sequenceDiagram
    participant F as canforge flash
    participant A as ECU application
    participant B as ECU bootloader
    F->>A: 10 03, 85 02, 28 03 01 (extended session, DTCs and cyclic messages off)
    F->>A: 10 02 (programming session)
    A->>B: restarts into the bootloader
    F->>B: 3E 00 until it answers (at most 3 s)
    F->>B: 22 F189, 22 F1A0 (bootloader version, active slot)
    F->>B: 27 01 / 27 02 (seed and key)
    F->>B: 31 01 FF00 (erase the free slot)
    F->>B: 34 (request download)
    loop every block
        F->>B: 36 n + block (no answer: same block again, up to 3 sends)
    end
    F->>B: 37 (transfer exit)
    F->>B: 31 01 FF01 (check the image)
    F->>B: 11 01 (restart)
    B->>A: the new release starts on trial
    F->>A: 22 F189, 22 F1A0 until it runs and confirms itself (up to 15 s)
```

Each step prints one line, and a negative response ends the run with the name of the
error code (NRC). I added the re-send of an unanswered block because of btms-ecu, where
one update in five was failing because a stalled simulator lost a frame. ISO 14229-1
allows a repeated block, and the bootloader already ignored duplicates.

```sh
./build/cli/canforge flash --bus vcan0 --package dist/btms-0.5.1
./build/cli/canforge flash --bus vcan0 --package spoiled/ --expect-reject   # a test: the ECU must refuse it
./build/cli/canforge flash --bus vcan0 --vcu-standby --package dist/btms-1.0.1
```

The BTMS ECU accepts an update only while the vehicle is parked, which means while its
vehicle controller commands STANDBY. Otherwise it answers the programming request with
`0x22` (conditions not correct). `--vcu-standby` plays that controller for as long as
the update runs: `VCU_Cmd` (0x100) every 100 ms, mode STANDBY, with its alive counter
and CRC. It refuses to start if another node already sends 0x100, so stop `canforge sim`
first. You'll find the package layout and the exact request sequence at the top of
[`cli/src/Flash.hpp`](cli/src/Flash.hpp).

### C code generation

Firmware on a microcontroller can't link a DBC parser, so I wrote `gen-c` to turn the
database into plain C: one struct, one pack function and one unpack function per
message.

```sh
./build/cli/canforge gen-c --database dbc/tests/data/powertrain.dbc \
    --node ECM --prefix pt --out generated/      # writes pt_com.h and pt_com.c
```

For `TransmissionData` from the powertrain example, you get:

```c
typedef struct {
    uint8_t gear_actual; /* 7|4@0+ (1,0) [0|15] */
    uint8_t gear_target; /* 3|4@0+ (1,0) [0|15] */
    float output_shaft_speed; /* 15|16@0+ (0.25,0) [0|16383.8] rpm */
    int8_t oil_temperature; /* 31|8@0- (1,0) [-128|127] degC */
    float torque_request; /* 39|16@0- (0.1,0) [-3276.8|3276.7] Nm */
} transmission_data_t;

void transmission_data_pack(const transmission_data_t *m, uint8_t data[8]);
void transmission_data_unpack(transmission_data_t *m, const uint8_t data[8]);
```

and inside the pack function, one shift-and-mask statement per byte a signal touches:

```c
    /* OutputShaftSpeed: 15|16@0+ (0.25,0) [0|16383.8] rpm */
    {
        const uint32_t raw = pt_round_u32(m->output_shaft_speed / 0.25f, 0.0f, 65535.0f);
        data[1] = (uint8_t)(data[1] | (uint8_t)((raw >> 8) & 0xFFu));
        data[2] = (uint8_t)(data[2] | (uint8_t)(raw & 0xFFu));
    }
```

The output is C11 using only `<stdint.h>` and `<stdbool.h>`, with no heap and no loops.
Bit positions come from the same renumbering the runtime codec uses, so Intel and
Motorola share a single code path here too. My test compiles the output with a real C
compiler under `-Werror -Wconversion -pedantic`, feeds it 20,000 random value sets per
message, and requires every packed byte to equal what `Signal::encode` produces. A
scaled signal becomes a `float` only where single precision can still resolve one raw
step; beyond that it becomes a `double`. It skips multiplexed messages and IEEE-float
signals, and tells you when it does.

I added `--raw` for 8-bit parts without floating point, like the sensor node in
btms-ecu. Every field then holds its signal's raw integer, scaled or not, and the limit
macros give the raw range. Pack cuts a value to the signal's bits but doesn't clamp it
to the database's `[min|max]`, so a raw marker outside it (255 for "sensor broken", say)
still reaches the wire.

### Simulator and dashboard

The simulator runs a whole small car from one config file. A drive script moves the
throttle, brake and gears over time, a longitudinal vehicle model (mass, gear ratios,
torque, wheel radius) turns that into engine speed and road speed, and simulated ECUs
send it on the bus on their own schedules, with rolling counters and CRCs. You can
inject faults per node, with a seed so they repeat.

```mermaid
flowchart LR
    drive["drive script<br/>throttle, brake, gear"] --> plant["vehicle model<br/>mass, gears, torque"]
    plant --> ecm["ECM<br/>EngineData every 10 ms,<br/>EngineControl1 every 20 ms"]
    plant --> tcm["TCM<br/>TransmissionData every 20 ms"]
    plant --> abs["ABS<br/>WheelSpeeds every 20 ms"]
    faults["faults: drop, delay, freeze,<br/>out of range, stop, bit flips"] -.-> ecm
    faults -.-> tcm
    faults -.-> abs
    ecm --> bus(("virtual bus<br/>or vcan0"))
    tcm --> bus
    abs --> bus
    bus --> dash["canforge dash"]
    bus --> log["candump log"] --> dump["canforge dump"]
```

The config reads almost like a description of the car. This is part of
`sim/tests/data/vehicle.cfg`:

```
drive
  at 0s   throttle 0 brake 0 gear 1
  at 2s   throttle 60
  at 12s  throttle 35 gear 2
  at 22s  throttle 80 gear 3

node ECM
  tx EngineData cycle 10ms jitter 500us
    signal EngineSpeed        = plant.engine_rpm
    signal EngineCoolantTemp  = plant.coolant_temp_c
    signal IdleActive         = square low 0 high 1 period 4s duty 0.25

fault stuck_rpm    freeze EngineSpeed node ECM
fault ecm_offline  stop node ECM
fault noise        bitflip 0.01 node ABS
```

The dashboard has five tabs: a live trace, frames grouped by message, signal plots,
statistics (period and jitter per message, bus load) and a transmit panel. I kept all of
its logic in a `ViewModel` with no ftxui in it, which is the only reason any of it is
testable. `docs/dashboard.tape` and `docs/uds.tape` are
[vhs](https://github.com/charmbracelet/vhs) scripts that record it (`vhs
docs/dashboard.tape`). Both run on the in-process bus, so you can reproduce them
yourself with no hardware and no root. The captured text of the UDS firmware download is
in [`docs/uds-session.txt`](docs/uds-session.txt).

Every claim in this section has a test behind it. `ctest --test-dir build` runs all 434,
and the suite breakdown is further down.

## Commands

| Command | What it does |
| --- | --- |
| `sim` | runs the vehicle simulator on a bus |
| `dash` | live dashboard: trace, grouped, plot, statistics, transmit |
| `uds` | runs a diagnostic session against a simulated ECU |
| `diag` | talks UDS to an ECU on a bus: sessions, security access, data identifiers, trouble codes |
| `dump` | decodes a log file (candump, ASC or BLF) with a database |
| `info` | summarises a DBC database |
| `gen-c` | generates C pack and unpack code from a DBC database |
| `flash` | updates an ECU's firmware over UDS: erase, download, check, restart |

`canforge --help` lists every option.

## Benchmarks

I measured these with GCC 11.4 at `-O3`, on aarch64 in a container. You can reproduce
them with `./build/bench/canforge_bench_codec` and
`./build/bench/canforge_bench_pipeline`.

The signal codec, single-threaded, over a 12-signal powertrain mix and 4096 distinct
frames:

| Operation | Throughput | Per signal |
|---|---:|---:|
| `decode_raw`, bit extraction only | 467 M/s | 2.14 ns |
| `decode`, extraction plus scaling | 304 M/s | 3.29 ns |
| `encode_raw`, bit insertion only | 369 M/s | 2.71 ns |
| `decode_raw_reference`, one bit at a time | 157 M/s | 6.37 ns |

And the rest of the pipeline:

| Operation | Result |
|---|---:|
| Parse a 5000-signal / 625-message DBC (345 KiB) | 6.9 ms (51 MB/s) |
| Write it back out | 4.8 ms |
| `Database::validate()` on it | 0.4 ms |
| Virtual bus: arbitrate and deliver 200,000 frames | 10 ms, so 19.4 M frames/s |
| ...which is 54 s of simulated 500 kbit/s bus time | 5224× real time |
| Identifier lookup plus decode of every signal | 215 M signals/s |

For scale, a 500 kbit/s bus saturated with 8-byte frames carries about 3700 frames per
second, so decoding every signal of every frame costs roughly 0.02% of one core, and the
codec is never the bottleneck.

I also ran `bench/canforge_soak` for 467,000 frames across 31 simulated minutes, with
the view model taking snapshots at 60 Hz throughout. Memory use (resident set) was flat
at 6136 KiB from about t = 12 s to the end, because I capped every structure that
accumulates: the trace ring buffer, the signal history, the frames-per-second window,
and the per-message statistics, which keep a running mean instead of a stored history.

## Fuzzing, and what it actually found

A fuzzer feeds a parser millions of random and mutated inputs and watches for crashes. I
wrote four targets in `fuzz/`: the DBC parser, the BLF reader, the ASC and candump
readers, and the ISO-TP reassembler. They're written against the libFuzzer entry point,
and a standalone driver lets the same targets run under GCC with AddressSanitizer where
clang isn't available.

They found one real bug, in the BLF reader. A log container header carries an
`uncompressedSize` field that the file controls, and it went straight into
`std::vector::reserve()`. A 200-byte file could therefore ask for a 4 GiB allocation,
which is a denial of service in anything that opens an untrusted log. My fix clamps the
hint, bounds the output during inflation at 256 MiB, and rejects an implausible header
size outright.

One bug in a table looks better than it is, so you should know how much fuzzing has run
so far. The container I developed in had no clang, so libFuzzer never ran there.
Everything below came from the standalone GCC driver, which mutates inputs with no
coverage feedback and is a lot weaker because of it:

| Target | Executions | Crashes |
|---|---:|---:|
| `fuzz_dbc` | 135,000 | 0 |
| `fuzz_blf` | 104,000 | 1, fixed above |
| `fuzz_asc` | 150,000 | 0 |
| `fuzz_isotp` | 900,000 | 0 |

That's about 1.3 million executions, against the 10 million per target I'd planned, and
without coverage guidance it explores far less of the possible inputs. The `fuzz-long`
CI job runs each target to 10 million under real libFuzzer on a weekly schedule, and
those runs haven't happened yet. Treat that table as a floor. The corpus is committed
and replayed on every CI run, so anything found later becomes a permanent regression
test.

## Tests

There are 434 of them:

| Suite | Tests | Covers |
|---|---:|---|
| `core_tests` | 83 | Result, CanId, frame layout, DLC tables, 78 hand-computed codec vectors, 8 property tests over 20,000 layouts each |
| `core_no_alloc_test` | 5 | the allocation trap, and its own self-check |
| `dbc_tests` | 65 | lexer, parser, diagnostics, multiplexing, round-trip, one case per error class |
| `codegen_tests` | 22 | naming and typing rules, and generated C compiled and compared with the runtime codec byte for byte, Intel and Motorola, scaled and `--raw` |
| `transport_tests` | 69 | timing, arbitration, filters, inflate, three log formats, replay (6 skipped without vcan0) |
| `isotp_tests` | 41 | segmentation, every timeout, every error, STmin to the microsecond, property tests |
| `uds_tests` | 63 | every service, the NRC table, responsePending, a full 4 KB firmware download; the client on a bus through `BusLink` (segmented responses, keepalive, timeouts, foreign traffic); the DID file reader and decoder |
| `sim_tests` | 57 | signal sources, plant physics, ECU scheduling, counters and checksums, config diagnostics, every fault |
| `tui_tests` | 25 | period and jitter measurement, filtering, ring buffers, sparkline scaling, thread safety |
| `fuzz_corpus_*` | 4 | replay every committed fuzzing input |

The 78 golden vectors in `core/tests/test_signal_golden.cpp` are the part I'd point at
first. I worked out each one by hand from the bit-numbering rules and wrote the
derivation in a comment above it, so you can check the arithmetic without trusting my
implementation. Several are published J1939 parameters (SPN 190 engine speed, SPN 84
wheel speed, SPN 110 coolant temperature, SPN 91 pedal position), where the physical
result is documented independently of any decoder. A codec that generates its own
expected values proves nothing.

### What the first CI run found

Version 0.1.0 had 383 tests. I ran all of them locally on GCC 11.4 / aarch64,
warning-clean at `-Werror` in both `Debug` and `RelWithDebInfo`, together with the
`find_package` consumer, both CLI demos end to end, and the soak test. There was no
clang and no root in that container, so the first CI run was the first time any of this
met clang, ThreadSanitizer, clang-format or a real kernel interface. It found three
things, all about portability, none about logic:

- clang rejects an unused namespace-scope `constexpr` under `-Werror`, where GCC says
  nothing at all. One dead constant in the CLI broke every clang job.
- Both `NoAllocSelfCheck` tests passed on GCC and failed on clang. C++14 lets a compiler
  delete a `new` expression whose allocation it can prove unnecessary, and clang does
  exactly that at `-O2`, so the self-checks were being optimised out of existence, which
  is the very failure they exist to catch. They now call `::operator new` directly,
  which is an ordinary function call and stays put.
- The allocation trap can't link under ThreadSanitizer, whose runtime defines
  `operator new` itself. Sanitizer builds now switch that target off instead of
  filtering its tests out afterwards.

The second one is my favourite bug in the project. A test that silently stops testing
anything is worse than no test, and it took a second compiler to show it.

The clang-tidy job took three goes to get right. Its header filter matched on the word
"canforge", and CI checks out at `.../canforge/canforge/`, so it was linting the whole
of GoogleTest and ftxui. It was being handed `.hpp` files, which have no entry in the
compilation database and so got parsed with no include paths. And it was linting `tui/`
in a build with the TUI switched off, so ftxui's headers weren't on disk at all. That
last one is what kept it red, and it showed up as nine unrelated errors. Two of the nine
were those phantom `tui/` errors. Three were real: `256u * 1024u * 1024u` assigned to a
`std::size_t` does the multiplication in `unsigned int`, and there were two more of that
shape in the inflate path. Those are fixed, not suppressed. The remaining four are false
positives, each annotated at the site with the check named: `CANFORGE_TRY` takes a
declarator, so its argument can't be put in parentheses; the DBC writer checks its
optional on the line above the dereference; and the two fuzz harnesses own a `FILE*` on
purpose. `modernize-*` and `readability-*` stay advisory, because the codebase disagrees
with a few thousand of them on style, and which checks count as errors is declared in
`.clang-tidy` instead of being forced to `*` on the command line.

The sanitizer build, which compiles at `-O1`, also caught two `-Wsign-conversion`
warnings the `-O2` build didn't, because the optimiser could no longer prove the ranges.
Building at more than one optimisation level turned out to be part of the check.

## What I'd do differently

The BLF reader is guesswork with tests around it. The format is undocumented, and
Vector's SDK headers disagree with python-can about where a container's payload starts,
so the reader sniffs which layout it's looking at. That works against fixtures I built
to match both, but I've never fed it a log from a real Vector tool. I should have found
a real capture first and written the reader against it.

The vehicle model should have been a lookup table. I wrote the torque curve as a
piecewise function with hand-tuned constants, so every change in behaviour meant editing
arithmetic. A table of (rpm, throttle) to torque with interpolation would be less code,
easier to tune, and closer to how engine maps actually work.

`Result<T, E>` isn't constexpr, and that leaked into the API. A union with a
non-trivially-destructible alternative can't have a constexpr destructor in C++17, so
`CanId` needed a separate `make_standard<Id>()` path for compile-time constants next to
the runtime `standard()` that returns a `Result`. Two ways to build the same thing is a
wart. It goes away in C++23 with `std::expected`.

The fuzzers belonged near the start. The one bug they found was in code that had already
passed 63 unit tests. Fuzzing a parser is cheap and finds a kind of bug that
example-based tests structurally can't, so there was no good reason to leave it until
last.

The dashboard's transmit panel is thinner than everything around it. It parses
`Signal=value` pairs with an `istringstream` and reports failures as a status string.
Every other input path in the project has typed errors and real diagnostics, and that
one doesn't, because I ran out of room. It should use the same `text::Lexer` the config
parser does.

Extended multiplexing took three attempts. I first modelled the multiplex role as a
single enum, which can't express `m0M`, a signal that's switched in by an outer
multiplexor and also switches an inner group itself. Then I modelled presence as one
comparison against the root multiplexor, which is wrong for nested groups. The version
that works walks the multiplexor chain upward. Reading `SG_MUL_VAL_` properly before
writing any of it would have saved all three.

## Where to start reading

`core/src/Signal.cpp` is the bit extraction, and `core/tests/test_signal_golden.cpp` is
the 78 layouts I worked out by hand to check it. Reading those two together is the
fastest way to see whether I know what I'm doing. After that, `isotp/src/IsoTp.cpp` for
the transport state machine and `sim/src/UdsServer.cpp` for the diagnostic side.

## References

ISO 11898-1:2015 for frame formats, arbitration, bit stuffing, the DLC tables, the
reserved base-identifier rule and the removal of the remote frame from CAN FD. ISO
15765-2:2016 for ISO-TP. ISO 14229-1 for UDS. ISO 15031-6 / SAE J2012 for DTC numbering
and the P/C/B/U letters. SAE J1850 for the CRC-8 polynomial the simulator uses, and SAE
J1939 for the parameter definitions behind the golden vectors. RFC 1951 and RFC 1950 for
DEFLATE and zlib.

DBC has no public specification. The format is whatever Vector's CANdb++ writes, so
every deviation this parser tolerates is documented where it's handled, naming the tool
that produces it.

## Licence

MIT. See [LICENSE](LICENSE).
