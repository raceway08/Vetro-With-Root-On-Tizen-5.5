# Vetro With Root on Tizen 5.5

An experimental project documenting work to run **Vetro on a rooted Samsung TV running Tizen 5.5**, with a TV-side root agent intended to manage the Vetro service and provide a reliable local control point.

This is a work in progress, not a plug-and-play installer. The service lifecycle, automatic startup, and recovery behavior are still being developed and tested.

> **Tested hardware:** Samsung UN50TU8000FXZA  
> **Platform:** Tizen 5.5  
> **Firmware:** T-NKLAKUC-2743.0

Only the hardware and firmware listed above have been used for the reported testing. Results on other Samsung models, Tizen versions, or firmware revisions are unknown.

## Project goals

- Run Vetro on a Samsung Tizen 5.5 television.
- Keep the Vetro service available independently of whether its visible app UI is open.
- Use a TV-side root agent as a local management and health-check layer.
- Make the TV-side service recover cleanly after application or TV restarts.
- Allow an external, always-on Home Assistant server to communicate with the TV without making Home Assistant dependent on the TV staying awake.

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

### 3. Home Assistant

Home Assistant is intended to remain on a separate, always-on host. The TV is a device being controlled; it should not be responsible for hosting Home Assistant or keeping the Home Assistant server alive.

The intended design is for the TV-side agent to provide a local control/status interface that an external Home Assistant installation can use. Reliable reconnect behavior, TV power-state handling, and long-term availability still need further validation.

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
| Home Assistant communication and reconnect behavior | Intended; requires further testing |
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

At the time of writing, this repository contains the project documentation and license. It does **not** yet contain a complete installer, root bootstrap, service manager, or a reproducible end-to-end setup script. The commands and paths in this README describe observed development work and should not be interpreted as an automated installation procedure.

## Roadmap

- [ ] Document the exact prerequisites and supported root setup for the test firmware.
- [ ] Add a reproducible Vetro installation and configuration procedure.
- [ ] Finish root-agent startup and persistence across TV reboots.
- [ ] Implement and verify Vetro service supervision and recovery.
- [ ] Confirm that the Vetro service stays available when the UI is closed.
- [ ] Document safe start, stop, restart, status, and log-check procedures.
- [ ] Validate Home Assistant communication and reconnection after TV or network restarts.
- [ ] Test additional Samsung models and firmware revisions.
- [ ] Add a tested recovery and rollback procedure.

## Credits

This is an experimental community project. AI tools, including ChatGPT and DeepSeek, were used to assist with parts of the code and documentation. Changes still require review and validation on the target television.

## License

See [LICENSE](LICENSE). This project includes the GNU General Public License, version 3.
