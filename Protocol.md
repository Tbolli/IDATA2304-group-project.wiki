# Smart Farming Protocol Documentation (`protocol.md`)

## 1. Introduction

This document describes the **application-layer communication protocol** used in the IDATA2302 assignment. It is a custom protocol built on top of TCP for reliable communication between **sensor/actuator nodes** and **control-panel nodes** via a central **broker** (server). The protocol supports exchanging sensor readings, actuator commands, images, and control traffic.

The design goals are **scalability**, **flexibility**, and **extensibility**. The protocol supports multiple sensor types, dynamic node registration, subscriptions, push/pull data flows, and backward-compatible versioning.

---

## 2. Terminology

| Term | Description |
|------|-------------|
| Sensor Node (SN) | A device or process with one or more sensors and actuators (e.g., temperature, humidity, fan, heater). |
| Control Panel (CP) | A user-facing node that visualizes sensor data and sends commands to sensor nodes. |
| Server / Broker | Central node that authenticates, routes, and mediates messages between SNs and CPs. |
| DATA_REPORT | Message containing sensor readings, actuator status, or aggregated values. |
| DATA_REQUEST | Pull request from CP to SN for sensor readings, aggregates, or images. |
| SUBSCRIBE / UNSUBSCRIBE | Messages used by CPs to request or cancel push updates. |
| UID | Unique Identifier automatically assigned to each node by the server (similar to DHCP). |
| COMMAND | Instruction from CP to SN to change actuator state. |
| HEARTBEAT | Periodic message sent by nodes to indicate liveliness (see Section 5). |
| ERROR | Generic error message used to report problems. |

---

## 3. Transport

- **Transport Protocol:** TCP  
- **Port:** 5050  
- **Reasoning:** TCP provides reliable, ordered delivery which is essential for sensor readings, aggregated data, and especially for image transfers that may be split into chunks. TCP handles retransmission, sequencing, and stream integrity so the application layer can focus on semantics rather than reliability. UDP offers lower latency but lacks reliability guarantees required for this system.  
- **Encryption Layer:** TLS is used to provide end-to-end encryption, authentication, and integrity. TLS prevents interception and tampering and allows nodes to verify identities before exchanging sensitive information. Use of TLS ensures confidentiality and trustworthiness of the data channel.

---

## 4. Architecture

### Sensor Nodes
- Generate sensor data such as temperature, humidity, fan speed, and other measurements.  
- Contain multiple sensors and actuators.  
- Can read sensor values and update actuator settings.  
- Maintain a persistent socket connection to the server for continuous communication.  
- Include a simulation loop (for development/test) that periodically updates sensor readings and actuator states to mimic real-world behavior.

### Server / Broker
- Operates as a TCP/TLS server responsible for accepting and managing client connections.  
- Assigns a unique identifier (UID) to each connecting client.  
- Validates, decodes, and dispatches incoming packets to appropriate targets or services.  
- Routes messages between clients (SN ↔ CP) and manages subscription forwarding.  
- Maintains in-memory state for fast access to session information, subscriptions, recent sensor data, and transient metadata.

### Control Panel
- Provides a graphical user interface (GUI) for monitoring and interacting with the system.  
- Displays real-time sensor data, actuator states, historical charts, logs, and alerts.  
- Allows manual actuator control and triggering of actions.  
- Can spawn new sensor-node instances (for testing) — e.g., launch separate JVM processes initialized with provided configuration.  
- Communicates with the server to fetch data and to send commands in real time.

### Library
- Defines the shared communication protocol, message types, header layout, and serialization rules.  
- Provides serialization and deserialization utilities for messages, readings, commands, and control frames.  
- Implements validation, version handling, and helper primitives for clients and the server.  
- Distributed as a common dependency for SNs, CPs, and the server to ensure consistent encoding/decoding.

---

## 5. Information Flow

The Smart Farming Protocol uses well-defined flows that depend on message type and node roles. Flows may follow push or pull models depending on the use case.

### 5.1 Typical Message Flows

#### 1. Node Initialization and Identification
- On connection, an SN or CP sends an `ANNOUNCE` message to identify itself and request registration (see Message Types). This message also describes the node’s capabilities, including whether it is a CP or SN, which sensors and actuators it provides, and any additional supported features.
- The server responds with `ANNOUNCE_ACK` providing an ID and confirming registration.  
- After successful registration, CP nodes may send a `CAPABILITIES_QUERY` to request information about other SN nodes in the system.

#### 2. Regular Sensor Updates (Push Model)
- SNs periodically send `DATA_REPORT` messages containing current sensor readings, actuator states, or aggregated values.  
- The server forwards `DATA_REPORT` messages to any CPs that are subscribed to that sensor or node.

