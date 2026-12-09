# Liminal Night PBR

An interactive WebGL2 Deferred PBR relighting showcase featuring Chinese liminal night aesthetics, depth-based parallax occlusion, raymarched shadows, and procedural horror/dreamcore post-processing.

## Features

- **WebGL2 Deferred PBR Pipeline**: Cook-Torrance GGX specular BRDF with Albedo, Normal, Depth, Roughness, and Metallic G-Buffer channels.
- **Dynamic 3D Lighting**: Interactive handheld flashlight following pointer/touch, flickering overhead streetlamp, and crimson alley ambient glow.
- **Depth-Driven Effects**: 6-step 2.5D parallax occlusion mapping, screen-space ambient occlusion (SSAO), and 32-step raymarched cast shadows.
- **Mobile & Desktop Support**: Responsive portrait/landscape fit modes, touch flashlight aiming, pinch-to-adjust beam cone, and optional gyroscope parallax.
- **Procedural Web Audio**: Synthesized sub-bass drone, alley wind, 50Hz fluorescent hum, and pentatonic chimes.

## Structure

- `index.html`: Main WebGL2 rendering engine, shaders, UI controls, and Web Audio synthesizer.
- `maps/*.js`: Externalized G-Buffer texture modules (`albedo`, `normal`, `depth`, `roughness`, `metallic`, `original`).
