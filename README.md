# Count-state geometry

Download [index.html](index.html) and open it locally in a browser with JavaScript enabled. The viewer works offline. It needs no installation or external data.

The six panels show Qwen3-8B at 10k context tokens across layers L1–L36. Each prompt contains ten records. Color encodes the running index *k*. The first row reproduces the two conditions in Fig. 1C. Use **Compare** to put any one Thinking condition beside Non-thinking.

| Condition | Display layer | Held-out NCC | States across both splits |
| --- | ---: | ---: | ---: |
| Non-thinking | L13 | 46% | 300 |
| Thinking · quoted lines | L15 | 97% | 300 |
| Thinking · all formats | L25 | 72% | 299 |
| Thinking · unnumbered | L19 | 75% | 300 |
| Thinking · numbered list | L31 | 98% | 300 |
| Thinking · comma chain | L12 | 90% | 300 |

## Reading the panels

**All formats** pools 30 natural trajectories without a format filter. One trajectory contains nine observed records and contributes nine points. **Unnumbered** pools first passes without item numbers. Scores can still contain digits and later recaps can use numbers.

Three panels show specific formats.

- **Quoted lines** have one quoted record per line in prompt order, with an optional leading dash. The selected state is at the line ending. The last item has a different newline boundary.
- **Numbered list** uses `k. CITY - SCORE`. The state is taken at the last score digit. This group was selected for complete, correct numbered traces. It is the original paired comparison with Non-thinking, which uses prompt evidence span ends.
- **Comma chain** includes clauses such as `CITY with SCORE, …`. The ten evaluation traces have two introductory records and a continuous chain for records 3–10. The original 20 discovery traces allow more variation. The boundary rule was refined after inspecting an earlier visualization, so this comparison is exploratory.

The conditions can overlap. Only Non-thinking and the numbered list form a paired comparison. Each condition uses 20 discovery and 10 evaluation trajectories. The display layers maximize discovery out-of-fold nearest-centroid classification (NCC) balanced accuracy, grouping folds by trajectory. The viewer documents selection details and the earlier split for the paired conditions.

## Using the viewer

- Drag to rotate, scroll or use +/− to zoom, or focus a plot and press the arrow keys. Hover to inspect coordinates.
- Change a layer with the slider, dropdown, or NCC curve. **Same layer** initially uses the Non-thinking layer. **Restore defaults** returns all six panels to their independently selected layers and cameras.
- PCA is fitted separately for each condition and layer. The display uses three components. NCC uses 16 components with a 10% chance level. Changing the displayed split changes the points and their means. The saved scores stay fixed.
- PNG and coordinate CSV exports include visible panels only. JSON includes every condition and layer. The paired panels use shared anonymous sample IDs. Natural panels use the original generation seed as their ID.
- [layer_metrics.csv](layer_metrics.csv) has 216 condition–layer records. The `condition` column matches the JSON keys. The original `mode` value `native_thinking` is retained for the numbered list. Blank cells indicate unavailable metrics. The viewer uses one-based layer numbers and JSON uses zero-based keys.
