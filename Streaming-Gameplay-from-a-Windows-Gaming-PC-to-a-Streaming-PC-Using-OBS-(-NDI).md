# Streaming Gameplay from a Windows Gaming PC to a Streaming PC Using OBS (+NDI)

This guide explains how to stream gameplay from one Windows PC (the **Gaming PC**) to another Windows PC (the **Streaming PC**) using **OBS Studio** and **NDI (via DistroAV)**. The Gaming PC captures and sends the video over your local network, while the Streaming PC handles overlays, audio, and the live stream output.

---

## Overview

**High-level setup:**

- **Gaming PC**
  - Runs the game
  - Runs OBS
  - Captures the game window
  - Sends video output over the local network using NDI (DistroAV)

- **Streaming PC**
  - Runs OBS
  - Receives the NDI stream from the Gaming PC
  - Adds overlays, chat, and audio
  - Streams live to your platform (Twitch, YouTube, etc.)

Both machines must be on the same **wired Ethernet network** for best performance.

---

## Requirements

### Hardware

- Two Windows PCs:
  - One **Gaming PC**
  - One **Streaming PC**
- Wired Ethernet connection between both PCs (Gigabit recommended)

### Software (Install on **both** PCs)

- [OBS Studio](https://obsproject.com/download)
- [**DistroAV** (NDI plugin for OBS)](https://github.com/DistroAV/DistroAV/releases/latest)
- [**NDI Tools**](https://ndi.video/tools/?utm_source=DistroAV&utm_medium=links&utm_campaign=DistroAV-Wiki)

> ⚠️ Make sure OBS is closed while installing plugins.

---

## Network Notes

- Both PCs must be on the same local network
- Avoid Wi‑Fi if possible; wired Ethernet provides much lower latency and fewer dropped frames
- Firewalls may need to allow OBS and NDI traffic

---

## Setup Instructions

### Step 1: Configure the Gaming PC

1. Start your game on the Gaming PC.
2. Launch **OBS Studio**.
3. Create or select your main scene.
4. Add a **Window Capture** source:
   - Click **+** under *Sources*
   - Select **Window Capture**
   - Choose your game window from the list
5. Verify the game appears correctly in the OBS preview.

#### Enable NDI Output

1. In OBS, go to **Tools → DistroAV Settings**.
2. Toggle **Program Output** to **ON**.
3. Close the settings window.

At this point, OBS on the Gaming PC is sending the game video over your local network using NDI.

---

### Step 2: Configure the Streaming PC

1. Launch **OBS Studio** on the Streaming PC.
2. Create or select your main scene.
3. Add an **NDI Source**:
   - Click **+** under *Sources*
   - Select **NDI Source**
   - Leave the source name as default (or name it as desired)
4. In the **Source** dropdown list:
   - Select the entry named:
     ```
     <GamingPC-MachineName> (OBS)
     ```
5. Click **OK**.

You should now see the gameplay from the Gaming PC appear in the preview window.

---

## Streaming and Customization

Once the NDI feed is visible, the Streaming PC is ready to go live.

### Recommended Tasks on the Streaming PC

- Add stream overlays (alerts, borders, branding)
- Add chat windows
- Configure microphones and audio sources
- Apply filters and transitions
- Start the live stream to your platform of choice

> 💡 All stream customization should be done **only** on the Streaming PC.

---

## Troubleshooting

### NDI Source Not Appearing

- Ensure **Program Output** is enabled in DistroAV on the Gaming PC
- Confirm both PCs are on the same network
- Restart OBS on both machines
- Verify NDI Tools is installed on both PCs

### High Latency or Dropped Frames

- Use wired Ethernet instead of Wi‑Fi
- Close unnecessary applications on both PCs
- Lower the output resolution or frame rate on the Gaming PC

### Black Screen in Window Capture

- Run OBS and the game with the same GPU (especially on laptops)
- Try switching between Window Capture and Game Capture
- Make sure the game is not minimized

---

## Summary

This setup offloads streaming and encoding work to a second PC, improving game performance and stream stability. Using OBS with DistroAV (NDI) allows for a clean, low-latency local network video pipeline while keeping your Gaming PC focused on gameplay.

---

