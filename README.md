# Overcoming the Small Object Problem: A Survey of Vision-Based Human Detection for UAV Search and Rescue

**Alen Kazhymukan** · School of Engineering and Digital Sciences, Nazarbayev University

📄 **[Read the paper (PDF)](./paper.pdf)**

---

## Overview

UAVs can scan large areas quickly, which makes them a powerful tool for search and rescue (SAR). Detecting people from the air is still hard. From high altitude a person shrinks to a few pixels, the background is cluttered, and the drone has very little onboard compute. Standard deep detectors lose tiny objects and their edges as features pass through successive downsampling layers.

This survey reviews recent (2022–2025) architectural approaches to small-object detection in UAV imagery. It groups them into three families: **feature fusion**, **attention mechanisms**, and **super-resolution**. It then compares them on modern YOLO and RT-DETR baselines. The central finding is a tension between accuracy and deployability: the most accurate models are too heavy, or too poorly benchmarked, to judge whether they can run on edge hardware.

## Why this problem is hard

- **Tiny targets.** Even in 4K footage, a human seen from altitude often occupies **≤ 32×32 pixels**.
- **Limited hardware.** Onboard compute is constrained, so models must be efficient enough for real-time inference.
- **Complex backgrounds.** Dark forests, snow and mixed terrain reduce detection performance.
- **Real stakes.** In the Almaty region of Kazakhstan alone, 438 SAR operations were conducted from 2020 to April 2025, and 16 people died.

## Scope and method

A narrative review of research published **2022–2025**. Selection criteria:
- the paper proposes an **architectural change** (for example, a new module), not just fine-tuning;
- the paper targets **small-object detection**;
- the model is benchmarked on **VisDrone**, to allow a side-by-side comparison.

## Taxonomy

```mermaid
flowchart LR
    P["Small-object human detection<br/>for UAV SAR"] --> A["A. Feature Fusion<br/>combine shallow + deep layers<br/>to keep spatial detail"]
    P --> B["B. Attention<br/>dynamic heatmaps that suppress<br/>background and highlight targets"]
    P --> C["C. Super-Resolution<br/>upscale the input or add an SR head<br/>before or alongside detection"]
```

| Group | Idea | How it fights the small-object problem |
|---|---|---|
| **A. Feature Fusion** | Bridges high-resolution shallow layers with semantically rich deep layers | Structurally preserves silhouettes and edges lost during downsampling |
| **B. Attention** | Computes attention heatmaps over features | Dynamically mutes background noise and emphasizes the target |
| **C. Super-Resolution** | Enlarges targets via preprocessing or an auxiliary SR head | Increases the number of pixels the detector sees on the target |

## Results at a glance

Performance as reported by the original papers (mAP@0.5 unless noted).

| Paper | Group | Method | Base model | Dataset | mAP@0.5 | Params (M) | Gain vs. baseline | Reported FPS |
|---|---|---|---|---|---|---|---|---|
| Shui & Zhi [8] | A | DAFM fusion | RT-DETR | VisDrone | **49.2** | n/a | +2.1 (vs. 47.1) | n/a |
| Jiang et al. [7] | A | MFFSODNet | YOLO | VisDrone + PVD | 45.5 | **4.5** | +15 | 70 (TITAN RTX) |
| Xiong et al. [4] | B | LFA-DETR | RT-DETR-18 | VisDrone | 42.0 | 17.77 | +4.2 (vs. 37.8) | 84 (RTX 4090) |
| Qiu et al. [6] | A | FM-YOLO (MANet fusion) | YOLOv8 | VisDrone | 41.6 | n/a | +2.5 (vs. 39.1) | n/a |
| Zhang et al. [3] | A | MAF-YOLO | YOLOv11 | VisDrone | 40.4 | 16.46 | +3.2 (vs. 37.2) | n/a |
| Faraji & Chen [1] | A | Drone-YOLO (AG-FPN) | YOLOv5 | VisDrone | 39.6 | 48.1 | +11.6 (vs. 28.0) | **114** (RTX 2060) |
| Liu et al. [2] | B | Enhanced attention PANet | PANet | VisDrone | 31.1 | 35.4 | +7.3 (vs. 23.8) | n/a |
| Yang et al. [5] | C | SR-boosted RT-DETR | RT-DETR | VisDrone | 29.2 | n/a | +0.9 (vs. 28.3) | n/a |
| Zhu et al. [10] | C | Selective SR | Custom | JZ-UAV | 15.8 | n/a | +0.3 (vs. 15.5) | n/a |
| Zhang et al. [9] | B | FESA-DETR | RT-DETR-18 | VisDrone | 14.3 (APs) | 16.46 | +1.6 APs (vs. 12.7) | n/a |

