# Caltech-101 Image Classification — Adversarial Robustness, XAI & Model Hardening

## Project Overview

This project investigates how two pretrained CNN architectures — **ResNet-34** and **MobileNetV2** — behave on the **Caltech-101** image classification task, with a particular focus on **adversarial robustness**.

The work follows a complete experimental pipeline:

1. Prepare and preprocess the Caltech-101 dataset.
2. Fine-tune ResNet-34 and MobileNetV2 using transfer learning.
3. Establish clean-data baselines on validation and test sets.
4. Generate adversarial examples using **Fast Gradient Sign Method (FGSM)**.
5. Study how attack strength (`epsilon`) affects both models.
6. Select a controlled attack strength for deeper analysis.
7. Use **Vanilla Saliency Maps** and **Grad-CAM** to understand model behavior.
8. Perform a forensic analysis of successful adversarial cases.
9. Harden both models using **adversarial training**.
10. Compare original and hardened models on clean and adversarial inputs.

The main goal is not only to measure whether an attack works, but to understand **why the models fail and whether the models can be made more robust**.

---

## Dataset

The project uses the **Caltech-101** dataset.

- **8,677 images**
- **101 classes**
- Images have varying original resolutions and may contain grayscale samples.

The dataset is split reproducibly into:

- **70% Training**
- **15% Validation**
- **15% Test**

A fixed random seed (`42`) is used for the split so that the same partition can be reproduced.

---

## 1. Data Preprocessing

The pretrained CNNs expect RGB images with a fixed input size, so a preprocessing pipeline was designed rather than simply stretching every image to `224 × 224`.

### Resize with Aspect-Ratio Preservation

A custom `ResizeWithPadding` transformation was implemented.

Instead of directly resizing an image to `224 × 224`, the image is first scaled while preserving its aspect ratio. Padding is then added until the final image becomes `224 × 224`.

This avoids unnecessary geometric distortion of the original object.

### RGB Conversion

Some Caltech-101 samples are grayscale, while the pretrained models expect three-channel RGB input.

Therefore:

```python
img.convert("RGB")
```

is applied to every image.

### Data Augmentation

For training:

- Random horizontal flip with probability `0.5`

For validation/test:

- No random augmentation

This keeps evaluation deterministic while providing a small amount of augmentation during training.

### Normalization

Images are normalized using the standard ImageNet statistics:

```text
Mean = [0.485, 0.456, 0.406]
Std  = [0.229, 0.224, 0.225]
```

This is important because both models use ImageNet-pretrained weights.

---

## 2. DataLoaders

The transformed datasets are wrapped in PyTorch `DataLoader`s.

- Batch size: **32**
- Training loader: shuffled
- Validation loader: not shuffled
- Test loader: not shuffled
- CUDA is used when available

The notebook ran with a CUDA device.

---

# 3. Transfer Learning

Instead of training both CNNs completely from scratch, pretrained ImageNet models were used.

The two architectures are:

### ResNet-34

ResNet-34 is a deeper residual CNN that uses residual connections to make optimization easier.

For this project:

- The pretrained backbone is mostly frozen.
- The final convolutional block (`layer4`) is unfrozen.
- The original classification layer is replaced with a new classifier for **101 Caltech-101 classes**.

### MobileNetV2

MobileNetV2 is a lightweight CNN designed to achieve good performance with substantially fewer parameters.

For this project:

- Most pretrained layers are frozen.
- The final feature block is unfrozen.
- The original classifier is replaced with a new classifier for **101 classes**.

This creates a useful comparison between a relatively larger model and a lightweight architecture.

---

## Fine-Tuning Configuration

Both models use:

- Loss: `CrossEntropyLoss`
- Optimizer: `Adam`
- Learning rate: `1e-4`
- Epochs: `10`

Only trainable parameters are passed to the optimizer.

### Batch Normalization Handling

Because most pretrained layers remain frozen, frozen BatchNorm layers are explicitly kept in evaluation mode so that their running statistics do not continue changing during fine-tuning.

This keeps the frozen part of the pretrained representation stable.

---

# 4. Clean Baseline Results

Before testing adversarial robustness, both models are evaluated on clean data.

### Validation Performance

| Model | Best Validation Accuracy |
|---|---:|
| ResNet-34 | **96.23%** |
| MobileNetV2 | **~94.23%** |

ResNet-34 provides the stronger clean validation performance.

However, the parameter counts are very different:

| Model | Approx. Parameters |
|---|---:|
| ResNet-34 | **21.3M** |
| MobileNetV2 | **2.35M** |

