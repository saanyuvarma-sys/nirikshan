 # Nirikshan — The Desk Light That Catches Delays Before They Happen

*Industrial Hackathon 2026 — Team Shaktara*

## The Problem

Government offices handle thousands of service requests every day — pensions, certificates, approvals — each with a deadline (SLA). Right now, delays are noticed only after they happen, because tracking is manual. No one knows which desk or stage is causing the hold-up, and the citizen waiting has no visibility into why their request is stuck.

## Our Solution

Nirikshan is a physical desk device — a small light that acts like a traffic signal for government files.

- Each file/request carries an RFID tag.
- As it moves between stages (submission, verification, approval, dispatch), a reader senses it automatically — no manual entry.
- A simple rule-based system checks: how long the file has waited, how close the deadline is, and whether that stage has a history of delays.
- Based on this, a light on the staff member's desk turns *green, amber, or red*, with a short message explaining why it's urgent and what to do (escalate, reassign, prioritise).

## What Makes It Different

1. *It beats like a heartbeat* — the light pulses faster as a deadline nears, so urgency is felt, not just seen.
2. *The file remembers its past* — recurring delays at a stage are flagged early, not just today's snapshot.
3. *A quiet thank-you for good work* — a calm blue pulse rewards staff when a request finishes on time.
4. *Citizens are kept in the loop too* — SMS alerts notify citizens of status changes, no app or smartphone required.

## Tech Stack

- *Hardware:* ESP32 microcontroller, MFRC522 RFID reader/tags, RGB LED
- *Communication:* MQTT / local Wi-Fi
- *Logic:* Rule-based risk scoring (no ML required for MVP — explainable by design)
- *Landing Page:* HTML, CSS, vanilla JavaScript (single-file, no dependencies)

## Landing Page

This repository contains the project's landing page (index.html), built to explain the problem, walk through the solution, and let interested offices request a pilot.

### Running locally
Simply open index.html in any browser — no build step or server required.

### Live Demo
[Add your GitHub Pages link here once deployed]

## Team

*Team Shaktara*
- Saanyu Varma

## License

Built for Industrial Hackathon 2026. 
