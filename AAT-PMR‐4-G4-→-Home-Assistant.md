
# Integração via Python + MQTT Discovery

> Este documento descreve a abordagem **Python + MQTT (Discovery)** para expor controles do **AAT PMR-4 G4** como entidades no Home Assistant.

---

## Arquitetura

```
PMR (TCP 5000)
        ↓
Python Bridge (Socket TCP)
        ↓
MQTT (Mosquitto)
        ↓
Home Assistant (MQTT Discovery)
```

---

## Pré-requisitos

- Broker MQTT (ex.: Mosquitto) acessível pelo Home Assistant
- Integração MQTT habilitada no Home Assistant
- Python 3.10+ no host que vai rodar o bridge

Dependência:

```bash
pip install paho-mqtt
```

---

## Configuração (variáveis de ambiente)

O script abaixo lê estas variáveis:

- `PMR_IP` (default: `192.168.1.50`)
- `PMR_PORT` (default: `5000`)
- `PMR_ZONES` (default: `4`)
- `MQTT_HOST` (default: `localhost`)
- `MQTT_PORT` (default: `1883`)
- `MQTT_USER` (default: vazio)
- `MQTT_PASS` (default: vazio)
- `MQTT_DISCOVERY_PREFIX` (default: `homeassistant`)
- `PMR_DEVICE_ID` (default: `aat_pmr4`)
- `PMR_BASE_TOPIC` (default: `pmr/<PMR_DEVICE_ID>`)
- `PMR_POLL_SECONDS` (default: `5`)
- `PMR_SOCKET_TIMEOUT` (default: `2`)

Exemplo de execução:

```bash
PMR_IP=192.168.1.50 PMR_PORT=5000 PMR_ZONES=4 MQTT_HOST=192.168.1.10 MQTT_PORT=1883 python3 pmr4_mqtt_bridge.py
```

---

## Script (pmr4_mqtt_bridge.py)

> Ajuste o parser `parse_getall()` se o seu `GETALL` tiver variações no firmware/modelo.

