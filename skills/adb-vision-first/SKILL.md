---
name: adb-vision-first
description: Implement and refactor Android automation code into a vision-first pipeline where screenshot understanding happens before language-model planning. Use when tasks mention UI element detection, bounding boxes, OCR/layout parsing, coordinate extraction, or passing structured visual context into an LLM to produce tap/swipe/input actions.
---

# ADB Vision-First Pipeline

Implement automation in this fixed order:

1. Capture screenshot from device.
2. Run vision model to detect UI elements and coordinates.
3. Normalize detection results into a stable schema.
4. Send only normalized visual context + user goal to LLM.
5. Execute resulting action plan with guardrails.

## Integration Workflow

### 1) Define data contracts first

Use a typed contract for model handoff. Include at least:
- Element id
- Label/text
- Bounding box `(x1, y1, x2, y2)`
- Confidence (optional)
- Extra attributes (optional)

Use `references/contracts.md` as the canonical payload examples.

### 2) Keep vision model and LLM model decoupled

Expose two callables/interfaces:
- `vision_model(screenshot) -> VisionAnalysis`
- `language_model(vision_analysis, task) -> LLMActionPlan`

Avoid coupling either side to ADB command execution.

### 3) Constrain LLM input

Send compact, structured input to the LLM:
- Screen width/height
- Top candidate elements
- Task goal

Do not send raw image bytes to the LLM when the requirement is “vision first, then language”.

### 4) Validate plan before execution

Before running actions:
- Verify target element ids exist.
- Verify coordinates are within screen bounds.
- Reject unknown action names.
- Apply retry policy at executor layer, not planner layer.

### 5) Add observability

For each cycle log:
- Task
- Number of detected elements
- Chosen element ids
- Final action plan

Keep raw model outputs optionally attached for debugging.

## Refactor Checklist

When converting an existing “LLM-directly-controls-screen” script:

- Extract screenshot capture into a single function.
- Insert a vision analysis stage immediately after screenshot.
- Replace prompt-time coordinate guessing with detected coordinates.
- Convert free-form LLM response into typed action plan.
- Keep execution layer unchanged except for plan validation.

## Common Failure Handling

- Empty detections: trigger one retry with fresh screenshot; otherwise return recoverable error.
- Low confidence detections: require alternative candidate or user-confirm step.
- Stale screen: re-capture screenshot before executing multi-step plans.

## Output Standard

Prefer plans that use element ids first, coordinates second:

- Preferred: `{action: "tap", target_element_id: "btn_checkout"}`
- Fallback: `{action: "tap", x: 925, y: 2120}`

This reduces fragility across resolution/layout changes.
