# SVG Inverse Compensation Animation Generator

## Concept

When an SVG element scales up or down via `<animateTransform type="scale">`, all child elements scale proportionally — text stretches, stroke widths balloon, and carefully positioned internal structures distort. This is the fundamental tension in SVG animation: you want the parent to grow, but the children to stay visually unchanged.

The standard workaround is to apply an opposing scale to every child element. If the parent scales to 200%, each child must scale to 50% (`100 / 200 * 100`). This is **inverse compensation**: for any target scale factor `S`, every internal element receives a counter-scale of `100 / S`. The parent grows; the children shrink at exactly the same rate. Net visual result: the internal structures appear fixed in size regardless of the outer animation.

Manually computing these counter-scale values is tedious for any non-trivial animation. A single smooth transition from 100% to 1462.5% already requires hundreds of intermediate `values` entries. Multi-segment animations — where the scale first expands, then contracts, then expands again — multiply this complexity.

This tool computes the complete `values` and `keyTimes` arrays for inverse compensation across up to 5 animation segments. You define the target scale percentages; it generates the ready-to-paste `<animateTransform>` code.

### Under the hood

For a single segment from `P₁%` to `P₂%`, the counter-scale at animation progress `t` is:

```
scale(t) = 100 / (P₁ + (P₂ − P₁) × keyTime(t))
```

For multi-segment sequences (`100% → P₁% → P₂% → …`), each segment is computed independently and stitched at boundaries. The global `keyTimes` are distributed evenly across all segments, ensuring seamless transitions with no duplicate frames at segment junctions.

## Customization

| Parameter | Description |
|---|---|
| **Target scale sequence** | Up to 5 target percentages. Start is always 100%. Example: `100% → 1462.5% → 500%` |
| **Steps per segment** | Sampling resolution per segment. Higher values produce smoother curves |
| **Duration** | Total animation time (e.g. `5s`, `1.2s`) |
| **Begin** | Trigger: click, auto-start, hover, or indefinite loop |
| **Restart** | Whether the animation replays on re-trigger |
| **Fill** | Freeze at final state or remove after completion |
| **Precision** | Decimal places for computed values (0–20) |
| **Sampling curve** | Linear (uniform spacing) or front-dense (values cluster at segment start, controlled by exponent) |
| **Density exponent** | When front-dense, controls how aggressively values concentrate at the beginning of each segment |

The generated code is a single `<animateTransform>` element with `attributeName="transform" type="scale"`. Paste it directly into any SVG `<g>`, `<rect>`, `<path>`, or any animatable element. The `calcMode` is locked to `linear` since the counter-scale curve itself encodes all easing.

---

[Use the tool →](https://jzcreative.github.io/svg-inverse-compensation/)

反比补偿动画计算器由 JZ Creative Studio 提供 · powered by Marshall JI