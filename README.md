# RayneoGenUI · OpenRayneo

[English](README.en.md) · [Agent Display Skill](https://github.com/Tobi1chi/OpenRayneo/tree/main/skills/openrayneo-display) · [Drawing Tutorial](skills/openrayneo-display/references/drawing.md) · [Animation Tutorial](skills/openrayneo-display/references/animation.md) · [Legacy Companion App](Legacy/README.md)

Let your agent display task progress, charts, and animated graphics directly on RayNeo iO glasses. The phone runs an rApp built with the official Thunderbird SDK, while the computer runs a local gateway. You can keep chatting with the agent or turn the glasses’ dial to switch cards. The display connection requires no model key or microphone.

## Getting Started

You’ll need the companion Thunderbird AI mobile app, connected iO glasses, and a computer on the same trusted local network. Node.js 24.11+ and uv are recommended for the computer. This is currently a development version; see [Release Readiness](docs/runbook.md) for the store review status.

1. Install dependencies and build from the repository root.

   ```sh
   npm ci
   npm run check
   npm run build
   npx --no-install rapp verify build/RayneoGenUI.rpk --json
   ```

2. Import `build/RayneoGenUI.rpk` in the Thunderbird AI developer tools and open the app. The display will remain blank the first time it starts.
3. Run `npm run gateway` on the computer. If you have multiple network interfaces, add `--` followed by the actual private IPv4 address. On the phone’s home screen, select “Scan to Connect” and verify the address and certificate. Once paired, the display will show “Waiting for agent push.”
4. In another terminal, set the control key generated for this session in the `OPENRAYNEO_KEY` environment variable. Do not send the key, QR code, or screenshots containing credentials to a model. Run the examples below, or have an agent on the same computer use the [Display Skill](skills/openrayneo-display/SKILL.md).

   ```sh
   cd skills/openrayneo-display
   uv run scripts/display.py status
   uv run scripts/display.py define examples/saturn.json
   uv run scripts/display.py present examples/orbit.json
   ```

The host plays the binary-star orbit, so the computer doesn’t need to send data frame by frame. To close it, run `uv run scripts/display.py close orbit REV`, replacing REV with the version number in the publish receipt.

## Design Your Own Displays

| What you want to do | Where to start |
| --- | --- |
| Draw curves, gauges, and icons | [Drawing Primitives and Bindings](skills/openrayneo-display/references/drawing.md) |
| Keep graphics rotating or scaling | [Native Layer Animations](skills/openrayneo-display/references/animation.md) |
| Update multiple cards independently and switch the foreground card | [Calls and Protocol](docs/protocol.md) |
| Troubleshoot scanning and connections, or prepare for release | [Runbook](docs/runbook.md) |

Voice input is disabled in the current version. The camera is used only to scan QR codes on demand. Offline examples do not load automatically. The phone can preview the current card and calibrate the dial. Turn counterclockwise to go to the previous card, clockwise to go to the next card, and press to use the host’s default behavior.

## How the Two Skills Work Together

- [openrayneo-display](skills/openrayneo-display/) is for agents using the glasses. Copy the entire directory into that agent’s skills directory to keep the scripts, examples, and tutorials together. The scripts access only the loopback interface on the computer running the gateway.
- The official Thunderbird `rapp-development` skill is for agents developing rApps. Run `npx --no-install rapp agent setup --client codex` to install the skill that matches the project SDK and configure the local MCP. See the runbook for store tools.

[Legacy](Legacy/) contains the original Swift, Android, Bridge, original skill, architecture notes, and workflows. Start in that directory when developing the legacy version. The legacy version and the rApp use different deployment methods and control interfaces.
