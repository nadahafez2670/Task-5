# Task 1.2 — Detect the Pattern
## Classical Computer Vision — Red and Blue Ball Detection

> **Notebook note:** The assignment requires submitting the complete solution as a Python `.py` file. During development, I am currently using a Colab notebook because I currently have a problem with my laptop. The notebook is organized into clear steps so that the complete pipeline, experiments, tuning, and results can be followed and reproduced.

---

## 1. Objective

The objective is to develop a **classical computer vision system using OpenCV** to detect red and blue balls in 20 images.

For every detected ball, the system should determine:

- its color,
- its position,
- its size,
- and finally generate a label file in the required format.

The implementation does not use deep learning. The solution is based on color segmentation, morphology, contour analysis, geometric filtering, scoring, Non-Maximum Suppression (NMS), and evaluation using Ground Truth.

---

# 2. Development Strategy

The detector was developed incrementally rather than choosing arbitrary detection parameters from the beginning.

The main reasoning was:

1. Inspect the input dataset first.
2. Normalize image resolution because the images have very different dimensions.
3. Use color information to separate red and blue regions from the background.
4. Clean the segmentation masks using morphology.
5. Extract connected contours.
6. Describe each contour using geometric properties.
7. Remove regions that clearly do not look like balls.
8. Score the remaining candidates according to how ball-like they are.
9. Create Ground Truth to measure how well the candidates correspond to real balls.
10. Tune the score threshold using the Ground Truth instead of choosing it manually.
11. Use NMS to remove overlapping duplicate detections.
12. Evaluate the final detections using TP, FP, FN, Precision, Recall, F1, and Accuracy.
13. Generate the final label files.

This gives the notebook a clear experimental structure: **observation → design choice → implementation → evaluation → tuning**.

---

# 3. Dataset Inspection

The dataset contains 20 images:

`ball_1.jpg` to `ball_20.jpg`

The images have substantially different resolutions and orientations. For example, some images are portrait while others are landscape, and their dimensions range from small images around `443 × 960` to images above `3000` pixels in one dimension.

### Why inspect the dataset first?

A detector based directly on fixed pixel sizes could behave differently on different images. Therefore, understanding the image dimensions is important before selecting area, width, height, and other geometric thresholds.

The dataset was successfully read with:

- **20 images**
- Minimum number of pixels: **425,280**
- Maximum number of pixels: **5,992,704**

---

# 4. Resolution Normalization

A maximum image dimension of:

`TARGET_MAX_DIM = 1500`

was used.

The image is resized while preserving its aspect ratio.

### Why was resolution normalization used?

The original images have very different resolutions. Without normalization, the same physical ball could produce very different contour areas and dimensions depending on the input resolution.

Normalizing the resolution makes the image-processing stage more consistent while keeping the original coordinates recoverable using the scale factor.

For example:

- Original: `1080 × 1920`
- Normalized: `844 × 1500`
- Scale factor: approximately `0.7812`

The contour measurements are converted back to the original image coordinate system after processing.

---

# 5. Color Segmentation

The first detection stage is based on the observation that the target objects have known colors: **red and blue**.

The image is blurred using Gaussian Blur and then converted to HSV.

Both HSV and RGB information are used.

## 5.1 Why HSV?

HSV separates:

- Hue — the basic color,
- Saturation — color strength,
- Value — brightness.

This is useful because lighting changes often affect brightness more directly than the actual hue.

Therefore, HSV gives a more suitable representation for separating colored balls from many background regions.

---

## 5.2 Red Segmentation

Two HSV hue ranges are used for red:

- `0–10`
- `170–179`

The second range is necessary because red wraps around the HSV hue scale.

In addition, RGB dominance is checked:

```text
R > G × 1.15
R > B × 1.15
```

### Why combine HSV and RGB?

HSV provides the color range, while RGB dominance provides an additional check that the region is actually red-dominant.

This helps reduce regions that may fall inside the HSV range but do not have sufficiently strong red dominance.

---

## 5.3 Blue Segmentation

Blue is segmented using:

```text
H = 95–135
S >= 100
V >= 40
```

and RGB dominance:

```text
B > R × 1.15
B > G × 1.05
```

### Why use RGB dominance for blue as well?

It adds a second color constraint and helps reduce accidental segmentation of background regions that have a hue close to the selected blue range.

---

# 6. Gaussian Blur

Before segmentation, Gaussian Blur with a `5 × 5` kernel is applied.

### Why?

Real images contain small pixel-level variations, compression artifacts, and small visual disturbances.

Blurring reduces these high-frequency variations before thresholding, which makes the resulting masks more stable.

The goal is not to remove the ball itself, but to make the segmentation less sensitive to tiny pixel fluctuations.