#### 3. On-Demand Data Retrieval (Pull Model)
- CPs issue `DATA_REQUEST` messages when they need specific data on demand (e.g., aggregated stats or image transfer initiation).  
- The server forwards the request to the target SN, which replies with `DATA_REPORT`, `IMAGE_METADATA`, or starts an image transfer using `IMAGE_CHUNK` messages as needed.

#### 4. Actuator Control (Commands)
- CPs send `COMMAND` messages to modify actuator state on SNs routed thorugh the server.  
- SNs execute the command and confirm completion with `COMMAND_ACK`. The server relays the command and the acknowledgement as necessary.

#### 5. Subscriptions
- CPs can subscribe to one or more sensors or nodes using `SUBSCRIBE`.  
- Server responds with `SUBSCRIBE_ACK`.  
- While subscribed, the CP receives forwarded `DATA_REPORT` messages automatically.  
- Unsubscription is done via `UNSUBSCRIBE` with `UNSUBSCRIBE_ACK` returned by the server.

#### 6. Image Transfer
- For large images, a two-step flow is used:
  1. `IMAGE_METADATA` (sent by SN or Server) provides information about size, chunk count, checksum, and image format.  
  2. Image payload is sent as a sequence of `IMAGE_CHUNK` messages.  
  3. The receiver replies with `IMAGE_TRANSFER_ACK` when the complete image is assembled and verified.

#### 7. Error Handling
- Any participant may emit an `ERROR` message when encountering malformed packets, protocol violations, unsupported message types, invalid target IDs, or internal failures.  
- Error messages include a code and a human-readable description to help diagnostics.

---

## 6. Message Types (Enumeration)

| Type Name | Hex | Direction | Purpose |
|-----------|-----:|-----------|--------|
| DATA_REPORT | 0x01 | SN → Server → CP | Sensor readings, actuator status, aggregated values |
| DATA_REQUEST | 0x02 | CP → Server → SN | Pull request for sensor readings, aggregates, or images |
| COMMAND | 0x12 | CP → Server → SN | Actuator control command |
| COMMAND_ACK | 0x13 | SN → Server → CP | Acknowledgement of command execution |
| SUBSCRIBE | 0x0B | CP → Server | Request push updates |
| UNSUBSCRIBE | 0x0C | CP → Server | Cancel subscription |
| SUBSCRIBE_ACK | 0x0D | Server → CP | Confirms subscription |
| UNSUBSCRIBE_ACK | 0x0E | Server → CP | Confirms cancellation |
| CAPABILITIES_QUERY | 0x21 | CP / Server → SN | Query to request capabilities from a node |
| CAPABILITIES_LIST | 0x22 | SN → Server → CP | Response listing available sensors/actuators and features |
| ANNOUNCE | 0x1E | SN / CP → Server | Node announces itself on connect (registration request) |
| ANNOUNCE_ACK | 0x1D | Server → SN / CP | Server acknowledges announce and provides UID or status |
| IMAGE_METADATA | 0x07 | SN / Server → CP | Metadata for upcoming image transfer |
| IMAGE_CHUNK | 0x08 | SN / Server → CP | A chunk of image payload |
| IMAGE_TRANSFER_ACK | 0x09 | CP / Server → SN | Acknowledgement that an image transfer completed successfully |
| ERROR | 0xFE | Any → Any | Generic error message |

> Note: Message directions above show the common flow. The server may relay or transform messages as required.

---

## 7. Header Format (Binary)

All frames use a fixed header followed by a variable-length body.

| Field | Size | Description |
|-------|------:|-------------|
| Protocol Name | 3 bytes | Fixed value `0x53 0x46 0x50` ("SFP") |
| Version | 1 byte | Protocol version (e.g., `0x01`) |
| Message Type | 1 byte | See Message Types (Section 6) |
| Source ID | 4 bytes | UID of sender (`0x00000000` if not yet assigned) |
| Target ID | 4 bytes | UID of intended recipient (`0xFFFFFFFF` for broadcast) |
| Payload Length | 4 bytes | Length of the body in bytes (big-endian) |
| Message ID | 16 bytes | UUID used for logging |

- **Body:** Variable. CBOR for structured messages (e.g., `DATA_REPORT`) or raw bytes for image chunks.

---

## 8. Message Body Examples

### 8.1 DATA_REPORT (sensor reading or aggregated)
```json
{
  "sensor_id": "temperature_1",
  "value": 23.7,
  "unit": "C",
  "aggregation": "instant",
  "timestamp": "2025-10-20T11:00:00Z"
}
