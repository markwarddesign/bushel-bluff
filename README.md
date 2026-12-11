# Harvest Valley

A top-down farming community sim that runs in the browser. Plow, plant and harvest your fields, haul grain by tractor, semi or boat-towing 4-wheeler, meet the neighbors, take on contracts, settle scores at the county fair tractor pull, and raise a family on your own homestead.

**Play:** https://markwarddesign.github.io/harvest-valley/

## What's in the valley

- **Farming:** cultivate, seed (wheat, corn, canola), fertilize and harvest. Big open fields with no fences. Start with a small tractor and combine, then buy a 300 hp tractor, an 8-wheel articulated 4WD, an X8 combine or a tracked X12 with 13-tile tools. Fold your gear for roads and bridges.
- **Hauling & selling:** grain trailers, semi trucks with 40,000 L hoppers, roadside grain bins, the elevator, the mill and the rail terminal (semis only).
- **Community:** a town with a diner, school, vet, bookshop, church and truck dealer; neighbors who farm their own land, post contracts and challenge you to tractor pulls.
- **Life on the farm:** upgrade your house, court Jess or Sam, get married, raise kids who grow up to help, and adopt a dog.
- **Fun on the side:** 4-wheelers and side-by-sides, boats on the lake, fishing, a clay shooting range at the fair, tubing down the river, haggling with grain buyers, and real crashes.

## Controls

On a phone or tablet you get an on-screen joystick (push the way you want to go — vehicles steer there), a big context button (talk, drive, sell…), small buttons that appear when they apply, and pinch to zoom. Sideways works best.

| | Keys |
|---|---|
| Drive / walk | WASD or arrow keys (Shift to jog) |
| Talk, enter/exit, use | E |
| Hitch / unhitch | Q |
| Fold / unfold, or fish | F |
| Seed type | R |
| Combine unload pipe | U |
| Hire a worker | J |
| Valley map | M |
| Time speed | [ and ] |
| Zoom | Mouse wheel or + / − |
| Help | H |

## Running locally

It's a single `index.html` with no dependencies:

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765. Progress saves in the browser's local storage.