```python
#!/usr/bin/env python3
import os
import time
import json
import socket
from typing import Dict, Any, Optional

import paho.mqtt.client as mqtt

# ====== CONFIG ======
PMR_IP = os.getenv("PMR_IP", "192.168.1.50")
PMR_PORT = int(os.getenv("PMR_PORT", "5000"))
ZONES = int(os.getenv("PMR_ZONES", "4"))

MQTT_HOST = os.getenv("MQTT_HOST", "localhost")
MQTT_PORT = int(os.getenv("MQTT_PORT", "1883"))
MQTT_USER = os.getenv("MQTT_USER", "")
MQTT_PASS = os.getenv("MQTT_PASS", "")

DISCOVERY_PREFIX = os.getenv("MQTT_DISCOVERY_PREFIX", "homeassistant")
DEVICE_ID = os.getenv("PMR_DEVICE_ID", "aat_pmr4")
BASE_TOPIC = os.getenv("PMR_BASE_TOPIC", f"pmr/{DEVICE_ID}")

POLL_SECONDS = int(os.getenv("PMR_POLL_SECONDS", "5"))
SOCKET_TIMEOUT = float(os.getenv("PMR_SOCKET_TIMEOUT", "2"))


def mk_cmd(tid: int, body: str) -> str:
    return f"[t{tid:03d} {body}]"


def parse_getall(resp: str, zones: int) -> Optional[Dict[str, Any]]:
    """Parse de GETALL (ajuste se seu firmware variar).

    Espera algo como:
      [R001 GETALL PMR7 V1.13 OFF 12345 60 6 30 OFF 14 14 20 7 ...]

    Campos (alto nível):
    - model, firmware, power, tcpport, tcptimeout
    - por zona: input, volume, mute, bass, treble, balance, preamp
    """
    resp = resp.strip()
    if "GETALL" not in resp:
        return None

    start = resp.find("[")
    end = resp.rfind("]")
    if start != -1 and end != -1 and end > start:
        resp = resp[start + 1 : end]  # remove [ ]

    tokens = resp.split()
    try:
        idx = tokens.index("GETALL")
    except ValueError:
        return None

    payload = tokens[idx + 1 :]
    if len(payload) < 5:
        return None

    model = payload[0]
    fw = payload[1]
    power = payload[2]
    tcpport = int(payload[3])
    tcptimeout = int(payload[4])

    zone_fields = 7
    expected = 5 + zones * zone_fields
    if len(payload) < expected:
        return None

    zones_data: Dict[str, Any] = {}
    offset = 5
    for z in range(1, zones + 1):
        chunk = payload[offset : offset + zone_fields]
        offset += zone_fields
        zones_data[str(z)] = {
            "input": int(chunk[0]),
            "volume": int(chunk[1]),
            "mute": chunk[2],
            "bass": int(chunk[3]),
            "treble": int(chunk[4]),
            "balance": int(chunk[5]),
            "preamp": int(chunk[6]),
        }

    return {
        "model": model,
        "firmware": fw,
        "power": power,
        "tcpport": tcpport,
        "tcptimeout": tcptimeout,
        "zones": zones_data,
        "ts": int(time.time()),
    }


class PMRBridge:
    def __init__(self) -> None:
        self.sock: Optional[socket.socket] = None
        self.mqttc = mqtt.Client()

    def mqtt_connect(self) -> None:
        if MQTT_USER:
            self.mqttc.username_pw_set(MQTT_USER, MQTT_PASS)
        self.mqttc.on_message = self.on_mqtt_message
        self.mqttc.connect(MQTT_HOST, MQTT_PORT, 60)
        self.mqttc.subscribe(f"{BASE_TOPIC}/zone/+/set/#")
        self.mqttc.loop_start()

    def pmr_connect(self) -> None:
        if self.sock:
            try:
                self.sock.close()
            except Exception:
                pass
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        s.settimeout(SOCKET_TIMEOUT)
        s.connect((PMR_IP, PMR_PORT))
        self.sock = s

    def pmr_send(self, cmd: str) -> str:
        if not self.sock:
            self.pmr_connect()
        assert self.sock is not None
        self.sock.sendall((cmd + "\r\n").encode("utf-8"))
        try:
            data = self.sock.recv(8192)
            return data.decode("utf-8", errors="ignore")
        except socket.timeout:
            return ""

    def publish(self, topic: str, payload: Any, retain: bool = True) -> None:
        if isinstance(payload, (dict, list)):
            payload = json.dumps(payload)
        self.mqttc.publish(topic, payload, retain=retain)

    def publish_discovery(self) -> None:
        device = {
            "identifiers": [DEVICE_ID],
            "name": "AAT PMR",
            "manufacturer": "AAT",
            "model": "PMR-4 G4",
        }

        for z in range(1, ZONES + 1):
            zid = str(z)
            state_topic = f"{BASE_TOPIC}/zone/{zid}/state"
            cmd_base = f"{BASE_TOPIC}/zone/{zid}/set"

            # Sensor JSON por zona (atributos)
            sensor_cfg_topic = f"{DISCOVERY_PREFIX}/sensor/{DEVICE_ID}_zone{zid}_json/config"
            sensor_cfg = {
                "name": f"PMR Zone {zid} State",
                "unique_id": f"{DEVICE_ID}_zone{zid}_json",
                "state_topic": state_topic,
                "value_template": "{{ value_json.volume }}",
                "json_attributes_topic": state_topic,
                "device": device,
            }
            self.publish(sensor_cfg_topic, sensor_cfg, retain=True)

            # Volume
            num_cfg_topic = f"{DISCOVERY_PREFIX}/number/{DEVICE_ID}_zone{zid}_volume/config"
            num_cfg = {
                "name": f"PMR Zone {zid} Volume",
                "unique_id": f"{DEVICE_ID}_zone{zid}_volume",
                "command_topic": f"{cmd_base}/volume",
                "state_topic": state_topic,
                "value_template": "{{ value_json.volume }}",
                "min": 0,
                "max": 87,
                "step": 1,
                "mode": "slider",
                "device": device,
            }
            self.publish(num_cfg_topic, num_cfg, retain=True)

            # Mute
            sw_cfg_topic = f"{DISCOVERY_PREFIX}/switch/{DEVICE_ID}_zone{zid}_mute/config"
            sw_cfg = {
                "name": f"PMR Zone {zid} Mute",
                "unique_id": f"{DEVICE_ID}_zone{zid}_mute",
                "command_topic": f"{cmd_base}/mute",
                "state_topic": state_topic,
                "value_template": "{{ value_json.mute }}",
                "payload_on": "ON",
                "payload_off": "OFF",
                "device": device,
            }
            self.publish(sw_cfg_topic, sw_cfg, retain=True)

    def on_mqtt_message(self, client, userdata, msg) -> None:
        topic = msg.topic
        payload = msg.payload.decode("utf-8", errors="ignore").strip()

        # topic: pmr/<device>/zone/<z>/set/<cmd>
        parts = topic.split("/")
        if len(parts) < 6:
            return
        z = parts[3]
        cmd = parts[5]

        try:
            if cmd == "volume":
                v = int(float(payload))
                self.pmr_send(mk_cmd(1, f"VOLSET {z} {v}"))
            elif cmd == "mute":
                if payload.upper() == "ON":
                    self.pmr_send(mk_cmd(2, f"MUTEON {z}"))
                else:
                    self.pmr_send(mk_cmd(3, f"MUTEOFF {z}"))
        except Exception:
            pass

    def poll_loop(self) -> None:
        while True:
            try:
                resp = self.pmr_send(mk_cmd(10, "GETALL"))
                state = parse_getall(resp, ZONES)
                if state:
                    for z, zstate in state["zones"].items():
                        self.publish(f"{BASE_TOPIC}/zone/{z}/state", zstate, retain=True)
                    self.publish(
                        f"{BASE_TOPIC}/device/state",
                        {
                            "model": state["model"],
                            "firmware": state["firmware"],
                            "power": state["power"],
                            "tcpport": state["tcpport"],
                            "tcptimeout": state["tcptimeout"],
                            "ts": state["ts"],
                        },
                        retain=True,
                    )
                time.sleep(POLL_SECONDS)
            except Exception:
                try:
                    self.pmr_connect()
                except Exception:
                    pass
                time.sleep(2)


def main() -> None:
    b = PMRBridge()
    b.mqtt_connect()
    b.publish_discovery()
    b.pmr_connect()
    b.poll_loop()


if __name__ == "__main__":
    main()
```

---

## Entidades criadas no Home Assistant

Para cada zona (1..4 por padrão):

- `PMR Zone X Volume` (Number, slider 0–87)
- `PMR Zone X Mute` (Switch)
- `PMR Zone X State` (Sensor com atributos JSON: input, bass, treble, balance, preamp, volume, mute)

---

## Observação sobre o parser GETALL

Se você colar aqui uma linha real da resposta do seu `GETALL`, dá para ajustar `parse_getall()` para ficar 100% alinhado ao seu firmware/modelo.
