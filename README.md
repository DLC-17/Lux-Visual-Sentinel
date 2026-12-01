# 🛡️ Lux Visual Sentinel

**Lux Visual Sentinel** is a Python desktop agent that reviews a visible webpage for
possible phishing and social-engineering indicators, then types an audit summary
into a text editor. It uses screenshots rather than parsing the page's HTML.

> **Important:** This agent can control the desktop mouse and keyboard. Run it only
> in a session you own or are authorized to control, and stay present while it runs.
> Its findings are not a guarantee that a page is safe or malicious.

## Problem

People can be misled by webpages that look legitimate but use look-alike domains,
fake security warnings, or pressure tactics. Traditional file and code scans may
not surface these visual cues. Lux Visual Sentinel aims to provide a second look
at what is on screen and produce a plain-text report for the user to review.

## Illustrative preview

This is a **sample workflow illustration, not a screenshot of a live agent run**.
The repository is a desktop automation script and does not include an app UI.

![Illustrative visual-audit workflow preview](docs/assets/visual-audit-preview.svg)

## System architecture

```mermaid
flowchart LR
    subgraph Desktop["User's desktop"]
        Browser["Visible browser page"]
        Capture["AsyncScreenshotMaker"]
        Agent["OAGI TaskerAgent"]
        Actions["AsyncPyautoguiActionHandler"]
        Editor["Text editor and audit report"]
        Browser --> Capture
        Capture --> Agent
        Agent --> Actions
        Actions --> Editor
    end

    Model["Lux Foundation Model<br/>lux-actor-1"]
    Key["LUX_API_KEY<br/>environment variable"]
    Agent <--> Model
    Key -. authenticates .-> Agent
    Editor --> User["User reviews the report"]
```

## Solution

**Lux Visual Sentinel** is a "Large Action Model" (LAM) agent built on the
**Lux Foundation Model** and **OAGI**. Instead of parsing HTML, it looks at the
screen and generates a plain-text security audit report.

## Key features

- **Visual phishing review:** Checks for URL typos, mismatched UI fonts, and
  low-resolution or inconsistent logos that may indicate a spoofed site.
- **Behavioral analysis:** Looks for urgency tactics such as countdown timers.
- **Report writing:** Uses desktop controls to open a text editor and enter an
  audit report, without integrating directly with the browser.

## Tech stack

- **Model:** Lux Foundation Model (`lux-actor-1`)
- **Framework:** [OAGI](https://github.com/oagi) (Open Agent Interface)
- **Capabilities:** `AsyncScreenshotMaker` (vision) and
  `AsyncPyautoguiActionHandler` (desktop actions)
- **Language:** Python 3.10+

## Configuration

Set your Lux API key as an environment variable. Do not commit the key to Git.

**macOS / Linux:**

```bash
export LUX_API_KEY="your_actual_key_here"
```