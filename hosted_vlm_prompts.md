# Prompts for the hosted vision-language models

These are the exact prompts behind the results of the 21 hosted vision-language models (Section III-D of the paper).

All models get the same system message and the same description of a tumbleweed. Only the output format differs: each model is asked for the box format that its developer documents, or for coordinates from 0.0 to 1.0 where none is documented. Version B is version A without the line that states the image size, because some models used that size as the scale of their boxes.

- Each request holds one image: the system message, then one user message with the text below, followed by the image.
- `{width}` and `{height}` are replaced by the size, in pixels, of the image that is sent.
- `CONF`, `X_MIN` and the other names in capitals are part of the prompt and are sent as they are.

| Version | Coordinates | Box in the reply | Models |
|---|---|---|---|
| [A](#user-message-a) | 0 to 1000, x first | `bbox_2d`: [x_min, y_min, x_max, y_max] | Qwen4-Max, Qwen4-35B-A3B, Qwen3-VL-8B, Nova Lite, Seed 2.1 Turbo, Seed 2.0 Mini, Muse Wonder, Muse Ember, GPT-6.3 Astra, GPT-6 Luna, GLM-5.3 FlashX |
| [B](#user-message-b) | 0 to 1000, x first, without the line on the image size | `bbox_2d`: [x_min, y_min, x_max, y_max] | Nova 2 Lite, DeepSeek V4.1 Flash, GLM-5.4 |
| [C](#user-message-c) | 0 to 1000, y first | `box_2d`: [y_min, x_min, y_max, x_max] | Gemini 4 Argon, Gemini 3.5 Flash-Lite |
| [D](#user-message-d) | pixels | `box`: [x_min, y_min, x_max, y_max] | Claude Fable 5.2, Claude Haiku 5.5 |
| [E](#user-message-e) | 0.0 to 1.0 | `box`: [x_min, y_min, x_max, y_max] | MiniMax-M4, MiniMax-M3.1 Flash, Kimi K3.1 Pro |

## System message

Used for all models.

```text
You are a precise visual object detector used for highway hazard analysis. You answer only with strict JSON that matches the requested schema. You never add explanations, markdown fences, or any text outside the JSON object.
```

## User message A

Coordinates: 0 to 1000, x first. Models: Qwen4-Max, Qwen4-35B-A3B, Qwen3-VL-8B, Nova Lite, Seed 2.1 Turbo, Seed 2.0 Mini, Muse Wonder, Muse Ember, GPT-6.3 Astra, GPT-6 Luna, GLM-5.3 FlashX.

```text
Detect every TUMBLEWEED visible in this highway image.

A tumbleweed is a detached, dried, roughly spherical tangle of woody stems and branches,
usually pale brown or straw-coloured, that rolls or piles up on and beside roads.

Count as a tumbleweed:
- tumbleweeds rolling on the roadway, shoulder, or median
- tumbleweeds piled against guardrails, fences, signs, or stalled vehicles
- partly blurred or motion-streaked tumbleweeds

Do NOT count:
- living shrubs or bushes still rooted in the ground
- trees, grass tufts, rocks, road debris, tyre fragments
- vehicles, dust clouds, or shadows

Annotate EACH distinguishable tumbleweed with its own tight bounding box, even inside a pile.
The image you are given is {width} x {height} pixels.

Reply with ONLY a JSON object of exactly this shape, and nothing else:

{"detections": [{"label": "tumbleweed", "confidence": CONF, "bbox_2d": [X_MIN, Y_MIN, X_MAX, Y_MAX]}]}

CONF, X_MIN, Y_MIN, X_MAX and Y_MAX are placeholders. Replace every one of them with a number you
measured from THIS image, and output one such entry per tumbleweed you actually see.

Rules for "bbox_2d":
- exactly four integers: [x_min, y_min, x_max, y_max]
- relative coordinates from 0 to 1000 (x divided by image width, y divided by image height, times 1000)
- origin is the TOP-LEFT corner of the image; x grows right, y grows down
- x_min < x_max and y_min < y_max

"confidence" is your own certainty in [0.0, 1.0].
List at most 50 tumbleweeds; if there are more, list the 50 you are most sure of.
If the image contains no tumbleweed at all, reply exactly: {"detections": []}
```

## User message B

Coordinates: 0 to 1000, x first, without the line on the image size. Models: Nova 2 Lite, DeepSeek V4.1 Flash, GLM-5.4.

```text
Detect every TUMBLEWEED visible in this highway image.

A tumbleweed is a detached, dried, roughly spherical tangle of woody stems and branches,
usually pale brown or straw-coloured, that rolls or piles up on and beside roads.

Count as a tumbleweed:
- tumbleweeds rolling on the roadway, shoulder, or median
- tumbleweeds piled against guardrails, fences, signs, or stalled vehicles
- partly blurred or motion-streaked tumbleweeds

Do NOT count:
- living shrubs or bushes still rooted in the ground
- trees, grass tufts, rocks, road debris, tyre fragments
- vehicles, dust clouds, or shadows

Annotate EACH distinguishable tumbleweed with its own tight bounding box, even inside a pile.
Reply with ONLY a JSON object of exactly this shape, and nothing else:

{"detections": [{"label": "tumbleweed", "confidence": CONF, "bbox_2d": [X_MIN, Y_MIN, X_MAX, Y_MAX]}]}

CONF, X_MIN, Y_MIN, X_MAX and Y_MAX are placeholders. Replace every one of them with a number you
measured from THIS image, and output one such entry per tumbleweed you actually see.

Rules for "bbox_2d":
- exactly four integers: [x_min, y_min, x_max, y_max]
- relative coordinates from 0 to 1000 (x divided by image width, y divided by image height, times 1000)
- origin is the TOP-LEFT corner of the image; x grows right, y grows down
- x_min < x_max and y_min < y_max

"confidence" is your own certainty in [0.0, 1.0].
List at most 50 tumbleweeds; if there are more, list the 50 you are most sure of.
If the image contains no tumbleweed at all, reply exactly: {"detections": []}
```

## User message C

Coordinates: 0 to 1000, y first. Models: Gemini 4 Argon, Gemini 3.5 Flash-Lite.

```text
Detect every TUMBLEWEED visible in this highway image.

A tumbleweed is a detached, dried, roughly spherical tangle of woody stems and branches,
usually pale brown or straw-coloured, that rolls or piles up on and beside roads.

Count as a tumbleweed:
- tumbleweeds rolling on the roadway, shoulder, or median
- tumbleweeds piled against guardrails, fences, signs, or stalled vehicles
- partly blurred or motion-streaked tumbleweeds

Do NOT count:
- living shrubs or bushes still rooted in the ground
- trees, grass tufts, rocks, road debris, tyre fragments
- vehicles, dust clouds, or shadows

Annotate EACH distinguishable tumbleweed with its own tight bounding box, even inside a pile.
The image you are given is {width} x {height} pixels.

Reply with ONLY a JSON object of exactly this shape, and nothing else:

{"detections": [{"label": "tumbleweed", "confidence": CONF, "box_2d": [Y_MIN, X_MIN, Y_MAX, X_MAX]}]}

CONF, Y_MIN, X_MIN, Y_MAX and X_MAX are placeholders. Replace every one of them with a number you
measured from THIS image, and output one such entry per tumbleweed you actually see.

Rules for "box_2d":
- exactly four integers: [y_min, x_min, y_max, x_max]
- normalised to 0-1000 (y divided by image height, x divided by image width, times 1000)
- origin is the TOP-LEFT corner of the image; x grows right, y grows down
- y_min < y_max and x_min < x_max

"confidence" is your own certainty in [0.0, 1.0].
List at most 50 tumbleweeds; if there are more, list the 50 you are most sure of.
If the image contains no tumbleweed at all, reply exactly: {"detections": []}
```

## User message D

Coordinates: pixels. Models: Claude Fable 5.2, Claude Haiku 5.5.

```text
Detect every TUMBLEWEED visible in this highway image.

A tumbleweed is a detached, dried, roughly spherical tangle of woody stems and branches,
usually pale brown or straw-coloured, that rolls or piles up on and beside roads.

Count as a tumbleweed:
- tumbleweeds rolling on the roadway, shoulder, or median
- tumbleweeds piled against guardrails, fences, signs, or stalled vehicles
- partly blurred or motion-streaked tumbleweeds

Do NOT count:
- living shrubs or bushes still rooted in the ground
- trees, grass tufts, rocks, road debris, tyre fragments
- vehicles, dust clouds, or shadows

Annotate EACH distinguishable tumbleweed with its own tight bounding box, even inside a pile.
The image you are given is {width} x {height} pixels.

Reply with ONLY a JSON object of exactly this shape, and nothing else:

{"detections": [{"label": "tumbleweed", "confidence": CONF, "box": [X_MIN, Y_MIN, X_MAX, Y_MAX]}]}

CONF, X_MIN, Y_MIN, X_MAX and Y_MAX are placeholders. Replace every one of them with a number you
measured from THIS image, and output one such entry per tumbleweed you actually see.

Rules for "box":
- exactly four integers: [x_min, y_min, x_max, y_max], the top-left and bottom-right corners
- ABSOLUTE PIXEL coordinates in this image: x from 0 to {width}, y from 0 to {height}
- origin is the TOP-LEFT corner of the image; x grows right, y grows down
- x_min < x_max and y_min < y_max

"confidence" is your own certainty in [0.0, 1.0].
List at most 50 tumbleweeds; if there are more, list the 50 you are most sure of.
If the image contains no tumbleweed at all, reply exactly: {"detections": []}
```

## User message E

Coordinates: 0.0 to 1.0. Models: MiniMax-M4, MiniMax-M3.1 Flash, Kimi K3.1 Pro.

```text
Detect every TUMBLEWEED visible in this highway image.

A tumbleweed is a detached, dried, roughly spherical tangle of woody stems and branches,
usually pale brown or straw-coloured, that rolls or piles up on and beside roads.

Count as a tumbleweed:
- tumbleweeds rolling on the roadway, shoulder, or median
- tumbleweeds piled against guardrails, fences, signs, or stalled vehicles
- partly blurred or motion-streaked tumbleweeds

Do NOT count:
- living shrubs or bushes still rooted in the ground
- trees, grass tufts, rocks, road debris, tyre fragments
- vehicles, dust clouds, or shadows

Annotate EACH distinguishable tumbleweed with its own tight bounding box, even inside a pile.
The image you are given is {width} x {height} pixels.

Reply with ONLY a JSON object of exactly this shape, and nothing else:

{"detections": [{"label": "tumbleweed", "confidence": CONF, "box": [X_MIN, Y_MIN, X_MAX, Y_MAX]}]}

CONF, X_MIN, Y_MIN, X_MAX and Y_MAX are placeholders. Replace every one of them with a number you
measured from THIS image, and output one such entry per tumbleweed you actually see.

Rules for "box":
- exactly four numbers: [x_min, y_min, x_max, y_max]
- NORMALISED to the range 0.0-1.0 (x divided by image width, y divided by image height)
- origin is the TOP-LEFT corner of the image; x grows right, y grows down
- x_min < x_max and y_min < y_max, up to 4 decimal places

"confidence" is your own certainty in [0.0, 1.0].
List at most 50 tumbleweeds; if there are more, list the 50 you are most sure of.
If the image contains no tumbleweed at all, reply exactly: {"detections": []}
```
