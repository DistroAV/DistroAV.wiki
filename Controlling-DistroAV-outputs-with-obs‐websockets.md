# Controlling DistroAV Outputs with obs-websockets

DistroAV registers its NDI® outputs with OBS, so you can read, change, start and stop them remotely through [obs-websocket](https://github.com/obsproject/obs-websocket) (built into OBS 28 and later).

> **Note:** obs-websocket uses a **WebSocket** connection (`ws://<host>:<port>`, default port `4455`), not HTTP REST. Each "command" below is an obs-websocket **request** (`op: 6`) sent over that connection. HTTP-only tools must go through a WebSocket bridge.

---

## Outputs exposed by DistroAV

| Output name (`outputName`) | Output kind (`outputKind`) | Matches in OBS UI |
|---|---|---|
| `NDI Main Output` | `ndi_output` | **Tools → DistroAV NDI® Settings → Main Output** |
| `NDI Preview Output` | `ndi_output` | **Tools → DistroAV NDI® Settings → Preview Output** |

Both outputs are always created when OBS starts, **including when they are disabled**. You can query and change their settings while they are stopped, and then start them remotely.

---
[obs_output_settings_modify_getoutputstatus.html](https://github.com/user-attachments/files/32966949/obs_output_settings_modify_getoutputstatus.html)


## Supported output settings

| Key | Type | Default | Description |
|---|---|---|---|
| `ndi_name` | string | *(name set in DistroAV settings)* | NDI source name that receivers on the network see. |
| `ndi_groups` | string | *(groups set in DistroAV settings, usually empty)* | Comma-separated list of NDI groups to publish to. Leave it empty to use the default group (`public`). |
| `uses_video` | bool | `true` | Send video. Advanced: leave at the default. |
| `uses_audio` | bool | `true` (Main) / `false` (Preview) | Send audio. The Preview Output never carries audio. Advanced: leave at the default. |

**Notes**

- `GetOutputSettings` returns only values that were explicitly set. A key at its default value (usually `uses_video`, and `uses_audio` on the Main Output) may not appear in the response.
- The characters `\ / : * ? " < > |` in `ndi_name` are replaced with a space. This matches the DistroAV settings dialog.
- Settings that you change on `NDI Main Output` or `NDI Preview Output` are **saved to the DistroAV configuration** and persist across OBS restarts. If the DistroAV settings dialog is open, it refreshes to show the new values.
- If you change settings while the output is **active**, the output stops and restarts automatically with the new name/groups. Receivers see the old source disappear and the new one appear.
- Starting or stopping an output remotely also updates the saved **enabled** state. An output that you started over obs-websocket starts again automatically the next time OBS launches.

---

## Supported requests

| Request | Request data | Purpose |
|---|---|---|
| `GetOutputList` | *(none)* | List all outputs, including the DistroAV outputs. |
| `GetOutputSettings` | `outputName` | Read the settings of an output. |
| `SetOutputSettings` | `outputName`, `outputSettings` | Change one or more settings. Keys you omit keep their current values. |
| `GetOutputStatus` | `outputName` | Get the live status (`outputActive`, etc.). |
| `StartOutput` | `outputName` | Start the output (enable NDI sending). |
| `StopOutput` | `outputName` | Stop the output (disable NDI sending). |
| `ToggleOutput` | `outputName` | Start the output if it is stopped, or stop it if it is active. |

### Event

| Event | Subscription | Purpose |
|---|---|---|
| `OutputStateChanged` | `Outputs` (`eventSubscriptions` bit `64`) | Sent whenever a DistroAV output starts or stops. |

---

## Examples

All requests use the standard obs-websocket v5 envelope:

```json
{ "op": 6, "d": { "requestType": "<Request>", "requestId": "<any unique id>", "requestData": { ... } } }
```

### List outputs

```json
{ "op": 6, "d": { "requestType": "GetOutputList", "requestId": "1" } }
```

Response (excerpt):

```json
{
  "outputs": [
    { "outputName": "NDI Main Output",    "outputKind": "ndi_output", "outputActive": true,  ... },
    { "outputName": "NDI Preview Output", "outputKind": "ndi_output", "outputActive": false, ... }
  ]
}
```

### Read settings

```json
{ "op": 6, "d": { "requestType": "GetOutputSettings", "requestId": "2",
  "requestData": { "outputName": "NDI Main Output" } } }
```

Response:

```json
{ "outputSettings": { "ndi_name": "OBS Main", "ndi_groups": "" } }
```

### Change the NDI name and groups

```json
{ "op": 6, "d": { "requestType": "SetOutputSettings", "requestId": "3",
  "requestData": {
    "outputName": "NDI Main Output",
    "outputSettings": { "ndi_name": "Studio A Program", "ndi_groups": "studio-a,monitors" }
  } } }
```

### Check whether an output is running

```json
{ "op": 6, "d": { "requestType": "GetOutputStatus", "requestId": "4",
  "requestData": { "outputName": "NDI Preview Output" } } }
```

Response (excerpt):

```json
{ "outputActive": false, ... }
```

### Start / stop an output

```json
{ "op": 6, "d": { "requestType": "StartOutput", "requestId": "5",
  "requestData": { "outputName": "NDI Preview Output" } } }
```

```json
{ "op": 6, "d": { "requestType": "StopOutput", "requestId": "6",
  "requestData": { "outputName": "NDI Preview Output" } } }
```

### Subscribe to output start/stop events

`Outputs` events are part of the default subscription (`All` = `2047`), so if you leave out `eventSubscriptions` from the `Identify` message (`op: 1`), you receive them. To receive **only** output events:

```json
{ "op": 1, "d": { "rpcVersion": 1, "eventSubscriptions": 64 } }
```

You then receive messages like this one:

```json
{ "op": 5, "d": { "eventType": "OutputStateChanged",
  "eventData": { "outputName": "NDI Main Output", "outputActive": true, "outputState": "OBS_WEBSOCKET_OUTPUT_STARTED" } } }
```

---

## Using a client library

**JavaScript ([obs-websocket-js](https://github.com/obs-websocket-community-projects/obs-websocket-js))**

```js
import OBSWebSocket from 'obs-websocket-js';
const obs = new OBSWebSocket();
await obs.connect('ws://localhost:4455', 'password'); // default subscription includes Outputs events
obs.on('OutputStateChanged', e => console.log(e.outputName, e.outputActive));

await obs.call('SetOutputSettings', {
  outputName: 'NDI Main Output',
  outputSettings: { ndi_name: 'Studio A Program' }
});
await obs.call('StartOutput', { outputName: 'NDI Main Output' });
```

**Python ([obsws-python](https://github.com/aatikturk/obsws-python))**

```python
import obsws_python as obs
cl = obs.ReqClient(host='localhost', port=4455, password='password')
cl.send('SetOutputSettings', {'outputName': 'NDI Preview Output',
                              'outputSettings': {'ndi_name': 'Studio A Preview'}})
cl.send('StartOutput', {'outputName': 'NDI Preview Output'})
print(cl.send('GetOutputStatus', {'outputName': 'NDI Preview Output'}, raw=True))
```

---

## Troubleshooting

- **`StartOutput` fails or returns but nothing is sent:** check that `ndi_name` is not empty. Also check the OBS log for DistroAV warnings (for example `WARN-426`: the video format is not supported).
- **Settings revert after an OBS restart:** make sure you are on a DistroAV version that saves output settings changed over obs-websocket. Older versions applied the change only for the current session.
- **Authentication:** if obs-websocket authentication is enabled (**Tools → WebSocket Server Settings**), your client must answer the `Hello` challenge. Client libraries handle this for you.
- **Test HTML File:** [obs_output_settings_modify_getoutputstatus.html](https://github.com/user-attachments/files/32966949/obs_output_settings_modify_getoutputstatus.html)

