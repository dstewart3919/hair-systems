# Hair Systems

An interactive 3D app for cycling through the known ways to make hair in games and film. It runs in the browser, needs WebGL 2, and has no build step.

Open `index.html` through any web server, or serve the folder with GitHub Pages.

## What is in it

- **Build (20):** painted scalp, helmet, cards, tubes, shells and fins, strands, hair mesh, coils, Gaussian splats, volume and level-of-detail chains.
- **Move (25):** wind wave, spring bones, Verlet, TressFX, XPBD, Cosserat and elastic rods, super-helices, augmented mass-spring, grid and fluid hair, and more.
- **Shade (15):** Kajiya-Kay, Marschner, Unreal's model, principled, dual scattering, microfacet, fur, cel and more.
- **Shadow (8)** and **Blend (10):** opacity maps, voxel shadows, hashed alpha, depth peeling, strand filtering and more.
- **Style:** 16 hairstyles on a bust, 3 coats on a fox, plus hair and skin colours.
- **Tools:** grab, comb, cut, blow-dry, side-by-side compare and an automatic tour.

Each system has a note on how it works, who made it and where it is used. Several recent research methods are compact versions, and their notes say so.

## Files

| File | What it does |
| --- | --- |
| `head.js`, `subject.js` | Bust data, the fox, hairline and distance fields |
| `groom.js` | Hairstyles, guide hairs, strands and cards |
| `sim.js` | Physics solvers |
| `shaders.js`, `render.js` | GLSL and drawing passes |
| `guide.js` | Names, credits and notes for every system |
| `math.js`, `main.js` | Maths helpers, controls and frame loop |

## Credits

Bust shape from the MakeHuman base mesh, public domain (CC0 1.0).
