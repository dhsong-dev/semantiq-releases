# OPC UA server performance

[한국어](../ko/PERFORMANCE.md)

DXDY's own measurements of the OPC UA server in SemantiQ 1.0.0-rc.6 (2 January 2027), using the Linux release build as shipped.

- With **200,000 tags** changing every second and 1 to 20 clients subscribed to them, **no value was lost.**
- The server used 42–62 % of one CPU core and about 440–470 MB of memory while doing so.
- Values of 5,000 tags read every 0.1 s reached the client in 51–58 ms (median).

> These tests used simulated devices, with every program on one computer. They do not guarantee performance on site, which depends on the devices and the network.

## Subscribing to 200,000 tags

Every value changes every second. With several clients, the 200,000 tags are split evenly between them. The publishing interval is 0.5 s.

| Clients | Connection | Lost values | Server CPU | Server memory | Median latency | 99 % latency |
|---:|---|---:|---:|---:|---:|---:|
| 0 | | | 14–16 % | 220–268 MB | | |
| 1 | Not encrypted | 0 | 50–62 % | 442–450 MB | 545–601 ms | 780–837 ms |
| 4 | Not encrypted | 0 | 49–52 % | 438–459 MB | 410–431 ms | 604–628 ms |
| 10 | Not encrypted | 0 | 44 % | 448–456 MB | 297–367 ms | 566–571 ms |
| 20 | Not encrypted | 0 | 42–45 % | 457–468 MB | 271–340 ms | 548–555 ms |
| 1 | Signed and encrypted | 0 | 56 % | 450–471 MB | 544–555 ms | 732–736 ms |
| 10 | Signed and encrypted | 0 | 44–45 % | 456–474 MB | 330–377 ms | 565–584 ms |

- 100 % CPU is one full core. The test computer has four.
- Latency runs from the moment the server read the value from the device to the moment the client received it. It includes waiting for the 0.5 s publishing interval.
- Encrypted means Basic256Sha256 with SignAndEncrypt.

## With history storage on

The same subscriptions, while the historian stored the values of all 205,000 tags.

| Subscription | Lost values | Server CPU | Server memory | Median latency | 99 % latency |
|---|---:|---:|---:|---:|---:|
| None | | 26 % | 366–396 MB | | |
| 200,000 tags, 1 client | 0 | 70 % | 567–580 MB | 550–560 ms | 764–769 ms |
| 200,000 tags, 10 clients | 0 | 61–63 % | 581–587 MB | 377–390 ms | 591–599 ms |

## Fast values

5,000 tags read every 0.1 s, publishing interval 0.1 s. About 55,000 values a second went to the clients.

| Condition | Lost values | Median latency | 99 % latency |
|---|---:|---:|---:|
| 1 client | 0 | 51–58 ms | 112–114 ms |
| 5 clients | 0 | 56 ms | 107 ms |
| 1 client, signed and encrypted | 0 | 58–59 ms | 113–115 ms |
| While storing all history and serving 200,000 tags to 10 other clients | 0 | 68–69 ms | 193–203 ms |

## Response times

| Operation | Median |
|---|---:|
| Connect (not encrypted) | 5 ms |
| Connect (signed and encrypted) | 28 ms |
| Read 1,000 tags | 4 ms |
| Create 5,000 monitored items | 31 ms |

## Reading history (HistoryRead)

100 tags in one request, over 31 days of history stored every 10 seconds. The server kept reading 205,000 tags and storing their history meanwhile.

| Request | Rows | Time |
|---|---:|---:|
| 1 hour, every value | 36,000 | 0.06–0.11 s |
| 1 day, every value | 864,000 | 0.98–1.16 s |
| 1 day, 1-minute averages | 144,000 | 0.48–0.55 s |
| 30 days, 1-hour averages | 72,000 | 0.40–0.58 s |

## After a restart

We stopped and started a server with 205,000 tags three times. Four clients were connected 3.9–4.3 s after the program started, and had received a Good value for all 200,000 tags after 5.0–5.5 s.

## How we measured

| | |
|---|---|
| Computer | Cloud virtual machine, 4 cores of an Intel Xeon at 2.60 GHz, 15 GB memory, Ubuntu 24.04 |
| Devices | 41 simulated Modbus TCP devices on the same computer: 200,000 tags read every second and 5,000 every 0.1 s, each value going up by 1 at every read |
| Clients | A Rust test program (async-opcua 0.19) on the same computer, sampling interval 0, queue size 10 |
| Runs | Subscription tests ran twice for 30 s each. Ranges in the tables are the two runs; memory is the average during a run |
| Lost values | If two consecutive values of a tag differ by more than 1, the values between them count as lost |

## Not measured

- The server installed on Windows
- Real PLCs, or a network between separate computers
- Commercial OPC UA clients
- Continuous running for more than a day
- More than 20 clients

The server is not certified by the OPC Foundation.
