# quota-dashboard

A clean dashboard for tracking AI quota usage.

quota-dashboard helps you see how much of your AI quota you have used, how usage is trending, and when limits are about to expire — all in one calm, at-a-glance view.

## Features

- **Usage ring** — a clear visual ring showing current quota consumption at a glance
- **Trend chart** — usage trends over time so you can spot spikes and patterns
- **Connector stats** — per-connector statistics for each connected AI service or API
- **Expiry alerts** — timely alerts before quota or credits expire, so nothing goes to waste

## Tech

Built with plain HTML, CSS, and JavaScript — no heavy framework required.

## Design

Designed in an Apple design language: clean typography, generous whitespace, soft surfaces, and subtle motion that keeps the focus on your data.


## Usage

Open `index.html` directly in a modern browser — no build step, server, or dependencies are required. You can also serve the repository folder with any static file server (for example, `python3 -m http.server`) and visit the local address it prints.

The dashboard shows an SVG quota ring, a canvas usage-trend chart (switch between 7, 14, and 30 days), per-connector statistics, and expiry alerts. All figures currently come from the clearly labeled `SAMPLE_DATA` object near the end of `index.html`; replace those values — or load your own API response into the same shape — to display real quota data. Use the **Refresh sample** button to redraw the dashboard and update its timestamp.
