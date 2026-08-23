# MAVP2P Installation and Setup Guide for Raspberry Pi

## Overview
This guide covers the installation and configuration of `mavp2p` on a Raspberry Pi companion computer. The setup allows the Pi to act as a telemetry bridge, pulling MAVLink data from a Flight Controller over TCP and broadcasting it to multiple endpoints (like Mission Planner on a Ground Station laptop) using TCP and UDP.

## Prerequisites
* A Raspberry Pi running a 64-bit Linux OS (required for the `arm64v8` binary).
* SSH access to your Raspberry Pi.
* A Flight Controller connected to the same network (default IP in this guide: `192.168.144.30`).
* **Tailscale** installed and configured on both the Pi and your Ground Station (required for the systemd service dependencies).

---

## Part 1: Installation

1. Create a temporary installation directory and navigate into it:
   ```bash
   mkdir install
   cd install
   ```

2. Download the `mavp2p` binary from the official GitHub repository. *(Note: This downloads v1.3.1 for ARM64)*:
   ```bash
   wget https://github.com/bluenviron/mavp2p/releases/download/v1.3.1/mavp2p_v1.3.1_linux_arm64v8.tar.gz
   ```

3. Extract the downloaded archive:
   ```bash
   tar xvf mavp2p_v1.3.1_linux_arm64v8.tar.gz
   ```

4. Move the executable to a standard system path so it can be run from anywhere:
   ```bash
   sudo mv mavp2p /usr/local/sbin
   ```

5. Verify the installation by checking the help menu:
   ```bash
   mavp2p --help
   ```

---

## Part 2: Manual Testing (Optional)

Before fully automating the startup, you can verify your connections manually.

1. Reboot your Raspberry Pi and SSH back into it.
2. Run the following command to create a bridge between the Flight Controller and your Ground Station laptop:
   ```bash
   mavp2p tcpc:192.168.144.30:5760 udpc:dell-laptop:14550
   ```
   *Explanation: `tcpc` connects as a TCP client to the Flight Controller. `udpc` sends UDP packets to the hostname `dell-laptop` on port 14550.*
3. Open Mission Planner on your laptop. Because UDP is being used, Mission Planner should auto-detect the MAVLink stream and connect automatically.

---
