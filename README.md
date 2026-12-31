# Portfolio

My personal site and blog, live at [ayoola-morakinyo.vercel.app](https://ayoola-morakinyo.vercel.app).

## What's in it

- **A 3D project shelf** built with React Three Fiber. Each project is a cover you can pull off the shelf and open.
- **A blog and a podcast page** generated from Markdown at build time, with an RSS feed and sitemap.
- **Live GitHub activity**, fetched through a small serverless function and refreshed on every build.
- **Custom motion**: smooth scrolling, scroll-driven text animation, a custom cursor and an animated grain background. The reusable parts are published on npm as [`@ayo0la/scroll-animations`](https://github.com/ayo0la/scroll-animations), [`@ayo0la/cursor`](https://github.com/ayo0la/cursor) and [`@ayo0la/grain-canvas`](https://github.com/ayo0la/grain-canvas).

## Stack

Vite, JavaScript, React, Three.js, GSAP and Lenis. Tests run on Vitest.

## Run it

```bash
npm install
npm run dev      # local site
npm test         # test suite
npm run build    # fetches GitHub data, builds the blog and shelf, then the site
```

## Writing a post

Add a Markdown file to `content/blog/` and run `npm run blog`.
