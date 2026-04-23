# Muscle Royalty PNPM Install-Safe Base

This is a pnpm-based install-safe base built from Stable v1 only.

## Purpose
Use this as the only deployment base on Vercel going forward.

## Included
- Stable v1 codebase
- Pinned dependency versions
- pnpm-lock.yaml for Vercel package-manager detection
- No later experimental feature patches layered on top

## Recommended Vercel settings
- Framework Preset: Vite
- Install Command: leave blank
- Build Command: npm run build
- Output Directory: dist
- Node.js Version: 20.x

## Important
Vercel should auto-detect pnpm from pnpm-lock.yaml.
