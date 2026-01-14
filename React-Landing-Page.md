# LeafyLedger Landing Page

The Landing Page represents the public face of the LeafyLedger application, designed to introduce users to the core value proposition: **"Grow smarter gardens, not spreadsheets."**

It features a modern, interactive design that highlights the application's key capabilities through a dynamic "Feature Map."

## Key Sections

### 1. Hero Section
The top section captures user attention with a bold headline and clear call-to-action.
- **Headline:** "Grow smarter gardens, not spreadsheets."
- **Subtitle:** Explains the core promise of unifying plant lifecycles, climate data, layout planning, and cost analysis.
- **Call to Action:** "Get started" / "Log in" buttons to direct users to the authentication flow.

### 2. Feature Map (interactive)
A comprehensive interactive pie chart allows users to explore the five main pillars of the application. Clicking on a slice or a chip updates the detail panel.

#### Features Overview:

| Feature ID | Label | Description | Color Code |
| :--- | :--- | :--- | :--- |
| `growth` | **Growth Timeline** | Models plant life cycles from seed to bloom to wither. Visualization of the garden at any date. | ![#22c55e](https://placehold.co/15x15/22c55e/22c55e.png) Green `#22c55e` |
| `climate` | **Climate & Soil** | Matches plants to local climate expectations (temperature, humidity, sunlight). | ![#38bdf8](https://placehold.co/15x15/38bdf8/38bdf8.png) Blue `#38bdf8` |
| `layout` | **Garden Layout** | Integration with Unreal Engine to visually shape the garden and place plants. | ![#a855f7](https://placehold.co/15x15/a855f7/a855f7.png) Purple `#a855f7` |
| `finance` | **Financial View** | Estimates costs (seeds, maintenance) vs. potential value/yield. | ![#f97316](https://placehold.co/15x15/f97316/f97316.png) Orange `#f97316` |
| `events` | **Unexpected Events** | Simulation of random events like floods or frosts to see their impact on the timeline. | ![#eab308](https://placehold.co/15x15/eab308/eab308.png) Yellow `#eab308` |

### 3. Navigation
A clean, transparent navigation bar stays at the top, allowing easy access to Login or Sign Up actions at any time.

## Technical Implementation
- **Path:** `src/pages/LandingPage.tsx`
- **Component:** `LandingPage`
- **State:** Manages `selectedId` to track which feature is currently being highlighted in the pie chart.
- **Styling:** Uses a custom aesthetic with "blobs" and gradients defined in corresponding CSS files to create an organic, premium feel.
