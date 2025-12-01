# Character Bounding Boxes in PDFium and pypdfium2

This document explains how character bounding boxes are created in PDFium, with emphasis on tight vs loose functionality and its implications for superscript and subscript detection.

## Table of Contents

1. [Overview](#overview)
2. [Tight vs Loose Bounding Boxes](#tight-vs-loose-bounding-boxes)
3. [How PDF Positions Text](#how-pdf-positions-text)
4. [Superscript and Subscript Detection](#superscript-and-subscript-detection)
5. [Implementation in pypdfium2](#implementation-in-pypdfium2)
6. [Detection Strategies](#detection-strategies)

---

## Overview

PDFium provides two types of character bounding boxes:

- **Tight Box**: The actual bounding box of the visible character pixels
- **Loose Box**: The complete font bounds including ascenders, descenders, and baseline space

These boxes serve different purposes and provide complementary information about character positioning.

---

## Tight vs Loose Bounding Boxes

### Tight Bounding Box (`loose=False`)

The tight bounding box represents the **actual rendered glyph bounds**.

**Characteristics:**
- Wraps tightly around the visible character pixels
- Varies based on the specific character shape
- Reflects the **actual vertical position** where the character is rendered
- Different for each character based on its visual form

**Example:**
```
Character 'i':  Small width, extends to cap height
Character 'g':  Extends below baseline (descender)
Character '-':  Small height, centered vertically
```

**API:** `FPDFText_GetCharBox(textpage, index, left, right, bottom, top)`

### Loose Bounding Box (`loose=True`)

The loose bounding box represents the **full font cell bounds**.

**Characteristics:**
- Height equals the **font size** (always)
- Width equals the character's advance width
- Covers the entire possible extent of any character in that font at that size
- Independent of the specific character's visual form
- Includes space for ascenders, descenders, and baseline

**Key Insight:**
> The height of the loose box will always be the same as the font size.

This means all characters in the same font at the same size will have **identical loose box heights**, regardless of their individual shapes.

**API:** `FPDFText_GetLooseCharBox(textpage, index, rect)`

### Visual Comparison

```
      Tight Box (varies by glyph)       Loose Box (constant height)

  d:  ┌─┐                               ┌─────────┐
      │d│ ← extends to ascender         │    d    │
      └┬┘                               │         │
      ─┴─ ← baseline                    └─────────┘

  p:      ┌─┐                           ┌─────────┐
      ──┬─│p│ ← baseline                │    p    │
        └─┘   ← extends to descender    │         │
                                        └─────────┘

  -:  ───                               ┌─────────┐
      ─────  ← baseline (centered)      │    -    │
                                        │         │
                                        └─────────┘
```

---

## How PDF Positions Text

### PDF Content Stream Operators

PDFs use text operators to position characters without necessarily changing font properties:

**Text Positioning Operators:**
- `Tm` (Set Text Matrix) - Sets the complete text matrix
- `Td` (Text Position) - Moves to next position with offset
- `TD` (Text Position with Leading) - Like Td but also sets leading
- `Ts` (Text Rise) - **Adjusts vertical position without changing font size**

### The Ts (Text Rise) Operator

The **Text Rise** operator is the key to understanding superscript/subscript:

```
Ts operator effects:
  Positive value → Moves text UP (superscript)
  Negative value → Moves text DOWN (subscript)
  Zero value     → Normal baseline position
```

**Crucially:** `Ts` changes vertical position but **NOT the font size**.

### Example PDF Content Stream

```postscript
BT                    % Begin text
  /F1 12 Tf          % Set font to F1 at size 12pt
  100 200 Td         % Position text at (100, 200)
  (H)Tj              % Draw "H" (normal)
  (e)Tj              % Draw "e" (normal)
  5 Ts               % Set text rise to +5 units
  (2)Tj              % Draw "2" (superscript - moved up 5 units)
  0 Ts               % Reset text rise
  (O)Tj              % Draw "O" (normal)
ET                    % End text
```

**Result:** "He²O" where the "2" appears as superscript.

### What This Means for Bounding Boxes

**Font Metadata (appears identical):**
- Character "e": Font=F1, Size=12pt
- Character "2": Font=F1, Size=12pt ← Same font, same size!

**Actual Rendering Position (different):**
- Character "e": Y-position = 200
- Character "2": Y-position = 205 ← Moved up by Ts operator

**Bounding Boxes:**
- Character "e": Tight box bottom=200, top=209
- Character "2": Tight box bottom=**205**, top=**214** ← Different position!

Both have the same loose box height (12pt), but different tight box Y-coordinates.

---

## Superscript and Subscript Detection

### No Automatic Tagging

**Important:** PDFium and pypdfium2 do **NOT** automatically tag or mark characters as superscript or subscript. This must be detected manually by analyzing bounding boxes.

### Why Loose Boxes Simplify Detection

Since the loose box height equals the font size, we can use this insight:

**Normal text on the same line:**
- All characters share the same loose box height
- Same font size = same loose height

**Superscript/subscript text:**
- Often uses a **smaller font size** (e.g., 8pt vs 12pt for normal text)
- Different loose box height reveals the size difference

**Alternative case (same font size):**
- Loose box height is the same as normal text
- But tight box vertical position differs
- Must compare tight vs loose alignment

### Detection Algorithm

```python
def detect_script_type(textpage, index):
    """
    Detect if a character is superscript, subscript, or normal.

    Returns: 'normal', 'superscript', or 'subscript'
    """
    tight = textpage.get_charbox(index, loose=False)
    loose = textpage.get_charbox(index, loose=True)

    tight_height = tight[3] - tight[1]  # top - bottom
    loose_height = loose[3] - loose[1]  # top - bottom

    # Calculate vertical position of tight box within loose box
    if loose_height > 0:
        # How far is the tight bottom from the loose bottom?
        relative_offset = (tight[1] - loose[1]) / loose_height

        # Thresholds (adjust based on your PDFs)
        if relative_offset > 0.3:  # Tight box sits high in loose box
            return 'superscript'
        elif relative_offset < -0.1:  # Tight box extends below loose box
            return 'subscript'

    return 'normal'
```

### Key Observation

From the conversation, a critical insight emerged:

> "Normal text get set to the same height (loose), and script is different"

**This means:**
1. Group characters by loose box height
2. The most common height is likely normal text
3. Characters with different loose heights are potentially super/subscript
4. Within a height group, analyze tight box positions for fine-grained detection

---

## Implementation in pypdfium2

### Current API

The `PdfTextPage` class provides the `get_charbox()` method:

```python
def get_charbox(self, index, loose=False):
    """
    Get the bounding box of a single character.

    Parameters:
        index (int):
            Index of the character to work with, in the page's character array.
        loose (bool):
            Get a more comprehensive box covering the entire font bounds,
            as opposed to the default tight box specific to the one character.
    Returns:
        Float values for left, bottom, right and top in PDF canvas units.
    """

    if loose:
        rect = pdfium_c.FS_RECTF()
        ok = pdfium_c.FPDFText_GetLooseCharBox(self, index, rect)
        l, b, r, t = rect.left, rect.bottom, rect.right, rect.top
    else:
        l, b, r, t = c_double(), c_double(), c_double(), c_double()
        ok = pdfium_c.FPDFText_GetCharBox(self, index, l, r, b, t)  # yes, lrbt!
        l, b, r, t = l.value, b.value, r.value, t.value

    if not ok:
        raise PdfiumError("Failed to get charbox.")

    return l, b, r, t
```

**File location:** `src/pypdfium2/_helpers/textpage.py:189-214`

### Underlying PDFium API

**Tight Box:**
```python
FPDFText_GetCharBox(textpage, index, left_ptr, right_ptr, bottom_ptr, top_ptr)
```
- Returns four separate double pointers
- Order: left, right, bottom, top (note: **lrbt** not lbrt!)

**Loose Box:**
```python
FPDFText_GetLooseCharBox(textpage, index, rect)
```
- Returns a single `FS_RECTF` structure
- Structure contains: left, bottom, right, top

**File location:** `autorelease/bindings.py:3094-3102`

### Additional Available APIs (Not Yet Wrapped)

These functions exist in the raw PDFium API but are not exposed in pypdfium2's Python helpers:

- `FPDFText_GetMatrix(textpage, index)` - Returns transformation matrix
- `FPDFText_GetCharOrigin(textpage, index)` - Returns character origin (x, y)
- `FPDFText_GetCharAngle(textpage, index)` - Returns character rotation angle

These could provide additional information for more sophisticated detection.

---

## Detection Strategies

### Strategy 1: Group by Loose Height

Best for PDFs where super/subscript uses different font sizes:

```python
def group_by_loose_height(textpage):
    """Group characters by their loose box height."""
    height_groups = {}

    for i in range(textpage.count_chars()):
        loose = textpage.get_charbox(i, loose=True)
        height = round(loose[3] - loose[1], 2)

        if height not in height_groups:
            height_groups[height] = []
        height_groups[height].append(i)

    return height_groups

# The most common height is likely normal text
# Smaller heights are likely super/subscript
```

### Strategy 2: Analyze Tight/Loose Relationship

Best for PDFs where super/subscript uses the same font size but different positioning:

```python
def analyze_vertical_alignment(textpage, index):
    """Analyze where the tight box sits within the loose box."""
    tight = textpage.get_charbox(index, loose=False)
    loose = textpage.get_charbox(index, loose=True)

    tight_bottom = tight[1]
    tight_top = tight[3]
    loose_bottom = loose[1]
    loose_top = loose[3]

    # Calculate how much of the tight box extends above/below loose box
    overhang_top = max(0, tight_top - loose_top)
    overhang_bottom = max(0, loose_bottom - tight_bottom)

    # Calculate vertical center offset
    tight_center = (tight_bottom + tight_top) / 2
    loose_center = (loose_bottom + loose_top) / 2
    vertical_offset = tight_center - loose_center

    return {
        'overhang_top': overhang_top,
        'overhang_bottom': overhang_bottom,
        'vertical_offset': vertical_offset
    }
```

### Strategy 3: Baseline Comparison

Compare characters to their neighbors:

```python
def detect_with_baseline_comparison(textpage, index):
    """Compare character position to neighbors."""
    if index == 0 or index >= textpage.count_chars() - 1:
        return 'normal'

    prev_tight = textpage.get_charbox(index - 1, loose=False)
    curr_tight = textpage.get_charbox(index, loose=False)
    next_tight = textpage.get_charbox(index + 1, loose=False)

    # Calculate baseline (bottom of tight box)
    prev_baseline = prev_tight[1]
    curr_baseline = curr_tight[1]
    next_baseline = next_tight[1]

    avg_neighbor_baseline = (prev_baseline + next_baseline) / 2
    baseline_diff = curr_baseline - avg_neighbor_baseline

    threshold = 2.0  # Adjust based on your PDFs

    if baseline_diff > threshold:
        return 'superscript'
    elif baseline_diff < -threshold:
        return 'subscript'
    else:
        return 'normal'
```

### Combined Strategy

For robust detection, combine multiple approaches:

```python
def robust_script_detection(textpage):
    """Combine multiple detection strategies."""
    results = []

    # First pass: group by loose height
    height_groups = group_by_loose_height(textpage)
    most_common_height = max(height_groups.keys(),
                             key=lambda h: len(height_groups[h]))

    # Second pass: analyze each character
    for i in range(textpage.count_chars()):
        loose = textpage.get_charbox(i, loose=True)
        height = round(loose[3] - loose[1], 2)

        # Check 1: Different font size?
        if abs(height - most_common_height) > 0.5:
            # Likely super/subscript due to smaller font
            alignment = analyze_vertical_alignment(textpage, i)
            if alignment['vertical_offset'] > 0:
                results.append('superscript')
            else:
                results.append('subscript')
        else:
            # Same font size, check baseline
            script_type = detect_with_baseline_comparison(textpage, i)
            results.append(script_type)

    return results
```

---

## Summary

**Key Takeaways:**

1. **Tight boxes** show where characters actually render; **loose boxes** show font bounds
2. **Loose box height = font size** (always)
3. **PDFs use text operators** (like `Ts`) to position super/subscript without changing font size
4. **No automatic detection** - you must analyze bounding boxes yourself
5. **Characters with same loose height** likely use the same font size
6. **Different tight positions** with same loose height indicate vertical offset (super/subscript)

**For Detection:**

- Group by loose height to find size differences
- Compare tight vs loose alignment to detect positioning offsets
- Compare to neighbor baselines for context-aware detection
- Combine strategies for robust results

**Not Automatically Tagged:**

Superscript and subscript are **not flagged** in the PDF structure or by PDFium. Detection requires manual analysis of character properties and bounding boxes.
