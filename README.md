# Commercial Motion Vol 1: Dark-Glass SaaS and Luxury Studio Backdrops

Four silent 1080p looping backdrops built for SaaS hero sections, Framer and Webflow sites, Next.js landing pages, and product ads. The pack pairs three 16:9 landscape hero loops with one 9:16 vertical product podium, delivered in both lossless 1080p masters and web-sized MP4 copies with matching 5-second poster frames.

Live preview: [https://khanglvm.github.io/commercial-motion-vol1/](https://khanglvm.github.io/commercial-motion-vol1/)
Watch 45s showreel (YouTube): [https://youtu.be/d0YjYp349cc](https://youtu.be/d0YjYp349cc)
Purchase the full buyer pack: [https://whop.com/khang-le/](https://whop.com/khang-le/)

## Included clips

| Clip | Aspect | Resolution | Duration | Master / web size | Loop check | Best placement |
| --- | --- | --- | --- | --- | --- | --- |
| `01-obsidian-glass-caustics-1080p.mp4` | 16:9 | 1920x1080 | 7.833s (24 fps) | 1.85 MB / 1.85 MB | SSIM 0.9861 (MAE 1.546) | AI and SaaS hero sections with left headline space |
| `02-travertine-gold-podium-1080p.mp4` | 9:16 | 1080x1920 | 7.833s (24 fps) | 1.68 MB / 1.68 MB | SSIM 0.9897 (MAE 1.728) | Vertical skincare, cosmetics, and hardware ads |
| `03-quantum-fiber-horizon-1080p.mp4` | 16:9 | 1920x1080 | 7.833s (24 fps) | 4.94 MB / 3.15 MB | SSIM 0.9376 (MAE 3.067) | Fintech and security hero sections with upper headline space |
| `04-ceramic-linen-sunlight-1080p.mp4` | 16:9 | 1920x1080 | 7.833s (24 fps) | 3.04 MB / 3.04 MB | SSIM 0.9710 (MAE 2.610) | Luxury brand, interior, hospitality, and wellness pages |

Every file is silent H.264 (`yuv420p`) with `moov` atom moved to the front (`+faststart`) for immediate progressive playback.

## Buyer pack contents

The downloadable buyer pack (`commercial-motion-vol1-pack.zip`) contains:

- `deliverables/`: Four lossless 1080p silent `+faststart` master MP4 files.
- `web/`: Four web-optimized MP4 loops (1.68 MB to 3.15 MB) sized for fast page loads.
- `posters/`: Four PNG poster frames captured at `t=5.0s` for instant first paint before playback begins.
- `LICENSE-COMMERCIAL.txt`: Royalty-free commercial license covering web, ads, and client work.
- `README.md`: Technical specs and embed guide.

This public repository hosts the interactive preview page (`index.html`), the web preview loops (`web/`), and the poster frames (`posters/`) so you can inspect loop motion and compression before buying. The lossless master files live in the commercial buyer pack.

## Embed in HTML, Framer, Webflow, or Next.js

Use the matching file from `web/` paired with its PNG from `posters/` so the browser paints a crisp frame before the stream starts:

```html
<video
  autoplay
  loop
  muted
  playsinline
  width="1920"
  height="1080"
  poster="posters/01-obsidian-glass-caustics-1080p_poster_5s.png"
>
  <source src="web/01-obsidian-glass-caustics-1080p-web.mp4" type="video/mp4" />
</video>
```

Pause background loops when the visitor enables reduced motion (`window.matchMedia('(prefers-reduced-motion: reduce)')`).

## License

Commercial use in websites, SaaS products, ads, and unlimited client deliverables is included with purchase. Reselling or redistributing the raw files as stock footage or a download pack is prohibited. Read [LICENSE-COMMERCIAL.txt](LICENSE-COMMERCIAL.txt) for full terms.
