# gemofun: keeping small measurements small

## Overview

If you log values from field hardware, you have probably watched a modest gateway run out of room. This project addresses that. First published in 2023, this time series compressor takes a stream of sensor readings and writes it in a far denser form, while preserving every value exactly.

## Where it sits

A typical arrangement places the service between the devices and longer-term storage. Devices send points over the local network to port 6619, the service packs them into blocks, and an upload job of your choosing moves finished blocks away. Because the gateway only needs to hold recent data, blocks expire after 9 days.

## Design choices

Three decisions shape the behaviour.

First, nothing is approximated. Some storage engines round values to save space; this one never does, since calibration work often depends on the last digits.

Second, blocks are independent. Losing one does not corrupt the rest, and any block can be decoded on its own with no shared dictionary.

Third, resource use is bounded. A client may send no more than 96 points in one batch, which stops a reconnecting device from flooding memory with its whole backlog in a single request. Clients with more to send simply make further requests.

## Capacity

Expect around 4700 points per second on small embedded boards with one core dedicated to the work. Fleets of a few hundred slow sensors sit comfortably below that. High-frequency sources such as accelerometers may need several instances, each owning its own set of series.

## Setup

Install the package, then start the service with a data directory:

```
pip install gemofun
gemofun serve --data ./blocks
```

A health endpoint reports queue depth plus how long the longest-waiting point has been unflushed. Watch the second number: if it climbs, the disk is not keeping up.

## Day-to-day care

Most installations need very little attention. Glance at free space weekly, and review the list of active series now and then. Renamed or retired devices leave behind names that receive nothing, which is harmless but confusing for the next person who reads the list.

When you replace a gateway, stop gemofun cleanly first so that pending points are written out, then copy the data directory to the new machine. No index has to be rebuilt afterwards, because each block describes itself. Point the devices at the new address and confirm that the queue depth settles near zero within a minute or two.

## Exporting data

Blocks can be expanded back into comma-separated text for analysis elsewhere. Exports accept a series name and a time window, and they preserve original ordering.

## Caveats

Clock jumps on a device reduce the savings for the affected block but do not damage it. Duplicate timestamps are kept as separate points; deduplication is left to whatever consumes the data. There is no built-in authentication, so keep the listener on a trusted network.

## Licensing and contributions

Released under BSD-3-Clause. Contributions are reviewed for correctness first and speed second. A change to the encoder needs a round-trip demonstration on awkward inputs, including very large gaps and repeated identical values.
