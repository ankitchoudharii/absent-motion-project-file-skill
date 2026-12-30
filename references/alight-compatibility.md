# Alight Motion XML Compatibility & Differences

Absent Motion can import Alight Motion `.xml` files directly, but native Absent Motion `.xml` differs in several key ways:

1. **Effect IDs**:
   - Absent Motion uses `absent.<key>` (e.g. `absent.gaussianblur`, `absent.tiles`, `absent.oscillate`).
   - Alight Motion uses `com.alightcreative.effects.*` (e.g. `com.alightcreative.effects.gaussianblur`, `com.alightcreative.effects.textspacing`).
2. **Root Attributes**:
   - Native Absent Motion sets `am="app.absentmotion"`, `amver="1002592"`, `ffver="106"`.
   - Imported Alight projects carry `alightImport="true"` and `alightPivots="true"` to preserve Alight-specific pivot/frame-edge/blend semantics.
3. **Blend Mode Aliases**:
   - `difference` → `diff`
   - `add` → `linear-dodge`
   - `luminosity` → `luminance`
4. **Rotation & Skew**:
   - `<rotation>` in XML is **negated degrees** (`-90` = `90°` CW in UI).
   - `<skew>` in XML is **radians**.
5. **Opacity & Blend Source**:
   - Alight Motion `multiply`, `subtract`, `screen`, `lighten`, `darken` have different alpha-blending curves; Absent Motion adjusts opacity on import when `alightImport="true"`. For native Absent Motion projects, use standard linear `0.0..1.0` opacity.
