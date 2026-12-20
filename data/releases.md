---
type: hub
description: One page per version, aggregating the features and fixes it shipped.
stage: living
generated:
  by: human:author
  at: 2026-08-01T00:00:00Z
---

# 🚀 Releases

*One page per shipped version in `releases/<version>.md`, newest first, each
aggregating its features and fixes as inclusion links. `releases/unreleased.md`
accumulates work as it ships; cutting a release renames it to the version number
and starts a fresh accumulator (the ship skill does this). The chart
counts the links under each page's `## Added`, `## Changed` and `## Fixed`,
placing the versions side by side in release order.*

``` chart
title: Items per release
height: 200
data: {query: {filter: {type: release, stage: released}, project: {version: 1, date: 1, body: $content}}}
transform:
  - calculate: "indexof(datum.body, '\\n## Added')"
    as: a
  - calculate: "datum.a < 0 ? '' : slice(datum.body, datum.a + 9)"
    as: aRest
  - calculate: "indexof(datum.aRest, '\\n## ') < 0 ? datum.aRest : slice(datum.aRest, 0, indexof(datum.aRest, '\\n## '))"
    as: aSection
  - calculate: "indexof(datum.body, '\\n## Changed')"
    as: c
  - calculate: "datum.c < 0 ? '' : slice(datum.body, datum.c + 11)"
    as: cRest
  - calculate: "indexof(datum.cRest, '\\n## ') < 0 ? datum.cRest : slice(datum.cRest, 0, indexof(datum.cRest, '\\n## '))"
    as: cSection
  - calculate: "indexof(datum.body, '\\n## Fixed')"
    as: f
  - calculate: "datum.f < 0 ? '' : slice(datum.body, datum.f + 9)"
    as: fRest
  - calculate: "indexof(datum.fRest, '\\n## ') < 0 ? datum.fRest : slice(datum.fRest, 0, indexof(datum.fRest, '\\n## '))"
    as: fSection
  - calculate: "length(split(datum.aSection, '\\n[')) - 1"
    as: Added
  - calculate: "length(split(datum.cSection, '\\n[')) - 1"
    as: Changed
  - calculate: "length(split(datum.fSection, '\\n[')) - 1"
    as: Fixed
  - fold: [Added, Changed, Fixed]
    as: [kind, items]
encoding:
  x: {field: version, type: ordinal, sort: {field: date, op: min}, title: null, axis: {labelAngle: 0}}
layer:
  - mark: {type: bar, cornerRadiusEnd: 2, tooltip: true}
    encoding:
      y: {field: items, type: quantitative, stack: zero, title: Items, axis: {tickMinStep: 1}}
      color: {field: kind, type: nominal, title: null, scale: {domain: [Added, Changed, Fixed], range: ["#0090ff", "#f76b15", "#30a46c"]}, legend: {orient: top}}
      tooltip:
        - {field: version, title: Version}
        - {field: date, type: temporal, title: Released, format: "%b %-d, %Y"}
        - {field: kind, title: Kind}
        - {field: items, title: Items}
  - transform:
      - aggregate: [{op: sum, field: items, as: total}]
        groupby: [date, version]
    mark: {type: text, dy: -8, fontSize: 11}
    encoding:
      y: {field: total, type: quantitative}
      text: {field: total}
```

[Unreleased](releases/unreleased.md)

[0.4.0](releases/example-0.4.0.md)

[0.3.1](releases/example-0.3.1.md)

[0.3.0](releases/example-0.3.0.md)

[0.2.0](releases/example-0.2.0.md)

[0.1.0](releases/example-0.1.0.md)
