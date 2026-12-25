<p align="center">
  <img src="assets/profile-banner.svg" alt="Dibya Jyoti Sarangi. R&D, Data, Forward Deployed Engineer. Marine batteries, energy and applied AI." width="100%">
</p>

## 30 engineers off Excel. About 1,000 governed approvals in 16 weeks.

I build data and AI tools inside the engineering teams that make marine batteries. Without them, purchasing can order the wrong part revision, and one battery health report takes a week.

I work next to the people who will use the tool, put it into production, and stay to support it. My field is marine batteries and energy, and marine engineering is where I want to keep doing this.

Today I am a Mid-Level Battery Data Analytics Engineer at AYK Energy in Zhuhai, China. I trained as a physicist at IIT Delhi (Dr. Shankar Dayal Sharma Gold Medal) and ICFO Barcelona.

[Connect on LinkedIn](https://www.linkedin.com/in/dibya-jyoti-sarangi37) · [Engineering portfolio](https://dibyajyotisarangi.com/) · [Watch a 30-second walkthrough](https://dsarangi7.github.io/Wirelens/docs/media/wirelens-demo-30s.mp4)

[![Wirelens: following one cable through a marine battery rack, step by step](https://raw.githubusercontent.com/dsarangi7/Wirelens/main/docs/media/wirelens-demo-preview.webp)](https://dsarangi7.github.io/Wirelens/docs/media/wirelens-demo-30s.mp4)

**Wirelens**, one of these tools. Pick a cable in a battery rack and it shows the technician every step of the route. [Try it in your browser](https://dsarangi7.github.io/Wirelens/?rack=s10195-r1).

## In production

| Result | What it is |
| ---: | --- |
| **10** | internal tools I built, deployed and support, used in R&D, production, quality, application engineering and pre-sales |
| **30** | engineers moved from Excel to one platform for BOMs, part numbers and engineering changes |
| **~1,000** | governed approvals in its first 16 weeks |
| **~1,400** | part number applications decided through it |
| **1&nbsp;week&nbsp;→&nbsp;minutes** | battery state-of-health analysis, from raw logs to the customer report |

Company work is shown at summary level only: no customer names and no internal data. [Read the BOM platform case study](https://dibyajyotisarangi.com/projects/bom-engineering-workspace).

## How I put AI into an engineering team

![Five steps: what you have, AI reads and drafts, rules check it, an engineer decides, it reaches the work](assets/how-i-deploy.svg)

- **AYK Tech Desk** is an AI assistant that runs on a local server. Engineers open the cited document beside the answer.
- **DrawCheck** reads a drawing and drafts the inspection list. Nothing goes to the MES until an inspector approves it.
- **The BOM platform** ties approved part revisions to the ERP workflow, so purchasing can use the right one.

I also build with AI. I run multi-agent workflows with Claude and OpenAI models for coding, review and evaluation, and I test each new model on real work before I rely on it.

## What does your team need?

| Your team needs to… | Repo | Check it yourself |
| --- | --- | --- |
| See which battery packs need attention, and why | [**Fleet Battery Intelligence**](https://github.com/dsarangi7/Fleet-Battery-Intelligence-Platform)<br>Monitoring, from cell to fleet. Synthetic data. | [Live dashboard](https://dsarangi7.github.io/Fleet-Battery-Intelligence-Platform/) · [Architecture](https://github.com/dsarangi7/Fleet-Battery-Intelligence-Platform/blob/main/docs/ARCHITECTURE.md) |
| Know when a state-of-charge estimate is wrong | [**SOC Modelling**](https://github.com/dsarangi7/SOC-Modelling)<br>Failure test. Both methods start 10 points off. Coulomb counting stays off; the Kalman filter is within about 0.1 points after five minutes (RMSE, synthetic data). | [Validation report](https://github.com/dsarangi7/SOC-Modelling/blob/report-making/validated_soc_soh_ecm/outputs/validation_report.md) · [Plot](https://github.com/dsarangi7/SOC-Modelling/blob/report-making/validated_soc_soh_ecm/outputs/figures/soc_estimation.png) |
| Get inspection data out of drawings and into the MES | [**DrawCheck**](https://github.com/dsarangi7/DrawCheck)<br>Integration, with an inspector's approval in the middle. | [How it reads a drawing](https://github.com/dsarangi7/DrawCheck#what-it-does) |
| Show a technician where every cable goes | [**Wirelens**](https://github.com/dsarangi7/Wirelens)<br>3D wiring guide built from SolidWorks models. | [Live demo](https://dsarangi7.github.io/Wirelens/?rack=s10195-r1) · [Server runbook](https://github.com/dsarangi7/Wirelens/blob/main/deploy/SERVER.md) |
| Draw rack wiring sheets from an AutoCAD file | [**WireFlow**](https://github.com/dsarangi7/WireFlow)<br>DXF in, production PDF out. | [Live example](https://dsarangi7.github.io/WireFlow/#/example) |
| Teach people to spot AI mistakes before they ship | [**Guard Arcade**](https://github.com/dsarangi7/guard-arcade)<br>Daily AI safety cases and 51 short lessons. | [Play](https://dsarangi7.github.io/guard-arcade/) |

After hours I also run [BatteryCalculators.com](https://batterycalculators.com/), free battery calculators that show their formulas, with [a section for ships and boats](https://batterycalculators.com/marine/).

`Python` · `SQL` · `MATLAB / Simulink` · `TypeScript` · `React / Next.js` · `Three.js` · `Docker` · `Local LLMs and RAG`

## Which step still runs on a spreadsheet?

If your team works on ships, batteries or energy systems, tell me which step that is. [Message me on LinkedIn](https://www.linkedin.com/in/dibya-jyoti-sarangi37).
