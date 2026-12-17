# English Annotation Guidelines

## Purpose

These guidelines define the English-language annotation workflow used in this portfolio. They are designed for object detection tasks on images containing everyday objects. All annotations produced under this workflow are self-authored demonstrations and do not represent client or production work.

---

## 1. Ontology Design

### 1.1 Category Selection

Before annotating, define a clear ontology — the set of allowed object categories. For this portfolio's sample scene, the ontology includes:

| Category | Allowed Labels |
|----------|---------------|
| drinkware | coffee mug, cup, glass, tumbler |
| stationery | book, notebook, pencil, pen, eraser |
| fruit | apple, orange, banana, pear |

### 1.2 Naming Conventions

- All labels must be written in **English** using lowercase.
- Use the most specific commonly understood term (e.g., "coffee mug" rather than just "mug").
- Avoid brand names, proper nouns, or ambiguous abbreviations.
- Each label maps to exactly one category in the ontology.

---

## 2. Object Inclusion and Exclusion

### 2.1 Include

- Any object that matches a category in the defined ontology.
- Objects that are at least 50% visible within the image frame.
- All instances of qualifying objects, even if repeated.

### 2.2 Exclude

- Objects that do not belong to any ontology category.
- Background elements (walls, floors, sky) unless specifically required.
- Text, logos, or watermarks unless the task specifies text annotation.
- Severely occluded objects (less than 30% visible) — flag for review instead.

---

## 3. Bounding Box Rules

### 3.1 Tight Box Principle

- Each bounding box must **tightly enclose** the visible extent of the object.
- Do not add excessive padding beyond the object boundary.
- A tolerance of 1–3 pixels is acceptable for minor imprecision.

### 3.2 Box Format

- Coordinates use **xyxy pixel format**: `[x_min, y_min, x_max, y_max]`.
- All coordinates must be non-negative integers within the image dimensions.
- `x_min` and `y_min` refer to the top-left corner; `x_max` and `y_max` refer to the bottom-right corner.
- Boxes must not extend beyond image boundaries.

### 3.3 Axis-Aligned Boxes

- All bounding boxes are axis-aligned (no rotated rectangles).
- For objects at an angle (e.g., a diagonal pencil), the box encloses the full rotated extent.

---

## 4. Occlusion and Truncation

### 4.1 Partially Occluded Objects

- If an object is partially hidden by another object, draw the box around the **full estimated extent** of the object if the hidden portion can be reasonably inferred.
- If the hidden portion cannot be inferred, annotate only the visible portion and note the occlusion.

### 4.2 Truncated Objects

- For objects cut off by the image boundary, draw the box to the image edge.
- Record a `truncated: true` attribute if applicable.
- Objects less than 30% visible should be flagged for reviewer decision.

---

## 5. Attribute Assignment

### 5.1 Standard Attributes

Each object should be annotated with relevant descriptive attributes, such as:

- `color` — primary visible color
- `state` — condition or status (e.g., open, closed, upright)
- `orientation` — direction (e.g., horizontal, vertical, diagonal)

### 5.2 Custom Attributes

Additional attributes may be defined per ontology. All custom attributes must be:

- Boolean, string, or numeric
- Consistently applied across all instances of the same category
- Defined in the project documentation

---

## 6. Uncertainty Recording

### 6.1 Confidence Scores

- Assign a confidence score between 0.0 and 1.0 to each annotation.
- Use the following ranges:
  - **0.95–1.0**: Object is clearly visible and unambiguous
  - **0.80–0.94**: Object is visible but slightly ambiguous (e.g., angle, partial occlusion)
  - **0.60–0.79**: Object is uncertain; flag for review
  - **Below 0.60**: Do not annotate; flag for reviewer decision

### 6.2 Uncertainty Notes

- Add a text note when confidence is below 0.95.
- Describe the source of uncertainty (e.g., "pencil is diagonal; box corners may not align perfectly").

---

## 7. Consistency Requirements

- Use the same label for the same object type throughout.
- Apply attributes uniformly — if one mug has `color: blue`, all mugs must have a `color` attribute.
- Maintain consistent coordinate precision (integer pixels only).
- Follow the same annotation order (left-to-right, top-to-bottom) when possible.

---

## 8. Privacy and Safety

- Do not annotate images containing personal or sensitive information.
- Do not include medical, biometric, or identifying data.
- All images used in this portfolio are self-created vector graphics.
- No real-world photographs of people or private spaces are included.

---

## 9. JSON Schema Validation

### 9.1 Required Fields

Each annotation file must include:

- `image_id` — unique string identifier
- `image_path` — relative path to the source image
- `image_width` and `image_height` — pixel dimensions
- `annotation_type` — e.g., `object_detection`
- `coordinate_format` — e.g., `xyxy_pixels`
- `objects` — array of object annotations

### 9.2 Object Fields

Each object in the `objects` array must include:

- `id` — sequential integer
- `label` — string label from ontology
- `category` — string category from ontology
- `bbox` — array of four integers `[x_min, y_min, x_max, y_max]`
- `attributes` — object of key-value attribute pairs
- `confidence` — float between 0.0 and 1.0

### 9.3 Validation Steps

1. Confirm all required fields are present.
2. Verify `bbox` values are within image dimensions.
3. Ensure `x_min` ≤ `x_max` and `y_min` ≤ `y_max`.
4. Check that all labels and categories match the ontology.
5. Confirm JSON parses without errors.

---

*These guidelines are part of a self-authored demonstration portfolio by Lazischemes.*
