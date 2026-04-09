# MANET Node Failure Detection System

## Overview
This project presents a simulation-based system for detecting node failures and malicious behavior in Mobile Ad Hoc Networks (MANET).

In dynamic wireless environments, nodes may temporarily stop communicating due to mobility or signal interference. Traditional systems often misinterpret this as node failure, leading to incorrect routing decisions.

This system introduces a probabilistic approach that verifies node behavior before declaring failure, improving reliability and reducing false alarms.

---

## Key Objectives
- Accurately detect node failures in dynamic MANET environments  
- Reduce false failure detection caused by temporary disconnections  
- Identify malicious nodes such as DDoS attackers  
- Enable secure and reliable data transmission  
- Improve routing decisions using trust-based mechanisms  

---

## Core Concept
Instead of directly assuming failure:

**Wait → Verify → Decide**

This approach ensures that:
- Temporary silence ≠ failure  
- Decisions are based on multiple parameters  
- Network reliability is improved  

---

## System Modules

| Module | Responsibility |
|--------|---------------|
| Source Node | Initiates data transmission |
| Router | Handles packet forwarding and routing |
| IoT Trust Center | Monitors nodes and detects failures/attacks |
| Destination Node | Receives and verifies transmitted data |
| Attacker Module | Simulates malicious behavior (DDoS, injected data) |

---

## Detection Mechanism

### Quick Check
- Uses neighbor feedback  
- Fast and low-cost verification  

### Deep Check
- Analyzes signal strength  
- Checks communication history  
- Considers node mobility  

This layered approach improves detection accuracy.

---

## Features
- Probabilistic node failure detection  
- Detection of malicious nodes (DDoS / injected data)  
- Trust-based secure routing  
- AES-based data encryption  
- Real-time simulation using Java UI  

---

## Architecture Overview
The system follows a modular structure:

- Source → initiates communication  
- Router → forwards packets  
- Trust Center → monitors behavior  
- Nodes → participate in communication  
- Detection Layer → analyzes node status  

This ensures scalability and separation of responsibilities.

---

## Technology Stack

### Core Technologies
- Java (Swing, Socket Programming)  
- MySQL  

### Supporting Tools
- Apache Tomcat  
- NS-2 Simulation Concepts  

---

## How to Run

1. Import the project into a Java IDE (Eclipse / NetBeans)  
2. Add required JAR dependencies  
3. Configure database connection (if required)  
4. Run main modules:
   - Source  
   - Router  
   - Destination  
5. Simulate communication and attack scenarios  

---

## Results
- Reduced false node failure detection  
- Improved communication reliability  
- Secure routing avoiding malicious nodes  
- Efficient handling of dynamic network conditions  

---

## Real-World Applications
- Military communication systems  
- Disaster response networks  
- IoT-based sensor networks  
- Smart city surveillance systems  

---

## What This Project Demonstrates
- Understanding of MANET architecture  
- Handling dynamic network conditions  
- Probabilistic decision-making  
- Network security concepts (DDoS detection)  
- Simulation of distributed systems  

---

## Developed by
**Fahim Shaik**   

---

## License
This project is licensed under the MIT License.
