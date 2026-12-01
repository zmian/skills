# Chart and dashboard cleanup

Apply when the requested UI contains charts or KPIs. Preserve the metric definitions, values, units, time range, aggregation, series identity, and the ability to compare them. Do not change chart type or data semantics as part of visual cleanup unless the user requests it.

## Give each element a job

- Name the measure, not the chart technology. A nearby heading can supply the title; avoid repeating it inside the plot. Use a factual takeaway as a title only for fixed data when that takeaway is verified. Live charts need titles that remain true as values change.
- Remove captions that only describe the obvious. Keep instructions needed for an unfamiliar interaction, units, definitions, caveats, uncertainty, and accessibility explanations.
- Remove competing frames, heavy axis borders, dense minor ticks, decorative backgrounds, glows, 3D effects, and mark shadows. Keep restrained gridlines or a baseline where they help comparison. Do not remove a meaningful zero line, threshold, reference band, or uncertainty interval as decoration.
- Avoid repeating every value as a mark label, axis tick, tooltip, and explanatory sentence. Keep the combination that supports the task: shape for trends, accessible exact values where needed, and labels for important points. Redundancy that supports accessibility or comprehension is useful.
- Prefer direct series labels when they fit without collisions. Keep legends when they support filtering, many series, crowded marks, or a chart type that cannot be labeled clearly. Preserve accessible series names and existing semantic colors.

## KPIs and hierarchy

A KPI usually needs its name, value with units, and one useful comparison with a period. Remove stacked captions or repeated percentages that restate the same fact. Retain context that distinguishes a count from a rate or a current value from a target.

Do not make every statistic equally prominent. If the screen's primary measure is clear and layout changes are in scope, emphasize it and reduce secondary measures. Otherwise report the hierarchy issue without restructuring the dashboard.

## Interaction and review

Remove decorative count-ups and charts redrawing from zero on every mount. A transition from an old value to new data may remain when it helps explain the update. Respect reduced motion.

Check long labels, small screens, dense data, missing values, zero values, negative values, empty states, and the supported themes where those cases are relevant. Verify tooltip, legend, filtering, keyboard, and accessible data access after edits. Do not present missing data as zero or remove a legend that controls series visibility.

Adapted from Felipe Basurto's MIT-licensed [Unslop UI](https://github.com/felipebasurto/unslop-ui), especially U12–U16, U23, and U20. This version adds explicit protections for chart semantics, uncertainty, and accessible interpretation. The license is retained in [../NOTICE.md](../NOTICE.md).
