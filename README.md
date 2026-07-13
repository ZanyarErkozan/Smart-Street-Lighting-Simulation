# Smart Street Lighting – Monitoring and Fault Reporting System

**Authors:** Zanyar Erkozan & Berke Filiz

---

## 📋 Overview

A **LoRaWAN-based smart street lighting simulation** built with **OMNeT++**, **INET**, and **FLoRa**. The project evaluates a **priority queueing mechanism** at the network server that processes critical fault alarms before routine telemetry — reducing end-to-end latency for emergency situations.

---

## 🏗️ System Architecture

```
Street Lights  →  LoRa Gateway  →  Network Server  →  Analysis
  (sensors)        (forwarder)      (priority queue)
```

| Component | Role |
|---|---|
| **StreetLightApp** | Generates periodic telemetry and stochastic fault packets |
| **Gateway** | Receives LoRa packets, forwards to server with priority separation |
| **GatewayQueue** | Priority queue variant — fault packets served before telemetry |
| **SmartNetworkServerApp** | Server-side queueing, delay calculation, and statistics |

---

## 🔍 Key Feature: Priority Queueing

The gateway maintains **two separate queues**:
- 🔴 **Fault Queue** (high priority) — always served first
- 🔵 **Telemetry Queue** (normal priority) — served when fault queue is empty

This ensures fault alarms reach the server with minimal delay even under heavy network load.

---

## 🛠️ How to Run

1. Install **OMNeT++ v6.0** (or compatible)
2. Install the **INET** framework
3. Install the **FLoRa** framework for LoRaWAN support
4. Import this project folder into the OMNeT++ IDE
5. Open `omnetpp.ini`
6. Select a configuration and click **Run**:
   - `NodeSweep` — sweeps across different node counts
   - `HighLoad` — high traffic stress test

---

## 📁 Files

| File | Description |
|---|---|
| `Gateway.cc` | LoRa gateway with priority queue logic |
| `GatewayQueue.cc` | Alternative gateway with queue variant |
| `SmartNetworkServerApp.cc` | Network server — delay stats and queueing |
| `StreetLightApp.cc` | Street light node — telemetry + fault generation |
| `StreetLight.cc` | Street light physical layer |
| `Network.ned` / `SmartLoRaNetwork.ned` | Network topology definitions |
| `omnetpp.ini` | Simulation config, traffic parameters, Monte Carlo seeds |
| `*.anf` | OMNeT++ analysis files for result visualization |
| `Berke_Filiz_Zanyar_Erkozan_CNG476FinalReport.pdf` | Full IEEE-style project report |

---

## 📚 Concepts Demonstrated

- LoRaWAN network simulation with OMNeT++ + FLoRa
- Priority queueing (M/G/1 with two priority classes)
- End-to-end latency analysis for fault vs. telemetry packets
- Monte Carlo simulation with multiple repetition seeds
- IoT sensor network design and evaluation