---

# 7. Morphological Cleaning

After creating the raw masks, two morphological operations are applied:

1. **Opening**
2. **Closing**

An elliptical structuring element is used.

### Opening

Opening is used first:

```text
Opening = Erosion → Dilation
```

### Why opening?

The raw color mask can contain small isolated regions caused by noise.

Opening removes many of these small isolated components while preserving the larger meaningful regions.

The experiment on the test image showed:

| Color | Stage | Foreground Pixels | Connected Regions |
|---|---|---:|---:|
| Red | Raw Mask | 39,243 | 69 |
| Red | After Opening | 38,074 | 11 |
| Red | After Opening + Closing | 39,239 | 8 |
| Blue | Raw Mask | 207 | 15 |
| Blue | After Opening | 28 | 2 |
| Blue | After Opening + Closing | 28 | 2 |

The large reduction in connected regions demonstrates that opening is effectively removing small fragmented regions.

### Closing

Closing is then applied:

```text
Closing = Dilation → Erosion
```

### Why closing?

After removing noise, some valid colored regions can contain small gaps or holes.

Closing helps connect nearby pixels and fill small gaps, producing more continuous regions before contour extraction.

The combination is therefore:

**remove small noise → repair small gaps → extract contours**

---

# 8. Contour Extraction

After morphological cleaning, contours are extracted using:

```python
cv2.findContours(
    mask,
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)
```

Only external contours are used.

### Why external contours?

The target is the outer shape of each colored region. Internal contours are not required for the ball bounding box and could introduce unnecessary detections.

---

# 9. Contour Features

Each sufficiently large contour is described using several geometric features.

The implementation calculates:

- Area
- X and Y position
- Width
- Height
- Aspect Ratio
- Circularity
- Extent
- Solidity
- Roundness

These features are used because a ball should generally have a compact, approximately circular shape.

---

# 10. Geometry Filtering

Before calculating the final ball score, obviously unsuitable contours are removed.

The current thresholds are:

```text
Minimum contour area : 50
Minimum final area   : 250
Minimum width        : 15
Minimum height       : 15

Aspect ratio         : 0.55 – 1.80
Circularity          : >= 0.12
Solidity             : >= 0.45
Roundness            : >= 0.20
```

### Why geometry filtering?

Color alone is not sufficient.

A red or blue region can belong to:

- background objects,
- reflections,
- clothing,
- text,
- large colored surfaces,
- fragmented regions,
- or other visual structures.

The geometry stage uses the expected shape of the target object to reject many of these regions before scoring.

The number of contours was reduced from:

**371 contours → 181 candidates**

after geometry filtering.

This is an important reduction in the search space.

---

# 11. Geometric Features — Why Each One Was Chosen

## Aspect Ratio

```text
Width / Height
```

A ball is approximately square when represented by its bounding box.

Therefore, values close to `1` are preferred.

However, the range is not forced to be exactly `1` because real images can contain perspective effects, partial occlusion, shadows, and imperfect segmentation.

---

## Circularity

Circularity is calculated as:

```text
4π × Area / Perimeter²
```

A perfect circle has a value close to `1`.

### Why?

Circularity measures how close the contour is to a compact circular shape.

It helps distinguish balls from long or irregular colored regions.

---

## Solidity

Solidity is:

```text
Contour Area / Convex Hull Area
```

### Why?

A ball should normally have a relatively filled and compact contour.

Low solidity can indicate highly irregular or fragmented shapes.

---

## Extent

Extent is:

```text
Contour Area / Bounding Box Area
```

### Why?

It measures how much of the bounding box is occupied by the contour.

This helps distinguish compact objects from very sparse or irregular regions.

---

## Roundness

Roundness compares the contour area with the area of its minimum enclosing circle.

### Why?

It gives another description of how well the region fits inside a circular shape.

Circularity and roundness measure related but not identical properties, so using both provides complementary geometric information.

---

# 12. Ball-Likeness Score

After geometry filtering, the remaining candidates are not immediately accepted as balls.

Instead, a **Ball-Likeness Score** is calculated.

The score combines:

- Aspect Score
- Circularity Score
- Solidity Score
- Roundness Score
- Extent Score

The Geometry Score is:

```text
0.25 × Aspect Score
+ 0.25 × Circularity Score
+ 0.20 × Solidity Score
+ 0.20 × Roundness Score
+ 0.10 × Extent Score
```

### Why use a score instead of one hard geometric rule?

A real ball does not always produce a perfect circle.

Its contour can be affected by:

- shadows,
- lighting,
- segmentation imperfections,
- perspective,
- partial occlusion,
- background interference.

Using a combined score allows a candidate that is slightly weak in one feature to remain viable if its other features strongly indicate a ball.

