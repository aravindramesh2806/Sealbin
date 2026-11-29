# Sealbin

A product concept for a 13-gallon stainless sensor bin that closes the full bag with one press and has a fresh one ready, using the store-bought bags people already buy.

**Live site:** https://aravindramesh2806.github.io/Sealbin/  
**3D cycle model:** https://aravindramesh2806.github.io/Sealbin/model/

## The problem

Taking out the trash means tying a full bag, dealing with drips, and finding a new bag. Self-sealing bins that exist today are small (3 to 4.4 gal) and only take their own refill rings. Premium sensor bins are full size but don't close or replace the bag, and recommend their own custom-fit liners.

## The product calls

- **Your own bags.** Standard 13-gallon bags, on a roll or in a dispenser box. Drawstring, flap-tie and plain all work. No proprietary liners.
- **One job for the person.** Fill, press, lift, ready: the only thing a person does is lift the closed bag out.
- **Works with or without a drawstring.** Hooks sweep a rim track to check for a drawstring; a bag without one has its sides tucked in and is closed by heat-seal jaws.
- **Kitchen-grade look.** Brushed stainless body, matte black lid housing; every mechanism lives in the lid.
- **Status at a glance.** A ring on the seal button: white when ready, amber when full, blue while working.

## What's in this repo

| Path | What it is |
|---|---|
| `index.html` | The landing page: design, how it works, comparison with existing bins, target specs, FAQ and an early-access sign-up. |
| `img/` | Concept renders of the planned design (AI-generated, not photos of a built unit). |
| `model/index.html` | An interactive Three.js model of the full 11-step cycle (fill, seal, lift, feed a new bag, open it) with x-ray view, labels and step-by-step playback. |

## Status

Concept stage: market check, mechanism design, 3D model and landing page with a waitlist. No physical prototype yet. Size, features and the planned $150 price are design targets.

## Run locally

Static files, no build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```
