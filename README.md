# border

A tribute to Yugo Nakamura's (yugop) classic interactive work "border".

**[Live Demo](https://iverson777.github.io/2026_yugop_border/)**

![screenshot](screenshot.png)
![screenshot](screenshot1.png)

## About

Interactive 2D viscous liquid simulation with layered fluid dynamics. Four distinct liquid layers respond to mouse movement with physically-based spring systems, each with unique viscosity, tension, and damping characteristics.

## Features

- **4-layer fluid simulation** with oil-and-water separation
- **Speed-sensitive mouse interaction** — slow = subtle ripple, fast = dramatic splash
- **Viscous physics** — thick, syrup-like fluid that slowly settles back to rest
- **10 color schemes** — CMYK, Ocean, Sunset, Forest, Neon, Earth, Arctic, Lava, Mono, Candy
- **1 / 4 layer toggle**
- **Touch support** for mobile devices
- Zero dependencies, single HTML file

## Layer Physics

| Layer | Character | Damping | Tension | Response |
|-------|-----------|---------|---------|----------|
| Blue (top) | Heavy, deep water | 0.996 | 0.0015 | Slow, wide |
| Magenta | Medium weight | 0.994 | 0.0025 | Moderate |
| Yellow | Light, bouncy oil | 0.992 | 0.004 | Quick |
| Black (front) | Mercury-like | 0.990 | 0.006 | Sharp, fast |

## Usage

Open `index.html` in any modern browser. Move your mouse across the surface — faster movement creates bigger waves.

## Credits

Tribute to [Yugo Nakamura](https://yugop.com) and his pioneering interactive work "border".
