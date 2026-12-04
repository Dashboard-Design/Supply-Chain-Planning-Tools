# Supply Chain Planning Tools
 
Small, single-file HTML tools for supply-chain and inventory planning. Each tool runs locally in the browser, so there is no server, no installation, and no license needed. Drag in a CSV or Excel file and get answers.
 
## Tools
 
| Tool | Question it answers | Folder |
|---|---|---|
| **Safety Cover Simulator** | How many spare days of stock does each supplier really need? | [`safety-cover-simulator`](./safety-cover-simulator) |
 
More tools will be added over time.
 
## Skill
 
[`skills/planning-tool-builder`](./skills/planning-tool-builder/SKILL.md) is a Claude skill that captures how these tools are built: the mindset (decisions over reports, honest limits), the house style, the checks, and the README and license steps. It is a work in progress and will be refined as more tools are added.
 
## Why HTML tools
 
- One file, easy to share and run offline
- Data stays on your machine
- Interactive what-if sliders, which static reports handle poorly
- Planners can work in the formats they already use (CSV, Excel)
 
They complement governed BI reports such as Power BI. They are for exploring and planning, not for replacing a shared reporting layer.
 
## Repo structure
 
```
supply-chain-planning-tools/
├── README.md
├── LICENSE
├── skills/
│   └── planning-tool-builder/
│       └── SKILL.md
└── safety-cover-simulator/
    ├── README.md
    ├── Safety_Cover_Simulator.html
    └── data/
        └── purchase_orders.csv
```
 
Each tool lives in its own folder with its own README and sample data.
 
## Getting started
 
1. Download or clone this repo.
2. Open a tool's `.html` file in a browser.
3. Press **Sample** or upload the CSV from that tool's `data` folder.
 
## About the data
 
The dataset in `safety-cover-simulator/data` appears to be synthetic, so use it for learning and demos, not as evidence about real suppliers. Source and license: *add the source link and license here*. The Sample button uses separately generated made-up data.
 
## Author
 
**Sajjad Ahmadi**, BI developer and dashboard designer · [LinkedIn](https://www.linkedin.com/in/sajjadahmadi/)
 
## License
 
Released under the [MIT License](./LICENSE). You are free to use, copy, modify and share these tools, including commercially, as long as the copyright notice is kept. The software is provided as is, without warranty. Do not use its output as the only basis for real purchasing decisions.
 