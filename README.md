/* VIBRANT HORROR ADD-ON v1.21.130 */
// 1. SATURN & EYES DEFINITION
#define PLANET_SCALE 0.15
#define EYE_GLOW_COLOR float3(1.0, 0.0, 0.0)

// 2. DAY/NIGHT VIBRANCY
float3 getVibrantSky(float time, float2 uv) {
    if(time < 0.25) return lerp(float3(1.0, 0.5, 0.0), float3(1.0, 0.8, 0.1), uv.y); // Orange-Yellow
    if(time < 0.5) return float3(0.4, 0.8, 1.0); // Noon Blue
    return lerp(float3(0.2, 0.0, 0.4), float3(0.0, 0.1, 0.3), uv.y); // Purple Night
}

// 3. HORROR WINTER FOG (The "Winter" look)
float3 applyWinterFog(float3 color, float dist) {
    float fog = saturate(dist / 15.0);
    return lerp(color, float3(0.8, 0.8, 0.9), fog);
}

// 4. BROKEN SKY (End Dimension)
void checkEndSky(float health, float2 uv) {
    if(health < 0.5 && noise(uv) > health) discard;
}
