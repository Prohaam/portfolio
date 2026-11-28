# Deadlock Hero Shorts: My Video Pipeline

**Type:** personal Claude skill + Python pipeline · **See it:** my channel Radio BossFight ([X](https://x.com/RadioBossfight))

60-second lore Shorts about Deadlock heroes, in Persian, with one consistent noir art-deco look. I record the voice; the pipeline builds the rest.

## How it works

1. **Inputs:** my voiceover, the text I read, a few minutes of gameplay, and official hero art
2. **Subtitle sync:** pauses in the voice are detected with FFmpeg, and the text is split to match them
3. **Timeline:** story beats map to scenes that change every 3-6 seconds: gameplay clips, official art with slow zoom, and procedurally drawn noir scenes (fog, rain, neon, fire)
4. **House style:** the same color grade, art-deco frame, subtitle style and motion on every episode
5. **Render and mix:** 720x1280 at 24 fps; voice on top, gameplay sound underneath

Never draws the hero or any copyrighted character: silhouettes only, official art used as is.

## Built with

Python, NumPy, OpenCV, Pillow (with right-to-left text shaping) and FFmpeg, driven by a Claude skill.
