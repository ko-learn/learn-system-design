# Learn System Design

An English-language website: Merancang sistem yang tumbuh. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-system-design/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-system-design/
npm run build           # output in dist/
npm run preview
npm run lint            # checks the lessons (structure, length, register, links)
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires Node.js 22.13 or later and Bash.

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | Requirements and Load Estimation, Building Blocks of a Web System |
| `scaling/` | Load Balancing, Caching, Designing a Rate Limiter |
| `data/` | Scaling the Database, Data Consistency, Sharding and Data Partitioning |
| `async/` | Message Queues, Backpressure and Load Shedding, Event-Driven Architecture |
| `reliability/` | Timeouts and Circuit Breakers, Failure Modes and Availability |
| `practice/` | Designing a URL Shortener, Choosing Trade-offs on Purpose, A Capacity Estimation Exercise |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-system-design`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-system-design/`.
