# BrokerCRM by Wolfrank Guzman 

# IB Futures CRM — Prospect & Lead Database

A single-file, zero-dependency, pure-black (`#000000`) CRM database built specifically for **Introducing Brokers (IBs)** in the futures industry. Track trader leads, capture futures-specific qualifying data, manage follow-up pipelines, and export records to CSV—all directly in the browser with local persistence.

![UI Theme](https://img.shields.io/badge/UI-Pure%20Black%20%23000000-000000?style=flat-square&logoColor=white)
![Stack](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS-333333?style=flat-square)
![Dependencies](https://img.shields.io/badge/Dependencies-None-555555?style=flat-square)
![Storage](https://img.shields.io/badge/Storage-localStorage%20%2B%20CSV-777777?style=flat-square)

---

## Key Features

- **High-Contrast Monochrome Terminal UI:** Built on a strict `#000000` background with `#0A0A0A` elevated surfaces, crisp `#FFFFFF` primary text, neutral grey labels/borders, and `Inter` + `JetBrains Mono` typography.
- **Live Pipeline Metrics:** Top-bar counters automatically calculate **Total Prospects**, **Hot Leads**, **Target Capital** (sum across Hot/Warm tiers), and **Follow-Ups Due**.
- **Futures-Specific Qualifying Intake:** Dedicated form fields tailored to futures traders rather than generic B2B sales.
- **Sortable & Filterable Database:** Search across all records in real time, filter by interest level pill, and sort columns directly from the table header.
- **Slide-Over Detail Drawer:** Click any prospect to view their full profile, qualifying answers, and notes without losing your place in the table.
- **Client-Side Persistence:** All changes save automatically to browser `localStorage` (pre-loaded with 3 sample trader leads for immediate testing).
- **One-Click CSV Export:** Download your entire prospect database in CSV format for backup, reporting, or import into downstream tools.

---

## Captured Data Fields

| Category | Fields |
| :--- | :--- |
| **Contact & Location** | Full Name, Email, Phone, Street Address, City, State, ZIP |
| **Pipeline Status** | Interest Level (`Hot`, `Warm`, `Cold`), Last Contact Date, Next Follow-Up Date |
| **Qualifying Questions** | Trading Experience, Primary Contracts (multi-select, e.g., `NQ`, `MNQ`, `ES`, `MES`), Platform / Data Feed (e.g., Quantower, Rithmic, NinjaTrader, Tradovate), Capital Tier, Estimated Monthly Round-Turn Volume, Current Broker / Prop Firm, Pain Points |
| **Notes** | Free-form call notes and follow-up context |

---

## Quick Start

No build tools, package managers, or backend servers are required.

1. **Clone or download the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   <img width="1078" height="1273" alt="image" src="https://github.com/user-attachments/assets/09133ca2-fefc-415b-a055-715f4a54ce24" />

![BrokerCRM](https://raw.githubusercontent.com/guzmanwolfrank/BrokerCRM/main/Images/Screenshot%202026-12-29%20130533.png)
