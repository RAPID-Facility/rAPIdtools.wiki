rAPIdtools ships a local web application, `rapidtools-gui`, that runs the detect / extract / analyze workflow for aerial and street-level imagery without code; it is built on the Python standard library, opens in your browser, and can be shared with colleagues behind an access token.

The full reference lives in the published docs: [Graphical interface](https://rapid-facility.github.io/rAPIdtools/gui.html). This page is the short version. For a server that colleagues reach over HTTPS, see [[Deployment]].

## Starting the app

```bash
rapidtools-gui            # console script installed with the package
python -m rapidtools.gui  # equivalent
```

Or from Python:

```python
from rapidtools.gui import launch_asset_analysis_app

launch_asset_analysis_app(port=8765, open_browser=True)
```

The server binds `127.0.0.1:8765` by default, writes downloads and results to `./asset_analysis_output`, and opens a browser tab. Press Ctrl+C to stop it.

### Command-line flags

| Flag | Default | Meaning |
| --- | --- | --- |
| `--host` | `127.0.0.1` | Interface to bind. Use `0.0.0.0` to reach it from other machines. |
| `--port` | `8765` | TCP port. |
| `--output-dir` | `./asset_analysis_output` | Where downloads and results are written. |
| `--no-browser` | off | Do not open a browser tab. |
| `--token` | unset | Shared access token required to use the app; `auto` generates one. |
| `--data-root` | unset | Limit the file browser and every file path to this directory. |
| `--smtp-host` | unset | SMTP relay for email notifications (email is off when unset). |
| `--smtp-port` | 587 | SMTP port (465 with `--smtp-ssl`). |
| `--smtp-user` | unset | SMTP login. |
| `--smtp-from` | unset | Sender address. |
| `--smtp-ssl` | off | Implicit TLS instead of STARTTLS. |
| `--public-url` | bound URL | Link put in notifications when the server sits behind a proxy or tunnel. |

### Environment variables

| Variable | Replaces |
| --- | --- |
| `RAPIDTOOLS_GUI_TOKEN` | `--token` |
| `RAPIDTOOLS_GUI_NO_BROWSER` | `--no-browser` (any non-empty value) |
| `RAPIDTOOLS_SMTP_HOST`, `RAPIDTOOLS_SMTP_PORT`, `RAPIDTOOLS_SMTP_USER`, `RAPIDTOOLS_SMTP_FROM` | the matching `--smtp-*` flags |
| `RAPIDTOOLS_SMTP_PASSWORD` | the SMTP password (there is no flag for it) |
| `RAPIDTOOLS_SMTP_SSL` | `--smtp-ssl` (`1`, `true` or `yes`) |
| `RAPIDTOOLS_PUBLIC_URL` | `--public-url` |

Flags win over the environment.

## The three steps

The aerial image stays on screen for the whole session and is updated with every result.

1. **Imagery.** Find the place on the map (satellite basemap, RAPID survey coverage, address search) and draw a box, then stitch a Bing or Google basemap over it (no API key; the tile count is checked before anything downloads), load a GeoTIFF from your computer, or download a UW RAPID sample. The image streams native-resolution pixels as you zoom (toggle *Full resolution* to fall back to the lightweight preview), so multi-gigabyte orthomosaics can be inspected without loading them into the browser. Street-level discovery can start from the box alone.
2. **Detect and analyze.** Three cards:
   - *Assets*: detect them in the image with SAM 3 (on a Bing or Google basemap or on the image itself, with *Keep every detected instance separate* for countable objects such as vehicles), discover objects along a Mapillary street survey (`vehicles, utility poles, fire hydrants` are located from Mapillary's own detections, the survey vehicle removed, repeated sightings triangulated; a Mapillary token is required and *RAPID token* fetches the one used by the examples), or load a GeoJSON with asset locations.
   - *Imagery for analysis*: aerial crops of the loaded image, Google Street View panoramas cropped to each footprint (no key), Mapillary panoramas of each footprint, or the closest Mapillary views of each discovered object. The asset can be marked on every crop with an outline, bounding box or corner brackets.
   - *Analysis model and prompt*: every model in [[Supported Models]] is available, including any Hugging Face vision-language checkpoint with optional 4-bit loading. *Fetch models* lists the IDs your key can reach. Temperature, output length and JSON mode live under *Advanced options*. The prompt comes from a file, the sample library (aerial CHS, street-level CHS, street-level recovery) or the prompt builder.
3. **Results.** Hover over an asset to see its attributes, click one to view the exact crops the model analyzed, colour the overlay by any inferred attribute, browse the attribute table and download the GeoJSON outputs (see [[Data Formats and Export]]).

## The prompt builder

*Build a prompt* walks through task and role, output fields (each becomes one attribute on every asset), visual indicators for every class, analysis steps and edge cases, and assembles a prompt in the layout of the sample prompts. Its assistant uses any rAPIdtools model backend text-only (the selected analysis model, or a local Gemma 4 or Qwen checkpoint) to draft a specification from a one-line description, refine it, suggest indicators for a class, review the finished prompt, or import an existing prompt. Nothing reaches the prompt editor until you press *Use this prompt*.

## The map

The interface opens on a map. Satellite tiles (Bing or Google) are fetched through the server, so no key is needed. Cyan lines show where street-level imagery exists on Mapillary: by default the UW RAPID Facility surveys, or every contributor with *RAPID surveys only* off. The RAPID routes come from a local database that the server builds on first start (about 15 seconds for the continental United States) and stores as `survey_routes_z13.json.gz` under `~/.cache/rapidtools`; *refresh* in the layer panel rebuilds it. Hold Shift and drag (or press *Draw box*) to choose the working area; the tile zoom level is picked automatically from the size of the box, up to a 2,500-tile limit.

## Long runs: cancel, leave, get notified

Jobs run on the server, not in the browser tab. Progress and log output stream into the page, **Cancel** stops detection or inference at the next tile or batch and keeps the results produced so far, and you can close the tab and reopen the same address later. A bar appears under the header once a job has been running for a while:

- **Notify me when it's done** sends one message to an email address or a webhook URL (Slack, Teams or any endpoint accepting JSON). Email needs an SMTP relay configured with the `--smtp-*` flags above; without one the bar accepts webhook URLs only and says so.
- **Browser alert** shows a desktop notification; the tab must stay open (a background tab is fine).

Headless: `POST /api/notify` with `{"target": ...}` arms the message, `/api/state` reports it under `notify`, and `rapidtools.gui.Notifier` can be used directly.

## Sharing with colleagues

Run the server on the machine with the GPU and the imagery, bind it to the network, and protect it with a token:

```bash
rapidtools-gui --host 0.0.0.0 --token auto --data-root /data/eaton --no-browser
```

The terminal prints a share link of the form `http://<host>:8765/?token=...`. Anyone opening that link, or entering the token on the sign-in page, can use the app; everyone else gets the sign-in page. `--data-root` confines the file browser and every path to one directory, and `RAPIDTOOLS_GUI_TOKEN` can supply the token instead of the flag. Everyone connected shares one workspace and one job queue, which suits a small team taking turns rather than many simultaneous users.

Keep the server on your institution's network or a VPN: the token protects the app, not the transport, which is plain HTTP. Binding a non-loopback interface without a token logs a warning. For HTTPS, Docker, notifications and a GPU, see [[Deployment]].

## Scripting the same workflow

The GUI drives `rapidtools.gui.AssetAnalysisWorkflow`, which is usable headlessly with four settings dataclasses:

| Dataclass | Method | Purpose |
| --- | --- | --- |
| `RegionImagerySettings` | `download_basemap()` | Stitch a Bing or Google basemap over a box or a GeoJSON extent. |
| `DetectionSettings` | `detect()` | SAM 3 detection on the image or a basemap. |
| `StreetDetectionSettings` | `discover_street()` | Object discovery along a Mapillary survey. |
| `InferenceSettings` | `analyze()` | VLM inference with the chosen imagery, model and prompt. |

```python
from rapidtools.gui import AssetAnalysisWorkflow, RegionImagerySettings

wf = AssetAnalysisWorkflow(progress_callback=print)
raster = wf.download_basemap(RegionImagerySettings(
    output_dir='output', provider='google', zoom=19,
    min_lon=-117.489, min_lat=47.711, max_lon=-117.487, max_lat=47.7125,
))
```

`AssistSettings` and `assist()` expose the prompt assistant; `PromptSpec`, `assemble_prompt` and `PromptAssistant` build prompts without the server. The complete example is in the [GUI docs](https://rapid-facility.github.io/rAPIdtools/gui.html); the underlying components are described in [[Aerial Imagery Workflows]] and [[Street-Level Imagery Workflows]].
