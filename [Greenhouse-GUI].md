# Home (Greenhouse Overview)

![Greenhouse Page](https://github.com/user-attachments/assets/e6ff83f5-c8e1-4bf3-892a-d8fab27b41af)

This page provides a real-time overview of the greenhouse environment and actuator states.  
It allows the user to quickly understand current sensor readings and system conditions.

## Temperature
Shows the current temperature in both Celsius (°C) and Fahrenheit (°F).  
Values update dynamically based on data from the greenhouse node.

## Humidity
Displays the current humidity percentage inside the greenhouse.  
The layout is kept simple to ensure quick readability.

## Actuators
Shows the state of the available actuators:
- Heater
- Fan
- Additional components (if supported)

Each actuator block reflects whether the component is active or inactive.

## Design Notes
- Light green background to match the Smart Farming visual theme.
- Clear separation between sensor data and actuator controls.
- Rounded panels and a minimal layout to improve readability.

---

# Nodes Overview

![Nodes Page](https://github.com/user-attachments/assets/6f4964a4-a8ca-407a-8d6d-18a81559ceff)

This page lists all greenhouse nodes connected to the system.  
It is used to monitor node status, inspect details, and verify connectivity.

## Nodes Table
Each node entry contains:
- Node ID
- IP Address
- Connection status (Online/Offline)
- Sensor type
- Any warnings or errors

Status indicators help users identify node conditions quickly.

## Node Details
When a node is selected, detailed information is shown on the right side:
- Temperature
- Humidity
- Actuator status (heater and fan)

This allows inspection without switching to another page.

## Refresh
The refresh button reloads all node data.  
Useful for confirming live updates during testing or troubleshooting.

## Design Notes
- Split layout: nodes list on the left, details panel on the right.
- Consistent green color theme with the rest of the UI.
- Simple spacing and table structure to keep the page organized.

---

# Data Log

![Data Log Page](https://github.com/user-attachments/assets/a820c0ba-1832-4e36-8c9f-3e701a015b73)

This page displays historical sensor data collected from the greenhouse.  
It helps track temperature and humidity changes over time and identify trends.

## Log Structure

### Timestamp
Shows the exact time each measurement was recorded.  
Useful for evaluating environmental changes throughout the day.

### Temperature
Displays the temperature value associated with each timestamp.

### Humidity
Shows the humidity level recorded at the same moment.

## Design Notes
- White card-style container to highlight the data table.
- Simple row formatting for readability.
- Minimal visual noise to keep focus on the recorded data.
