# cat-positional-prominence

Evaluates how prominently a cat is positioned within the compositional landscape of a photograph. Given a single image, the function returns a scalar score between 0 and 1 reflecting whether the cat occupies a zone of natural visual gravity — where the human eye falls first — or has been placed in the frame's periphery where the viewer must actively search for it.

## Input

The function accepts a single required field:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image` | image | Yes | A photograph containing a cat to evaluate for positional prominence. |

The image should contain at least one cat. The function evaluates the cat's placement within the frame — not its size, color, breed, or any other visual attribute.

## Output

A scalar score in the range **[0, 1]**:

| Score | Interpretation |
|-------|----------------|
| **0.9 – 1.0** | The cat is at the compositional heart of the frame — dead center or precisely at a rule-of-thirds power point. The eye finds it instantly. |
| **0.7 – 0.9** | The cat holds a strong position — near center or well-aligned with the thirds grid. The viewer's gaze arrives quickly and naturally. |
| **0.4 – 0.7** | The cat is in a moderate position — somewhat off-center with partial compositional alignment. The eye reaches it after brief scanning. |
| **0.2 – 0.4** | The cat is in a weak position — pushed away from center and misaligned with compositional guidelines. The viewer must look for it. |
| **0.0 – 0.2** | The cat is in the frame's periphery — tucked into a corner or pressed against a far edge. The viewer must actively search to find it. |

## What It Evaluates

The function assesses positional prominence through three complementary qualities:

### 1. Centrality

How close the cat is to the geometric center of the image. The center is the most authoritative position in any frame — it is where the viewer's gaze instinctively begins. A cat at or near the center inherits immediate visual authority, while a cat that has drifted toward the edges or corners loses centrality progressively. This quality measures the raw distance between the cat and the origin point of visual exploration.

### 2. Compositional Alignment

How well the cat's position coincides with the rule-of-thirds grid — the foundational compositional framework that divides the frame into nine equal sections. The four intersections where the grid lines cross (known as power points) are natural resting places for the human eye, and the grid lines themselves carry compositional weight. A cat at a power point scores highest; a cat along a grid line scores well; a cat adrift between all guidelines — in compositional dead space — scores lowest on this quality.

### 3. Visual Accessibility

How effortlessly and immediately the viewer's eye discovers the cat when first encountering the image. This is the experiential synthesis of placement: regardless of the geometric specifics, does the gaze arrive at the cat without labor? A visually accessible cat is one that the viewer perceives from the very first moment of looking. A visually inaccessible cat forces the eye to travel the full distance of the frame, scanning through competing or empty space before finding the subject.

## Use Cases

- **Photography curation**: Score and rank cat photographs by compositional placement quality when assembling portfolios, galleries, or contest entries.
- **Content recommendation**: Identify images where the subject occupies a position of natural visual gravity — images that stop the scroll because the eye arrives at the cat before the conscious mind decides whether to keep looking.
- **Automated image cropping**: Evaluate a cat's current positional prominence to make intelligent cropping decisions that preserve or enhance the subject's placement rather than accidentally diminishing it.
- **Compositional feedback**: Provide photographers with quantitative feedback on subject placement, helping them understand whether their cat occupies the frame's focal architecture or has been inadvertently marginalized.
- **Quality filtering**: Filter large image datasets to surface photographs where the cat is compositionally prominent, excluding images where the cat is peripheral or hard to find.

## Key Principle

Positional prominence is about **placement, not size**. A modestly sized cat sitting at a rule-of-thirds intersection will outscore a large cat crammed into a corner. The function measures where the cat is within the frame's hierarchy of attention — not how much of the frame it fills.