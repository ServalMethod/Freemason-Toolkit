# Freemasons’ Toolkit

An educational and recreational desktop app for Windows 11, made for Freemasons and the curious. It brings together the puzzles, ciphers and geometry associated with the Craft in a lodge-inspired blue and gold interface with a checkered pavement motif.

"Just because something is impossible that should not dissuade us from trying"     -Anonymous

## Features

**Magic Squares**
- Generate magic squares from 3×3 to 9×9, labeled with the seven traditional planetary names (Saturn through the Moon)
- Trace the number path as a line, the way planetary sigils are derived
- Puzzle mode: complete a partially hidden square, then check your work

**Pigpen Cipher**
- Type a message and see it encoded live in pigpen symbols
- Click symbols in the palette to build and read messages by sight

**Ciphers**
- Caesar, Atbash and Vigenère, with encode and decode
- "Try all 25 shifts" to break a Caesar message

**Geometry Canvas**
- A free sandbox with a virtual straightedge, compass and Mason’s Square, with snapping to points and to intersections
- Guided, step-by-step constructions: squaring the circle (Kochański), hexagon, pentagon, vesica piscis, and the 47th Proposition (3-4-5)
- A live readout comparing the area of your circle and square
- Undo, pan, zoom, and export to SVG, PNG or PDF

## A note on squaring the circle

Squaring the circle exactly with compass and straightedge is impossible, because π is transcendental (Lindemann, 1882). The app is upfront about this: it teaches the best-known approximations, Kochański’s and Ramanujan’s, and shows how close each one gets.

## Option A: build with GitHub (no installs)
1. Create a new GitHub repository and upload this folder's contents.
2. Open the Actions tab, run "Build Windows installer".
3. Download the artifact: it holds a setup .exe (NSIS) and an .msi.

## Option B: build on your PC
1. Install Node.js 20+, Rust (rustup.rs) and "Visual Studio Build Tools" (C++ workload). Windows 11 already has WebView2.
2. In this folder run:
   npm install
   npx tauri icon app-icon.png
   npx tauri build
3. Installer: src-tauri\target\release\bundle\nsis\
   Quick test without installing: npx tauri dev

The whole app lives in src/index.html. Edit it and rebuild. Exports (SVG/PNG/PDF) open a Save dialog in this app.
