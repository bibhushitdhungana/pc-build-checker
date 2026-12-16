# PC build checker

An interactive PC part picker with a 3D model of the build (three.js) that assembles as you pick parts and highlights clashes. Choose a CPU, motherboard, RAM, graphics card, drives, power supply, cooler and case, and the page:

- checks compatibility live (errors for parts that won't work together, warnings for poor matches, notes);
- estimates gaming FPS ranges and 1% lows for GTA 5 Enhanced, Red Dead Redemption 2, Cyberpunk 2077, Black Myth: Wukong, Forza Horizon 5, Shadow of the Tomb Raider, Counter-Strike 2 and Valorant at 1080p / 1440p / 4K and Medium / High / Ultra, with ray tracing and upscaling toggles;
- estimates Blender rendering, 3D modelling, video and photo editing, streaming, CAD, local AI and compile performance;
- estimates power draw, recommended PSU, CPU and GPU temperatures (with a room temperature slider), noise, bottleneck, memory headroom and upgrade path.

Estimates are scaled from public benchmark averages, not measured on a specific build: expect about ±12% for common parts, wider where marked "rough estimate".

## Run it

It is one static file with no build step. Open `index.html` in a browser, or serve the folder:

```
npx http-server .
```

## Publish it as a site

Any static host works, since the site is just `index.html`:

- **GitHub Pages:** repo Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`. (Pages on a private repo needs a paid GitHub plan; on a free plan, make the repo public first.)
- **Netlify / Vercel / Cloudflare Pages:** import the repo, no build command, publish directory `/`.

## Where things live in `index.html`

- `CPUS`, `GPUS`, `BOARDS`, `RAMS`, `DRIVES`, `PSUS`, `COOLERS`, `CASES`: the parts catalog. Add a part by copying a line and editing its fields.
- `GAMES`: per-game anchors (`a` = GPU-bound FPS for a performance index of 100 at 1440p High, `c` = CPU cap, `v` / `m` = VRAM / RAM need in GB).
- `check()`: compatibility rules.
- `gameFps()`, `power()`, `cpuTemp()`, `gpuTemp()`: the estimate model.

## Planned

- NPR prices per part
- Side-by-side build comparison
- Budget-based "suggest a build"
