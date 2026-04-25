# NDI & Streaming

AnchorCast can send the projection feed to OBS, vMix, Wirecast, or any NDI-capable software for live streaming.

---

## NDI Output

AnchorCast appears as an NDI source named **AnchorCast** in any NDI-compatible software on the same network.

### Requirements

- **NDI 6 SDK** installed on the AnchorCast computer ([ndi.video/for-developers](https://ndi.video/for-developers/ndi-sdk/))
- The NDI addon compiled for your Electron version (see below)
- Both computers on the same network (wired recommended for reliability)

### Building the NDI Addon (Windows)

1. Install [NDI 6 SDK](https://ndi.video/for-developers/ndi-sdk/) — installs to `C:\Program Files\NDI\NDI 6 SDK\`
2. Install **Visual Studio Build Tools** with the C++ workload
3. Run:

```bash
cd ndi-addon
npm install --ignore-scripts
node-gyp rebuild --target=31.0.0 --arch=x64 --dist-url=https://electronjs.org/headers
```

Or run `build-ndi.bat` — it auto-detects your Electron version.

### Connecting in OBS

1. In OBS: **Sources → Add → NDI Source**
2. Select **AnchorCast** from the source name dropdown
3. Click OK

### Connecting in vMix

1. In vMix: **Add Input → NDI / Desktop Capture**
2. Select **AnchorCast** from the list

### Connecting in Wirecast

1. In Wirecast: **Add Shot → NDI Sources**
2. Select **AnchorCast**

---

## MJPEG Stream Fallback

If the NDI addon is not available, AnchorCast streams via MJPEG — compatible with any browser-based streaming tool.

**Stream URL:** `http://[AnchorCast-IP]:49876/stream`

### OBS (MJPEG)

1. Add Source → **Browser Source**
2. URL: `http://localhost:49876/stream` (if OBS is on the same machine)
3. Width: 1920, Height: 1080

### vMix (MJPEG)

1. Add Input → **Web Browser**
2. URL: `http://[PC-IP]:49876/stream`

---

## Tips

> Use a wired Ethernet connection between the AnchorCast computer and the streaming computer for lowest latency NDI output.

> The MJPEG stream adds ~1–2 seconds of latency. NDI is near-zero latency.
