<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:7F1D1D,100:DC2626&height=210&section=header&text=Aryan%20Awasthi&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Software%20Engineering%20%7C%20Backend%20%26%20Systems&descAlignY=58&descSize=18&animation=fadeIn" alt="Aryan Awasthi — Software Engineering, Backend and Systems"/>
</p>

B.Tech Computer Science student interested in **backend engineering, distributed systems, and developer tools**.

I enjoy building software that goes beyond the interface: network protocols, simulation engines, data pipelines, and systems whose behavior can be tested and explained.

[LinkedIn](https://www.linkedin.com/in/aryan-awasthi-9402b3289/) · [Email](mailto:aryanawasthi1974@gmail.com)

---

## Featured projects

### [Raspberry Pi Pico Simulator](https://github.com/aryan2064/Raspberry-PI-Pico-Simulator)
**Browser-based circuit simulation and Python execution**

A client-side virtual lab for building Raspberry Pi Pico circuits, wiring electronic components, and running MicroPython-style programs without physical hardware.

- Custom simulation engine uses union-find to resolve connected pins into electrical nets, with digital and simplified analog signal propagation and multi-driver conflict detection.
- Pyodide (WebAssembly) runs Python in a Web Worker with a custom `machine.Pin` and `machine.PWM` compatibility layer; worker termination and topology replay support stopping and restarting scripts.
- Models the Pico's 40-pin header and 10 placeable components, including sensors, a stepper motor, and RC timing components. The repository contains 169 regular tests and a separate real-Pyodide integration check.

`TypeScript` · `React` · `Pyodide` · `Web Workers` · `WebAssembly` · `Vitest`

### [HireGuard](https://github.com/aryan2064/HireGuard)
**Explainable recruitment fraud risk triage**

A local-first investigation tool for reviewing suspicious job offers, comparing recruiter messages with supporting documents, and surfacing evidence for human review.

- Combines PDF and image text extraction, calibrated TF-IDF logistic regression, rule-based warnings, and cross-document consistency checks.
- Persists investigations in SQLite; visualizes shared identifiers as graphs and compares case wording with offline MiniLM embeddings.
- On a held-out set of 3,505 job postings, the posting classifier recorded **92.67% fraud-class precision, 81.29% recall, and 86.60% F1**. Results on short scam messages are documented separately and are substantially weaker.

`Python` · `FastAPI` · `Next.js` · `SQLite` · `scikit-learn` · `Docker` · `GitHub Actions`

### [Campus P2P File Distribution System](https://github.com/aryan2064/Campus-P2P-File-Distribution-System)
**Tracker-assisted peer-to-peer file sharing over a LAN**

A distributed file transfer prototype that separates peer discovery and swarm metadata from the actual transfer of file contents.

- Implements a custom length-prefixed JSON protocol over raw TCP sockets for handshakes, bitfields, piece requests, and availability updates.
- Schedules concurrent piece downloads using rarest-first selection, SHA-256 integrity verification, retries, and persistent piece manifests.
- Includes tracker heartbeats and stale-peer eviction, a React dashboard, API and unit tests, and configurable transfer/scaling benchmarks.

`JavaScript` · `Node.js` · `TCP sockets` · `Express` · `React` · `SHA-256`

### [Detoxify](https://github.com/aryan2064/Detoxify)
**Interest-driven YouTube feed browser extension**

A Chrome Manifest V3 extension that replaces the YouTube home feed with tutorials based on user-selected topics.

- Fetches video metadata through the YouTube Data API and applies duration, view-count, title-keyword, and duplicate filters.
- Connects a React extension popup and content script to an Express API, with interest profiles stored in MongoDB.

`JavaScript` · `React` · `Chrome Extension APIs` · `Node.js` · `MongoDB` · `YouTube Data API`

### [Neuron101](https://github.com/aryan2064/Neuron101)
**Neural network from scratch**

A tutorial-based learning project implementing a 784 → 10 → 10 handwritten-digit classifier using NumPy rather than a deep learning framework.

- Implements vectorized forward propagation, ReLU, softmax, manual backpropagation, and full-batch gradient descent.
- Includes a Jupyter notebook, handwritten mathematical derivations, and visualization of digit predictions.

`Python` · `NumPy` · `Pandas` · `Matplotlib` · `Jupyter`

---

## Technical toolkit

| Area | Technologies and concepts |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, C, C++, Java |
| Backend & data | FastAPI, Node.js, Express, REST APIs, SQLite, MongoDB, SQLAlchemy |
| Systems | TCP sockets, peer-to-peer protocols, Web Workers, WebAssembly, graph algorithms, state machines |
| Frontend | React, Next.js, HTML, CSS, Vite, browser extension APIs |
| Data & ML | NumPy, Pandas, scikit-learn, TF-IDF, logistic regression, embeddings |
| Engineering tools | Git, GitHub, Docker, GitHub Actions, pytest, Vitest |

---

## Other work

- [The-Py-Lab](https://github.com/aryan2064/The-Py-Lab) — Python utilities and experiments
- [CPP-Craftsmanship](https://github.com/aryan2064/CPP-Craftsmanship) — C++ programming projects
- [web-wonders](https://github.com/aryan2064/web-wonders) — web development experiments
- [healthcare-app](https://github.com/aryan2064/healthcare-app) — Android healthcare prototype
- [Quantum-Computing](https://github.com/aryan2064/Quantum-Computing) — quantum computing coursework and notebooks
