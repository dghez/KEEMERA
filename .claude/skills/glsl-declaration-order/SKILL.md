---
name: glsl-declaration-order
description: Order GLSL uniforms, attributes and varyings by type (bool, float, vec2, vec3, vec4, sampler2D). Use whenever writing or editing a GLSL shader (vertex, fragment, ShaderMaterial, onBeforeCompile, post-processing pass) or the JS uniforms object that feeds it. In keemera this covers src/shards, src/shaders snippets and examples/basic.
---

# GLSL declaration order

Every shader declares its `attribute`/`in`, `uniform` and `varying`/`out` variables ordered by type:

1. `bool`
2. `float`
3. `vec2`
4. `vec3`
5. `vec4`
6. `sampler2D`

## Rules

- Sort within each qualifier block. Blocks stay separate: attributes, then uniforms, then varyings.
- Types not in the list slot in by size: `int` right after `bool`, `ivec*` with their `vec*` peers, `mat3`/`mat4` after `vec4`, other samplers (`samplerCube`, `sampler3D`, `sampler2DArray`) after `sampler2D`.
- Arrays sort by element type (`uniform float uWeights[4]` sits with floats).
- Within one type, keep the existing or most logical order (e.g. `uTime` before `uProgress`). Don't reshuffle names alphabetically.
- Keep the JS `uniforms` object in the same order as the GLSL declarations.
- Varyings use the same order in the vertex and the fragment shader.
- When editing a shader that's out of order, fix the order of the blocks you touch.

## Example

```glsl
attribute float aRandom;
attribute vec3 aOffset;

uniform bool uDebug;
uniform float uTime;
uniform float uProgress;
uniform vec2 uResolution;
uniform vec3 uColor;
uniform vec4 uRect;
uniform sampler2D uTexture;

varying float vAlpha;
varying vec2 vUv;
varying vec3 vNormal;
```

```js
uniforms: {
    uDebug: { value: false },
    uTime: { value: 0 },
    uProgress: { value: 0 },
    uResolution: { value: new Vector2() },
    uColor: { value: new Color() },
    uRect: { value: new Vector4() },
    uTexture: { value: null },
}
```

## Keemera notes

- Applies to every `/* glsl */` string in `src/shards`, `src/shaders` and `examples/basic`.
- Uniforms shared from `store.uniforms` (spread or assigned into a material) follow the same type order as local ones: they're declared in the GLSL like any other uniform, so place them by type, not grouped by source.
