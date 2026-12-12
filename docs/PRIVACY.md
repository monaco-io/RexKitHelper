# RexKit privacy policy

Updated December 12, 2026 for the RexKit 2.0 preview

RexKit is the new name of PulseBar. This document describes version 2.0 and the optional RexKit Helper. Earlier versions may behave differently, especially for public IP lookups.

## Screen capture and image editing

Screen capture, scrolling screenshots and recording use macOS Screen Recording access. Images and recognized text are processed on the Mac. Selecting a file uses the system file dialog. Editing an existing image does not require Screen Recording access. The app reads clipboard images when you choose to edit one. Copy actions put the requested result on the macOS clipboard, where other apps and system clipboard features may access it.

Selection starts with window bounds. Tab enables finer selection using the captured pixels. With optional Accessibility access, the direct edition can also request element bounds and support automatic scrolling. The Store edition uses image analysis and manual scrolling. Text recognition, barcode and face detection use on-device processing. Automatic redaction can miss sensitive information. Inspect the result before sharing.

Pinned images remain visible on the desktop until closed and may be visible when sharing your screen. Recordings can include system audio or microphone input if you choose those options. Microphone access is requested when needed. Recording and export use temporary files. A copied video may keep a temporary file until the clipboard changes or the app exits. Saved exports remain at the location you chose. RexKit does not upload captures, clipboard content, recordings or recognized text to a server.

## Monitoring stays on your Mac

RexKit does not operate an account system, advertising service, analytics service, or monitoring-data server. Neither the app nor its helper sends resource readings, application usage, LAN addresses, or event history to the developer or another party. The optional public-IP lookup described below contacts ipify.

The app reads CPU, memory, disk, network-interface, GPU and internal-battery statistics locally. While the Network ranking is visible, the optional Helper reads local per-process byte counters using macOS `nettop` every two seconds. Switching to IP addresses or history, leaving the card or closing the panel stops those requests. RexKit requests no connection details and inspects no packet contents. Network and disk rankings are excluded from saved performance events.

If you install and enable RexKit Helper, it reads accessible process counters, hardware temperatures and the startup SSD power-on counter when supported. It returns resource values, app names and identifiers or bundle paths used for grouping and icons to authorized RexKit clients under the same macOS user. It does not receive captures, inspect process command lines or read your documents. Some counters and sensors may be unavailable.

## IP addresses and external lookup

The IP button in the network ranking opens a view that reads active Wi-Fi and Ethernet IPv4 and IPv6 addresses locally. RexKit 2.0 contacts [ipify](https://www.ipify.org/) over HTTPS at `api64.ipify.org` only when you explicitly request a public IP lookup. Opening network details, a network change or a timer does not trigger a public lookup. A VPN or proxy can affect the result. The provider sees the outgoing IP and ordinary connection metadata. No captured content, monitoring data, LAN addresses, identifiers or event history are included. The provider’s own privacy policy applies.

Closing the inspector cancels in-flight lookups. Addresses and lookup times are held in memory. You can copy the selected address to the clipboard. In PulseBar 1.18, public lookup could run automatically while network details were visible.

## Local storage and controls

Preferences are stored in the app's local container. Live charts hold the last hour in memory and clear when the app exits. Performance events can include resource readings and app names from a top-app snapshot. The app retains up to seven days and 200 events locally. Use **Events → Clear events** to remove the saved event history. Reset clears live charts and disk totals. Saved events remain available.

The app records performance events locally without sending notifications. Login startup is optional. RexKit Helper runs for your macOS user after you choose **Enable Helper**. It samples only on request. Choose **Disable Helper** to unregister the service before removing it.

## Updates and external links

The main app receives updates through the Mac App Store. The optional helper is downloaded from GitHub Releases. Support, privacy and download links open in your browser. The destination's privacy policy applies. No monitoring data is included in these links.

Local development builds can import an existing ShotLite shortcut, drawing styles and color format once. Mac App Store builds keep preferences in the app container and do not import settings from other apps.

## Contact

For privacy questions, [open an issue](https://github.com/monaco-io/RexKitHelper/issues). GitHub issues are public. Omit sensitive information, IP addresses and unredacted diagnostic samples.

Material changes to this policy will be documented here with an updated date.
