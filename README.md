# RupeeFlow — Finance Assistant

RupeeFlow is a browser-based INR finance and transaction interface for tracking payment activity and working with UPI-related flows.

## Features

- INR transaction interface
- Payment method support and transaction views for Google Pay, cash, and UPI
- UPI QR payment request view
- Transaction reminders and AI intelligence interface
- Responsive layout for desktop and mobile browsers

## Run locally

This project is delivered as a single-page HTML application.

1. Clone or download this repository.
2. Open `index.html` in a modern browser.

The page loads Tailwind CSS and Chart.js from public CDNs and uses the Inter font from Google Fonts, so an internet connection is required for those external assets.

## Deployment

The app can be hosted as a static website. For GitHub Pages, open the repository's **Settings → Pages**, select the `main` branch and the root folder, then save.

## Project structure

```
finance-assistant/
└── index.html
```

## Notes

This repository contains the supplied frontend HTML. No backend service, database, or production payment processing integration is included unless added separately.
