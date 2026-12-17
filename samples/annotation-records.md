# Annotation Records — Sample Scene

## Scene Description

This record documents the annotation of a self-authored vector scene (`sample-scene.svg`) depicting four common objects arranged on a wooden desk. The scene is designed for demonstration purposes only and does not represent any client or production dataset.

**Scene Layout:**
- A blue coffee mug sits on the left side of the desk
- A closed green book is positioned in the center
- A red apple is placed on the right side
- A yellow pencil lies diagonally above the book

All objects are clearly separated with no occlusion between them, making this a straightforward annotation exercise.

---

## Annotation Table

| # | Label | Attributes | Bounding Box (x_min, y_min, x_max, y_max) | Confidence | Rationale |
|---|-------|-----------|------------------------------------------|------------|-----------|
| 1 | coffee mug | color: blue; state: upright; contents_visible: true | 115, 245, 235, 340 | 0.97 | Blue ceramic mug with visible handle and coffee contents. Box tightly encloses rim, body, and handle. |
| 2 | book | color: green; state: closed; orientation: horizontal; cover_lines_visible: true | 310, 240, 490, 340 | 0.96 | Closed green hardcover book with visible spine and title lines. Box covers full book including spine and page edges. |
| 3 | apple | color: red; state: whole; stem_visible: true; leaf_visible: true | 575, 250, 665, 350 | 0.98 | Red apple with stem and leaf clearly visible. Circular shape makes tight bounding straightforward. |
| 4 | pencil | color: yellow; state: sharpened; orientation: diagonal; eraser_visible: true | 330, 178, 490, 222 | 0.94 | Yellow pencil positioned diagonally above the book. Box encompasses the rotated pencil including eraser end. |

---

## Discussion

### Tight Bounding Boxes

Each bounding box was drawn to tightly enclose the visible extent of the object without excessive padding:

- **Mug:** The box includes the rim (top), body, and handle (right side). The bottom edge aligns with the base of the mug on the desk surface.
- **Book:** The box covers the full width of the book from spine edge to right cover edge, and the full height from top cover to bottom.
- **Apple:** The circular apple is enclosed by a square bounding box that touches the outermost points of the fruit body.
- **Pencil:** Due to the diagonal orientation, the bounding box is rectangular and covers the rotated extent of the pencil from eraser to tip.

### Object Separation

All four objects are clearly separated in the scene with no overlapping or occlusion. Each object occupies a distinct region of the image, which simplifies the annotation process and reduces the risk of boundary ambiguity.

### Uncertainty Assessment

- **High confidence (≥ 0.95):** Mug (0.97), Book (0.96), Apple (0.98) — these objects have clear boundaries and distinctive shapes.
- **Moderate confidence (0.94):** Pencil (0.94) — the diagonal orientation introduces slight ambiguity at the corners of the bounding box, as the box must be axis-aligned while the object is rotated.

No objects were partially occluded or truncated at image boundaries, so no occlusion-related uncertainty applies to this scene.

---

*This is a self-authored demonstration. All annotations are for the bundled vector image only.*
