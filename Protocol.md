# Smart Farming Protocol Documentation (`protocol.md`)

## 1. Introduction

This document describes the **application-layer communication protocol** used in the SMG smart farming system. A custom protocol built on top of TCP for reliable communication between **sensor/actuator nodes** and **control-panel nodes ** to exchange sensor readings, actuator commands, images, and aggregated data via a central **broker**.  

The protocol is designed to be **scalable, flexible, and extensible**, supporting multiple sensor types, dynamic node registration, subscriptions, and push/pull data flows.

---

## 2. Terminology

| Term | Description |
|------|-------------|
| Sensor Node (SN) | A device with one or more sensors and actuators (e.g., temperature, humidity, fan, heater). |
| Control Panel (CP) | A user-facing node that visualizes sensor data and sends commands to sensor nodes. |
| Server / Broker | Central node that routes messages between SNs and CPs |
| DATA_REPORT | Message containing sensor readings, actuator status, or aggregated values |
| DATA_REQUEST | Pull request from CP to SN for sensor readings, aggregates, or images |
| SUBSCRIBE | CP requests push updates for specific sensor(s) |
| UID | Unique Identifier automatically assigned to each node (similar to DHCP). |
| Command| An instruction sent from CP to one or more SNs or actuators. |
| HEARTBEAT | Periodic message to indicate the node is online |

---

## 3. Transport

- **Transport Protocol:** TCP  
- **Port:** 5050
- **Reasoning:** TCP ensures reliable, ordered delivery, which is important for sensor readings, aggregated data, and image chunks. TCP also simplifies reliability (retransmission, sequencing) and allows streaming (e.g., image data).
- **Encryption Layer:** RSA (public/private key for session key exchange), followed by symmetric AES for payload encryption.

---

## 4. Architecture

- **Actors:**  
  - Sensor/Actuator Nodes (SNs)  
  - Control Panel Nodes (CPs)  
  - Server / Broker (central router and registry)

- **Clients / Servers:**  
  - SNs and CPs act as TCP clients to the server.  
  - Server listens for connections and routes messages appropriately.

---

## 5. Information Flow

- **Push Model:** SN → Server → CP for regular sensor updates and actuator status.  
- **Pull Model:** CP → Server → SN for aggregated data or images.  
- **Subscriptions:** CP subscribes to SNs for regular updates.

---

## 6. Protocol Type

| Type Name | Hex | Direction | Purpose |
|-----------|-----|-----------|--------|
| DATA_REPORT | 0x01 | SN → Server → CP | Sensor readings, actuator status, aggregated values |
| COMMAND | 0x02 | CP → Server → SN | Actuator control commands |
| COMMAND_ACK | 0x03 | SN → Server → CP | Command acknowledgment |
| SUBSCRIBE | 0x0B | CP → Server | Request push updates |
| UNSUBSCRIBE | 0x0C | CP → Server | Cancel subscription |
| SUBSCRIBE_ACK | 0x0D | Server → CP | Confirms subscription |
| DATA_REQUEST | 0x11 | CP → Server → SN | Pull request for sensor readings, aggregated data, or images |
| IMAGE_DATA | 0x0F | SN → Server → CP | Image payload (chunked or single) |
| IMAGE_METADATA | 0x10 | SN → Server → CP | Optional image size, format, chunks, hash |
| NODE_REGISTER / NODE_REQUEST_ID | 0x12 | SN → Server | SN registration or dynamic ID request |
| ERROR | 0xFE | Any → Any | Generic error |
| HEARTBEAT | 0xFF | Any → Server | Keep-alive or connection monitoring |

---

## 7. Header Format (Binary)

| Field | Size | Description |
|-------|------|-------------|
| Protocol Magic | 2 bytes | Fixed value 0x53 0x46 (Smart Farming) |
| Version | 1 byte | Protocol version (0x01) |
| Message Type | 1 byte | See Type Enumeration |
| Source ID | 4 bytes | Node ID of sender |
| Target ID | 4 bytes | Node ID of intended recipient |
| Flags | 1 byte | Optional flags (e.g., aggregation, chunked image) |
| Payload Length | 4 bytes | Length of the body in bytes |
| Message ID | 16 bytes | UUID to track requests/responses |

- **Body:** Variable size; usually JSON for structured data or raw bytes for images.

---

## 8. Message Body Examples

### 8.1 DATA_REPORT (sensor reading or aggregated)
```json
{
  "sensor_id": "temperature_1",
  "value": 23.7,
  "aggregation": "average",
  "period": "1h",
  "timestamp": "2025-10-20T11:00:00Z"
}
