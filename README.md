# Roku Controller

Unofficial Roku ECP remote for Windows (beta)

## What it does

- Discovers Roku devices on your LAN
- Remote control: D-pad, home/back, playback
- App shortcuts & app launcher
- TV-only controls (volume/power/inputs) (if supported by your Roku)

## Download

- Go to Releases
- ZIP package provided (directory build)

## Install & Run (Windows)

1. Download the ZIP from Releases
2. Extract the ZIP
3. Run `Roku Remote.exe`
   - Keep the extracted folder together; don’t run from inside the ZIP

## Windows SmartScreen (beta)

- This is unsigned beta software
- If you see a warning, click “More info” → “Run anyway”

## Roku Device Requirement

- On your Roku:  
  Settings → System → Advanced system settings → Control by mobile apps → Enabled/Permissive
- Your PC and Roku must be on the same Wi-Fi/LAN

## Privacy & Network Behavior

- The app scans your local network to find Roku devices
- It sends ECP commands to devices on your network
- It does not send your device list to any server
- Update checks call GitHub Releases

## Known Issues / Limitations (beta)

- Works only on the same LAN
- Some ECP commands may not work depending on Roku OS/settings
- First launch may show a Windows warning
- Some features may be flaky on certain Roku models

## Troubleshooting

- Not finding devices?  
  - Check that your PC and Roku are on the same network  
  - Ensure “Control by mobile apps” is enabled or permissive on your Roku
- Firewall or VPN may block discovery
- Restart your Roku or toggle the setting if needed

## Feedback / Bug Reports

Please include in your issue:
- App version (e.g., vX.Y.Z-beta.N) (found in About sidebar; open with i icon button)
- Windows version
- Roku model / OS version (if known)
- Steps to reproduce
- Logs (if available)

## Legal / Disclaimer

- Not affiliated with Roku.
- Roku is a trademark of Roku, Inc.
- See LICENSE for license details.

## Changelog

See Releases for changelog.
