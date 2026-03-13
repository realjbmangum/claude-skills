# Remotion (Programmatic Video)

**Trigger:** "use remotion", "create video with code", "programmatic video"

## Instructions

1. **Setup:** `npx create-video@latest` or add to existing project with `npm i remotion @remotion/cli`
2. **Project structure:**
   - `src/Root.tsx` — Register compositions
   - `src/Composition.tsx` — Main video component
   - `remotion.config.ts` — Build/render config
3. **Key concepts:**
   - `useCurrentFrame()` — Get current frame number
   - `useVideoConfig()` — Get fps, width, height, durationInFrames
   - `<Sequence from={frame}>` — Time-based sequencing
   - `<AbsoluteFill>` — Full-frame positioning
   - `interpolate(frame, [start, end], [from, to])` — Animation helper
4. **Preview:** `npx remotion preview`
5. **Render:** `npx remotion render src/index.ts CompositionId out.mp4`
6. **Common patterns:**
   - Text animations: interpolate opacity/transform over frames
   - Image sequences: map data to `<Sequence>` components
   - Audio sync: `<Audio src={audio} />` with frame-based timing
7. **Best practices:**
   - Keep compositions pure (no side effects)
   - Use `staticFile()` for assets in /public
   - Calculate all positions from frame number
   - Test at different fps before final render
