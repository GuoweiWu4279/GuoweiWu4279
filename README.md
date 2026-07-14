# Guowei Wu (Gary)

**I build and ship production software end to end — desktop, web, and AI-agent systems.**

Two of my products are live in production right now: both are code-signed Windows apps with their own websites and pricing. I'm currently building an autonomous AI-agent system that runs like a small software company defined entirely in files. My background is in quantitative finance, which is where a lot of the modeling and testing rigor comes from.

I care about the hard part — taking something from an idea to a real, tested product that people actually use — whether that's a desktop app, a real-time signal engine, or a team of AI agents. Most interested in AI engineering and product roles.

---

## Shipped and live

### Meridian — real-time behavioral risk management for traders
**[meridianpsi.com](https://meridianpsi.com)**

Meridian scores a futures trader's discipline in real time — a live 0–100 index across seven behavioral signals (revenge entries, stop manipulation, oversizing, overtrading pace, and more) — and can step in before a bad trade goes through, escalating from an alert all the way to pausing trading or disconnecting the broker. Native NinjaTrader 8 integration.

*What it takes to ship this:* a real-time signal engine (C#), a native trading-platform integration, a code-signed auto-updating desktop app, a live product site, and a subscription product. Built and shipped, not prototyped. The behavioral model and NinjaTrader 8 integration architecture are documented publicly in [meridian-ninjatrader-risk-management](https://github.com/GuoweiWu4279/meridian-ninjatrader-risk-management).

### CrazySmartPDF — Excel to PDF, without the layout fights
**[crazysmartpdf.com](https://crazysmartpdf.com)** · [Download](https://github.com/GuoweiWu4279/crazysmartpdf-download/releases)

A converter with an actual layout engine: it keeps rows from splitting across page breaks and fits wide sheets across pages instead of crushing them unreadably — the things Excel's own export gets wrong. It flags blank or clipped pages instead of silently dropping content. Delivered three ways: an Excel add-in, a standalone desktop app, and a free web converter.

*What it takes to ship this:* a custom layout and rendering engine (.NET, PDFium) built from scratch, code-signed (Azure Trusted Signing), and delivered as a plugin, a desktop app, and a web tool.

---

## Building

### HIVE — an autonomous AI-company operating system
**[hive-agent-os](https://github.com/GuoweiWu4279/hive-agent-os)**

Most "AI agent" projects are one model in a loop. HIVE is a team: a coordinator hands work to builder agents, and independent checker and red-team agents review that work with real veto power — the builder is never allowed to grade its own output. The organization "lives in files," so a run survives across sessions and crashes. And the rules that keep it honest — nothing ships without an independent PASS, irreversible actions stop for a human — are enforced in code by git hooks, not left to good intentions.

It's my take on the part of agentic systems that actually matters: not the demo, but making the output trustworthy.

---

## Engineering and quant range

The modeling and analysis side of what I do. The products above are where I take it end to end.

- **[True_Option_Value_Calculation_Model](https://github.com/GuoweiWu4279/True_Option_Value_Calculation_Model)** — an interactive engine for the real value of startup stock options: a full liquidation waterfall (preferences, participation, dilution), Monte Carlo across exit scenarios, and Federal + California tax (AMT, QSBS, LTCG). 34 golden tests gate the engine. *Python · Streamlit · NumPy · Plotly.*
- **[saas-sales-profitability-analysis](https://github.com/GuoweiWu4279/saas-sales-profitability-analysis)** — SaaS sales and profitability analysis. *Python · Tableau.*
- **[Workday_Operating_FinancialModel](https://github.com/GuoweiWu4279/Workday_Operating_FinancialModel)** — a driver-based three-statement operating model.

---

## Tools I build with

- **Languages:** C# / .NET · Python · TypeScript / JavaScript · SQL
- **Products:** Windows desktop apps · code signing and auto-update · Excel add-ins (.xll) · PDF rendering (PDFium) · web
- **AI systems:** multi-agent orchestration · agent tooling · hook-based guardrails
- **Data and quant:** NumPy · Streamlit · Plotly · Tableau · Monte Carlo, financial and tax modeling

---

## Contact

- Products: [meridianpsi.com](https://meridianpsi.com) · [crazysmartpdf.com](https://crazysmartpdf.com)
- [LinkedIn](https://www.linkedin.com/in/guowei-wu-fpa) · wugary4279@gmail.com
