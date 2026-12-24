# HangerOS v0.9 — Passive-Aggressive Bistro

A satirical pixel-art food-ordering kiosk built for **UXpocalypse**, an event by **IIITV's Coding Club**.

HangerOS v0.9 promises a quick, friendly bistro order — then turns every tap into a tiny battle against dark patterns, passive-aggressive copy, and hostile-but-finishable UX.

> This is a fictional demo. No real food is ordered, no payments are processed, and no data leaves your browser.

---

## Event

**UXpocalypse** · IIITV's Coding Club

This project was created as an interactive entry for **UXpocalypse**, showcasing how a playful, retro-themed web experience can be built in a single self-contained HTML file.

## Highlights

- **Retro pixel-art kiosk UI** with crisp borders, hard offset shadows, responsive layout, and a warm diner palette.
- **Name & Email gate** featuring a custom on-screen pixel keyboard where the `⌫` key secretly clears the entire field (`clr all`), plus mandatory consent checkboxes below the keyboard.
- **Schrödinger's Bistro Menu** supporting multi-item and repeat-quantity ordering — while whichever item you tap *first* immediately goes out of stock and stays permanently locked as `SOLD OUT`.
- **Add-Ons upsell zone** with extra toppings and a blinking **Truffle Fries** CTA that subtly determines how hard the next screen fights you.
- **Dripping surprise fees** that appear one by one in the cart (`Screen Convenience Fee`, `Pixel Wear & Tear Tax`, `Ambient Lighting Charge`).
- **Passive-aggressive tip selector** (`0% MONSTER`, `15% CHEAP`, `20% OKAY`, `35% LEGEND`) that judges your generosity in real time.
- **Two-beat coupon math modal** asking you to solve `2x - 9 = 23` using only `▲`/`▼` steppers — confirming you're right, then revealing no coupons exist.
- **6-step charity guilt-trip loop** for a pre-selected `$12.50` donation that eventually locks itself ON.
- **Dodging `CHECKOUT` button** that hops away across the arena (with a toast explaining why) unless **Truffle Fries** are in your order.
- **Hostile payment screen** where **UPI** is offline, **Cash** traps you in an overcrowded register queue, and **Card** adds a `$9.75` surcharge.
- **Annoying stalling loading bars** between stage transitions (`0% → 28% → 79% → 64% → 99% → 100%`).
- **Rigged 5-star feedback form** on receipt `#487` that auto-corrects any rating of 3 stars or lower to 5 stars, plus synthesized **8-bit Web Audio** blips and bonks (with a mute toggle).

## Tech Stack

- **HTML5** — single-file kiosk structure in `hanger_os_kiosk.html`
- **Tailwind CSS (CDN)** & custom CSS3 — pixel borders, animations, and responsive grid
- **Vanilla JavaScript** — full 6-stage state machine, modals, dodging button logic, and loading overlays
- **Web Audio API** — procedurally generated 8-bit sound effects (zero external audio files)
- **Fonts:** [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) and [VT323](https://fonts.google.com/specimen/VT323) via Google Fonts

## Getting Started

Because this is a pure static site with no build step, you can serve it with any simple HTTP server:

```bash
# from the project directory
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000/hanger_os_kiosk.html
```

You can also double-click `hanger_os_kiosk.html` to open it directly in any modern web browser.

## How to Explore the Demo

1. Enter your **name** and **email** using the on-screen pixel keyboard, tick all three mandatory consent boxes, and proceed.
2. On the **Menu**, tap any item first to trigger the out-of-stock modal, then combine items and quantities normally.
3. Visit **Add-Ons** — either take the glowing **Truffle Fries** CTA or click *Continue without fries* to experience the dodging checkout button.
4. In the **Cart**, watch the surprise fees drip in, adjust the passive-aggressive tip, try the **Add Coupon** algebra puzzle, and attempt to opt out of the **$12.50** charity donation.
5. Catch the **CHECKOUT** button to reach **Payment**, test **UPI** and **Cash**, then pay with **Card**.
6. Receive Order **#487** and try leaving a low rating on the **Feedback** form before hitting **RESTART**.

## Project Structure

```text
.
├── hanger_os_kiosk.html   # Complete single-file kiosk app (HTML, CSS, JS, Audio)
└── README.md              # Project overview and documentation
```

## Credits

- **Event:** Built for **UXpocalypse** by **IIITV's Coding Club**.
- **AI-assisted development:** Built collaboratively with **Gemini**.
- **Fonts:** [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) and [VT323](https://fonts.google.com/specimen/VT323) via Google Fonts.

## Notes

- All branding, menu items, prices, fees, and order numbers are fictional.
- Every dark pattern and friction point is intentional satire and remains completely finishable from start to restart.