## Key findings

- **Best accuracy:** transformer-based fusion. Shui & Zhi [8] reach **49.2 mAP** on RT-DETR but report neither parameters nor FPS.
- **Best efficiency:** Jiang et al. [7] reach **45.5 mAP with only 4.5M parameters**, but run at 70 FPS on a TITAN RTX. That suggests real-time performance on weaker edge hardware is far from guaranteed.
- **Fastest reported:** Faraji & Chen [1] run at **114 FPS** on an RTX 2060, but 48.1M parameters suggest much lower speed on Jetson-class devices.
- **Attention vs. fusion:** on VisDrone, fusion models currently lead (49.2 and 45.5 vs. 42.0 mAP). Attention may still adapt better to non-urban SAR terrain.
- **Super-resolution works as an auxiliary module, not a standalone approach.** Standalone SR results are low (15.8 and 29.2 mAP). An end-to-end SR head [5] is more promising than selective upscaling [10] (+0.9 vs. +0.3 mAP).
- **No paper wins on all three axes.** None of the surveyed works achieves high mAP, a low parameter count *and* reported edge-device FPS at the same time.

## Open problems and future directions

1. **A SAR-specific benchmark.** Nearly all methods are evaluated on VisDrone, which consists of urban scenes. Performance in real SAR conditions (snow, dark forest, mountains) cannot yet be measured fairly.
2. **Edge-hardware benchmarking.** The most promising transformer-based models rarely report FPS, especially on edge GPUs. Their deployability on UAVs is an open question.
3. **Combining the three approaches.** No work has tested whether fusion, attention and super-resolution are complementary or redundant when integrated end to end.

## Ethical considerations

- **Privacy:** SAR flights capture bystanders and private property in high detail, which raises consent questions for data storage and training.
- **Dual use:** human-detection models built for rescue could be repurposed for military use or unauthorized tracking.
- **Over-reliance on automation:** detectors can hallucinate or misclassify people, so they should support human operators, not replace them.

## Papers reviewed

### A. Feature Fusion
- [1] H. Faraji, B. Chen. *Drone-YOLO: Improved YOLO for Small Object Detection in UAV.* ICIVC 2023.
- [3] G. Zhang, A. Xiong, J. Wei, K. Zeng. *MAF-YOLO: A Multi-Scale Adaptive Fusion Object Detection Method for Small Objects and Occlusion in UAV Images.* ICICML 2025.
- [6] W. Qiu, C. Dong, X. Liu, Y. Zhai, Y. Li. *FM-YOLO: A Novel Approach to Small Object Detection for Dense Vehicle Scenarios in UAV Images.* IGARSS 2025.
- [7] L. Jiang, B. Yuan, J. Du, B. Chen, H. Xie, J. Tian, Z. Yuan. *MFFSODNet: Multiscale Feature Fusion Small Object Detection Network for UAV Aerial Images.* IEEE TIM, vol. 73, 2024.
- [8] Y. Shui, X. Zhi. *UAV Small Object Detection via Multi-Scale Feature Fusion and Adaptive Attention Mechanism.* ICAIRC 2025.

### B. Attention
- [2] X. Liu, C. Leng, X. Niu, Z. Pei, I. Cheng, A. Basu. *Find Small Objects in UAV Images by Feature Mining and Attention.* IEEE GRSL, vol. 19, 2022.
- [4] H. Xiong, Y. Chen, H. Fan, X. Li. *LFA-DETR: A Small Object Detection Framework for UAV Aerial Images Integrating Local Feature Augmentation and Dual-Branch Attention.* ICVRV 2025.
- [9] B. Zhang, L. Sun, B. Su, X. Liu. *Feature Enhancement and Selective Attention Detection Transformer for UAV Small Object Detection.* ICCEIC 2025.

### C. Super-Resolution
- [5] X. Yang, F. Zhou, W. Wei, L. Zhang. *Super-Resolution-Boosted RT-DETR for Object Detection in UAV Imagery.* IGARSS 2025.
- [10] J. Zhu, Y. Yang, K. Wang. *Image Super-Resolution Reconstruction-Based Small Object Detection for UAV.* YAC 2025.

## Citation

```bibtex
@misc{kazhymukan2025uavsurvey,
  title  = {Overcoming the Small Object Problem: A Survey of Vision-Based Human Detection for UAV Search and Rescue},
  author = {Kazhymukan, Alen},
  year   = {2025},
  note   = {Manuscript, Nazarbayev University},
  howpublished = {\url{https://github.com/alen00701/uav-human-detection-survey}}
}
```
