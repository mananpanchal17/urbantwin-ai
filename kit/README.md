# Kit side of UrbanTwin AI (mirror)

The Omniverse Kit half of the streaming demo. It runs inside NVIDIA's `kit-app-template`
(`C:\Users\arnav\omniverse\kit-app-template`, branch `phase13-streaming-kit`); this folder is a copy so
the code the dashboard depends on is versioned with the rest of the project.

| Path | Goes to (in kit-app-template) | What it does |
|---|---|---|
| `extensions/urbantwin.view_commands/` | `source/extensions/` | Applies allow-listed browser commands: camera, Before/After (`demoState`), overlays `behavior`, `congestion` (Pune heat map, `/World/Routes`), `flood` (Pune demo water, `/World/Flood`), `shade`, `none`. Keeps `/World/Interventions` (Pune After arm) visible in every lens but `none`. |
| `extensions/urbantwin.stage_autoload/` | `source/extensions/` | Opens the stage from `/app/auto_load_usd` with a clean view (no editor chrome). |
| `apps/urbantwin_streaming.kit` | `source/apps/` | The headless streaming app. |
| `launch_urbantwin_streaming.bat`, `launch_urbantwin_inspector.bat` | repo root | Launchers; `URBANTWIN_STAGE` selects the stage (`tools/demo_launch.ps1 -City pune` sets it). |

After copying, relaunch Kit (`.\tools\demo_launch.ps1 -City pune -Force` from the Argus repo). The API
(`api/validation.py`) and dashboard (`frontend/lib/types.ts`) carry the same overlay allow-list; change all
three together.

## Prepare the Pune scene on Windows

The checkout includes the city geometry. Generate the pedestrian routes, animated layers and 400 m view before starting Kit for the first time. From the UrbanTwin repository root, run these commands in PowerShell using the same Python environment as the API.

```powershell
python -m pip install numpy usd-core
Push-Location .\cities\pune
python .\pune_sim.py
python .\pune_view.py
Pop-Location
$env:URBANTWIN_STAGE = (Resolve-Path '.\cities\pune\main_view_400m.usda').Path.Replace('\', '/')
```

Start the [Kit streaming host](../docs/PHASE13_STREAMING_KIT.md) from the same PowerShell session so it inherits `URBANTWIN_STAGE`. Keep Kit running while you use the [dashboard](../README.md).

## Check the live 3D view

With the API running on port 8000, check the stream from a second PowerShell window.

```powershell
Invoke-RestMethod 'http://127.0.0.1:8000/api/stream/config' | Select-Object status, city, stage
```

- **`offline`** — Check the Kit log for startup errors and confirm the signaling server is listening on TCP port 49100.
- **`available`** — The API can reach the signaling server. Open or refresh [UrbanTwin](http://127.0.0.1:3001/) in Brave, Chrome or Edge and look for **Viewport live**.
- **RTX Loading** — The browser can receive video while Kit is still compiling shaders. On the first launch this can take several minutes. Leave Kit running until the log shows `RTX ready`, then check that buildings, pedestrians and traffic appear.