This makes MobileNetV2 much more lightweight while still achieving strong classification performance.

### Official Clean Test Baseline

After selecting the best checkpoint based on validation accuracy:

| Model | Clean Test Accuracy |
|---|---:|
| ResNet-34 | **95.70%** |
| MobileNetV2 | **93.55%** |

These clean test results establish the baseline against which adversarial degradation is measured.

---

# 5. Adversarial Attack — FGSM

After establishing clean baselines, the models are tested against adversarial examples.

The selected attack is **Fast Gradient Sign Method (FGSM)**.

FGSM does not modify the model parameters. Instead, it modifies the input image using the gradient of the classification loss with respect to the input.

The formulation is:

\[
x_{adv} = x + \epsilon \cdot sign(\nabla_x J(\theta,x,y))
\]

where:

- `x` = original image
- `x_adv` = adversarial image
- `ε` = perturbation strength
- `J` = classification loss
- `θ` = model parameters
- `y` = true label
- `∇x J` = gradient of the loss with respect to the input

### Why the Gradient?

The gradient tells us how changing each input pixel affects the loss.

FGSM keeps only the **sign** of the gradient, meaning it uses the direction that increases the loss and applies a perturbation of controlled magnitude.

The model weights remain unchanged.

---

## Attack Constraints

The attack is applied in the **normalized input space**, because that is the representation received by the pretrained networks.

After adding the perturbation, the adversarial tensor is clipped to the valid normalized range corresponding to the original `[0, 1]` image range.

This prevents the generated adversarial image from leaving the valid input domain.

---

# 6. FGSM Sanity Check

Before running the attack across the entire test set, a single-batch experiment is performed.

The purpose is to verify that:

1. Some clean images are correctly classified.
2. FGSM produces a non-zero perturbation.
3. The adversarial image remains within the valid normalized range.
4. The attack can change a model prediction.

Only images that are **correctly classified before the attack** are considered when measuring attack success.

This is important because an image that was already misclassified cannot be considered a successful adversarial attack.

---

# 7. Attack Strength Experiment

Multiple values of `epsilon` are tested:

```text
0.001
0.003
0.005
0.010
0.020
0.030
```

Two metrics are tracked:

### Adversarial Accuracy

The percentage of originally correct samples that remain correctly classified after the attack.

### Attack Success Rate (ASR)

The percentage of originally correct samples that become misclassified after FGSM.

Therefore:

\[
ASR = 1 - Adversarial\ Accuracy
\]

for the evaluated clean-correct subset.

---

## FGSM Results

### ResNet-34

| Epsilon | Adversarial Accuracy | Attack Success Rate |
|---:|---:|---:|
| 0.001 | 97.44% | 2.56% |
| 0.003 | 90.88% | 9.12% |
| 0.005 | 85.92% | 14.08% |
| 0.010 | 75.28% | 24.72% |
| 0.020 | 62.96% | 37.04% |
| 0.030 | 56.40% | 43.60% |

### MobileNetV2

| Epsilon | Adversarial Accuracy | Attack Success Rate |
|---:|---:|---:|
| 0.001 | 91.94% | 8.06% |
| 0.003 | 75.66% | 24.34% |
| 0.005 | 61.92% | 38.08% |
| 0.010 | 44.33% | 55.67% |
| 0.020 | 34.70% | 65.30% |
| 0.030 | 30.51% | 69.49% |

### Interpretation

The experiment shows a clear relationship between perturbation strength and vulnerability:

- Increasing `epsilon` increases the attack success rate.
- ResNet-34 is considerably more robust than MobileNetV2 under the tested FGSM configuration.
- At `ε = 0.01`, MobileNetV2 already has an ASR of **55.67%**, compared with **24.72%** for ResNet-34.
- At `ε = 0.03`, MobileNetV2 reaches **69.49% ASR**, while ResNet-34 reaches **43.60%**.

This comparison is specific to the current dataset, preprocessing, training procedure, and FGSM attack. It does not claim that one architecture is universally more robust.

---

# 8. Selecting the Attack Strength

A fixed `epsilon` is needed for the later explainability, forensic, and defense experiments.

A common correctly classified image was tested with both models.

At:

- `ε = 0.01` → maximum perturbation magnitude = `0.01`
- `ε = 0.03` → maximum perturbation magnitude = `0.03`

Both models were successfully fooled at `ε = 0.01`.

Therefore:

> **ε = 0.01 was selected as the fixed attack strength for the rest of the project.**

