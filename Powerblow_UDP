#!/usr/bin/env python3
"""
FunGen T-Code (UDP 8000) → Kiiroo PowerBlow BLE bridge
SR6 stays on USB/COM6; this only handles the PowerBlow.
"""

import asyncio
import re
import socket
from bleak import BleakClient, BleakScanner

# --- Config ---
UDP_IP = "0.0.0.0"
UDP_PORT = 8000
DEVICE_NAME = "PowerBlow"
SUCTION_AXIS = "A1"          # Change to "L3" if FunGen maps suck to L3

# BLE UUIDs
UUID_INIT_TX  = "00001902-0000-1000-8000-00805f9b34fb"
UUID_SUCT_TX  = "00001401-0000-1000-8000-00805f9b34fb"
UUID_REL_TX   = "00001402-0000-1000-8000-00805f9b34fb"

client = None
last_intensity = -1
last_release_time = 0

def map_position(pos: int) -> int:
    """Map T-Code position (0–9999 or 0–99) to PowerBlow intensity (0x80–0xFF)."""
    normalized = pos / 9999.0 if pos > 150 else pos / 99.0
    intensity = int(0x80 + normalized * (0xFF - 0x80))
    return max(0x80, min(0xFF, intensity))

async def send_suction(intensity: int, duration: int = 0x30):
    global client, last_intensity
    if not client or not client.is_connected or intensity == last_intensity:
        return
    last_intensity = intensity
    try:
        await client.write_gatt_char(UUID_SUCT_TX, bytes([intensity, duration]), response=False)
        print(f"Suction {intensity:#04x}")
    except Exception as e:
        print(f"Suction error: {e}")

async def send_release():
    global client, last_intensity
    if not client or not client.is_connected:
        return
    last_intensity = 0
    try:
        await client.write_gatt_char(UUID_REL_TX, bytes([0x80, 0x20]), response=False)
        print("Release")
    except Exception as e:
        print(f"Release error: {e}")

async def init_device():
    try:
        await client.write_gatt_char(UUID_INIT_TX, bytes.fromhex("0032000000"), response=False)
        print("PowerBlow initialized")
    except Exception as e:
        print(f"Init note: {e}")

def parse_tcode(text: str) -> dict:
    """Extract axis:value pairs from T-Code string."""
    axes = {}
    for match in re.finditer(r"([A-Z]\d+)(\d{2,4})", text, re.IGNORECASE):
        axes[match.group(1).upper()] = int(match.group(2))
    return axes

async def udp_listener():
    sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    sock.bind((UDP_IP, UDP_PORT))
    sock.setblocking(False)
    print(f"Listening on UDP {UDP_PORT} for T-Code...")

    loop = asyncio.get_event_loop()
    while True:
        try:
            data, _ = await loop.sock_recvfrom(sock, 1024)
            text = data.decode(errors="ignore").strip()
            if not text:
                continue

            axes = parse_tcode(text)
            if SUCTION_AXIS not in axes:
                continue

            pos = axes[SUCTION_AXIS]
            if pos < 8:                     # near-zero = release vacuum
                await send_release()
            else:
                intensity = map_position(pos)
                await send_suction(intensity)

        except Exception as e:
            print(f"UDP error: {e}")
            await asyncio.sleep(0.005)

async def main():
    global client
    print("Scanning for PowerBlow...")
    devices = await BleakScanner.discover(timeout=12.0)
    target = next((d for d in devices if d.name and DEVICE_NAME.lower() in d.name.lower()), None)

    if not target:
        print("PowerBlow not found. Confirm it is on and in Bluetooth mode.")
        return

    print(f"Connecting to {target.name} [{target.address}]")
    async with BleakClient(target.address) as c:
        client = c
        await init_device()
        await udp_listener()

if __name__ == "__main__":
    asyncio.run(main())
