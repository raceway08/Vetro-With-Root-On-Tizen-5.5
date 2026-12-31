# Vetro With Root on Tizen 5.5

An experimental project documenting work to run **Vetro on a rooted Samsung TV running Tizen 5.5**, with a TV-side root agent intended to manage the Vetro service and provide a reliable local control point.

This is a work in progress, not a plug-and-play installer. The service lifecycle, automatic startup, and recovery behavior are still being developed and tested.

> **Tested hardware:** Samsung UN50TU8000FXZA  
> **Platform:** Tizen 5.5  
> **Firmware:** T-NKLAKUC-2743.0

Only the hardware and firmware listed above have been used for the reported testing. Results on other Samsung models, Tizen versions, or firmware revisions are unknown.

## Models tested

| Samsung TV model | Tizen version | Firmware tested | Test status |
|---|---|---|---|
| **UN50TU8000FXZA** | 5.5 | `T-NKLAKUC-2743.0` | Tested — primary development device |
| Other models | — | — | Untested — no verified features yet |

### Working features by model

| Samsung TV model | Confirmed working features | Limitations / not yet verified |
|---|---|---|
| **UN50TU8000FXZA** | Root access and shell-level inspection; TV-side root agent runs and is reachable over the local network; agent `/status` endpoint responds with HTTP 200 and reports process information such as PID, uptime, and hostname; Vetro package files and service/UI application IDs can be inspected. | Vetro background service is not yet confirmed to stay running independently of the UI; automatic startup after a TV reboot and automatic recovery after a service failure are not yet reliable/verified. |
| **Other models** | None confirmed. | Not tested. Compatibility and feature support are unknown. |

**Testing note:** A successful root-agent health check confirms that the agent is responding; it does not prove that the Vetro background service is running. Features are listed as working only when they have been observed on the stated model and firmware.


## Exact installed Vetro build

The installation record identifies **Vetro 0.7.9** (`vetrotvapp.app`) as the package installed on the test TV. The signed `vetro.wgt` recovered in the source export has SHA-256:

```text
0d0eaccfcd3f8bdd720c360f59601b2560d7c5a70bc6063034d64fabaa1d3a2d
```

Its embedded build metadata identifies source revision `e84b5bd931af8d17fc6f4c9c78f74073e5a872d2` and marks the source tree as dirty, indicating local modifications were present when it was built.

See [BUILD-RECORD.md](BUILD-RECORD.md) for package details, archive checksum, and the distinction between the installed package and the later, unsuccessful `vetro-9000.wgt` install attempt.

**Repository status:** The build record is committed, but the full source export and binary package have not yet been added to this GitHub repository. The record documents the verified artifacts; it is not a download link to the WGT.

## Project goals

- Run Vetro on a Samsung Tizen 5.5 television.
- Keep the Vetro service available independently of whether its visible app UI is open.
- Use a TV-side root agent as a local management and health-check layer.
- Make the TV-side service recover cleanly after application or TV restarts.

## Current architecture

### 1. TV-side root agent

The development setup has a root-agent directory at:

```text
/opt/usr/share/tvroot/
```

Its PID file has been observed at:

```text
/opt/usr/share/tvroot/agent.pid
```

The agent exposes an HTTP health endpoint on port **9090**. During testing, `/status` returned HTTP 200 and reported agent/process information such as the PID, uptime, hostname, and port.

The agent is intended to act as the local management layer for the Vetro service. Its boot persistence, supervision, and recovery behavior are still being refined.

### 2. Vetro application and service

The Tizen package ID used during development is:

```text
vetrotvapp
```

The service and UI components have been referenced separately:

| Component | Tizen application ID |
|---|---|
| Vetro background service | `vetrotvapp.svc` |
| Vetro application UI | `vetrotvapp.app` |

The goal is for the service component to continue doing its background work without requiring the visible application to remain open. That behavior must be verified on the target TV; it should not yet be considered reliable across reboots or firmware changes.

The following configuration locations were inspected on the test television:

```text
/opt/usr/home/owner/apps_rw/vetrotvapp/res/wgt/config.xml
/opt/usr/apps/vetrotvapp/res/wgt/config.xml
```

These are observed paths from the development device, not a guarantee that every Tizen installation uses the same layout.

## Development status

| Area | Status |
|---|---|
| Target TV identified | Tested on the UN50TU8000FXZA |
| Tizen / firmware identified | Tizen 5.5, T-NKLAKUC-2743.0 |
| Root-agent health endpoint | `/status` responded successfully during testing |
| Vetro package/service IDs | Identified and inspected |
| Vetro service running independently of its UI | Intended behavior; still under test |
| Automatic service startup after TV boot | Not yet confirmed as reliable |
| Automatic recovery after service failure | Still in development |
| Compatibility with other TVs and firmware | Not tested |

A service-launch check during development reported that `vetrotvapp.svc` was not running. This is one of the issues the project is working to resolve; do not assume that installing or registering the package alone makes the service persistent.

## Checking the root agent

From a computer on the same trusted network, the agent health endpoint can be checked with PowerShell:

```powershell
$Tv = "TV_IP_ADDRESS"
Invoke-RestMethod -Uri "http://$($Tv):9090/status"
```

Replace `TV_IP_ADDRESS` with the television's current IP address.

A successful response should contain agent/process status information. An HTTP response from this endpoint confirms that the agent is answering; it does **not** by itself prove that the Vetro service is running.

## Development notes

- The development environment has used Tizen's device-management/debugging tools and a root shell on the television.
- SSH on port 22 was refused by the test TV during troubleshooting. SSH access is therefore not assumed by this project; use the device's already-configured management method.
- The root-agent directory, PID-file location, package IDs, and configuration paths above are observations from the test device. Re-check them before applying changes to another TV.
- Back up relevant configuration and package-manager data before changing application registration, service configuration, or system files. Keep a copy off the television so it remains available if the TV becomes inaccessible.
- After changing a service or application configuration, verify the result on the TV rather than assuming that a successful file write means the service launched.

## Security warnings

Root access gives software extensive control over the television. Incorrect changes can make the TV unstable or unusable and may affect warranty or manufacturer support.

The agent's port **9090 must remain on a trusted local network**. Do not forward it from your router, expose it through a public reverse proxy or tunnel, or make it reachable from the internet.

Treat any command-execution or privileged-control endpoint (including any `/exec`-style route in a development build) as equivalent to root shell access. Do not expose such an endpoint to untrusted devices. Review the agent's access controls before connecting additional clients.

Only test on hardware you own or are authorized to administer. Keep recovery and backup options available before making system-level changes.

## Repository contents

This repository currently contains its project documentation, license, and the exact installed-build provenance record. The full Vetro source snapshot and signed `vetro.wgt` are present in the inspected export archive but have **not yet been committed here**. The project does not currently provide a complete, verified end-to-end installer.

## Roadmap

- [ ] Document the exact prerequisites and supported root setup for the test firmware.
- [ ] Add a reproducible Vetro installation and configuration procedure.
- [ ] Finish root-agent startup and persistence across TV reboots.
- [ ] Implement and verify Vetro service supervision and recovery.
- [ ] Confirm that the Vetro service stays available when the UI is closed.
- [ ] Document safe start, stop, restart, status, and log-check procedures.
- [ ] Test additional Samsung models and firmware revisions.
- [ ] Add a tested recovery and rollback procedure.

## Credits

This is an experimental community project. AI tools, including ChatGPT and DeepSeek, were used to assist with parts of the code and documentation. Changes still require review and validation on the target television.

## License

See [LICENSE](LICENSE). This project includes the GNU General Public License, version 3.