The choice gives a meaningful attack while keeping the perturbation magnitude relatively small.

---

# 9. Model Explainability

After showing that FGSM can fool the models, the next question is:

> **What regions of the image are the models relying on when they make their predictions?**

Two XAI techniques were implemented:

1. **Vanilla Saliency Maps**
2. **Grad-CAM**

Both are applied to clean and/or adversarial predictions to investigate changes in model attention.

---

## Vanilla Saliency Maps

Vanilla Saliency is a pixel-level explanation.

The gradient of the selected class score with respect to the input image is calculated:

\[
Saliency = \left|\frac{\partial Score}{\partial Input}\right|
\]

A large gradient means that the prediction is sensitive to changes in that pixel.

In implementation:

- The input image is cloned.
- `requires_grad=True` is enabled.
- A forward pass is performed.
- The target class score is selected.
- Backpropagation is performed.
- The absolute input gradients are calculated.
- The maximum response across RGB channels is used.
- The resulting map is normalized.

For the adversarial analysis, the target is the **incorrect adversarial class** predicted by the model.

The top **10%** of saliency values are also used to identify the most influential pixels.

For a `224 × 224` image:

```text
Total pixels = 50,176
Top 10% ≈ 5,018 pixels
```

---

# 10. Grad-CAM

Grad-CAM provides a higher-level spatial explanation than Vanilla Saliency.

Instead of directly examining individual pixels, it uses:

- Feature maps from a late convolutional layer
- Gradients flowing through that layer
- Global average pooling of the gradients
- Weighted combination of the feature maps
- ReLU
- Normalization
- Upsampling to the original image size

### Target Layers

| Model | Grad-CAM Target |
|---|---|
| ResNet-34 | `layer4[-1]` |
| MobileNetV2 | `features[-1]` |

These layers were selected because they contain high-level convolutional features while retaining spatial information.

For adversarial examples, Grad-CAM explains the **incorrect adversarial prediction**, which helps investigate what visual evidence the model used for its wrong decision.

---

# 11. Forensic Analysis

The project then moves from general robustness measurements to individual successful attacks.

A successful adversarial case must satisfy:

```text
Clean prediction = True label
AND
Adversarial prediction != True label
```

Initially, the test loader's ordering caused a potential indexing problem because the loader was shuffled.

This was identified and corrected.

## Why `shuffle=False` Matters

When samples are shuffled, the position of an image inside a batch cannot safely be treated as its original dataset index.

To make the forensic analysis deterministic:

- A new test loader was created with `shuffle=False`.
- Dataset indices were then tracked consistently.
- Successful attacks were re-identified using the true dataset ordering.

This correction prevents comparing the wrong images across the two architectures.

---

# 12. Common Successful Adversarial Cases

The forensic stage searches for examples where **both models** are correctly classified on the clean input and successfully fooled by FGSM with `ε = 0.01`.

For example, one analyzed case had:

| Model | Clean | Adversarial |
|---|---:|---:|
| ResNet-34 | 89 | 77 |
| MobileNetV2 | 89 | 60 |

Both models received the same original image and the same attack strength, yet they produced different incorrect classes.

Another analyzed case showed both architectures being pushed toward the same incorrect class.

These examples are useful because they reveal that different architectures can respond differently to the same adversarial perturbation.

---

## Important Interpretation

The Saliency Maps and Grad-CAM visualizations are used as **interpretability evidence**.

They can show which regions are associated with the model's prediction, but they should not be interpreted as direct causal proof that a particular region alone caused the attack.

The forensic analysis therefore combines:

- Prediction changes
- Perturbation information
- Saliency maps
- Grad-CAM
- Architecture comparison

rather than relying on one visualization alone.

---

# 13. Model Hardening

After measuring the vulnerability of the original models, the final phase investigates whether the models can be made more robust.

The chosen defense is **adversarial training**.

Instead of training only on clean images, each training batch is used to generate FGSM adversarial examples with:

```text
epsilon = 0.01
```

The model is then trained using both clean and adversarial examples.

The combined objective is:

\[
L = \frac{L_{clean} + L_{adv}}{2}
\]

This encourages the model to maintain normal classification performance while also learning to correctly classify adversarial inputs.

---

## Adversarial Training Configuration

Both hardened models are trained for:

- `10` epochs
- `Adam`
- Learning rate `1e-4`
- FGSM `epsilon = 0.01`
- Combined clean + adversarial loss

The hardened models start as independent copies of the original trained models.

---

# 14. Original vs Hardened Results

