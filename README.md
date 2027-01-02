# SemantiQ

**Industrial data platform in one native binary**: device connectivity (Modbus, OPC UA, Siemens S7,
Mitsubishi MELSEC, LS XGT, KEYENCE, EtherNet/IP, BACnet, SNMP, MQTT and more), OPC UA server, Asset Administration Shell (AAS), historian, alarms, web HMI,
reports and asset health (predictive maintenance) — no Docker, no external database required.

[한국어](README.ko.md)

> This repository holds **release builds and documentation only**. The source code is not public.
> Licensing: see [LICENSE.md](LICENSE.md).
> **Free edition**: driver collection, OPC UA server, AAS, dashboards, alarms, MQTT and AI access, with
> no end date once registered (company name and email). Every screen carries a watermark with the
> registered name and DXDY. Paid features except redundancy open for 2 hours per start, then only they
> stop. Until it is registered everything except redundancy runs for 2 hours per start, then all of it
> stops, collection included.
> **Paid**: historian and trends, web HMI, reports, Health, redundancy, data archive. No watermark.
> A 30-day trial of everything, without the watermark, is available on request: contact@dxdy.kr.
> Commercial use of the free edition is allowed. Reselling or redistributing it, presenting it as your own
> product and removing the watermark are not. With a paid licence you may sell and deliver it to your customers,
> under its own name: see [LICENSE.md](LICENSE.md).

## Download

> What is published now is a **release candidate (rc)**. Try it on a test machine before using it on real equipment.

Get the package for your platform from [Releases](../../releases). Each release has:

| File | For |
|---|---|
| `SemantiQ-Setup.exe` | Windows 10/11, Windows Server 2016 or newer: double-click install |
| `semantiq-<version>-windows-x86_64.zip` | The same Windows, install by command |
| `semantiq-<version>-linux-x86_64.tar.gz` | Linux with systemd and glibc 2.34+ (Debian 12, Ubuntu 22.04+, RHEL/Rocky/Alma 9) |
| `semantiq-<version>-linux-x86_64-musl.tar.gz` | Older Linux (static build) |
| `SHA256SUMS-<version>.txt` | SHA-256 of every package |

Verify before installing:

```sh
sha256sum -c --ignore-missing SHA256SUMS-<version>.txt
```

## Install

Linux (as root, from the unpacked folder):

```sh
tar xzf semantiq-<version>-linux-x86_64.tar.gz
cd semantiq-<version>-linux-x86_64
sudo ./install.sh                 # --opcua-port 4841 etc. when a port is taken
```

Windows: double-click `SemantiQ-Setup.exe` and choose Install. It is not code-signed, so Windows warns
first: choose "More info" → "Run anyway", then "Yes" for the unknown publisher. A port that is taken is
replaced by the next free one, and the last window says which. To remove it: Windows Settings → Apps →
Installed apps → SemantiQ; settings and history stay unless you choose otherwise. Without windows, from an
administrator prompt (for scripts and AI agents): `SemantiQ-Setup.exe --quiet` (exit code 0 when it runs).

Windows by command (administrator PowerShell, from the unpacked folder):

```powershell
Expand-Archive semantiq-<version>-windows-x86_64.zip .
cd semantiq-<version>-windows-x86_64
powershell -ExecutionPolicy Bypass -File .\install.ps1   # -OpcUaPort 4841 etc. when a port is taken
```

The installer checks the package against its checksums and the ports before changing anything,
installs a service (systemd unit / Windows service with automatic restart), prints the web
address and the first `master` password. Running it again over an existing install upgrades it,
keeps data and settings, and puts the previous version back if the new one does not start.

> **Before real use:** a new installation opens without sign-in, with full access, for anyone on the
> same local network. Require sign-in under Settings → Users·roles → Menus·permissions.

To update, open Settings → Server → Updates: it shows the latest version and installs it. On a
machine without internet access, run the installer of the new version. Data collection stops
briefly while the version changes.

| Port | Use |
|---|---|
| 8080 | Web (redirects to HTTPS) |
| 8443 | Web HTTPS (self-signed certificate until you install your own) |
| 4840 | OPC UA server (off until you turn it on) |
| 5434 | SQL access to the history over the PostgreSQL protocol (read-only) |

Full guide (Korean): [docs/ko/INSTALL_NATIVE.md](docs/ko/INSTALL_NATIVE.md).
When something stops: [docs/ko/SERVICE_RECOVERY.md](docs/ko/SERVICE_RECOVERY.md).

## Use from an AI agent (MCP)

SemantiQ has a built-in MCP server at `POST /mcp`. Create a token in the web UI
(Settings → External access → AI integration (MCP), Admin) with one of four tool sets: `full`,
`tagSetup` (register channels, devices and tags), `readOnly` or `compact` (12 tools for small local models). Tools call the same REST paths
the web UI uses, so a token can do only what its account can. There is **no tool that writes
values to field devices**; configuration changes are previewed first (`dryRun`) and deletes
need `confirm`.

A token can also be made on the server without the web UI. It is printed once:

```sh
sudo -u semantiq env SEMANTIQ_INSTALL_KIND=systemd /opt/semantiq/semantiq-api account mcp-token <name> --tools full
```

The Windows command is in [docs/ko/MCP.md](docs/ko/MCP.md).

```json
{
  "mcpServers": {
    "semantiq": {
      "type": "http",
      "url": "https://<host>:8443/mcp",
      "headers": { "Authorization": "Bearer ${SEMANTIQ_MCP_TOKEN}" }
    }
  }
}
```

Tool reference (Korean): [docs/ko/MCP.md](docs/ko/MCP.md).

The default HTTPS certificate is self-signed, and an MCP client must trust it. It names `localhost`,
the computer and its IPv4 addresses at the first start. Copy `/var/lib/semantiq/local/web-tls/server.crt`
(never `server.key`) to the client and start it with `NODE_EXTRA_CA_CERTS=<file>`, or install a site
certificate. Tool descriptions are in Korean.

## Tag addresses

How to write a tag address for each driver and data type (LS, MELSEC, S7, KEYENCE, EtherNet/IP, Modbus and the
others), with examples: [docs/en/ADDRESSES.md](docs/en/ADDRESSES.md).

OPC UA server performance with 200,000 tags, and how it was measured: [docs/en/PERFORMANCE.md](docs/en/PERFORMANCE.md).

## Try it without a PLC

Add a channel with the **Simulator** driver in the web UI: it generates tag values so
dashboards, alarms and MCP tools can be tried, and the historian and HMI for 2 hours per start. A minimal collector configuration is
in [examples/ingestion.toml](examples/ingestion.toml).

## Support

Questions and licences: contact@dxdy.kr. Bug reports: [Issues](../../issues) or mail (Issues are
public: leave out company names, plant details and passwords). Security problems: see [SECURITY.md](SECURITY.md)
— please do not open a public issue for them.
