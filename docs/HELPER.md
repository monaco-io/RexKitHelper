# RexKit Helper

RexKit 2 requires macOS 26 or later on Apple silicon. Install one optional helper per user for app rankings, sensor temperatures and the startup SSD power-on counter. Capture and basic monitoring work independently.

**Upgrade the main app first.** PulseBar 1.x and Helper 2.x cannot exchange readings. Keep your existing helper while using PulseBar 1.x. The main app is distributed through the Mac App Store. Check [Releases](https://github.com/monaco-io/RexKitHelper/releases) for published installers.

## Installation

1. Download `RexKit-Helper.pkg` from [Releases](https://github.com/monaco-io/RexKitHelper/releases). In RexKit 2.0.1 you can also use **Settings → System Monitor → RexKit Helper → Download Helper** or **Update Helper**.
2. If upgrading from 2.0.0 or earlier, open the previous helper, choose **Disable Helper**, quit it and move it to the Trash. Check both `/Applications` and `~/Applications`. An older copy can have the same Finder display name. Use **Get Info** to check its version and location.
3. Run the installer. It places `RexKit Helper.app` in your personal Applications folder. In Finder press **Command-Shift-G** and enter `~/Applications`.
4. Choose **Open Helper**, then **Enable Helper**. Approve the background item under **System Settings → General → Login Items & Extensions** if prompted. Check for **Helper connected**.

If RexKit detects a second copy, use **Show Other Copy in Finder** to locate it. Keep the new copy in your personal Applications folder. After disabling and removing an old copy, re-enable the new one.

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
