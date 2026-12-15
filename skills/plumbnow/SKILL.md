---
name: plumbnow
description: Plan plumbing visits with PlumbNow's tools (diagnose issue, find slots, quote job, compare plumbers, build dispatch request, maintenance plan). Use when someone asks for help with any of these.
---

# PlumbNow

The plugin connects the `plumbnow` MCP server. Pick the tool that matches the question:

- **Diagnose issue** (`diagnose_issue`): Diagnose a reported plumbing symptom (leak, burst_pipe, clog, no_hot_water, low_pressure, running_toilet, sewer_smell): likely causes, severity, immediate shutoff and safety steps, and whether to call a pro.
- **Find slots** (`find_slots`): Find start times, every 30 minutes from each window start (or the 'after' time), inside plumber availability windows that fit a job length, optionally filtered by weekday and earliest start / latest finish (earliest 40 slots, Monday first).
- **Quote job** (`quote_job`): Quote a plumbing job plus optional add-ons from a pricebook you supply: line items, total USD and total minutes.
- **Compare plumbers** (`compare_plumbers`): Rank 2-6 plumbers from your own price, rating and travel-time numbers (score = 50% rating, 30% price, 20% distance) and pick the best.
- **Build dispatch request** (`build_dispatch_request`): Draft (never send) a dispatch-request message to a plumber with job, date, time, your name, optional callback number and unit count.
- **Maintenance plan** (`maintenance_plan`): Compute the next N plumbing checkup dates every K months after a last visit date.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
