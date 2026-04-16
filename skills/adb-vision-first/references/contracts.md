# Vision-First Contracts

## VisionAnalysis example

```json
{
  "screen_width": 1080,
  "screen_height": 2400,
  "elements": [
    {
      "element_id": "btn_checkout",
      "label": "去结算",
      "bbox": [820, 2080, 1030, 2160],
      "confidence": 0.98,
      "attributes": {
        "clickable": true,
        "text": "去结算"
      }
    }
  ],
  "raw_output": null
}
```

## LLMActionPlan example

```json
{
  "goal": "点击去结算",
  "actions": [
    {
      "action": "tap",
      "target_element_id": "btn_checkout"
    }
  ],
  "reasoning": "识别到唯一高置信按钮，优先点击",
  "raw_output": null
}
```

## Action schema suggestions

- `tap`: `target_element_id` or (`x`, `y`)
- `swipe`: (`start_x`, `start_y`, `end_x`, `end_y`, `duration_ms?`)
- `input_text`: (`target_element_id?`, `text`)
- `back`: no extra fields
- `home`: no extra fields

## Validation rules

1. Coordinates must be integers within screen bounds.
2. `bbox` uses `[x1, y1, x2, y2]` and must satisfy `x1 < x2`, `y1 < y2`.
3. Unknown action names must be rejected before execution.
4. If both `target_element_id` and coordinates are missing for `tap`, reject plan.
