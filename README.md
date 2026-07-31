# [Your Keyboard Name] — 65% Custom Mechanical Keyboard with OLED Screen

> A white 65% mechanical keyboard with a custom OLED screen, inspired by the SKYLOONG GK87 Pro Spartan. Built for the [Hack Club KEEB](https://keeb.hackclub.com/) program.

---

## ✨ Concept

I want a compact, clean white keyboard that still has arrow keys and a few nav keys — but with a small screen I can customize with GIFs, logos, typing stats, or whatever I feel like. The SKYLOONG GK87 Pro Spartan's 1.7" TFT screen above the arrow cluster is the main inspiration, but I'm going 65% for a more compact footprint.

**Key features:**
- 65% layout (~67 keys)
- White aesthetic (PCB, plate, case, keycaps)
- Custom OLED/TFT screen for real-time info and art
- Hot-swappable switches
- USB-C wired connection

---

## 🖼️ Inspiration

| SKYLOONG GK87 Pro Spartan |
|---------------------------|
| ![GK87 Pro Spartan with TFT screen showing time and custom art](https://github.com/user-attachments/assets/gk87-inspiration.jpg) |
| *1.7" TFT screen above the arrow cluster, white case, clean aesthetic* |

---

## ⌨️ Layout

Planned 65% layout with a screen cutout above the arrow cluster.

```
┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────────┬────┐
│ESC │ 1  │ 2  │ 3  │ 4  │ 5  │ 6  │ 7  │ 8  │ 9  │ 0  │ -  │ =  │ BKSP   │DEL │
├────┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─────┼────┤
│ TAB   │ Q  │ W  │ E  │ R  │ T  │ Y  │ U  │ I  │ O  │ P  │ [  │ ]  │  \  │PGUP│
├───────┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴─────┼────┤
│ CAPS   │ A  │ S  │ D  │ F  │ G  │ H  │ J  │ K  │ L  │ ;  │ '  │ ENTER   │PGDN│
├────────┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴────┬────┼────┤
│ SHIFT     │ Z  │ X  │ C  │ V  │ B  │ N  │ M  │ ,  │ .  │ /  │SHIFT │ UP │FN  │
├─────┬─────┴┬───┴──┬─┴────┴────┴────┴────┴────┴───┬┴────┼────┼────┬──┼────┼────┤
│CTRL │WIN   │ALT   │           SPACE               │ALT  │CTRL│LFT │  │DWN │RGT │
└─────┴──────┴──────┴───────────────────────────────┴─────┴────┴────┘  └────┴────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                           [  OLED / TFT SCREEN  ]                          │
│                        (time, WPM, GIFs, custom art)                       │
└──────────────────────────────────────────────────────────────────────────────┘
```

> **Note:** Exact layout subject to change based on PCB routing and case constraints.

---

## 🛠️ Bill of Materials (BOM)

| Part | Description | Est. Cost | Status |
|------|-------------|-----------|--------|
| **MCU** | RP2040 (Raspberry Pi Pico or Pro Micro RP2040) | $5–8 | 🔲 |
| **Screen** | SSD1306 128×64 OLED or ST7789 1.3" TFT | $3–8 | 🔲 |
| **Switches** | Gateron Milky Yellow / Akko Cream Yellow (x70) | $20–30 | 🔲 |
| **Keycaps** | White PBT dye-sub set, 65% compatible | $25–40 | 🔲 |
| **PCB** | Custom 2-layer PCB, white solder mask (JLCPCB) | $20–40 | 🔲 |
| **Plate** | White FR4 or aluminum | $15–30 | 🔲 |
| **Case** | 3D printed white resin / stacked white acrylic | $20–50 | 🔲 |
| **Stabilizers** | PCB-mount, white or clear | $10–15 | 🔲 |
| **Diodes** | 1N4148 through-hole (x70) | $2–3 | 🔲 |
| **Hotswap Sockets** | Kailh or Gateron (x70) | $15–20 | 🔲 |
| **USB-C Connector** | Mid-mount or through-hole | $1–2 | 🔲 |
| **Misc** | Screws, standoffs, rubber feet, cables | $5–10 | 🔲 |
| **Total** | | **~$130–240** | |

---

## 📁 Project Structure

```
.
├── README.md              # This file
├── layout/
│   └── layout.json        # Keyboard Layout Editor export
├── pcb/
│   ├── keeb.kicad_pro     # KiCad project
│   ├── keeb.kicad_sch     # Schematic
│   └── keeb.kicad_pcb     # PCB layout
├── case/
│   └── case.step          # 3D case model (Fusion 360 / Blender)
├── firmware/
│   └── qmk/               # QMK firmware config
├── bom.md                 # Detailed BOM with links
└── docs/
    ├── build-log.md         # Progress photos & notes
    └── screen-demo.md       # Screen content ideas & code
```

---

## 🧠 Screen Ideas

The screen will sit above the arrow cluster and display:

- [ ] **Custom logo / GIF** on startup
- [ ] **Real-time WPM graph** while typing
- [ ] **Current layer indicator** (base, fn, adjust)
- [ ] **Typing stats** (session time, total keystrokes)
- [ ] **System info** (CPU/RAM usage via companion app)
- [ ] **Date & time**
- [ ] **Battery level** (if I add wireless later)

---

## 🚀 Progress

| Milestone | Status | Date |
|-----------|--------|------|
| Repo created | ✅ Done | 2026-07-31 |
| Layout finalized | 🔲 Not started | |
| PCB schematic | 🔲 Not started | |
| PCB routed | 🔲 Not started | |
| Case designed | 🔲 Not started | |
| Parts ordered | 🔲 Not started | |
| PCB assembled | 🔲 Not started | |
| Firmware flashed | 🔲 Not started | |
| Build complete | 🔲 Not started | |

---

## 📚 Resources & References

- [Hack Club KEEB](https://keeb.hackclub.com/) — Official program page
- [SKYLOONG GK87 Pro Spartan](https://www.epomaker.com/products/gk87-pro-spartan) — Inspiration keyboard
- [Keyboard Layout Editor](http://www.keyboard-layout-editor.com/) — Layout design tool
- [QMK Firmware](https://qmk.fm/) — Open-source keyboard firmware
- [Vial](https://get.vial.today/) — Real-time keymap configuration
- [KiCad](https://www.kicad.org/) — PCB design software
- [JLCPCB](https://jlcpcb.com/) — PCB manufacturing

---

## 📝 License

This project is open-source. Feel free to fork, modify, and build your own!

---

> *Built with curiosity and too many late nights for the Hack Club KEEB program.*
