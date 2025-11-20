# Smart Farming Protocol Documentation (`protocol.md`)

## 1. Introduction

This document describes the **application-layer communication protocol** used in the IDATA2302 assigment. It's a custom protocol built on top of TCP for reliable communication between **sensor/actuator nodes** and **control-panel nodes** to exchange sensor readings, actuator commands, and other data via a central **broker**.  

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
- **Reasoning:** TCP provides reliable and ordered delivery, which is important for sensor readings, aggregated data, and image fragments. It also manages retransmission and sequencing, and it supports continuous streaming such as image data. This ensures that no data is corrupted or lost. Although UDP is faster, its additional speed is not necessary for our protocol.
- **Encryption Layer:** TLS provides end-to-end encryption, ensuring that all data exchanged between nodes is protected against interception and tampering. It also handles authentication, allowing nodes to verify each other’s identity before exchanging sensitive information. By using TLS, the communication channel maintains confidentiality, integrity, and trustworthiness throughout the entire data transfer process.

---

## 4. Architecture
**Sensor Nodes:**  
- Generate sensor data such as temperature, fan speed, and other measurements.  
- Contain multiple sensors and actuators.  
- Can manage both sensors and actuators by reading their values or updating them.  
- Maintain a socket connection to the server for continuous communication.  
- Include a simulation loop that periodically updates sensor readings and actuator states, allowing the system to mimic real-world.

**Server**  
- Operates as a TCP server responsible for managing all incoming and outgoing connections.  
- Assigns a unique identifier to each client upon connection, enabling organized communication and tracking.  
- Handles and processes all incoming packets, including validation, decoding, and dispatching the data to the appropriate components.  
- Routes packets between clients, ensuring efficient and correct data flow across the network.  
- Maintains an in-memory storage layer for fast access to client session information, and subscriptions.

**Control Panel**  
- Provides a graphical user interface (GUI) for monitoring and interacting with the entire system.  
- Displays real-time sensor data, actuator states, and system alerts in a clear and organized layout.  
- Allows users to manually adjust actuator settings or trigger actions directly from the interface.  
- Allows the user to spawn new sensor nodes directly from the interface. The control panel can launch additional sensor-node applications in separate JVM instances, each initialized with user-defined configuration data.  
- Communicates with the server to fetch updated data and send user-generated commands in real time.

**Library**  
- Defines the communication protocol used throughout the system, ensuring all components follow a consistent structure when exchanging data.  
- Provides serialization and deserialization utilities for converting messages, sensor readings, actuator commands, and control signals to and from a compact binary or structured format.   
- Acts as a shared dependency across the server, sensor nodes, and control panel to maintain a unified communication standard.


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
| DATA_REQUEST | 0x02 | CP → Server → SN | Pull request for sensor readings, aggregated data, or images |
| COMMAND | 0x12 | CP → Server → SN | Actuator control commands |
| COMMAND_ACK | 0x13 | SN → Server → CP | Command acknowledgment |
| SUBSCRIBE | 0x0B | CP → Server | Request push updates |
| UNSUBSCRIBE | 0x0C | CP → Server | Cancel subscription |
| SUBSCRIBE_ACK | 0x0D | Server → CP | Confirms subscription |
| UNSUBSCRIBE_ACK | 0x0E | Server → CP | Confirms cancelation of subscription |
| IMAGE_METADATA | 0x08 | Server → CP | Metadata about the image |
| IMAGE_CHUNK | 0x09 | Server → CP | Image chunks of a total image |
| CAPABILITIES_QUERY | 0x21 | CP / Server → Server / SN / CP | Query to ascertain the capabilities of a given SN |
| CAPABILITIES_ANNOUNCE | 0x22 | CP / SN / Server → Server / CP | The response of a CAPABILITIES_QUERY, giving information such as sensor nodes, acutators, and wheter it is a SN / CP  |
| IDENTIFICATION_REQUEST | 0x1B | SN / CP → Server | Asks for a logical ID / address |
| IDENTIFICATION_OFFER | 0x1C | Server → SN / CP | Server offers ID for SN / CP |
| IDENTIFICATION_ACCEPT | 0x1D | SN / CP → Server | SN / CP accepts offered ID |
| IDENTIFICATION_ACK | 0x1E | Server → SN / CP| Server acknowledges the ID accept |
| ERROR | 0xFE | Any → Any | Generic error |
| HEARTBEAT | 0xFF | Any → Server | Keep-alive or connection monitoring |

---

## 7. Header Format (Binary)

| Field | Size | Description |
|-------|------|-------------|
| Protocol Name | 3 bytes | Fixed value 0x53 0x46 0x50 (Smart Farming Protocol) |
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
