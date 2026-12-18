# Rupam Baidya — Network Infrastructure & AI Automation

Personal portfolio site of **Rupam Baidya**, a network engineer from Kolkata, India.
I keep ISP and business networks reliable, and I build AI-assisted NOC workflows
that cut repetitive operations work.

**Live site:** https://toton12345.github.io

---

## What's on the site

- **Services:** network engineering, ISP and FTTH solutions, network hardening,
  NOC and monitoring, Linux infrastructure, AI and workflow automation.
- **Hardware:** interactive 3D models (drag to rotate) of the equipment I work
  on: core/edge routers, aggregation switches, GPON OLT and Linux servers.
- **Featured project: AI-assisted NOC.** Delivered for Zita Telecom Private Limited.
- **Mini game: SOC Analyst, Spot the Threat.** Ten ISP log events. Decide if
  each one is harmless noise or an attack, and read the analyst's reasoning.
- **Experience:** Hathway Cable & Datacom Ltd and Zita Telecom Private Limited.
- **Engagement approach:** Understand → Implement → Validate.

## Featured project: AI-assisted NOC

An AI-assisted NOC workflow that turns raw monitoring alerts into clear,
actionable incidents.

```
Zabbix alert ──▶ n8n workflow ──▶ Local LLM ──▶ Engineer review ──▶ Incident summary
 (monitoring)    (orchestration)  (enrich +     (human in loop)     (NOC team)
                                   summarise)
```

- Alert enrichment with device and context data
- Automatic incident summaries for the NOC team
- Troubleshooting suggestions, always reviewed by an engineer

**Stack:** Zabbix · n8n · Local LLM · Linux · Docker

## Experience

| Role | Company | Period |
|---|---|---|
| Associate Network Engineer | Hathway Cable & Datacom Ltd, Kolkata | Sep 2026 – Present |
| L2 Network Engineer | Zita Telecom Private Limited, Kolkata | Jan 2026 – Sep 2026 |
| Network Engineer | Zita Telecom Private Limited, Kolkata | Feb 2025 – Jan 2026 |

## Skills

| Area | Tools and protocols |
|---|---|
| Routing & switching | Huawei CE / NE, Cisco, MikroTik, Juniper, BGP, OSPF, MPLS, VLAN, LACP, STP |
| Access networks | GPON / EPON, PPPoE / IPoE |
| Monitoring & analysis | Zabbix, PRTG, Wireshark, SNMP |
| Systems & automation | Debian / Ubuntu, Docker, Bash / Expect, n8n, local LLMs |

## Built with

- One static `index.html` page: HTML, CSS and vanilla JavaScript. No build step.
- [three.js](https://threejs.org) r170, loaded from jsDelivr, for the 3D device models.
- Inter and JetBrains Mono fonts from Google Fonts.
- Hosted on GitHub Pages (`.nojekyll` turns off Jekyll processing).

## Run locally

```bash
git clone https://github.com/toton12345/toton12345.github.io.git
cd toton12345.github.io
python3 -m http.server 8000
```

Then open http://localhost:8000. Use a local server, not `file://`: the
3D models load as ES modules, and browsers block those from `file://`.

## Contact

- LinkedIn: [linkedin.com/in/rupam-baidya](https://linkedin.com/in/rupam-baidya)
- GitHub: [@toton12345](https://github.com/toton12345)
- Email: rupambaidya2012@gmail.com

Open to consulting and remote projects for ISPs, MSPs and businesses.

---

© Rupam Baidya. All rights reserved.
