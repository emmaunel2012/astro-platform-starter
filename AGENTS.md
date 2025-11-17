# AGENTS.md - Astro Platform Starter

## Project Overview

This repository is an **Astro Platform Starter** demonstrating Netlify's core primitives and features. It serves as a comprehensive example of how to build modern, dynamic web applications using Astro.js on Netlify's platform.

**Live Demo**: [astro-platform-starter.netlify.app](https://astro-platform-starter.netlify.app/)

## Tech Stack

- **Framework**: Astro 5.15.0 with React 19.2.0 integration
- **Styling**: Tailwind CSS 4.1.16
- **Platform**: Netlify with official `@astrojs/netlify` adapter
- **Runtime**: Node.js v18.20.8+

## Core Features Demonstrated

### 1. Edge Functions & Geographic Routing
**Location**: `netlify/edge-functions/rewrite.js`, `src/pages/edge/`

The project demonstrates Netlify Edge Functions for dynamic routing based on visitor geography:
- Detects visitor's country code
- Redirects Australian visitors to `/edge/australia`
- Redirects all other visitors to `/edge/not-australia`
- Shows framework-agnostic edge computing capabilities
- Used behind the scenes for Astro Middleware

### 2. Netlify Blobs Storage
**Location**: `src/pages/blobs/`, `src/pages/api/blob.ts`, `src/pages/api/blobs.ts`

Interactive demo of Netlify Blobs object storage:
- **POST endpoint**: Store user-generated random "blobby shapes" as JSON
- **GET endpoint**: List all stored blob keys
- **Single blob retrieval**: Fetch individual blobs by key
- React components for shape editing, previewing, and management
- Uses `@netlify/blobs` package with strong consistency options
- Upload functionality can be disabled via environment configuration

**Key Components**:
- `NewShape.tsx` - Create new random shapes
- `ShapeEditor.tsx` - Edit shape properties
- `ShapePreview.tsx` - Visual preview of shapes
- `StoredShapes.tsx` - Browse and manage stored shapes

### 3. On-Demand Revalidation & Cache Control
**Location**: `src/pages/revalidation.astro`, `src/pages/api/revalidate.ts`

Advanced caching strategy demonstration:
- Server-rendered page with CDN-level caching (365 days)
- Uses `Cache-Tag` headers for granular cache invalidation
- Tags include: `/revalidation`, `cats-related`, `all-pets-related`
- Purge API integration via `@netlify/functions`
- Interactive button to invalidate random cache tags
- Non-cacheable for browsers, but cacheable at CDN level
- Supports stale-while-revalidate patterns

**Cache Headers Example**:
```js
{
  "Cache-Control": "public, max-age=0, must-revalidate",
  "Netlify-CDN-Cache-Control": "public, s-maxage=31536000, stale-while-revalidate=31536000",
  "Cache-Tag": "/revalidation,cats-related,all-pets-related"
}
```

### 4. Netlify Image CDN
**Location**: `src/pages/image-cdn.astro`

Demonstrates automatic image optimization:
- Built-in Astro `<Image />` component integration
- Automatic Netlify Image CDN usage
- Responsive images with `srcset` generation
- Side-by-side comparison of original vs. optimized images
- Automatic format detection (WebP in development)
- Size reduction visualization with performance metrics

**Features**:
- Multiple image sizes: 640w, 1280w, 2048w
- Responsive sizing with media queries
- Performance measurement using Performance API
- Visual file size comparison overlay

## Project Structure

```
├── netlify/
│   └── edge-functions/          # Edge Functions for geo-routing
├── public/
│   ├── images/                  # Static image assets
│   └── favicon.svg
├── src/
│   ├── assets/                  # Build-time assets
│   ├── components/              # Reusable Astro components
│   │   ├── Alert.astro
│   │   ├── Diff.astro           # Side-by-side comparison component
│   │   ├── EdgeFunctionExplainer.astro
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   ├── Logo.astro
│   │   └── Markdown.astro       # Markdown rendering with syntax highlighting
│   ├── layouts/
│   │   └── Layout.astro         # Base layout
│   ├── pages/
│   │   ├── api/                 # Server endpoints
│   │   │   ├── blob.ts          # Single blob retrieval
│   │   │   ├── blobs.ts         # Blob list/upload
│   │   │   └── revalidate.ts    # Cache purge endpoint
│   │   ├── blobs/
│   │   │   ├── _components/     # React components for blob demo
│   │   │   └── index.astro
│   │   ├── edge/                # Edge function demo pages
│   │   │   ├── australia/
│   │   │   ├── not-australia/
│   │   │   └── index.astro
│   │   ├── image-cdn.astro      # Image optimization demo
│   │   ├── index.astro          # Homepage
│   │   └── revalidation.astro   # Cache control demo
│   ├── styles/
│   │   └── globals.css          # Global styles with Tailwind
│   ├── types.ts                 # TypeScript type definitions
│   ├── utils.ts                 # Utility functions
│   └── utils/
│       └── highlighter.ts       # Syntax highlighting utilities
├── astro.config.mjs             # Astro configuration
├── package.json
├── renovate.json                # Renovate dependency automation
└── tsconfig.json
```

## Development Commands

| Command | Action |
|---------|--------|
| `npm install` | Install dependencies |
| `npm run dev` | Start local dev server at `localhost:4321` |
| `npm run build` | Build production site to `./dist/` |
| `npm run preview` | Preview build locally |
| `npm run astro` | Run Astro CLI commands |

## Netlify-Specific Features

### Adapter Configuration
```js
adapter: netlify({
    devFeatures: {
        environmentVariables: true
    }
})
```

### SSR & Prerendering
- Most pages use server-side rendering (`prerender: false`)
- API routes are server-rendered by default
- Supports streaming SSR and HTML streaming
- Edge Middleware support

### Platform Primitives Used
1. **Edge Functions** - Framework-agnostic edge computing
2. **Netlify Blobs** - Object storage for any data type
3. **Image CDN** - Automatic image optimization
4. **Cache Control** - Fine-grained cache management with tags
5. **Purge API** - On-demand cache invalidation
6. **Functions** - Serverless functions for API routes

## Environment & Configuration

- **Node Version**: v18.20.8+ (managed via nvm recommended)
- **Netlify Link**: Recommended for consistent local/production runtime
- **Upload Controls**: `uploadDisabled` flag in `src/utils.ts` for demo protection

## Dependencies

### Core Dependencies
- `@astrojs/netlify@^6.6.0` - Official Netlify adapter
- `@astrojs/react@^4.4.0` - React integration
- `@netlify/blobs@^10.3.1` - Blob storage client
- `@netlify/functions@^5.0.1` - Functions utilities
- `@tailwindcss/vite@^4.1.16` - Tailwind CSS integration

### UI & Utilities
- `blobshape@^1.0.0` - Random blob shape generation
- `marked@^16.4.1` & `marked-shiki@^1.2.1` - Markdown parsing with syntax highlighting
- `unique-names-generator@^4.7.1` - Generate unique names

## Recent Updates

### November 3, 2025
- **Initial Repository Setup**: Complete project structure with all demo features
- **Dependency Update**: Updated `@types/node` to v20.19.24 via Renovate
- All core features implemented:
  - Edge Functions with geo-routing
  - Netlify Blobs storage demo
  - On-demand revalidation
  - Image CDN optimization
- Automated dependency updates configured via Renovate

## Deployment

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/netlify-templates/astro-platform-starter)

One-click deployment to your own Netlify account. The deployed site will have:
- All features enabled
- Automatic deployments on git push
- Cache invalidation on new deployments
- Production environment variables

## Documentation Resources

- [Netlify Astro Docs](https://docs.netlify.com/frameworks/astro/)
- [Astro Server-Side Rendering](https://docs.astro.build/en/guides/server-side-rendering/)
- [Netlify Blobs](https://docs.netlify.com/blobs/overview/)
- [Netlify Edge Functions](https://docs.netlify.com/edge-functions/overview/)
- [Cache Tags & Purge API](https://www.netlify.com/blog/cache-tags-and-purge-api-on-netlify/)
- [Stale-While-Revalidate](https://www.netlify.com/blog/swr-and-fine-grained-cache-control/)

---

*This file documents the architecture, features, and evolution of the Astro Platform Starter for AI agents and developers.*
