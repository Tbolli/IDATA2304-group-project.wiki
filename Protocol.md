# Smart Farming Protocol Documentation (`protocol.md`)

## 1. Introduction

This document describes the **application-layer communication protocol** used in the IDATA2302 assignment. It defines how **sensor nodes (SNs)**, **control-panel nodes (CPs)**, and a central **server/broker** exchange data. The protocol supports transmission of sensor readings, actuator commands, image data, subscriptions, capability discovery, and error handling.

The protocol is built on top of **TCP** with optional **TLS** encryption for secure communication. It is designed to be **scalable, reliable, and extensible**, enabling dynamic registration of nodes, flexible data flow (push and pull), and interoperable communication between different node types.

---

## 2. Terminology

| Term | Description |
|------|-------------|
| Sensor Node (SN) | A node that exposes sensors, actuators, or the ability to capture images. |
| Control Panel (CP) | A user-facing node providing monitoring and actuation functions. |
| Server / Broker | Central component receiving all messages and routing them to intended recipients. |
| UID | Unique numeric identifier assigned to nodes after registration. |
| DATA_REPORT | Message with sensor readings, actuator states, and aggregate values. |
| DATA_REQUEST | Pull request for specific sensor/actuator/image data. |
| COMMAND | Message to change actuator values. |
| SUBSCRIBE | Request to receive push updates from a given SN. |
| CAPABILITIES_QUERY | Request for a list of available nodes and their descriptor information. |
| CAPABILITIES_LIST | Response listing node descriptors. |
| ANNOUNCE | Message by a node joining the system (includes metadata). |
| IMAGE_METADATA | Metadata describing an image to be sent in chunks. |
| IMAGE_CHUNK | Raw chunk of image data. |
| ERROR | Error message indicating malformed requests or failures. |

---

## 3. Transport

- **Transport Protocol:** TCP  
- **Reasoning:** TCP ensures reliable, ordered, and loss-free delivery—critical for sensor values, aggregated data, commands, and image chunks.  
- **Encryption Layer:** TLS is used to authenticate nodes and encrypt all communication.  
- **Port:** 5050 (default)

---

## 4. Architecture

### Sensor Nodes
- Provide sensor readings and actuator outputs.
- Can optionally provide images.
- Maintain a persistent TCP/TLS connection to the server.
- Periodically send `DATA_REPORT`.
- Include a simulation loop emulating real sensor/actuator values.

### Server / Broker
- Accepts all incoming connections.
- Assigns UIDs to nodes.
- Validates, parses, and routes messages.
- Stores subscriptions, descriptors, and session information.
- Tracks node availability and handles errors.

### Control Panel
- GUI application for monitoring and controlling the system.
- Displays real-time sensor data and historical information.
- Sends `COMMAND` and `DATA_REQUEST`.
- Can spawn new simulated sensor nodes.
- Subscribes to sensor nodes for updates.

### Library
- Shared across SNs, CPs, and Server.
- Defines:
  - Message types and body structures
  - CBOR serialization/deserialization
  - Node descriptors
  - Capabilities handling
  - Image chunking utilities
  - Validation logic

---

## 5. Information Flow

### 5.1 Joining the System
1. A node connects via TCP/TLS.
2. It immediately sends an `ANNOUNCE` containing:
   - node type (SN or CP)  
   - its sensors, actuators, and capabilities  
3. The server responds with `ANNOUNCE_ACK`, assigning a UID.  
4. CPs may send `CAPABILITIES_QUERY` to learn about other nodes.

### 5.2 Regular Sensor Updates (Push Model)
- SNs periodically send `DATA_REPORT` messages.
- Server forwards them to subscribed CPs.
- Format follows `DataReportBody` (lists of sensors, actuators, aggregates).

### 5.3 On-Demand Data Retrieval (Pull Model)
- CP sends a `DATA_REQUEST` with desired sensors/aggregates/images.
- Server forwards request to SN.
- SN replies with:
  - `DATA_REPORT` for numeric data  
  - `IMAGE_METADATA` followed by `IMAGE_CHUNK`s for images  

### 5.4 Actuator Commands
- CP sends `COMMAND` message with a list of actuator changes.
- SN applies changes and returns a `COMMAND_ACK`.

### 5.5 Subscriptions
- CP → Server: `SUBSCRIBE` specifying SN ID.
- Server → CP: `SUBSCRIBE_ACK`.
- Server forwards `DATA_REPORT` to CP automatically.
- Unsubscribe follows the same pattern using `UNSUBSCRIBE` and `UNSUBSCRIBE_ACK`.

### 5.6 Image Transfer
1. SN sends `IMAGE_METADATA`.
2. SN sends `IMAGE_CHUNK` messages sequentially.
3. CP acknowledges completion using `IMAGE_TRANSFER_ACK`.

### 5.7 Errors
- Any invalid or unexpected message results in an `ERROR` response.
- The sender may retry (idempotent due to Message ID).

---

## 6. Protocol Type

### Connection-Oriented
- The protocol uses **TCP**, maintaining a persistent connection.
- Message ordering is guaranteed.

### Stateful
- Server stores:
  - UID assignments  
  - Subscription tables  
  - Node descriptors  
  - Image-transfer state  
  - Aggregation state  
- Clients store:
  - Their UID  
  - Subscribed nodes  
  - Cached data  

Statefulness is essential for routing, subscriptions, and stable communication.

---

## 7. Message Types and Constants

### Allowed Message Types

