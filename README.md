# AlgroTech-Research
Blockchain &amp; IoT platform for Smart Agriculture (Presentation &amp; Conceptual Overview)
---

# Overview
AlgroTech is an integrated IoT–Blockchain framework designed to enable smart and transparent agriculture. The system combines real-time soil moisture monitoring, automated irrigation control, and secure data recording on the Ethereum blockchain. A QR code–based traceability mechanism allows consumers to directly verify crop information from the blockchain, ensuring transparency and trust.

---

# Features
- Real-time soil moisture monitoring using ESP32 sensors.
- Automated irrigation system triggered based on configurable thresholds.
- Decentralized data storage via Ethereum smart contracts (Solidity + Web3 + Ganache).
- QR code–enabled traceability for consumer verification.
- Modular and scalable architecture for future sensor and feature integration.

---

# Architecture
The system follows a layered modular design:

Sensing & Actuation Layer – ESP32 + soil moisture sensors + relay modules + water pumps.
2. Network & Communication Layer – Secure Wi-Fi transmission to backend.
3. Data Management Layer – Laravel backend handles processing, storage, and visualization.
4. Blockchain & Validation Layer – Ethereum smart contracts ensure data integrity.
5. Application Layer – Web interface for farmers and consumers; QR code verification.

*Workflow:
- Sensors collect soil moisture data in real-time.  
- Backend processes the data and visualizes it for the farmer.  
- Irrigation is triggered automatically if moisture falls below thresholds.  
- Validated data is recorded on the blockchain, generating a QR code for each crop batch.

---
