<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:141e30,100:ff512f&height=180&section=header&text=FALCONaid&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Drone%20ground%20command%20for%20rescue%20missions&descAlignY=58" alt="FALCONaid" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**[🚀 Live demo](https://nirban-roy.github.io/FALCONaid/)**

</div>

A front-end concept of a ground control centre for search-and-rescue drones.

> Telemetry and detections are **simulated** for demonstration.

## ✨ Features

| | |
|---|---|
| 🛰️ **Telemetry panel** | Altitude, speed and battery view |
| 🗺️ **Mission map** | Mission overview and controls |
| 🧍 **Detections** | Recent people, fire, flood, vehicle and structure events |
| 📦 **Payloads** | Inventory, capacity and drop control |
| 🆘 **Team actions** | Broadcast, alert and SOS buttons |

## 🔄 How it works

```mermaid
flowchart LR
    A(["Simulated drone"]):::input --> B["Ground command"]:::process
    B --> C[/"Telemetry"/]:::output
    B --> D[/"Detections"/]:::output
    B --> E[/"Payload actions"/]:::output
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
git clone https://github.com/Nirban-Roy/FALCONaid.git
```

Then open `index.html` in a web browser.

## 🗂️ Directory structure

```text
FALCONaid/
├── fire.png
├── flood.png
├── human.png
├── index.html
├── map.png
├── structure.png
└── vehicle.png
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