---

# 13. Relative Size Score

The implementation also calculates a relative size score using the logarithm of contour area.

The score is calculated separately for each:

```text
Image + Color
```

group.

### Why relative size?

Balls in the same image and color category can have different apparent sizes because of their positions in the scene.

The relative score provides additional information about how a candidate compares with other candidates in the same image/color group without relying only on one absolute area threshold.

---

# 14. Small Object Penalty

A small-object penalty is applied when:

```text
Area < 600
```

### Why?

Very small colored regions are more likely to be noise or irrelevant colored objects than actual balls.

Instead of completely removing every small region, the implementation applies a penalty to reduce its final score.

This keeps the approach flexible while making very small candidates less competitive.

---

# 15. Ground Truth

A Ground Truth file was created containing the actual balls and their bounding boxes.

The Ground Truth contains:

- **29 real balls**
- **15 Blue**
- **14 Red**

Each ball has:

- Image
- Ball ID
- Color
- X
- Y
- Width
- Height

### Why was Ground Truth created?

Ground Truth is not part of the detector itself.

It is used as a reference for evaluating and tuning the detector.

Without Ground Truth, a threshold could be chosen because the detections visually look reasonable. With Ground Truth, the threshold can be selected according to measurable detection performance.

This makes the tuning process evidence-based rather than subjective.

---

# 16. IoU Evaluation

Intersection over Union (IoU) is used to determine whether a predicted bounding box matches a Ground Truth bounding box.

```text
IoU = Intersection Area / Union Area
```

A prediction is considered a match when:

- the predicted and Ground Truth colors agree,
- and their IoU is at least the selected IoU threshold.

The initial tuning evaluation uses:

```text
IoU = 0.30
```

### Why use IoU?

The system must determine not only whether a ball was detected, but also whether its bounding box is located correctly.

IoU provides a quantitative measurement of bounding-box overlap.

---

# 17. Automatic Score Threshold Tuning

Instead of manually selecting the final score threshold, several thresholds were tested:

```text
0.40, 0.42, 0.44, ..., 0.74
```

For each threshold, the system calculates:

- TP
- FP
- FN
- Accuracy
- Precision
- Recall
- F1

The best threshold was selected by sorting primarily by:

1. F1
2. Accuracy
3. Recall
4. Precision

The experiment produced:

```text
Best Score Threshold = 0.72
Best F1               = 88.89%
Best Accuracy         = 80.00%
```

At `0.72`:

```text
Detections = 25
TP         = 24
FP         = 1
FN         = 5

Precision  = 96.00%
Recall     = 82.76%
F1         = 88.89%
```

### Why tune the threshold?

A low threshold keeps many candidates, increasing recall but also creating many false positives.

A high threshold removes more false positives but can also remove real balls.

The tuning stage searches for a better balance between these two effects.

---

# 18. Non-Maximum Suppression (NMS)

After score thresholding, NMS is applied separately for Red and Blue detections.

The NMS threshold is:

```text
0.20
```

### Why NMS?

A single ball can sometimes produce multiple overlapping candidate contours.

Keeping all of them would cause one physical ball to be counted multiple times.

NMS keeps the higher-scoring detection and suppresses sufficiently overlapping lower-scoring detections.

This helps reduce duplicate detections.

---

# 19. Final Evaluation

The detector is evaluated using:

- TP — True Positives
- FP — False Positives
- FN — False Negatives
- Precision
- Recall
- F1 Score
- Detection Accuracy

These metrics describe different aspects of the detector.

### Precision

Measures how many predicted detections are actually correct.

### Recall

Measures how many real balls were successfully detected.

### F1

Balances Precision and Recall.

### Accuracy used in this project

The implementation uses:

```text
TP / (TP + FP + FN)
```

This is useful here as a compact detection-quality measure because missed balls and false detections are both counted as errors.

---

# 20. Results by Color

The final color-based evaluation showed:

| Color | Real | Predicted | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Red | 14 | 11 | 10 | 1 | 4 | 90.91% | 71.43% | 80.00% |
| Blue | 15 | 14 | 14 | 0 | 1 | 100.00% | 93.33% | 96.55% |

This indicates that the current pipeline performs substantially better on the blue balls than the red balls.

The red class therefore represents a useful area for future improvement.

---

# 21. Difficult Images

Per-image evaluation was used to identify difficult cases rather than looking only at the overall score.

The lowest-F1 examples included:

- `ball_16.jpg`
- `ball_20.jpg`
- `ball_7.jpg`
- `ball_11.jpg`

For example:

`ball_16.jpg`

```text
Real       = 2
Predicted  = 0
TP         = 0
FP         = 0
FN         = 2
F1         = 0
```

