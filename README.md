# Hydro-Hero Smart Water Monitoring System

**README – Code Explanation**

## 1. Project Overview

Hydro-Hero is an embedded IoT-based smart water monitoring and conservation system built on the ESP32 platform. The firmware performs real-time flow sensing, consumption analytics, anomaly detection, alert generation, and remote dashboard monitoring through a built-in web server.

The system is designed to operate entirely on-device without requiring external cloud services. It provides real-time insights into water usage, leak detection, and system health.

---

## 2. Main Features

* Real-time water flow measurement
* Daily, weekly, monthly, and yearly usage tracking
* Statistical analytics and trend detection
* Leak and anomaly detection
* Water quality monitoring (simulated sensors)
* Budget and cost estimation
* Multi-zone water monitoring
* Automated valve control
* Built-in web dashboard
* Task scheduler for periodic operations
* System health monitoring

---

## 3. Hardware Requirements

* ESP32 microcontroller
* Water flow sensor (pulse-based)
* Relay-controlled solenoid valve
* Buzzer for alerts
* Status LED
* Temperature sensor (analog)

---

## 4. Software Architecture

The firmware is organized into modular subsystems:

### 4.1 Flow Measurement Module

Responsible for:

* Counting pulses from the flow sensor
* Converting pulses into:

  * Instantaneous flow rate (L/min)
  * Total water consumption
* Updating daily, weekly, monthly, and yearly counters

Key function:

```
updateFlowData()
```

Interrupt handler:

```
pulseCounter()
```

---

### 4.2 Statistics Module

Calculates:

* Average flow
* Peak and minimum flow
* Usage percentiles and median
* Today's usage against the last seven days

Key function:

```
updateStatistics()
```

---

### 4.3 Prediction Module

Uses a weighted average of the last seven finished days to estimate the values below. It needs one full day of data before it shows anything.

* Daily consumption
* Weekly consumption
* Monthly consumption
* Seasonal adjustments

Key function:

```
updatePredictions()
```

---

### 4.4 Alert Engine

Detects abnormal conditions:

* High flow
* Continuous low-level leaks
* Sudden flow drops
* No-usage conditions
* Water quality violations
* Budget exceedance
* System health issues

Alerts are stored in a circular buffer and categorized by severity.

Key function:

```
checkAlerts()
```

---

### 4.5 Water Quality Module

Simulates water quality parameters:

* Temperature
* pH level
* Turbidity
* Conductivity
* Chlorine concentration

Key function:

```
updateWaterQuality()
```

---

### 4.6 Billing Module

Calculates:

* Daily cost
* Monthly cost
* Total cost
* Carbon footprint

Based on:

```
ratePer1000L
```

Key function:

```
updateBilling()
```

---

### 4.7 Zone Management Module

Supports multiple monitoring zones such as:

* Kitchen
* Bathroom
* Garden
* Laundry

Each zone:

* Tracks its own usage
* Detects leaks independently

Key functions:

```
initializeZones()
updateZoneData()
```

---

### 4.8 Web Dashboard Module

A built-in web server provides:

* Real-time flow data
* Alerts and system status
* Water quality metrics
* Billing information
* Control interface for valve

Main handlers:

```
handleRoot()
handleAPIStatus()
handleAlertsPage()
```

---

### 4.9 System Health Module

Monitors:

* Free memory
* Wi-Fi signal strength
* System uptime

Key function:

```
checkSystemHealth()
```

---

### 4.10 Task Scheduler

Implements a cooperative task scheduler.

Each task has:

* Name
* Interval
* Last execution time
* Function pointer

Main functions:

```
addTask()
runScheduledTasks()
```

Scheduled tasks include:

* Flow updates
* Alerts
* Statistics
* Predictions
* Water quality
* Billing
* LED status
* Saving settings and the running total

---

## 5. Data Storage

The system uses:

### EEPROM

Stores, once an hour:

* Alert thresholds
* Valve, sound and LED switches
* Total consumption

Functions:

```
saveConfig()
loadConfig()
```

---

## 6. Main Program Flow

### setup()

Initializes:

* Serial communication
* Hardware pins
* EEPROM and configuration
* Wi-Fi connection
* Web server
* Zones
* Scheduled tasks

### loop()

Runs continuously:

1. Handles web requests
2. Executes scheduled tasks
3. Performs daily resets
4. Processes serial commands

---

## 7. Key API Endpoints

| Endpoint            | Function           |
| ------------------- | ------------------ |
| `/`                 | Main dashboard     |
| `/api/status`       | JSON system status |
| `/api/valve/toggle` | Toggle valve (POST) |
| `/api/alerts/acknowledge` | Acknowledge all alerts, or one with `?id=` (POST) |
| `/alerts`           | Alerts page        |

---

## 8. Serial Commands (Development)

Available commands:

```
reset       → Reset usage counters
valve on    → Open valve
valve off   → Close valve
status      → Print system status
```

---

## 9. Limits

* The dashboard has no login. Anyone on the same Wi-Fi network can open it and move the valve, so keep the board on a trusted network.
* pH, turbidity, conductivity, chlorine, pressure and the zones other than Main Supply are simulated values. Only flow and temperature come from sensors.
* E-mail and SMS alerts are logged, not sent: `sendNotification()` is the place to add a service.
* Set `ssid`, `password` and `timezone` at the top of the sketch before flashing.
* The sketch compiles for ESP32 with Arduino core 3.3.4 and ArduinoJson 6.21.5. This version has not been run on a board yet.

---

## 10. Technologies Used

* Embedded C/C++
* Arduino framework
* ESP32 microcontroller
* Wi-Fi networking
* Web server interface
* EEPROM storage
* JSON data exchange

---

## 11. Authors

Angel Lalu
Divya Bharti
Shreyas S

---

## 12. License

This software is an original, unpublished work protected under the Copyright Act, 1957 (India).
All rights reserved.

---
