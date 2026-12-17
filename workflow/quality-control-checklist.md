# Quality Control Checklist

## Purpose

This checklist provides a systematic quality assurance process for image annotation work. It is designed to be used after annotations are completed and before submission or review. All checks apply to every annotation file in this portfolio.

> **Note:** This is a self-authored demonstration workflow. All images are self-created vector graphics.

---

## Pre-Submission Checklist

Complete each item before marking an annotation file as ready.

### 1. Image Identity

- [ ] Confirm the `image_id` is unique and matches the expected naming convention.
- [ ] Confirm the `image_path` correctly points to the source image file.
- [ ] Verify the image dimensions (`image_width`, `image_height`) match the actual image.
- [ ] Confirm the source image file exists and is accessible.

### 2. Object Coverage

- [ ] Verify that all qualifying objects in the image have been annotated.
- [ ] Check that no qualifying objects have been missed.
- [ ] Confirm that excluded objects (per guidelines) are genuinely outside the ontology.
- [ ] Verify that repeated instances of the same object type are all annotated.

### 3. Label Correctness

- [ ] Confirm every label matches the defined ontology.
- [ ] Verify labels use English and follow naming conventions (lowercase, no brand names).
- [ ] Check that each label maps to the correct category.
- [ ] Ensure consistent labeling across similar objects (same object type = same label).

### 4. Box Tightness

- [ ] Verify each bounding box tightly encloses the visible object extent.
- [ ] Check that boxes do not include excessive empty space (padding > 3 pixels).
- [ ] Confirm boxes do not cut into the object (no missing visible parts).
- [ ] For axis-aligned boxes on rotated objects, verify the box covers the full rotated extent.

### 5. Coordinate Validity

- [ ] Confirm all coordinates are non-negative integers.
- [ ] Verify `x_min` ≤ `x_max` for every bounding box.
- [ ] Verify `y_min` ≤ `y_max` for every bounding box.
- [ ] Confirm all coordinate values are within image dimensions (`0 ≤ x ≤ width`, `0 ≤ y ≤ height`).
- [ ] Check that `coordinate_format` is correctly specified (e.g., `xyxy_pixels`).

### 6. Attribute Consistency

- [ ] Verify all required attributes are present for each object category.
- [ ] Check that attribute values use consistent formats (e.g., all colors are strings, all booleans are `true`/`false`).
- [ ] Confirm attributes are accurate and match the visible object properties.
- [ ] Ensure no attributes are missing that should be present per the ontology.

### 7. Duplicate and Missed Objects

- [ ] Scan the image again to confirm no objects were annotated twice.
- [ ] Check for any objects that may have been overlooked during the first pass.
- [ ] Verify that each object has a unique `id` in the objects array.
- [ ] Confirm the object count matches the expected number for this scene.

### 8. Uncertainty Notes

- [ ] Review all objects with confidence below 0.95.
- [ ] Confirm that uncertainty notes are included where confidence is low.
- [ ] Verify that confidence scores are reasonable given the annotation context.
- [ ] Check that flagged objects (confidence below 0.80) have been reviewed.

### 9. JSON Parse

- [ ] Validate that the JSON file parses without errors.
- [ ] Confirm all required top-level fields are present: `image_id`, `image_path`, `image_width`, `image_height`, `annotation_type`, `coordinate_format`, `objects`.
- [ ] Verify each object in the `objects` array has all required fields: `id`, `label`, `category`, `bbox`, `attributes`, `confidence`.
- [ ] Check that `bbox` arrays contain exactly four integer values.

### 10. Reviewer Decision

- [ ] Final visual inspection: compare annotated output against source image.
- [ ] Confirm all bounding boxes are visible and correctly positioned.
- [ ] Verify numbered tags (if present) match the annotation IDs.
- [ ] Document any remaining concerns or notes for the reviewer.

---

## Quality Rubric (1–5 Scale)

Use this rubric to score each annotation file on a scale of 1 to 5.

| Score | Level | Description |
|-------|-------|-------------|
| 5 | Excellent | All checks pass. Annotations are precise, complete, and consistent. No issues found. |
| 4 | Good | Minor issues only (e.g., slight box padding, missing optional attribute). Does not affect usability. |
| 3 | Acceptable | Some issues found (e.g., inconsistent labels, one missed object). Requires revision but is salvageable. |
| 2 | Needs Work | Significant issues (e.g., wrong coordinates, multiple missed objects, invalid JSON). Major revision needed. |
| 1 | Unacceptable | Critical failures (e.g., completely wrong annotations, corrupt file, missing required fields). Must be redone. |

---

## Pass / Revise / Reject Guidance

### Pass (Score 4–5)

- The annotation file meets quality standards and can be submitted.
- Any minor issues (score 4) should be noted but do not block submission.
- File is ready for use in the portfolio.

### Revise (Score 3)

- The annotation file has issues that can be corrected with targeted revisions.
- List all identified issues clearly.
- After revision, re-run this checklist to confirm fixes.
- Do not submit until score reaches 4 or higher.

### Reject (Score 1–2)

- The annotation file has critical failures that cannot be fixed with minor edits.
- The file must be re-annotated from scratch or returned to the annotator.
- Document the reasons for rejection so the process can be improved.
- After redo, the file must pass all checks at score 4 or above.

---

## Revision Log Template

When revising a file, use this format to track changes:

| Date | Issue Found | Fix Applied | Reviewer Score |
|------|------------|-------------|---------------|
| YYYY-MM-DD | [Describe issue] | [Describe fix] | [1–5] |

---

*This checklist is part of a self-authored demonstration portfolio by Lazischemes.*
