# Arduino mega 2560 CAN Bus – Two Node Communication on Serial-Monitor

![Platform](https://img.shields.io/badge/Platform-Arduino%20Mega%202560-00979D?logo=arduino) ![Protocol](https://img.shields.io/badge/Protocol-CAN%20Bus%20\(500%20kbps\)-007EC6) ![Controller](https://img.shields.io/badge/Controller-MCP2515%20\(8%20MHz\)-E05D44) ![Serial](https://img.shields.io/badge/Serial-9600%20Baud-4C1)

---

## 📌 Project Overview

This project demonstrates **two-node communication using the CAN (Controller Area Network) protocol** with **Arduino Mega 2560** boards and **MCP2515 CAN Bus Modules**.

The **Arduino Serial Monitor** serves as a manual interface to enter text messages. Messages typed into Node 1's Serial Monitor are packaged into CAN frames (up to 8 bytes) and transmitted over the differential CAN bus (`CANH` / `CANL`) to Node 2.

---

## ✨ Features

* **Standard 500 kbps CAN Bus:** Reliable differential communication using MCP2515 controllers with 8 MHz crystal oscillators.
* **Serial Monitor Interface:** Enter custom messages (up to 8 characters) directly from the Arduino IDE Serial Monitor.
* **Structured Frame Identification:** Uses CAN ID `0x101` for Node 1 transmissions (and reserves `0x102` for Node 2 responses).
* **Real-Time Reception Display:** Node 2 listens for incoming frames and prints the sender ID and payload directly to its Serial Monitor.
* **Expandable Architecture:** Easily upgradable to bidirectional messaging, multi-node networks, and hardware fault diagnostics.

---

## 🛠️ Hardware Requirements

| Sr. No. | Component | Quantity | Function |
| :---: | :--- | :---: | :--- |
| 1 | Arduino Mega 2560 (or compatible) | 2 | Main microcontroller for Node 1 and Node 2 |
| 2 | MCP2515 CAN Bus Module | 2 | SPI-to-CAN controller and transceiver |
| 3 | 120Ω Termination Resistor | 2 | Bus impedance matching at both ends of the CAN bus |
| 4 | USB Cables | 2 | Power and Serial Monitor communication |
| 5 | Jumper & Connecting Wires | As required | SPI and CANH/CANL bus interconnections |

---

## ⚙️ Communication Parameters

| Parameter | Configuration |
| :--- | :--- |
| **Communication Protocol** | CAN Bus |
| **CAN Controller** | MCP2515 |
| **CAN Speed** | 500 kbps |
| **Crystal Frequency** | 8 MHz |
| **Serial Baud Rate** | 9600 |
| **Node 1 CAN ID** | `0x101` |
| **Node 2 CAN ID** | `0x102` |
| **Maximum Data Length** | 8 Bytes |

---

## 🔌 Circuit Connections

### Arduino Mega 2560 ↔ MCP2515 (Both Nodes)

| MCP2515 Pin | Arduino Mega 2560 Pin | Description |
| :--- | :--- | :--- |
| `VCC` | `5V` | Power supply |
| `GND` | `GND` | Common ground |
| `CS` | `Pin 53` (SS) | SPI Chip Select |
| `SCK` | `Pin 52` | SPI Clock |
| `SI` (MOSI) | `Pin 51` | SPI Master Out Slave In |
| `SO` (MISO) | `Pin 50` | SPI Master In Slave Out |
| `INT` | `Pin 2` | Interrupt pin (optional) |

### CAN Bus Interconnection

| Node 1 (MCP2515) | Node 2 (MCP2515) | Note |
| :--- | :--- | :--- |
| `CANH` | `CANH` | High-level differential bus line |
| `CANL` | `CANL` | Low-level differential bus line |
| `GND` | `GND` | Shared ground reference |

> **Important Notes:**
>
> * Both MCP2515 modules **must** use matching CAN speed (`500 kbps`) and crystal frequency (`8 MHz`) settings in code.
> * Connect `CANH` to `CANH`, `CANL` to `CANL`, and **share a common GND** between both nodes.
> * Enable or connect **120Ω termination resistors** across `CANH` and `CANL` at both ends of the bus.
> * **CAN IDs identify messages, not physical node addresses.** Node 2 should listen for CAN ID `0x101` to receive Node 1's messages, and can transmit its own replies using `0x102`.

---

## 🔄 Working Principle

1. Both Arduino nodes initialize their **MCP2515** CAN controllers at **500 kbps** (8 MHz crystal).
2. **Node 1** waits for the user to enter a message in the Serial Monitor.
3. The user types a message (up to 8 characters) and presses **Enter** (`\n`).
4. Node 1 reads the serial string and transmits it onto the CAN bus using CAN ID **`0x101`**.
5. **Node 2** receives the transmitted CAN frame matching ID `0x101` and displays the message on its Serial Monitor.

---

## 💻 Serial Monitor Configuration & Output

* **Baud Rate:** `9600`
* **Line Ending:** Newline (`\n`)
* **Message Length:** Maximum `8` characters

### Example Output – Node 1 (Transmitter)

```text
NODE 1 READY
Enter message and press SEND:

SENT TO NODE 2 | ID: 0x101
MESSAGE: HELLO
```

### Example Output – Node 2 (Receiver)

```text
NODE 2 READY
RECEIVED FROM NODE 1 | ID: 0x101
MESSAGE: HELLO
```

---

## 📂 Suggested Repository Structure

```text
serial_monitor/
├── sketch_dec15a/
│   └── sketch_dec15a.ino  # Node 1 CAN transmitter sketch
├── sketch_dec15b/
│   └── sketch_dec15b.ino     # Node 2 CAN receiver sketch
├── docs/
│   └── wiring_diagram.png     # Schematic & CAN termination diagram
└── README.md
```

---

## 🚀 How to Run

1. Open the **Arduino IDE** and install your MCP2515 CAN library (e.g., `mcp_can` or `autowp/arduino-mcp2515`).
2. Wire both **Arduino Mega 2560** boards to their **MCP2515** modules as shown in the pinout table.
3. Upload `node1_transmitter.ino` to **Node 1** and `node2_receiver.ino` to **Node 2** *(a separate receiver sketch is required for Node 2)*.
4. Open a Serial Monitor window for each COM port set to **9600 baud** with **Newline (`\n`)** enabled.
5. Type a message (up to 8 characters) in Node 1's Serial Monitor, press **Send**, and verify reception on Node 2.

---

## 🏭 Applications

* Automotive communication systems
* Industrial automation
* Embedded systems
* Distributed control systems
* Real-time data communication

---

## 🔮 Future Improvements

* Implement **bidirectional communication** between Node 1 (`0x101`) and Node 2 (`0x102`).
* Add **message acknowledgment (ACK)** confirmation.
* Display received messages in real time on an LCD/GLCD.
* Expand the network to support **multiple CAN nodes**.
* Add **error detection**, fault diagnostics, and communication status monitoring.

---
## 📄 License

This project is open-source and intended for educational and academic use.