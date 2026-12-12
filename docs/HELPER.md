# RexKit Helper

RexKit 2 requires macOS 26 or later on Apple silicon. Install one optional helper per user for app rankings, sensor temperatures and the startup SSD power-on counter. Capture and basic monitoring work independently.

**Upgrade the main app first.** PulseBar 1.x and Helper 2.x cannot exchange readings. Keep your existing helper while using PulseBar 1.x. The main app is distributed through the Mac App Store. Check [Releases](https://github.com/monaco-io/RexKitHelper/releases) for published installers.

## Installation

1. In RexKit 2 open **Settings → System Monitor → RexKit Helper**. Choose **Download Helper** or **Update Helper**. Download only the matching `PulseBar-Helper.pkg`. If the matching version has not been released, wait for it before upgrading.
2. Disable and quit your previous helper before upgrading. The per-user installer targets `~/Applications/PulseBar Helper.app`. If your existing copy is in `/Applications`, remove the disabled copy before using the per-user installer. Keep one copy.
3. Choose **Open Helper** and **Enable Helper**. Allow it in System Settings → General → Login Items & Extensions if macOS requests approval. Once enabled, RexKit reconnects on its next sample.

Closing the registration window keeps the service enabled. To remove it, choose **Disable Helper**, quit the app and move that copy to Trash. To diagnose an issue, check the background item, the installed version and the app signature. A local ad-hoc main app cannot authenticate to the installed production service.

## Compatibility

| Main app | Helper | Result |
| --- | --- | --- |
| RexKit 2 | Helper 2.0.0 or a newer release supporting protocol 2 | App rankings, temperatures and optional SSD power-on hours |
| RexKit 2 | Helper missing protocol 2 | Update the helper |
| RexKit 2 | Absent, disabled or unreachable | Basic monitoring, with an install or open action |
| PulseBar 1.x | Helper 2.x | Upgrade the main app to RexKit 2 before changing the helper |

Allow two readings for CPU and disk rates. Network activity by app is sampled only while the ranking is visible. With a VPN or proxy, activity may appear under the forwarding app. Some sensors and process counters are unavailable on certain Macs. See [privacy](PRIVACY.md).

[Report a problem](https://github.com/monaco-io/RexKitHelper/issues) with app, helper and macOS versions. Do not attach raw process names, paths, IP addresses or screenshots containing private data.
