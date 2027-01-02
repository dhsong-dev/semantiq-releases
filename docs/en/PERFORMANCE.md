# OPC UA server performance

[한국어](../ko/PERFORMANCE.md)

DXDY's own measurements of the OPC UA server in SemantiQ 1.0.0-rc.6 (2 January 2027), using the Linux and Windows release builds as shipped.

- With **200,000 tags** changing every second and 1 to 20 clients subscribed to them, **no value was lost.**
- While doing so the server used 42–62 % of one CPU core and about 440–470 MB of memory on Linux, and 25–34 % and about 470–530 MB on Windows.
- Values of 5,000 tags read every 0.1 s reached the client in 51–61 ms (median).

> These tests used simulated devices, with every program on one computer. They do not guarantee performance on site, which depends on the devices and the network.

The numbers below are from Linux. The Windows numbers are under [Results on Windows](#results-on-windows).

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

- 100 % CPU is one full core. The Linux computer has 4 cores, the Windows computer 16.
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

## Results on Windows

The same tests with the Windows release build on a laptop. The two computers have different processors, so the difference from the Linux numbers above is not the difference between the operating systems.

### Subscribing to 200,000 tags

| Clients | Connection | Lost values | Server CPU | Server memory | Median latency | 99 % latency |
|---:|---|---:|---:|---:|---:|---:|
| 0 | | | 12–13 % | 227–321 MB | | |
| 1 | Not encrypted | 0 | 32–34 % | 474–514 MB | 454–463 ms | 632–645 ms |
| 4 | Not encrypted | 0 | 30 % | 484–509 MB | 304–306 ms | 571–572 ms |
| 10 | Not encrypted | 0 | 29 % | 499–512 MB | 284–325 ms | 541–554 ms |
| 20 | Not encrypted | 0 | 25–26 % | 512–524 MB | 306–321 ms | 533–541 ms |
| 1 | Signed and encrypted | 0 | 32–33 % | 518–528 MB | 400–405 ms | 625–645 ms |
| 10 | Signed and encrypted | 0 | 27–29 % | 509–516 MB | 257–270 ms | 548–552 ms |

Memory is the working set. The private memory the server had committed was larger: 361–1,051 MB over all the tests.

### With history storage on

| Subscription | Lost values | Server CPU | Server memory | Median latency | 99 % latency |
|---|---:|---:|---:|---:|---:|
| None | | 18 % | 257–347 MB | | |
| 200,000 tags, 1 client | 0 | 38–42 % | 505–535 MB | 391–474 ms | 638–647 ms |
| 200,000 tags, 10 clients | 0 | 34–35 % | 518–531 MB | 320–342 ms | 540–545 ms |

### Fast values

| Condition | Lost values | Median latency | 99 % latency |
|---|---:|---:|---:|
| 1 client | 0 | 61 ms | 112–113 ms |
| 5 clients | 0 | 59–60 ms | 107 ms |
| 1 client, signed and encrypted | 0 | 62 ms | 112–113 ms |
| While storing all history and serving 200,000 tags to 10 other clients | 0 | 62–63 ms | 130–154 ms |

### Other times

| Operation | Time |
|---|---:|
| Connect (the same with and without encryption) | 15 ms |
| Read 1,000 tags | 1.4 ms |
| Create 5,000 monitored items | 17 ms |
| History, 1 hour, every value (36,000 rows) | 0.04–0.06 s |
| History, 1 day, every value (864,000 rows) | 0.63–1.21 s |
| History, 1 day, 1-minute averages (144,000 rows) | 0.85–0.91 s |
| History, 30 days, 1-hour averages (72,000 rows) | 0.53–0.61 s |
| From starting the server again to a Good value for all 200,000 tags | 2.2 s |

The first three rows are medians. The restart test ran three times, with history storage off.

## How we measured

| | |
|---|---|
| Linux computer | Cloud virtual machine, 4 cores of an Intel Xeon at 2.60 GHz, 15 GB memory, Ubuntu 24.04 |
| Windows computer | Laptop, Intel Core Ultra 7 255H with 16 cores, 32 GB memory, NVMe SSD, Windows 11 Pro. The power plan was Balanced, and other everyday programs were running |
| Devices | 41 simulated Modbus TCP devices on the same computer: 200,000 tags read every second and 5,000 every 0.1 s, each value going up by 1 at every read |
| Clients | A Rust test program (async-opcua 0.19) on the same computer, sampling interval 0, queue size 10 |
| Runs | Subscription tests ran twice for 30 s each. Ranges in the tables are the two runs; memory is the average during a run |
| Lost values | If two consecutive values of a tag differ by more than 1, the values between them count as lost |

## Not measured

- The server installed as a Windows service (the Windows tests started the program directly)
- Real PLCs, or a network between separate computers
- Commercial OPC UA clients
- Continuous running for more than a day
- More than 20 clients

The server is not certified by the OPC Foundation.
