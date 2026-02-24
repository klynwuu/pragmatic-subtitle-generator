# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Pragmatic Subtitle Generator — a Remotion.dev project for programmatically generating videos with subtitles using React and TypeScript.

## Common Commands

- `npm install` — install dependencies
- `npx remotion studio` — launch the Remotion Studio dev server (preview compositions in browser)
- `npx remotion render <composition-id> out/<filename>.mp4` — render a specific composition to video
- `npx remotion render --codec=gif <composition-id> out/<filename>.gif` — render as GIF
- `npm run build` — build the project (if configured in package.json)
- `npx tsc --noEmit` — type-check without emitting

## Architecture

This is a Remotion project. Key concepts:

- **Compositions** are defined in `src/Root.tsx` — each `<Composition>` registers a renderable video with an id, dimensions, fps, and duration.
- **Video components** are React components that use Remotion hooks (`useCurrentFrame`, `useVideoConfig`, `interpolate`, `spring`) to animate based on the current frame.
- **`remotion.config.ts`** at the project root configures the Remotion bundler (Webpack overrides, etc.).
- Rendered output goes to `out/` which is gitignored.
- The `Local/` directory is gitignored and used for local-only assets/files not committed to the repo.

## Remotion Conventions

- Frame-based animation: all timing is in frames, not seconds. Use `fps` from `useVideoConfig()` to convert.
- `interpolate(frame, inputRange, outputRange)` is the primary animation primitive.
- `<Sequence from={frame}>` offsets child timelines.
- `<AbsoluteFill>` is the standard full-frame container (position: absolute, full width/height).
- Static assets go in `public/` and are referenced via `staticFile("filename")`.