This analysis is useful because an overall score alone does not explain where the detector fails.

---

# 22. Bounding Box and Object Location

For every accepted contour, the bounding rectangle is obtained using:

```python
cv2.boundingRect(contour)
```

This provides:

```text
X
Y
Width
Height
```

The top-left corner `(X, Y)` describes the ball location, while `Width` and `Height` describe its size.

For the final label format, the bounding box is converted to:

```text
x_center
y_center
width
height
```

and normalized by the image dimensions.

---

# 23. Label File Generation

The required class IDs are:

```text
0 = Blue
1 = Red
```

Each image receives a text file with the same base name.

For example:

```text
ball_1.jpg
ball_1.txt
```

Each line follows:

```text
<class_id> <x_center> <y_center> <width> <height>
```

The coordinates and dimensions are normalized to the range expected by the submission format.

Example:

```text
1 0.501389 0.802083 0.199074 0.119792
```

The label generation is based on the final detections after score thresholding and NMS, not on the intermediate candidate set.

---

# 24. Label Verification

After generating the label files, they are verified programmatically.

The verification checks:

- that the files exist,
- that the number of labels can be read,
- that each line has the expected five values,
- and that the generated values correspond to the selected detections.

The final dataset contains one `.txt` file corresponding to every input image, including images where the detector produced zero final detections.

---

# 25. Final Visualization

The notebook also provides visualizations of the final detections.

For each image:

- Red detections are drawn using red bounding boxes.
- Blue detections are drawn using blue bounding boxes.
- The detection score is displayed beside each detection.

These visual results provide a direct qualitative check of the numerical evaluation.

The visualization is useful for investigating difficult images and understanding why some candidates are accepted or rejected.

---

# 26. Files Produced by the Pipeline

The pipeline produces the following main outputs:

```text
final_detections.csv
evaluation_results.csv
per_image_evaluation.csv
all_detections_grid.png
all_detections_vs_gt_grid.png
```

The final submission also contains the generated label folder:

```text
labels/
    ball_1.txt
    ball_2.txt
    ...
    ball_20.txt
```

---

# 27. Why This Approach Was Chosen

The important design decision was to use several complementary stages instead of relying on one threshold.

### Color segmentation
Chosen because the task explicitly specifies red and blue objects.

### HSV
Chosen because color and brightness are separated, making color thresholding more suitable under varying illumination.

### RGB dominance
Added as a second color constraint to reduce accidental color segmentation.

### Gaussian Blur
Chosen to reduce small image variations before thresholding.

### Morphological Opening
Chosen to remove small isolated noise.

### Morphological Closing
Chosen to repair small gaps and make segmented regions more connected.

### Contours
Chosen because they provide the object boundaries required for geometric analysis and bounding boxes.

### Geometry filtering
Chosen because color alone can produce many non-ball regions.

### Ball-Likeness Score
Chosen because real balls are not always perfect circles, so combining several geometric properties is more flexible than using one strict shape rule.

### Relative size information
Added because object size varies between images and within scenes.

### NMS
Chosen to prevent multiple overlapping detections from being counted for the same physical ball.

### Ground Truth + IoU
Used to objectively measure localization quality and tune the detector.

### Automatic threshold tuning
Used to avoid selecting the final score threshold purely by visual inspection.

---

# 28. Limitations and Possible Improvements

The current detector is a classical CV solution and therefore has limitations.

The main observed issue is that red detection is weaker than blue detection.

Possible future improvements include:

- adaptive HSV thresholds,
- illumination normalization,
- more robust handling of shadows,
- better red segmentation for difficult lighting,
- adaptive morphology based on image resolution,
- improved size modeling,
- more advanced contour-merging strategies,
- more carefully tuned geometric weights,
- testing additional NMS thresholds,
- using more detailed per-image error analysis,
- and improving handling of partially occluded balls.

These improvements can be tested while keeping the same overall classical computer vision framework.

---

# 29. Summary

The final system follows this pipeline:

```text
Input Images
     ↓
Dataset Inspection
     ↓
Resolution Normalization
     ↓
Gaussian Blur
     ↓
HSV + RGB Color Segmentation
     ↓
Morphological Opening
     ↓
Morphological Closing
     ↓
External Contour Extraction
     ↓
Geometric Feature Extraction
     ↓
Geometry Filtering
     ↓
Ball-Likeness Scoring
     ↓
Ground Truth Evaluation
     ↓
Automatic Score Threshold Tuning
     ↓
NMS
     ↓
Final Detection
     ↓
IoU / TP / FP / FN Evaluation
     ↓
Label Generation
     ↓
Label Verification
```

The approach is intentionally modular so that each stage can be inspected independently, its parameters can be tuned, and its effect on the final detection performance can be measured.
