# 🚀 Sprint Report — Week 47 (Final Development Sprint)

### 📌 Overview  
This was the last development sprint before submission. We focused on bringing together all main components, finalizing documentation, and preparing for the upcoming video presentation. We had two working meetings (on Tuesday and Thursday) to coordinate final tasks, discuss integration, and finalize the GUI and testing structure.

---

### 🛠️ Main Progress

#### 🔹 Frontend (GUI)
- GUI work continued and was pushed under the branch **`feat/gui`**.
- Current version provides a simple but functional interface for control panel display and interactions.
- Mock server/test server inside the controlPanel package temporarily kept for reference.
- Figma GUI drafts will be added to the Wiki.

#### 🔹 Control Panel & Integration
- Control panel structure merged into `main` and branched out into **`feat/sensorNode`** to maintain clean project structure.
- Discussion about branch strategy and merging. Confirmed:
  - `feat/controlPanel` → merge to `main`
  - Further work continues from `main` to avoid missing classes or structural conflicts.

#### 🔹 Communication & Tests
- Work started on unit testing under `feat/unitTests`.
- Some classes and packages are not fully finalized, but core functionality will remain unchanged.
- Agreed to create tests for stable parts: nodes, client threads, and library-related modules.
- The protocol library module is almost finalized, with correct structure and naming.

---

### 🤝 Collaboration Notes
- Several Git issues with missing classes (ControlPanel not visible after clone).  
  → Resolved by merging `feat/controlPanel` directly into `main`.
- The team provided real-time help through a Discord call when Git pull and clone caused errors.
- Members helped each other understand package structure and branch usage.
- Javadoc completed for multiple classes, but some warnings related to Google-style formatting remain and are acceptable.
- Confirmed that formatting warnings can be ignored unless functional code changes are required.

---

### 👥 Team Update
- Remaining members continued development and redistributed tasks fairly.
- Planning for how presentation responsibilities will be divided among the remaining members.

---

### 🎯 Final Sprint Goals (Submission Sprint)
- Connect the GUI, Control Panel, TCP Server, and SensorNode into one working system.
- Continue refining the GUI and add final Figma visual updates.
- Finalize unit tests, document main features, and clean project structure.
- Record 10–20 min final presentation, covering:
  - Introduction & problem
  - Process & sprint work
  - Architecture & communication protocol (with diagrams)
  - Demo & results
  
---

### 📅 Next Steps
- Finish connection and system demo.
- Polish GUI and control panel visuals.
- Prepare slides, script, and visuals for the video presentation.
- Final meeting on Thursday to rehearse and finalize submission.

---

