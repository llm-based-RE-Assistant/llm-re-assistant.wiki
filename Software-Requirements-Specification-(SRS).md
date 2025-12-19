# Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Purpose
The purpose of this document is to describe the requirements of the **Requirements Engineering Assistant (REA)**, a prototype system that interactively collects requirements from users and generates a Software Requirements Specification.

### 1.2 Scope
REA is a web-based prototype that communicates with users in natural language, analyzes their input, identifies missing information, and generates an IEEE-style SRS.  
The system uses a locally hosted Large Language Model (LLM) running via the Ollama server.

### 1.3 References
- IEEE 830 / ISO 29148
- Course materials: *Requirements Engineering for Quality*
- Supervisor instructions (December 2025)

---

## 2. Overall Description

### 2.1 Product Perspective
REA is a standalone prototype running in a web browser and communicating with a Python backend connected to a local LLM.

### 2.2 Product Functions
- Collect stakeholder input through chat
- Detect missing or unclear requirements
- Ask clarifying questions
- Generate a structured IEEE-compliant SRS
- Display the SRS in the UI

### 2.3 User Characteristics
- Students
- Stakeholders describing a future software system

### 2.4 Constraints
- Python implementation
- Local LLM (Ollama)
- Simple web UI
- No file export required in early iterations

---

## 3. Specific Requirements

### 3.1 Functional Requirements

| ID | Requirement | Iteration | Status |
|----|------------|-----------|--------|
| FR1 | The system shall provide a chat-based user interface. | Iteration 1 | Implemented |
| FR2 | The system shall allow users to describe their software idea. | Iteration 1 | Implemented |
| FR3 | The system shall store the user conversation during a session. | Iteration 1 | Implemented |
| FR4 | The system shall detect missing requirement information. | Iteration 2 | Planned |
| FR5 | The system shall ask clarifying questions automatically. | Iteration 2 | Planned |
| FR8 | The system shall generate an IEEE-style SRS. | Iteration 1 | Implemented |
| FR10 | The system shall display the SRS directly in the UI. | Iteration 1 | Implemented |

---

### 3.2 Non-Functional Requirements

| ID | Requirement | Iteration | Status |
|----|------------|-----------|--------|
| NFR1 | Response time shall not exceed 10 seconds per dialog turn. | Iteration 1 | Planned |
| NFR2 | The interface shall be simple and require no training. | Iteration 1 | Implemented |
| NFR4 | The system shall handle incomplete responses gracefully. | Iteration 2 | Planned |

---

## 4. Requirement Evolution
This SRS is developed iteratively following a Design Science Research approach.
Requirements may be added, refined, or removed based on evaluation results of each iteration.
