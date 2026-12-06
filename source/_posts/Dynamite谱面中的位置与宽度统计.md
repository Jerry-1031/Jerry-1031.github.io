---
title: Dynamite谱面中的位置与宽度统计
date: 2026-12-7
updated: 2026-12-7
categories:
  - 文章
tags:
  - 音游
  - 数据分析
mathjax: true
---

使用截止至 2026-07-17 的 Dynamite · Reboot 服务器谱面进行统计，统计所有可解析谱面。统计视觉宽度，即正面 `wid` 不变，侧面 `wid` 除以 $2$；Hold/Sub 对统计一次。

共计 $4,977$ 个 XML 谱面，$6,330,141$ 个物件。

<!-- more-->

![geometry_histograms](images/posts/Dynamite谱面中的位置与宽度统计/geometry_histograms.png)

- Center position (6,330,141):
  - 2.50 (5.00%), 3.00 (3.36%), 4.00 (3.18%), 3.50 (2.75%), 1.50 (2.64%), 1.00 (2.63%), 2.00 (2.60%), 3.10 (2.49%)
- Visual width (6,330,141):
  - 1.00 (57.15%), 0.90 (3.69%), 0.75 (3.53%), 0.50 (3.43%), 0.80 (3.16%), 1.20 (2.97%), 1.50 (2.67%), 0.95 (2.07%)
- Front visual width (4,817,814):
  - 1.00 (65.89%), 1.20 (3.49%), 0.80 (2.95%), 0.90 (2.87%), 1.50 (2.51%), 1.10 (2.27%), 0.95 (1.72%), 1.25 (1.50%)
- Left visual width (810,954):
  - 1.00 (25.17%), 0.50 (13.72%), 0.75 (12.67%), 0.90 (5.89%), 0.65 (4.43%), 0.80 (4.21%), 0.60 (2.96%), 0.85 (2.89%)
- Right visual width (701,373):
  - 1.00 (34.08%), 0.75 (9.92%), 0.50 (8.01%), 0.90 (6.82%), 0.95 (3.76%), 1.50 (3.65%), 0.80 (3.45%), 1.25 (3.11%)
```

三面中，视觉宽度 $1.00$ 占比均最高，共占所有物件的 $57.15\%$。


```python
from collections import Counter
import math
from pathlib import Path
import re
import xml.etree.ElementTree as ET

import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt
from matplotlib.ticker import FuncFormatter

ROOT = Path("F:/dym")
OUTPUT = Path(__file__).with_name("geometry_histograms.png")
FACE_COLORS = {"Front": "#24558a", "Left": "#be693d", "Right": "#328779"}
PLAYABLE = {"NORMAL", "CHAIN", "HOLD"}
SCHEMAS = {
    "CMap": (("m_notes", "m_notesLeft", "m_notesRight"), "m_notes/CMapNoteAsset"),
    "DynamixMap": (("Center", "Left", "Right"), "Note"),
}


def read_xml(path):
    data = path.read_bytes()
    try:
        return ET.fromstring(data)
    except ET.ParseError:
        # Some exports contain UTF-8 bytes with a UTF-16 declaration.
        fixed, changes = re.subn(
            rb"""^(<\?xml[^>]*encoding\s*=\s*['"])utf-16(?:le|be)?(['"])""",
            rb"\g<1>utf-8\2",
            data.removeprefix(b"\xef\xbb\xbf"),
            count=1,
            flags=re.I,
        )
        if not changes:
            raise
        return ET.fromstring(fixed)


def collect():
    centers = Counter()
    widths = {face: Counter() for face in FACE_COLORS}
    files = skipped_files = invalid_notes = 0
    for path in ROOT.rglob("*.xml"):
        files += 1
        try:
            chart = read_xml(path)
            lanes, note_path = SCHEMAS[chart.tag]
        except (OSError, ET.ParseError, LookupError, ValueError):
            skipped_files += 1
            continue
        for face, lane in zip(widths, lanes):
            side_scale = 1 if face == "Front" else 2
            for note in chart.iterfind(f"{lane}/{note_path}"):
                if chart.tag == "CMap":
                    kind, left, width = (
                        note.findtext(key)
                        for key in ("m_type", "m_position", "m_width")
                    )
                else:
                    kind, left, width = (
                        note.get(key) for key in ("Type", "Position", "Size")
                    )
                if kind not in PLAYABLE:
                    continue
                try:
                    native_width = float(width)
                    center = float(left) + native_width / 2
                    center_bin = math.floor(center * 10 + 0.5 + 1e-9)
                    width_bin = math.floor(native_width / side_scale * 20 + 0.5 + 1e-9)
                except (TypeError, ValueError, OverflowError):
                    invalid_notes += 1
                    continue
                centers[center_bin] += 1
                widths[face][width_bin] += 1
    print(
        f"XML scanned: {files:,}; skipped: {skipped_files:,}; invalid note geometries: {invalid_notes:,}"
    )
    return centers, widths


def plot_series(ax, counts, scale, bounds, color, face=None):
    total = counts.total()
    if not total:
        return
    x, y = [], []
    for key in sorted(counts):
        value = key / scale
        if bounds[0] <= value <= bounds[1]:
            x.append(value)
            y.append(counts[key] / total)
    if face is None:
        ax.bar(x, y, width=0.88 / scale, color=color, zorder=2)
    else:
        ax.plot(x, y, color=color, marker=".", markersize=3, label=face)
    ax.set_xlim(bounds[0] - 0.5 / scale, bounds[1] + 0.5 / scale)


centers, widths = collect()
if not centers:
    raise SystemExit(f"No playable note geometry found in {ROOT}")
all_widths = sum(widths.values(), Counter())
print(f"Playable events: {centers.total():,}")
for label, counts, scale in (
    ("Center position", centers, 10),
    ("Visual width", all_widths, 20),
    *((f"{face} visual width", counts, 20) for face, counts in widths.items()),
):
    total = counts.total()
    peaks = ", ".join(
        f"{key / scale:.2f} ({count / total:.2%})"
        for key, count in counts.most_common(8)
    )
    print(f"{label} ({total:,}): {peaks}")
plt.rcParams.update({"axes.spines.top": False, "axes.spines.right": False})
fig, ((position, overview), (detail, by_face)) = plt.subplots(
    2,
    2,
    figsize=(13.3, 7.6),
    layout="constrained",
)

position.axvspan(0, 5, color="#dbe9f8", alpha=0.7, label="0.0–5.0")
position.axvspan(0.5, 4.5, color="#c6e8dc", alpha=0.85, label="0.5–4.5")
position.legend(frameon=False)

plot_series(position, centers, 10, (-1, 6), FACE_COLORS["Front"])
plot_series(overview, all_widths, 20, (0.05, 10), FACE_COLORS["Front"])
plot_series(detail, all_widths, 20, (0.2, 2.2), FACE_COLORS["Front"])
for face, counts in widths.items():
    plot_series(by_face, counts, 20, (0.2, 2.2), FACE_COLORS[face], face)
by_face.legend(frameon=False)

for ax, title in (
    (position, "Center position"),
    (overview, "Visual width"),
    (detail, "Common visual widths"),
    (by_face, "Common visual widths by side"),
):
    ax.set(title=title)
    if ax != position:
        ax.set_yscale("log")
    ax.yaxis.set_major_formatter(FuncFormatter(lambda value, _: f"{100 * value:g}%"))
    ax.grid(axis="y", alpha=0.2)
fig.savefig(OUTPUT)
plt.close(fig)
```
