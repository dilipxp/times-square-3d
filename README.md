# Times Square in 3D

An explorable 3D model of Times Square, New York City, built with [Three.js](https://threejs.org). Everything is generated in code in a single `index.html`: no model files, no build step.

## Run it

Serve the folder and open <http://localhost:8000>:

```
python -m http.server 8000
```

It needs an internet connection (Three.js and the billboard fonts load from CDNs) and a browser with WebGL 2.

## Controls

| Input | Action |
| --- | --- |
| `1` to `6` | Square, Red steps, Plaza, Helicopter, The ball, Fly through |
| Drag | Orbit, or look around in the walking views |
| `W` `A` `S` `D` / arrow keys | Walk (Red steps and Plaza views) |
| `Shift` | Run |
| Scroll | Zoom, or step forward and back when walking |
| `H` | Hide or show the controls |

The bar at the bottom also has a time-of-day slider, rain, landmark names and a New Year's ball drop.

## How it works

- **Streets:** Broadway crosses 7th Avenue at 45th Street, as in the real street plan. Units are metres.
- **Buildings:** merged into one mesh; windows, lit rooms and shopfronts are computed in the fragment shader.
- **Billboards:** original artwork drawn to a canvas atlas and animated in a shader. Their colours are painted into a small light map that tints the streets and walls.
- **Crowd and traffic:** people are animated on the GPU; cars follow lanes and obey the traffic lights.
- **Quality:** resolution and reflections adjust automatically to the frame rate.

## Accuracy

Positions and heights of landmarks are approximate and not based on survey data. Side-street buildings are invented, and all advertised brands are fictional. This project is not affiliated with any building or business it depicts.