The final evaluation uses the same FGSM configuration (`ε = 0.01`) for all four models.

| Model | Clean Accuracy | Adversarial Accuracy |
|---|---:|---:|
| ResNet-34 Original | 95.70% | 70.22% |
| **ResNet-34 Hardened** | **94.24%** | **73.68%** |
| MobileNetV2 Original | 93.55% | 39.83% |
| **MobileNetV2 Hardened** | **93.78%** | **59.63%** |

---

## Robustness Improvement

### ResNet-34

Adversarial accuracy:

```text
70.22% → 73.68%
```

Improvement:

```text
+3.46 percentage points
```

Clean accuracy:

```text
95.70% → 94.24%
```

Change:

```text
-1.46 percentage points
```

So ResNet-34 becomes somewhat more robust, with a small clean-performance trade-off.

### MobileNetV2

Adversarial accuracy:

```text
39.83% → 59.63%
```

Improvement:

```text
+19.80 percentage points
```

Clean accuracy:

```text
93.55% → 93.78%
```

Change:

```text
+0.23 percentage points
```

This is the strongest result of the defense phase: MobileNetV2 gains a substantial amount of adversarial robustness without sacrificing clean accuracy.

---

# 15. Main Findings

### 1. Both models achieve strong clean performance

The transfer-learning setup provides strong Caltech-101 classification performance, with ResNet-34 achieving the higher clean test accuracy.

### 2. MobileNetV2 is much lighter but more vulnerable

MobileNetV2 has approximately **2.35M parameters** compared with approximately **21.3M** for ResNet-34.

Despite its efficiency, it is considerably more vulnerable to the tested FGSM attack.

### 3. Increasing epsilon increases attack effectiveness

Across the tested values, larger perturbations consistently lead to lower adversarial accuracy and higher attack success rates.

### 4. A small perturbation can still cause misclassification

At `ε = 0.01`, both models can be successfully fooled even though the clean and adversarial images can appear visually similar.

The perturbation is not random noise; its direction is determined by the model's loss gradient.

### 5. The architectures respond differently to the same attack

The same adversarial image can produce different incorrect classes in ResNet-34 and MobileNetV2.

This indicates that their learned representations and decision boundaries respond differently to the perturbation.

### 6. XAI helps investigate the failure

Vanilla Saliency provides pixel-level sensitivity, while Grad-CAM provides a higher-level spatial explanation.

Together, they provide complementary evidence about how the model's focus changes under adversarial inputs.

### 7. Adversarial training improves robustness

Both hardened models show better adversarial accuracy.

The improvement is especially large for MobileNetV2:

```text
+19.80 percentage points
```

while its clean accuracy slightly improves.

---

# 16. Experimental Pipeline Summary

```text
Caltech-101
     │
     ▼
Dataset Split
70% Train / 15% Validation / 15% Test
     │
     ▼
Preprocessing
RGB → Resize with Padding → Tensor → ImageNet Normalization
     │
     ▼
Transfer Learning
 ┌───────────────┬────────────────┐
 │   ResNet-34   │   MobileNetV2  │
 └───────────────┴────────────────┘
     │
     ▼
Clean Baseline Evaluation
     │
     ▼
FGSM Attack
ε = 0.001 → 0.003 → 0.005 → 0.01 → 0.02 → 0.03
     │
     ▼
Robustness Comparison
     │
     ▼
Select ε = 0.01
     │
     ├──────────────► Vanilla Saliency
     │
     ├──────────────► Grad-CAM
     │
     ▼
Forensic Analysis
     │
     ▼
Adversarial Training
     │
     ▼
Original vs Hardened Evaluation
```

---

# 17. Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- CUDA / GPU acceleration
- Caltech-101
- ResNet-34
- MobileNetV2
- FGSM
- Vanilla Saliency Maps
- Grad-CAM
- Adversarial Training

---

# Conclusion

This project goes beyond training an image classifier by studying the complete relationship between **accuracy, adversarial vulnerability, explainability, and robustness**.

ResNet-34 provides the stronger clean and adversarial baseline in the original models, while MobileNetV2 offers a much smaller parameter footprint at the cost of significantly higher vulnerability to FGSM.

The XAI stage shows that adversarial misclassification can be investigated through both pixel-level and spatial explanations. Finally, adversarial training improves robustness for both architectures, with the largest gain observed for MobileNetV2.

Overall, the project demonstrates a full robustness workflow:

**Train → Evaluate → Attack → Explain → Investigate → Harden → Re-evaluate**