| Type | Hex | Sender | Description |
|------|-----|--------|-------------|
| DATA_REPORT | 0x01 | SN | Sensor and actuator values, aggregates |
| DATA_REQUEST | 0x02 | CP | Request for data from SN |
| COMMAND | 0x12 | CP | Modify actuator values |
| COMMAND_ACK | 0x13 | SN | Confirmation of command execution |
| SUBSCRIBE | 0x0B | CP | Subscribe to a sensor node |
| UNSUBSCRIBE | 0x0C | CP | Cancel subscription |
| SUBSCRIBE_ACK | 0x0D | Server | Subscription success/failure |
| UNSUBSCRIBE_ACK | 0x0E | Server | Unsubscription success/failure |
| CAPABILITIES_QUERY | 0x21 | CP / Server | Request descriptor list |
| CAPABILITIES_LIST | 0x22 | SN / Server | Response containing descriptor list |
| ANNOUNCE | 0x1E | SN / CP | Node announces itself |
| ANNOUNCE_ACK | 0x1D | Server | Node assigned UID |
| IMAGE_METADATA | 0x07 | SN | Image description |
| IMAGE_CHUNK | 0x08 | SN | Raw image data chunks |
| IMAGE_TRANSFER_ACK | 0x09 | CP | Confirmation of completed transfer |
| ERROR | 0xFE | Any | Generic error response |

---

## 8. Message Format

### 8.1 Header (Fixed Size)

| Field | Size | Description |
|------|------|-------------|
| Protocol Name | 3 bytes | `0x53 0x46 0x50` (“SFP”) |
| Version | 1 byte | `0x01` |
| Message Type | 1 byte | From section 7 |
| Source ID | 4 bytes | UID of sender |
| Target ID | 4 bytes | UID of recipient or broadcast |
| Payload Length | 4 bytes | Body size in bytes |
| Message ID | 16 bytes | UUID |

### 8.2 Body

- **Encoding:** CBOR (Concise Binary Object Representation)  
- JSON-like structure, but binary and compact  
- Image data (`IMAGE_CHUNK`) uses raw bytes

---

## 9. Errors

### 9.1 Error Codes

| Code | Meaning |
|------|---------|
| 1 | BAD_REQUEST |
| 2 | UNAUTHORIZED |
| 3 | UNSUPPORTED_OPERATION |
| 4 | NODE_NOT_FOUND |
| 5 | INVALID_ID |
| 6 | CHUNK_MISSING |
| 7 | CHECKSUM_MISMATCH |
| 8 | CAPABILITIES_MISSING |
| 100 | INTERNAL_SERVER_ERROR |
| 101 | UNKNOWN |

### 9.2 Error Handling Rules
- If a message is malformed → server sends `ERROR` to sender.
- If a node references an unknown UID → server sends `ERROR`.
- If an SN fails to handle an actuator command → send `COMMAND_ACK` with error status.
- If an image transfer fails (checksum mismatch, missing chunk) → receiver sends `ERROR`.

Nodes should:
- Log the error  
- Display the message to users (CP)  
- Retry if appropriate  

---

## 10. Realistic Scenario Example

### A user views temperature and controls a fan

1. **Node Startup**
   - SN connects and sends `ANNOUNCE`.
   - Server replies `ANNOUNCE_ACK` with UID `5`.

2. **Capabilities Discovery**
   - CP sends `CAPABILITIES_QUERY`.
   - Server replies with `CAPABILITIES_LIST`, containing SN with sensors `"temperature"` and actuator `"fan"`.

3. **Subscription**
   - CP subscribes using `SUBSCRIBE` for SN `5`.
   - Server returns `SUBSCRIBE_ACK`.

4. **Push Updates**
   - SN periodically sends `DATA_REPORT`:
     ```json
     {
       "sensors": [{ "id": "temperature", "value": 22.8 }]
     }
     ```
   - Server forwards reports to the CP.

5. **User Adjusts Fan**
   - User clicks “Set Fan = 50%”.
   - CP sends:
     ```json
     { "actuators": [{ "name": "fan", "newValue": 50 }] }
     ```
   - SN applies the command and replies with `COMMAND_ACK`.

6. **Image Transfer**
   - User requests latest image → CP sends `DATA_REQUEST`.
   - SN sends:
     - `IMAGE_METADATA`
     - several `IMAGE_CHUNK`s
   - CP sends `IMAGE_TRANSFER_ACK` on successful reconstruction.

---

## 11. Reliability Mechanisms

- **TCP guarantees ordered and reliable transport.**
- **TLS ensures integrity and prevents tampering.**
- **Message ID (UUID)** prevents duplicate processing.
- **Checksums in `IMAGE_METADATA`** ensure correct image reconstruction.
- **Sequence numbers in `IMAGE_CHUNK`** ensure correct chunk ordering.
- **Server rejects malformed or incomplete messages** via `ERROR`.

---

## 12. Security Mechanisms

- **TLS for encryption and authentication**
- **Node identity verified via ANNOUNCE**
- **Server only accepts CBOR-validated messages**
- **Error messages prevent malicious protocol misuse**
- **Potential for roles/permissions** (e.g., CP can issue commands, SN cannot)

---

## 13. Example Message Bodies

### 13.1 DATA_REPORT
```json
{
  "sensors": [
    { "id": "temperature", "value": 23.7, "unit": "C" }
  ],
  "actuators": [
    { "id": "fan", "value": 50.0 }
  ]
}
