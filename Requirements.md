# Requirements & Caveats

This page covers system requirements and known compatibility issues for running Sonorium.

---

## Home Assistant Addon Requirements

### Minimum Requirements
- Home Assistant OS, Supervised, or Container installation
- MQTT broker (Mosquitto addon recommended)
- At least one media_player entity for audio output

### Supported Architectures
- **amd64** (x86-64)
- **aarch64** (ARM64, Raspberry Pi 4/5)

---

## Proxmox / Virtualization Users

### CPU Type Must Be Set to "host"

**If you run Home Assistant as a VM in Proxmox (or other hypervisors), you MUST configure the CPU type correctly.**

Sonorium uses numpy for real-time audio processing. Numpy requires modern CPU instructions (AVX, SSE4) that are only available when the VM is configured to pass through the host CPU features.

#### Symptoms of Incorrect Configuration
```
Segmentation fault (core dumped)
```
The addon crashes immediately on startup with no other error message.

#### The Fix

1. **Shut down** your Home Assistant VM
2. In Proxmox, select the VM → **Hardware** → **Processor**
3. Change **Type** from `qemux86-64` (or similar) to **`host`**
4. **Start** the VM

#### Why This Matters

| CPU Type | What It Does | Numpy Works? |
|----------|--------------|--------------|
| `host` | Passes through your actual CPU features | **Yes** |
| `qemux86-64` | Emulates a generic x86-64 CPU | No - segfaults |
| `kvm64` | Basic KVM virtualized CPU | May work |
| `Westmere`, `SandyBridge`, etc. | Emulates specific Intel CPUs | Varies |

**Always use `host`** unless you have a specific reason not to (like live migration between different CPU types).

#### Other Hypervisors

- **VMware**: Use "Host" CPU passthrough
- **Hyper-V**: Enable nested virtualization and use default processor
- **VirtualBox**: Enable PAE/NX and use host CPU features

---

## Docker Requirements

- A Docker host on **amd64** (x86-64). The image is `ghcr.io/synssins/sonorium:latest`.
- The container on the host's network (`network_mode: host`), so it can find speakers on your network and speakers can reach it on port 8008.
- Home Assistant and MQTT are optional: without them, Sonorium uses the speakers it finds on the network.

See [Docker](https://github.com/synssins/sonorium#docker) in the README for the compose file.

---

## Standalone Windows App Requirements

### Minimum Requirements
- Windows 10 or later (64-bit)
- No installation required (portable executable)

### Optional
- DLNA/UPnP speakers for network streaming
- Sonos speakers (discovered automatically)
- Arylic/Linkplay speakers

---

## Audio File Requirements

### Supported Formats
- MP3
- WAV
- FLAC
- OGG

### Recommendations
- **Sample rate**: 44.1kHz or 48kHz
- **Bit depth**: 16-bit or 24-bit
- **Channels**: Stereo preferred, mono supported
- **Duration**: Any length (short files usually work best as Intermittent)

---

## Network Requirements

### For Network Speakers
- Speakers must be on the same network/VLAN as the Sonorium server
- HTTP port 8008 (or configured port) must be accessible
- mDNS/Bonjour for speaker discovery (optional but recommended)

### For Home Assistant Addon
- MQTT broker accessible from the addon
- Ingress enabled for sidebar access (default)
