# Open-Vocabulary Remote Sensing: A Survey of Detection, Segmentation, Grounding and Change Detection, with the SCOPE Reporting Protocol

Companion repository for the survey *Open-Vocabulary Remote Sensing: A Survey of Detection, Segmentation, Grounding and Change Detection, with the SCOPE Reporting Protocol* by Dr Bibin Wilson (2026). It holds the paper list, every table of the survey in machine-readable form, the figures and the search queries.

## Contents

- [Paper list](#paper-list): all 202 works cited in the survey, newest first, with arXiv and DOI links.
- `references.csv`: the same references with year, type (peer-reviewed, arXiv-only, other), arXiv ID and DOI.
- `references.bib`: the same references as BibTeX (`@misc` entries; check fields before reuse).
- `tables/`: every table in the paper as CSV, with its caption in the first row. Numbers in the tables are as reported by the original authors, not re-run.
- `figures/`: the figures of the paper (PDF and PNG).
- `search/`: the keyword queries behind the literature collection and `search_counts.py`, which counts matching records on arXiv and OpenAlex.

## SCOPE card

The survey proposes the SCOPE reporting protocol (Section 12.5). The card template is Table 9, available as [`tables/table-9.csv`](tables/table-9.csv) and as a fill-in form in [`scope-card/TEMPLATE.md`](scope-card/TEMPLATE.md). Results reported with a completed card can be added to the comparison tables through a pull request.

## Tables

| File | Caption | Rows |
| --- | --- | --- |
| [table-A](tables/table-A.csv) | Table A. Coverage of related surveys, as stated in each survey or read from it. | 12 |
| [table-1](tables/table-1.csv) | Table 1. Taxonomy of open-vocabulary and open-world remote sensing methods. Abbreviations as in the text, plus ZSD = zero-shot detection, OVD = open-vocabulary detection, Cls = classification, MLLM = multimodal large language model, RL = reinforcement learning and CoT = chain of thought. | 40 |
| [table-2](tables/table-2.csv) | Table 2. Zero-shot top-1 scene classification accuracy (%), as reported in [24], not re-run. | 6 |
| [table-3](tables/table-3.csv) | Table 3. Datasets used for open-vocabulary and open-world remote sensing evaluation. Sizes as published; "about" marks rounded figures. Year is that of the cited version. | 39 |
| [table-4](tables/table-4.csv) | Table 4. Base/novel and task split conventions in use. | 12 |
| [table-B](tables/table-B.csv) | Table B. The state of open-vocabulary remote sensing at a glance: the best result reported for each task and regime compiled in this survey, with a reference point from the same source. As reported, not re-run; rows are not comparable with one another. | 14 |
| [table-5a](tables/table-5a.csv) | Table 5. Open-vocabulary and zero-shot aerial detection, as reported, not re-run. AP50 unless noted. N = novel, B = base, HM = harmonic mean. (a) Novel-class generalisation on DIOR (16/4) and DOTA (11/4), compiled in [46]. | 6 |
| [table-5b](tables/table-5b.csv) | (b) VisDroneZSD GZSD (mAP), from [36]. | 7 |
| [table-5c](tables/table-5c.csv) | (c) Large-vocabulary, in-distribution transfer after training on LAE-1M (DIOR AP50; DOTA-v2.0 and LAE-80C mAP), from [39, 40]. Not novel-class results: LAE-1M contains DIOR and DOTA training data. | 4 |
| [table-5d](tables/table-5d.csv) | (d) Zero-shot transfer of general detectors to LAE-80C without fine-tuning (F1), from [44]. The last row is prompted only with the classes present in each image, one class per prompt (oracle vocabulary); the Grounding DINO row above it uses all 80 classes in one prompt. | 6 |
| [table-6](tables/table-6.csv) | Table 6. Training-free open-vocabulary semantic segmentation on the eight multi-class datasets of the SegEarth-OV suite (mIoU, %), as reported, not re-run. CLIP to SegEarth-OV from [48]; SegEarth-OV3 and GFMR from [53], whose SegEarth-OV3 average matches [49]; [49, 53] list different values for SegEarth-OV from those of [48] (for example 40.0 rather than 29.1 on Vaihingen). GFMR adapts SAM 3 normalisation parameters on each test image (test-time adaptation). OEM = OpenEarthMap. | 8 |
| [table-7](tables/table-7.csv) | Table 7. Training-free open-vocabulary change detection (F1 / IoU of the change class, %), as reported, not re-run. Compiled in [105] except the SegEarth-OV3-CD row, from [49]. The two sources report different numbers for shared baselines (DynamicEarth on LEVIR-CD: 66.7 F1 for its best configuration in [49], 61.70 for I-M-C in [105]), so the SegEarth-OV3-CD row is not directly comparable with the others. For SECOND, both scores are class-averaged. | 8 |
| [table-8](tables/table-8.csv) | Table 8. Reported inference cost of open-vocabulary detectors. Speeds are not comparable across GPUs. | 8 |
| [table-9](tables/table-9.csv) | Table 9. SCOPE card (template). | 10 |
| [table-C](tables/table-C.csv) | Table C. Open research questions for open-vocabulary remote sensing. | 8 |

## Reproducing the search counts

```
python3 search/search_counts.py search/queries.json --since 2021-01-01 --until 2026-12-16
```

The script needs only the Python standard library and network access to export.arxiv.org and api.openalex.org. It counts records published between the two dates.

## Contributing

Corrections, missing papers and new results are welcome as issues or pull requests. Please cite the original paper for every number you add.

## Citation

```
@misc{wilson2026openvocab,
  title  = {{Open-Vocabulary Remote Sensing: A Survey of Detection, Segmentation, Grounding and Change Detection, with the SCOPE Reporting Protocol}},
  author = {Bibin Wilson},
  year   = {2026},
  url    = {https://github.com/bibinwils/awesome-open-vocabulary-remote-sensing}
}
```

## Paper list

### 2026

- [33] C. Liu, J. Zhang, K. Chen, M. Wang, Z. Zou, Z. Shi, "Remote sensing spatiotemporal vision-language models: A comprehensive survey," IEEE GRSM, 2026. DOI: 10.1109/MGRS.2025.3598283. arXiv:2412.02573. [arXiv](https://arxiv.org/abs/2412.02573) · [DOI](https://doi.org/10.1109/MGRS.2025.3598283)
- [34] W. Zhang, W. Ye, Z. Yu, J. Mou, F. Zhu, J. Chen, "Vision-language foundation models for remote sensing: A survey of open-vocabulary perception, multimodal reasoning, and generation," IEEE JSTARS, 2026. DOI: 10.1109/JSTARS.2026.3749984. [DOI](https://doi.org/10.1109/JSTARS.2026.3749984)
- [37] Y. Li, W. Guo, X. Yang, N. Liao, S. Zhang, Y. Yu, W. Yu, J. Yan, "Exploiting unlabeled data with multiple expert teachers for open vocabulary aerial object detection and its orientation adaptation," IJCV, 2026. arXiv:2411.02057. [arXiv](https://arxiv.org/abs/2411.02057)
- [42] G. Wei, X. Yuan, Y. Zhou, H. Jing, Y. Liu, X. Qi, C. Zhao, H. Zhang, R. Xiao, "Open-text aerial detection: A unified framework for aerial visual grounding and detection," ICML, 2026. arXiv:2602.07827. [arXiv](https://arxiv.org/abs/2602.07827)
- [43] S. Yang, Z. Huang, J. Chen, Q. Liu, Y. Wang, "Beyond open vocabulary: Multimodal prompting for object detection in remote sensing images," arXiv:2602.01954, 2026. [arXiv](https://arxiv.org/abs/2602.01954)
- [44] C. Tsourveloudis, "Do open-vocabulary detectors transfer to aerial imagery? A comparative evaluation," arXiv:2601.22164, 2026. [arXiv](https://arxiv.org/abs/2601.22164)
- [45] X. Liu, Y. Huang, D. Zhang, L. Li, L. Sun, L. Jiao, "SOAR: Semi-supervised open-vocabulary aerial object detection via dual-aware enhanced prior denoising," AAAI, vol. 40, no. 9, pp. 7332–7340, 2026. DOI: 10.1609/aaai.v40i9.37671. [DOI](https://doi.org/10.1609/aaai.v40i9.37671)
- [46] J. Yao, Y. Zheng, S. Lu, W. Xu, P. Sun, "VK-Det: Visual knowledge guided prototype learning for open-vocabulary aerial object detection," AAAI, 2026. arXiv:2511.18075. [arXiv](https://arxiv.org/abs/2511.18075)
- [53] J. Wang, H. Ni, X. Niu, D. Hong, H. Guan, "A geometric-transformation feature-adaptive manifold restoration method for open-vocabulary semantic segmentation of remote sensing images," arXiv:2610.04300, 2026. [arXiv](https://arxiv.org/abs/2610.04300)
- [54] B. Li, T. Huo, H. Dong, D. Zhang, Z. Zhao, J. Gao, X. Li, "Perturbation-regularized open-vocabulary remote sensing segmentation with unified multi-domain evaluation," arXiv:2604.15652, 2026. [arXiv](https://arxiv.org/abs/2604.15652)
- [55] Y. Wei, A. Xiao, H. Chen, J. Xia, N. Yokoya, "MM-OVSeg: Multimodal optical-SAR fusion for open-vocabulary segmentation in remote sensing," CVPR, 2026. arXiv:2603.17528. [arXiv](https://arxiv.org/abs/2603.17528)
- [56] W. Chen, Z. Hu, Y. Zhang, H. Ning, Y. Tai, "ConInfer: Context-aware inference for training-free open-vocabulary remote sensing segmentation," CVPR Findings, 2026. arXiv:2603.29271. [arXiv](https://arxiv.org/abs/2603.29271)
- [63] S. Huang, S. He, B. Wen, "RSGround-R1: Rethinking remote sensing visual grounding through spatial reasoning," arXiv:2601.21634, 2026. [arXiv](https://arxiv.org/abs/2601.21634)
- [65] K. Li, X. Cao, Y. Deng, C. Pang, Z. Xin, D. Meng, Z. Wang, "DynamicEarth: How far are we from open-vocabulary change detection?" AAAI, 2026. arXiv:2501.12931. [arXiv](https://arxiv.org/abs/2501.12931)
- [66] X. Zhang, D. Li, Y. Xia, X. Dong, H. Yu, J. Wang, Q. Li, "OmniOVCD: Streamlining open-vocabulary change detection with SAM 3," arXiv:2601.13895, 2026. [arXiv](https://arxiv.org/abs/2601.13895)
- [67] Q. Guo, J. Wang, Y. Liu, Y. Zhong, "OpenDPR: Open-vocabulary change detection via vision-centric diffusion-guided prototype retrieval for remote sensing imagery," CVPR, pp. 20399–20409, 2026. arXiv:2603.27645. [arXiv](https://arxiv.org/abs/2603.27645)
- [68] M. Dou, S. Qiu, M. Hu, Y. Chen, H. Ye, X. Liao, Z. Sun, "AdaptOVCD: Training-free open-vocabulary remote sensing change detection via adaptive information fusion," arXiv:2602.06529, 2026. [arXiv](https://arxiv.org/abs/2602.06529)
- [69] D. Peng, Y. Peng, H. Guan, "Zero-OVCD: Bridging training-free foundation models and pseudo-label learning for open-vocabulary change detection," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3753971. [DOI](https://doi.org/10.1109/TGRS.2026.3753971)
- [71] Y. Wei, A. Xiao, Y. Ren, Y. Zhu, H. Chen, J. Xia, N. Yokoya, "SARLANG-1M: A benchmark for vision-language modeling in SAR image understanding," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3652099. arXiv:2504.03254. [arXiv](https://arxiv.org/abs/2504.03254) · [DOI](https://doi.org/10.1109/TGRS.2026.3652099)
- [73] R. Yu, J. Pan, Y. Liu, J. Wang, W. Xu, "Ground3: Large multimodal model for grounded detection across optical, SAR, and text modalities," arXiv:2612.11050, 2026. [arXiv](https://arxiv.org/abs/2612.11050)
- [75] A. Azeem, R. Wang, Q. Li, A. Siddique, "Prompt-free unknown label generation for open world detection in remote sensing," CVPR, 2026.
- [76] W. Li, J. Zhou, S. Wang, X. Li, "Hyperbolic geometry for open-world object detection in remote sensing imagery," arXiv:2609.09626, 2026. [arXiv](https://arxiv.org/abs/2609.09626)
- [78] Y. Zhang, Q. Zhou, J. Gao, Q. Wang, "STAR-IOD: Scale-decoupled topology alignment with pseudo-label refinement for remote sensing incremental object detection," arXiv:2605.20738, 2026. [arXiv](https://arxiv.org/abs/2605.20738)
- [105] H. Zhu, H. Chen, B. Du, S. Liu, Q. Liu, "ReA-OVCD: Training-free open-vocabulary change detection via semantic-spatial reliability assessment," arXiv:2606.20032, 2026. [arXiv](https://arxiv.org/abs/2606.20032)
- [106] K. Li, D. Wang, T. Wang, F. Dong, Y. Zhang, L. Zhang, X. Wang, S. Li, Q. Wang, "RSVG-ZeroOV: Exploring a training-free framework for zero-shot open-vocabulary visual grounding in remote sensing images," AAAI, 2026. arXiv:2509.18711. [arXiv](https://arxiv.org/abs/2509.18711)
- [107] X. Tang, J. Dong, J. Cheng, R. Fan, "OptiSAR-Net++: A large-scale benchmark and transformer-free framework for cross-domain remote sensing visual grounding," arXiv:2603.24876, 2026. [arXiv](https://arxiv.org/abs/2603.24876)
- [110] I. Mansour, F. Sica, M. Schmitt, "Prompting foundation models for zero-shot ship instance segmentation in SAR imagery," arXiv:2604.17920, 2026. [arXiv](https://arxiv.org/abs/2604.17920)
- [112] B. Li, C. Zhang, R. M. Timmerman, "Towards vision-language model for remote sensing image segmentation: A review and evaluation," GIScience & Remote Sensing, 2026. DOI: 10.1080/15481603.2026.2775157. [DOI](https://doi.org/10.1080/15481603.2026.2775157)
- [113] A. Zavras, D. Michail, X. X. Zhu, B. Demir, I. Papoutsis, "GAIA: A global, multimodal, multiscale vision-language dataset for remote sensing image analysis," IEEE GRSM, 2026. DOI: 10.1109/MGRS.2025.3650613. [DOI](https://doi.org/10.1109/MGRS.2025.3650613)
- [115] J. Pan, M. Ma, Q. Ma, C. Bai, S. Chen, "PriorCLIP: Visual-prior-guided vision-language model for remote sensing image-text retrieval," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3732655. [DOI](https://doi.org/10.1109/TGRS.2026.3732655)
- [116] A. Ma, W. Shen, R. Yang, Z. Zheng, J. Wang, Y. Zhong, "Knowledge-guided vision-language models prompt learning for open-vocabulary remote sensing image scene classification," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3715502. [DOI](https://doi.org/10.1109/TGRS.2026.3715502)
- [118] J. Nie, Q. Liu, T. Li, X. Lu, L. Zhang, "DR-CLIP: A deformable vision-language model for scale-invariant object counting in remote sensing images," Sensors, vol. 26, 2026. DOI: 10.3390/s26061863. [DOI](https://doi.org/10.3390/s26061863)
- [122] Y. Yao, X. Yuan, G. Cheng, "Dual-path learning toward open-vocabulary object detection in remote sensing images," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3733225. [DOI](https://doi.org/10.1109/TGRS.2026.3733225)
- [123] M. Liu, J. Li, D. Ren, H. Sun, "CRS-Det: Consistent region semantic modeling for remote sensing open-vocabulary object detection," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3741382. [DOI](https://doi.org/10.1109/TGRS.2026.3741382)
- [124] L. Li, X. Zhang, X. Feng, et al., "Dynamic semantic graph-guided cross-modal attention network for open-vocabulary object detection in aerial images," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3690207. [DOI](https://doi.org/10.1109/TGRS.2026.3690207)
- [125] Y. Li, Y. Bai, J. Ma, et al., "Learning instance-level knowledge with image-level supervision for open-vocabulary object detection in remote sensing images," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3699883. [DOI](https://doi.org/10.1109/TGRS.2026.3699883)
- [126] M. Ju, Y. Feng, W. Diao, C. Liu, "Addressing dense small-object detection in remote sensing: An open-vocabulary object detection framework," Remote Sensing, vol. 18, 2026. DOI: 10.3390/rs18060851. [DOI](https://doi.org/10.3390/rs18060851)
- [127] H. Li, "Open-vocabulary object detection for high-resolution remote sensing images," Computer Vision and Image Understanding, 2026. DOI: 10.1016/j.cviu.2025.104566. [DOI](https://doi.org/10.1016/j.cviu.2025.104566)
- [128] Z. Liu, C. Luo, W. Han, C. Grecos, "Vocabulary lock-in in remote-sensing open-vocabulary detectors for cross-taxonomy disaster damage assessment," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3753702. [DOI](https://doi.org/10.1109/TGRS.2026.3753702)
- [129] L. Wang, Y. He, H. Xu, L. Zhong, S. Chen, "Open-vocabulary forgetting in the downstream adaptation of remote sensing vision-language detectors," IEEE JSTARS, 2026. DOI: 10.1109/JSTARS.2026.3732147. [DOI](https://doi.org/10.1109/JSTARS.2026.3732147)
- [130] C. Liu, Y. Han, X. Kong, M. Li, Y. Li, "GLoP-SAM3: A dual postprocessing framework with global-local prior fusion and reliability gating for open-vocabulary remote sensing segmentation," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3713962. [DOI](https://doi.org/10.1109/TGRS.2026.3713962)
- [131] Y. Song, N. Liu, H. Yin, Y. Gao, C. Yang, Q. Ming, "Prompt-calibrated SAM 3 for open-vocabulary remote-sensing semantic segmentation," IEEE GRSL, 2026. DOI: 10.1109/LGRS.2026.3713378. [DOI](https://doi.org/10.1109/LGRS.2026.3713378)
- [132] S. Wang, X. Sun, J. Han, X. X. Zhu, "RSCLIP for training-free open-vocabulary remote sensing image semantic segmentation," IEEE JSTARS, 2026. DOI: 10.1109/JSTARS.2026.3688939. [DOI](https://doi.org/10.1109/JSTARS.2026.3688939)
- [133] B. Ye, T. Shao, F. Su, Z. Zhao, "Exploiting foundation models for costless open-vocabulary semantic segmentation of optical remote sensing images," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3677380. [DOI](https://doi.org/10.1109/TGRS.2026.3677380)
- [138] W. Huang, H. Li, S. Zhang, F. Deng, "Reducing semantic ambiguity in open-vocabulary remote sensing image segmentation via knowledge graph-enhanced class representations," ISPRS J. Photogramm. Remote Sens., 2026. DOI: 10.1016/j.isprsjprs.2025.11.029. [DOI](https://doi.org/10.1016/j.isprsjprs.2025.11.029)
- [139] J. Liu, T. Lei, T. Liu, et al., "Co-Match: Collaborative matching of text semantic prototypes and visual evidence recycling for open-vocabulary remote sensing semantic segmentation," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3756873. [DOI](https://doi.org/10.1109/TGRS.2026.3756873)
- [141] D. Zhang, M. Zeng, X. Li, "Towards open-vocabulary semantic segmentation for remote sensing images," Pattern Recognition, 2026. DOI: 10.1016/j.patcog.2026.113120. [DOI](https://doi.org/10.1016/j.patcog.2026.113120)
- [144] X. Pu, J. Liu, Q. Chen, H. Shen, F. Xu, "PanoEarth: Scaling open-vocabulary panoptic segmentation in remote sensing images," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3672643. [DOI](https://doi.org/10.1109/TGRS.2026.3672643)
- [150] K. Chen, C. Liu, B. Chen, J. Zhang, Z. Zou, Z. Shi, "RSRefSeg 2: Decoupling referring remote sensing image segmentation with foundation models," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2025.3647535. [DOI](https://doi.org/10.1109/TGRS.2025.3647535)
- [151] Y. Xia, Z. Wu, H. Huang, H. Wang, Y. Liu, "Learning to adapt SAM3 for referring remote sensing image segmentation," IEEE GRSL, 2026. DOI: 10.1109/LGRS.2026.3751884. [DOI](https://doi.org/10.1109/LGRS.2026.3751884)
- [154] Q. Liu, T. Huang, J. Yang, W. Xiang, "VPRef: A cross-domain benchmark for referring remote sensing image segmentation," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3757857. [DOI](https://doi.org/10.1109/TGRS.2026.3757857)
- [155] C. Sun, H. Han, J. Li, Y. Song, B. Zhang, "Zero-shot referring remote sensing image segmentation with expert knowledge priors and hierarchical relational matching," IEEE GRSL, 2026. DOI: 10.1109/LGRS.2025.3645616. [DOI](https://doi.org/10.1109/LGRS.2025.3645616)
- [156] Y. Jiang, G. Deng, M. Xu, C. Ruan, J. Zhao, L. Huang, "GeoSelect: Spatial-program execution for training-free referring remote sensing image segmentation," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3734378. [DOI](https://doi.org/10.1109/TGRS.2026.3734378)
- [158] Y. Liu, Y. Li, Z. Li, M. Liu, G. Yang, "Explicit semantic transition modeling for open-vocabulary remote sensing change detection," IEEE TGRS, 2026. DOI: 10.1109/TGRS.2026.3737745. [DOI](https://doi.org/10.1109/TGRS.2026.3737745)
- [160] Y. Su, Y. Song, J. Chen, Z. Wen, "Seg2Change: Adapting open-vocabulary semantic segmentation model for remote sensing change detection," arXiv:2604.11231, 2026. [arXiv](https://arxiv.org/abs/2604.11231)
- [167] C. Jiang, C. Wang, F. Wu, et al., "SARCLIP: A multimodal foundation framework for SAR imagery via contrastive language-image pre-training," ISPRS J. Photogramm. Remote Sens., 2026. DOI: 10.1016/j.isprsjprs.2025.10.017. [DOI](https://doi.org/10.1016/j.isprsjprs.2025.10.017)
- [168] Y. Ji, C. Wang, J. Chen, et al., "MovSeg: Efficient adaptation of vision-language models for multispectral open-vocabulary segmentation," IEEE JSTARS, 2026. DOI: 10.1109/JSTARS.2026.3658442. [DOI](https://doi.org/10.1109/JSTARS.2026.3658442)
- [169] B. Wilson, A. Jacob, "Prototype quantisation for on-device open-vocabulary recognition: Protocols, pitfalls, and catalogue capacity," arXiv:2612.20510, 2026. [arXiv](https://arxiv.org/abs/2612.20510)
- [170] K. Li, X. Cao, Z. Jiang, D. Meng, "Advances in open vocabulary perception for remote sensing images," Journal of Image and Graphics, vol. 31, no. 7, pp. 2381–2407, 2026. DOI: 10.11834/jig.260163. [DOI](https://doi.org/10.11834/jig.260163)
- [171] zhangda1018 (GitHub user), "Towards open-vocabulary learning in remote sensing: A survey," paper list, GitHub repository zhangda1018/Awesome-Remote-Sensing-Open-Vocabulary-Learning, 2026, accessed 16 December 2026.
- [175] B. Li, H. Dong, D. Zhang, Z. Zhao, H. Sun, J. Gao, "Exploring efficient open-vocabulary segmentation in the remote sensing" (RSKT-Seg), AAAI, vol. 40, no. 8, pp. 5982–5991, 2026. DOI: 10.1609/aaai.v40i8.37521. arXiv:2509.12040. [arXiv](https://arxiv.org/abs/2509.12040) · [DOI](https://doi.org/10.1609/aaai.v40i8.37521)
- [176] K. Li, D. Wang, Y. Zhu, T. Wang, W. Ni, T. Lei, Q. Wang, X. Gao, "Training-free open-vocabulary visual grounding for remote sensing images and videos," arXiv:2606.16124, 2026. [arXiv](https://arxiv.org/abs/2606.16124)
- [177] R. Faulkenberry, S. Prasad, "DINO Soars: DINOv3 for open-vocabulary semantic segmentation of remote sensing imagery" (CAFe-DINO), CVPR Workshops, pp. 7781–7791, 2026. arXiv:2605.03175. [arXiv](https://arxiv.org/abs/2605.03175)
- [179] J. Hu, Y. Zhang, Z. Xia, Y. Zhou, S. Ji, "Hi-OPD: Hierarchy-aware open-prompt detection for remote sensing images," arXiv:2609.25584, 2026. [arXiv](https://arxiv.org/abs/2609.25584)
- [180] C. Zhao, H. Li, Y. Li, H. Liu, L. Zeng, "Standalone DINOv3 for training-free open-vocabulary semantic segmentation in remote sensing" (DinoSplat-OV), arXiv:2608.03023, 2026. [arXiv](https://arxiv.org/abs/2608.03023)
- [181] B. Blumenstiel, H. Devimeux, J. Jakubik, K. Schindler, "TerraMesh-Masks: Open-vocabulary segmentation for Earth observation," arXiv:2611.08081, 2026. [arXiv](https://arxiv.org/abs/2611.08081)
- [182] Z. Zhang, Y. Wan, J. Luo, R. Liu, X. Tong, W. Huang, Y. Cao, F. Ling, P. Zhuang, J. Li, H. Chen, Q. Yuan, "SciOVS: Benchmarking open-vocabulary segmentation for scientific applications in Earth observation," arXiv:2612.03538, 2026. [arXiv](https://arxiv.org/abs/2612.03538)
- [183] D. Christopoulos, B. Psomas, S. Spanos, V. Marsocci, V. Ntouskos, G. Tolias, K. Karantzalos, "Finding changes on Earth: Open-vocabulary change localization in Earth observation," arXiv:2612.13564, 2026. [arXiv](https://arxiv.org/abs/2612.13564)
- [202] B. Wilson, V. Bevin, K. R. Ragesh, M. Sanjay, S. Vineeth, P. V. Ananthakrishnan, V. Rishikesh, "What survives extreme compression? Vision-language embedding alignment at microcontroller scale," arXiv:2603.00136, 2026. [arXiv](https://arxiv.org/abs/2603.00136)

### 2025

- [3] N. Ravi, V. Gabeur, Y.-T. Hu, et al., "SAM 2: Segment anything in images and videos," ICLR, 2025. arXiv:2408.00714. [arXiv](https://arxiv.org/abs/2408.00714)
- [4] N. Carion, L. Gustafson, Y.-T. Hu, S. Debnath, R. Hu, et al., "SAM 3: Segment anything with concepts," arXiv:2511.16719, 2025. [arXiv](https://arxiv.org/abs/2511.16719)
- [14] O. Siméoni, H. V. Vo, M. Seitzer, et al., "DINOv3," arXiv:2508.10104, 2025. [arXiv](https://arxiv.org/abs/2508.10104)
- [26] Z. Li, W. Yu, D. Muhtar, X. Zhang, P. Xiao, P. Ghamisi, X. X. Zhu, "FarSLIP: Discovering effective CLIP adaptation for fine-grained remote sensing understanding," arXiv:2511.14901, 2025. [arXiv](https://arxiv.org/abs/2511.14901)
- [27] W. Chen, Y. Deng, J. Wei, J. Chen, J. Chen, Y. Feng, et al., "DGTRSD and DGTRSCLIP: A dual-granularity remote sensing image-text dataset and vision-language foundation model for alignment," IEEE JSTARS, 2025. DOI: 10.1109/JSTARS.2025.3625958. Preprint first released as LRSCLIP, arXiv:2503.19311. [arXiv](https://arxiv.org/abs/2503.19311) · [DOI](https://doi.org/10.1109/JSTARS.2025.3625958)
- [28] Q. Zhu, J. Lao, D. Ji, J. Luo, K. Wu, Y. Zhang, L. Ru, J. Wang, J. Chen, M. Yang, D. Liu, F. Zhao, "SkySense-O: Towards open-world remote sensing interpretation with vision-centric visual-language modeling," CVPR, pp. 14733–14744, 2025. DOI: 10.1109/CVPR52734.2025.01373. [DOI](https://doi.org/10.1109/CVPR52734.2025.01373)
- [32] X. Weng, C. Pang, G.-S. Xia, "Vision-language modeling meets remote sensing: Models, datasets and perspectives," IEEE GRSM, 2025. arXiv:2505.14361. [arXiv](https://arxiv.org/abs/2505.14361)
- [35] Y. Zhou, J. Li, C. Ou, D. Yan, H. Zhang, X. Xue, "Open-vocabulary object detection in UAV imagery: A review and future perspectives," Drones, vol. 9, no. 8, art. 557, 2025. DOI: 10.3390/drones9080557. arXiv:2507.13359. [arXiv](https://arxiv.org/abs/2507.13359) · [DOI](https://doi.org/10.3390/drones9080557)
- [39] J. Pan, Y. Liu, Y. Fu, M. Ma, J. Li, D. P. Paudel, L. Van Gool, X. Huang, "Locate anything on Earth: Advancing open-vocabulary object detection for remote sensing community," AAAI, 2025. arXiv:2408.09110. [arXiv](https://arxiv.org/abs/2408.09110)
- [41] Z. Huang, Y. Feng, S. Yang, Z. Liu, Q. Liu, Y. Wang, "OpenRSD: Towards open-prompts for object detection in remote sensing images," ICCV, 2025. arXiv:2503.06146. [arXiv](https://arxiv.org/abs/2503.06146)
- [48] K. Li, R. Liu, X. Cao, X. Bai, F. Zhou, D. Meng, Z. Wang, "SegEarth-OV: Towards training-free open-vocabulary segmentation for remote sensing images," CVPR, 2025. arXiv:2410.01768. [arXiv](https://arxiv.org/abs/2410.01768)
- [49] K. Li, S. Zhang, Y. Wang, Y. Deng, Z. Wang, D. Meng, X. Cao, "SegEarth-OV3: Exploring SAM 3 for open-vocabulary semantic segmentation in remote sensing images," arXiv:2512.08730, 2025. [arXiv](https://arxiv.org/abs/2512.08730)
- [50] C. Ye, Y. Zhuge, P. Zhang, "Towards open-vocabulary remote sensing image semantic segmentation," AAAI, 2025. DOI: 10.1609/aaai.v39i9.33022. arXiv:2412.19492. [arXiv](https://arxiv.org/abs/2412.19492) · [DOI](https://doi.org/10.1609/aaai.v39i9.33022)
- [51] S. Dutta, A. Vasim, S. Gole, H. Rezatofighi, B. Banerjee, "AerOSeg: Harnessing SAM for open-vocabulary segmentation in remote sensing images," CVPR Workshops, 2025. arXiv:2504.09203. [arXiv](https://arxiv.org/abs/2504.09203)
- [52] S. Huang, S. He, H. Qin, B. Wen, "SCORE: Scene context matters in open-vocabulary remote sensing instance segmentation," ICCV, 2025. arXiv:2507.12857. [arXiv](https://arxiv.org/abs/2507.12857)
- [57] D. Zhang, F. Liu, Q. Tang, "CorrCLIP: Reconstructing patch correlations in CLIP for open-vocabulary semantic segmentation," CVPR, 2025. arXiv:2411.10086. [arXiv](https://arxiv.org/abs/2411.10086)
- [62] A. Shabbir, M. Zumri, M. Bennamoun, F. S. Khan, S. Khan, "GeoPixel: Pixel grounding large multimodal model in remote sensing," ICML, 2025. arXiv:2501.13925. [arXiv](https://arxiv.org/abs/2501.13925)
- [70] Y. Zhu, L. Li, K. Chen, C. Liu, F. Zhou, Z. Shi, "Semantic-CD: Remote sensing image semantic change detection towards open-vocabulary setting," IGARSS, pp. 6388–6392, 2025.
- [72] Q. Ma, X. Lu, W. Liu, P. Duan, X. Kang, S. Li, "SARVLM: A vision language foundation model for semantic understanding in SAR imagery," arXiv:2510.22665, 2025. [arXiv](https://arxiv.org/abs/2510.22665)
- [102] C. Pang, X. Weng, J. Wu, et al., "VHM: Versatile and honest vision language model for remote sensing image analysis," AAAI, 2025. arXiv:2403.20213. [arXiv](https://arxiv.org/abs/2403.20213)
- [103] S. Soni, A. Dudhane, H. Debary, et al., "EarthDial: Turning multi-sensory Earth observations to interactive dialogues," CVPR, 2025. arXiv:2412.15190. [arXiv](https://arxiv.org/abs/2412.15190)
- [109] K. Li, X. Cao, R. Liu, S. Wang, Z. Jiang, Z. Wang, D. Meng, "Annotation-free open-vocabulary segmentation for remote-sensing images," arXiv:2508.18067, 2025. [arXiv](https://arxiv.org/abs/2508.18067)
- [111] S. Chen, K. Wang, W. Pang, R. Yang, Z. Chen, R. Gao, A. K. H. Lau, D. Gu, C. Zhang, C. Li, "OSDA: A framework for open-set discovery and automatic interpretation of land-cover in remote sensing imagery," arXiv:2509.18693v1, 2025 (later versions retitled). [arXiv](https://arxiv.org/abs/2509.18693)
- [114] Q. Zhang, D. Wang, X. Yu, "RLita: A region-level image-text alignment method for remote sensing foundation model," Remote Sensing, vol. 17, 2025. DOI: 10.3390/rs17101661. [DOI](https://doi.org/10.3390/rs17101661)
- [117] V. Zermatten, J. Castillo-Navarro, D. Marcos, D. Tuia, "Learning transferable land cover semantics for open vocabulary interactions with remote sensing images," ISPRS J. Photogramm. Remote Sens., 2025. DOI: 10.1016/j.isprsjprs.2025.01.006. [DOI](https://doi.org/10.1016/j.isprsjprs.2025.01.006)
- [119] J. Xie, G. Wang, T. Zhang, et al., "LLaMA-Unidetector: An LLaMA-based universal framework for open-vocabulary object detection in remote sensing imagery," IEEE TGRS, 2025. DOI: 10.1109/TGRS.2025.3564332. [DOI](https://doi.org/10.1109/TGRS.2025.3564332)
- [120] J. Gu, L. Fan, J. Zhao, X. Cao, "CoseDet: Open-vocabulary remote sensing object detection with contextual semantic information," IEEE JSTARS, 2025. DOI: 10.1109/JSTARS.2025.3622239. [DOI](https://doi.org/10.1109/JSTARS.2025.3622239)
- [121] S. Wang, Y. Song, J. Xiang, Y. Chen, P. Zhong, R. Fu, "Mask-guided teacher-student learning for open-vocabulary object detection in remote sensing images," Remote Sensing, vol. 17, 2025. DOI: 10.3390/rs17193385. [DOI](https://doi.org/10.3390/rs17193385)
- [134] Q. Cao, Y. Chen, C. Ma, X. Yang, "Open-vocabulary high-resolution remote sensing image semantic segmentation," IEEE TGRS, 2025. DOI: 10.1109/TGRS.2025.3559557. [DOI](https://doi.org/10.1109/TGRS.2025.3559557)
- [135] X. Zhang, C. Zhou, J. Huang, L. Zhang, "TPOV-Seg: Textually enhanced prompt tuning of vision-language models for open-vocabulary remote sensing semantic segmentation," IEEE TGRS, 2025. DOI: 10.1109/TGRS.2025.3624767. [DOI](https://doi.org/10.1109/TGRS.2025.3624767)
- [136] K. An, Y. Wang, L. Chen, "Soft-guided open-vocabulary semantic segmentation of remote sensing images," IEEE TGRS, 2025. DOI: 10.1109/TGRS.2025.3628336. [DOI](https://doi.org/10.1109/TGRS.2025.3628336)
- [137] W. Wang, A. Xiao, W. He, H. Zhu, L. Xiao, "Text-to-image activation for open-vocabulary semantic segmentation in remote sensing," IEEE TGRS, 2025. DOI: 10.1109/TGRS.2025.3619504. [DOI](https://doi.org/10.1109/TGRS.2025.3619504)
- [140] J. Wu, J. Shi, Z. Zhao, Z. Liu, R. Zhi, "FreeMix: Open-vocabulary domain generalization of remote-sensing images for semantic segmentation," Remote Sensing, vol. 17, 2025. DOI: 10.3390/rs17081357. [DOI](https://doi.org/10.3390/rs17081357)
- [142] F. Li, Z. Zhang, X. Wang, X. Wang, Y. Xu, "Bridging vision foundation and vision-language models for open-vocabulary semantic segmentation of UAV imagery," Remote Sensing, vol. 17, 2025. DOI: 10.3390/rs17223704. [DOI](https://doi.org/10.3390/rs17223704)
- [143] B. Huang, J. Li, W. Luan, J. Tan, C. Li, L. Huang, "Expanding open-vocabulary understanding for UAV aerial imagery: A vision-language framework to semantic segmentation," Drones, vol. 9, 2025. DOI: 10.3390/drones9020155. [DOI](https://doi.org/10.3390/drones9020155)
- [147] Z. Hu, K. Gao, X. Zhang, et al., "Efficient Grounding DINO: Efficient cross-modality fusion and efficient label assignment for visual grounding in remote sensing," IEEE TGRS, 2025. DOI: 10.1109/TGRS.2025.3536015. [DOI](https://doi.org/10.1109/TGRS.2025.3536015)
- [148] S. Choudhury, P. Kurkure, B. Banerjee, "Improving visual grounding in remote sensing images with adaptive modality guidance," ISPRS J. Photogramm. Remote Sens., 2025. DOI: 10.1016/j.isprsjprs.2025.02.031. [DOI](https://doi.org/10.1016/j.isprsjprs.2025.02.031)
- [149] S. Lei, X. Xiao, T. Zhang, H.-C. Li, Z. Shi, Q. Zhu, "Exploring fine-grained image-text alignment for referring remote sensing image segmentation," IEEE TGRS, 2025. DOI: 10.1109/TGRS.2024.3522293. [DOI](https://doi.org/10.1109/TGRS.2024.3522293)
- [152] W. Mi, J. Wang, F. Zhuang, N. Zheng, "GRRSIS: Generalized referring remote sensing image segmentation," IEEE TGRS, 2025. DOI: 10.1109/TGRS.2025.3639131. [DOI](https://doi.org/10.1109/TGRS.2025.3639131)
- [153] X. Lu, L. Sun, L. Li, et al., "RRSECS: Referring remote sensing expression comprehension and segmentation," IEEE GRSM, 2025. DOI: 10.1109/MGRS.2025.3574685. [DOI](https://doi.org/10.1109/MGRS.2025.3574685)
- [157] Y. Zhuang, C. Huo, H. Yu, D. Wu, "OV-CD: Open vocabulary change detection for VHR remote sensing images," IGARSS, pp. 8147–8151, 2025.
- [159] Z. Zhu, B. Yang, "UniVCD: A new method for unsupervised change detection in the open-vocabulary era," arXiv:2512.13089, 2025. [arXiv](https://arxiv.org/abs/2512.13089)
- [161] X. Ma, S. Feng, B. Zhang, B. Wang, "ViLaCD-R1: A vision-language framework for semantic change detection in remote sensing," arXiv:2512.23244, 2025. [arXiv](https://arxiv.org/abs/2512.23244)
- [162] X. Zhang, D. Li, X. Dong, T. Wu, H. Yu, J. Wang, Q. Li, X. Li, "UniChange: Unifying change detection with multimodal large language model," arXiv:2511.02607, 2025. [arXiv](https://arxiv.org/abs/2511.02607)
- [164] Y. Qin, J. Chen, C. Wang, C. Pan, "BiSAM-CD: Zero-shot remote sensing change detection via bidirectional temporal memory in SAM2," IEEE TGRS, vol. 63, 2025.
- [165] Y. Zan, S. Ji, S. Chao, M. Luo, "Open-vocabulary generative vision-language models for creating a large-scale remote sensing change detection dataset," ISPRS J. Photogramm. Remote Sens., 2025. DOI: 10.1016/j.isprsjprs.2025.04.023. [DOI](https://doi.org/10.1016/j.isprsjprs.2025.04.023)
- [166] P. Wang, Z. Lu, Y. Li, B. Ding, D. Zhang, "SARCLIP: The first vision-language foundation model for SAR image," IEEE TGRS, 2025. DOI: 10.1109/TGRS.2025.3630131. [DOI](https://doi.org/10.1109/TGRS.2025.3630131)
- [174] Z. Huang, H. Yan, Q. Zhan, S. Yang, M. Zhang, C. Zhang, Y. Lei, Z. Liu, Q. Liu, Y. Wang, "A survey on remote sensing foundation models: From vision to multimodality," arXiv:2503.22081, 2025. [arXiv](https://arxiv.org/abs/2503.22081)
- [178] H. Li, W. Guo, H. Wu, M. Wu, J. Zhang, Q. Zhu, Y. Liu, X. Huang, C. Tao, "Remote sensing image intelligent interpretation with the language-centered perspective: Principles, methods and challenges," arXiv:2508.06832, 2025. [arXiv](https://arxiv.org/abs/2508.06832)
- [187] S. Fu, Q. Yang, Q. Mo, J. Yan, X. Wei, J. Meng, X. Xie, W.-S. Zheng, "LLMDet: Learning strong open-vocabulary object detectors under the supervision of large language models," CVPR, 2025. arXiv:2501.18954. [arXiv](https://arxiv.org/abs/2501.18954)
- [188] A. Wang, L. Liu, H. Chen, Z. Lin, J. Han, G. Ding, "YOLOE: Real-time seeing anything," ICCV, 2025. DOI: 10.1109/ICCV51701.2025.02280. arXiv:2503.07465. [arXiv](https://arxiv.org/abs/2503.07465) · [DOI](https://doi.org/10.1109/ICCV51701.2025.02280)
- [190] S. Huang, S. He, B. Wen, "ZoRI: Towards discriminative zero-shot remote sensing instance segmentation," AAAI, vol. 39, no. 4, pp. 3724–3732, 2025. DOI: 10.1609/aaai.v39i4.32388. [DOI](https://doi.org/10.1609/aaai.v39i4.32388)

### 2024

- [5] S. Liu, Z. Zeng, T. Ren, et al., "Grounding DINO: Marrying DINO with grounded pre-training for open-set object detection," ECCV, 2024. arXiv:2303.05499. [arXiv](https://arxiv.org/abs/2303.05499)
- [9] T. Cheng, L. Song, Y. Ge, et al., "YOLO-World: Real-time open-vocabulary object detection," CVPR, 2024. arXiv:2401.17270. [arXiv](https://arxiv.org/abs/2401.17270)
- [13] M. Oquab, T. Darcet, T. Moutakanni, et al., "DINOv2: Learning robust visual features without supervision," TMLR, 2024. arXiv:2304.07193. [arXiv](https://arxiv.org/abs/2304.07193)
- [16] F. Wang, J. Mei, A. Yuille, "SCLIP: Rethinking self-attention for dense vision-language inference," ECCV, 2024. arXiv:2312.01597. [arXiv](https://arxiv.org/abs/2312.01597)
- [17] M. Lan, C. Chen, Y. Ke, X. Wang, L. Feng, W. Zhang, "ClearCLIP: Decomposing CLIP representations for dense vision-language inference," ECCV, 2024. arXiv:2407.12442. [arXiv](https://arxiv.org/abs/2407.12442)
- [18] M. Lan, C. Chen, Y. Ke, X. Wang, L. Feng, W. Zhang, "ProxyCLIP: Proxy attention improves CLIP for open-vocabulary segmentation," ECCV, 2024. arXiv:2408.04883. [arXiv](https://arxiv.org/abs/2408.04883)
- [19] S. Cho, H. Shin, S. Hong, et al., "CAT-Seg: Cost aggregation for open-vocabulary semantic segmentation," CVPR, 2024. arXiv:2303.11797. [arXiv](https://arxiv.org/abs/2303.11797)
- [20] C. Zhu, L. Chen, "A survey on open-vocabulary detection and segmentation: Past, present, and future," IEEE TPAMI, 2024. arXiv:2307.09220. [arXiv](https://arxiv.org/abs/2307.09220)
- [21] J. Wu, X. Li, S. Xu, et al., "Towards open vocabulary learning: A survey," IEEE TPAMI, 2024. arXiv:2306.15880. [arXiv](https://arxiv.org/abs/2306.15880)
- [22] F. Liu, D. Chen, Z. Guan, X. Zhou, J. Zhu, Q. Ye, L. Fu, J. Zhou, "RemoteCLIP: A vision language foundation model for remote sensing," IEEE TGRS, 2024. DOI: 10.1109/TGRS.2024.3390838. arXiv:2306.11029. [arXiv](https://arxiv.org/abs/2306.11029) · [DOI](https://doi.org/10.1109/TGRS.2024.3390838)
- [23] Z. Zhang, T. Zhao, Y. Guo, J. Yin, "RS5M and GeoRSCLIP: A large scale vision-language dataset and a large vision-language model for remote sensing," IEEE TGRS, 2024. DOI: 10.1109/TGRS.2024.3449154. arXiv:2306.11300. [arXiv](https://arxiv.org/abs/2306.11300) · [DOI](https://doi.org/10.1109/TGRS.2024.3449154)
- [24] Z. Wang, R. Prabha, T. Huang, J. Wu, R. Rajagopal, "SkyScript: A large and semantically diverse vision-language dataset for remote sensing," AAAI, 2024. arXiv:2312.12856. [arXiv](https://arxiv.org/abs/2312.12856)
- [25] U. Mall, C. P. Phoo, M. K. Liu, C. Vondrick, B. Hariharan, K. Bala, "Remote sensing vision-language foundation models without annotations via ground remote alignment," ICLR, 2024. arXiv:2312.06960. [arXiv](https://arxiv.org/abs/2312.06960)
- [29] X. Guo, J. Lao, B. Dang, et al., "SkySense: A multi-modal remote sensing foundation model towards universal interpretation for Earth observation imagery," CVPR, 2024. arXiv:2312.10115. [arXiv](https://arxiv.org/abs/2312.10115)
- [30] K. Kuckreja, M. S. Danish, M. Naseer, A. Das, S. Khan, F. S. Khan, "GeoChat: Grounded large vision-language model for remote sensing," CVPR, 2024. arXiv:2311.15826. [arXiv](https://arxiv.org/abs/2311.15826)
- [31] X. Li, C. Wen, Y. Hu, Z. Yuan, X. X. Zhu, "Vision-language models in remote sensing: Current progress and future trends," IEEE GRSM, 2024. arXiv:2305.05726. [arXiv](https://arxiv.org/abs/2305.05726)
- [36] Y. Li, W. Guo, X. Yang, N. Liao, et al., "Toward open vocabulary aerial object detection with CLIP-activated student-teacher learning," ECCV, 2024. arXiv:2311.11646. [arXiv](https://arxiv.org/abs/2311.11646)
- [38] Z. Zang, C. Lin, C. Tang, T. Wang, J. Lv, "Zero-shot aerial object detection with visual description regularization," AAAI, 2024. arXiv:2402.18233. [arXiv](https://arxiv.org/abs/2402.18233)
- [40] G. Wei, X. Yuan, Y. Liu, Z. Shang, X. Xue, P. Wang, K. Yao, C. Zhao, H. Zhang, R. Xiao, "RT-OVAD: Real-time open-vocabulary aerial object detection via image-text collaboration," arXiv:2408.12246, 2024. [arXiv](https://arxiv.org/abs/2408.12246)
- [59] Z. Yuan, L. Mou, Y. Hua, X. X. Zhu, "RRSIS: Referring remote sensing image segmentation," IEEE TGRS, 2024. DOI: 10.1109/TGRS.2024.3369720. arXiv:2306.08625. [arXiv](https://arxiv.org/abs/2306.08625) · [DOI](https://doi.org/10.1109/TGRS.2024.3369720)
- [60] S. Liu, Y. Ma, X. Zhang, H. Wang, J. Ji, X. Sun, R. Ji, "Rotated multi-scale interaction network for referring remote sensing image segmentation," CVPR, 2024. arXiv:2312.12470. [arXiv](https://arxiv.org/abs/2312.12470)
- [61] Y. Zhou, M. Lan, X. Li, L. Feng, Y. Ke, X. Jiang, Q. Li, X. Yang, W. Zhang, "GeoGround: A unified large vision-language model for remote sensing visual grounding," arXiv:2411.11904, 2024. [arXiv](https://arxiv.org/abs/2411.11904)
- [64] X. Li, J. Ding, M. Elhoseiny, "VRSBench: A versatile vision-language benchmark dataset for remote sensing image understanding," NeurIPS Datasets and Benchmarks, 2024. arXiv:2406.12384. [arXiv](https://arxiv.org/abs/2406.12384)
- [77] Z. Tan, Z. Jiang, Z. Yuan, H. Zhang, "OPODet: Toward open world potential oriented object detection in remote sensing images," IEEE TGRS, vol. 62, 2024. DOI: 10.1109/TGRS.2024.3481951. [DOI](https://doi.org/10.1109/TGRS.2024.3481951)
- [100] Z. Xiong, Y. Wang, F. Zhang, et al., "Neural plasticity-inspired multimodal foundation model for Earth observation" (DOFA), arXiv:2403.15356, 2024. [arXiv](https://arxiv.org/abs/2403.15356)
- [101] D. Muhtar, Z. Li, F. Gu, X. Zhang, P. Xiao, "LHRS-Bot: Empowering remote sensing with VGI-enhanced large multimodal language model," ECCV, 2024. arXiv:2402.02544. [arXiv](https://arxiv.org/abs/2402.02544)
- [104] T. Ren, S. Liu, A. Zeng, et al., "Grounded SAM: Assembling open-world models for diverse visual tasks," arXiv:2401.14159, 2024. [arXiv](https://arxiv.org/abs/2401.14159)
- [108] Z. Zheng, Y. Zhong, L. Zhang, S. Ermon, "Segment any change," NeurIPS, 2024. arXiv:2402.01188. [arXiv](https://arxiv.org/abs/2402.01188)
- [145] K. Li, D. Wang, H. Xu, H. Zhong, C. Wang, "Language-guided progressive attention for visual grounding in remote sensing images," IEEE TGRS, 2024. DOI: 10.1109/TGRS.2024.3423663. [DOI](https://doi.org/10.1109/TGRS.2024.3423663)
- [146] C. Li, W. Zhang, H. Bi, et al., "Injecting linguistic into visual backbone: Query-aware multimodal fusion network for remote sensing visual grounding," IEEE TGRS, 2024. DOI: 10.1109/TGRS.2024.3450303. [DOI](https://doi.org/10.1109/TGRS.2024.3450303)
- [163] S. Dong, L. Wang, B. Du, X. Meng, "ChangeCLIP: Remote sensing change detection with multimodal vision-language representation learning," ISPRS J. Photogramm. Remote Sens., vol. 208, pp. 53–69, 2024.
- [172] Y. Zhou, Z. Zhong, L. Feng, W. Zhang, X. Jiang, J. Yan, X. Yang, "Towards vision-language geo-foundation model: A survey," arXiv:2406.09385, 2024. [arXiv](https://arxiv.org/abs/2406.09385)
- [173] A. Xiao, W. Xuan, J. Wang, J. Huang, D. Tao, S. Lu, N. Yokoya, "Foundation models for remote sensing and Earth observation: A survey," arXiv:2410.16602, 2024. [arXiv](https://arxiv.org/abs/2410.16602)
- [184] C. Yan, X. Chang, M. Luo, H. Liu, X. Zhang, Q. Zheng, "Semantics-guided contrastive network for zero-shot object detection" (ContrastZSD), IEEE TPAMI, vol. 46, no. 3, pp. 1530–1544, 2024. DOI: 10.1109/TPAMI.2021.3140070. arXiv:2109.06062. [arXiv](https://arxiv.org/abs/2109.06062) · [DOI](https://doi.org/10.1109/TPAMI.2021.3140070)
- [186] W. Bousselham, F. Petersen, V. Ferrari, H. Kuehne, "Grounding everything: Emerging localization properties in vision-language transformers" (GEM), CVPR, 2024. DOI: 10.1109/CVPR52733.2024.00367. arXiv:2312.00878. [arXiv](https://arxiv.org/abs/2312.00878) · [DOI](https://doi.org/10.1109/CVPR52733.2024.00367)

### 2023

- [2] A. Kirillov, E. Mintun, N. Ravi, et al., "Segment anything," ICCV, 2023. arXiv:2304.02643. [arXiv](https://arxiv.org/abs/2304.02643)
- [8] M. Minderer, A. Gritsenko, N. Houlsby, "Scaling open-vocabulary object detection," NeurIPS, 2023. arXiv:2306.09683. [arXiv](https://arxiv.org/abs/2306.09683)
- [58] Y. Zhan, Z. Xiong, Y. Yuan, "RSVG: Exploring data and models for visual grounding on remote sensing data," IEEE TGRS, 2023. arXiv:2210.12634. [arXiv](https://arxiv.org/abs/2210.12634)
- [86] J. Xia, N. Yokoya, B. Adriano, C. Broni-Bediako, "OpenEarthMap: A benchmark dataset for global high-resolution land cover mapping," WACV, 2023. arXiv:2210.10732. [arXiv](https://arxiv.org/abs/2210.10732)
- [99] J. Jakubik, S. Roy, C. E. Phillips, et al., "Foundation models for generalist geospatial artificial intelligence" (Prithvi), arXiv:2310.18660, 2023. [arXiv](https://arxiv.org/abs/2310.18660)
- [185] S. Wu, W. Zhang, S. Jin, W. Liu, C. C. Loy, "Aligning bag of regions for open-vocabulary object detection" (BARON), CVPR, 2023. DOI: 10.1109/CVPR52729.2023.01464. arXiv:2302.13996. [arXiv](https://arxiv.org/abs/2302.13996) · [DOI](https://doi.org/10.1109/CVPR52729.2023.01464)
- [189] Q. Yu, J. He, X. Deng, X. Shen, L.-C. Chen, "Convolutions die hard: Open-vocabulary segmentation with single frozen convolutional CLIP" (FC-CLIP), NeurIPS, 2023. arXiv:2308.02487. [arXiv](https://arxiv.org/abs/2308.02487)
- [196] W. Cai, K. Jin, J. Hou, C. Guo, L. Wu, W. Yang, "VDD: Varied drone dataset for semantic segmentation," arXiv:2305.13608, 2023. [arXiv](https://arxiv.org/abs/2305.13608)

### 2022

- [6] L. H. Li, P. Zhang, H. Zhang, et al., "Grounded language-image pre-training," CVPR, 2022. arXiv:2112.03857. [arXiv](https://arxiv.org/abs/2112.03857)
- [7] M. Minderer, A. Gritsenko, A. Stone, et al., "Simple open-vocabulary object detection with vision transformers," ECCV, 2022. arXiv:2205.06230. [arXiv](https://arxiv.org/abs/2205.06230)
- [10] X. Gu, T.-Y. Lin, W. Kuo, Y. Cui, "Open-vocabulary object detection via vision and language knowledge distillation," ICLR, 2022. arXiv:2104.13921. [arXiv](https://arxiv.org/abs/2104.13921)
- [11] X. Zhou, R. Girdhar, A. Joulin, P. Krähenbühl, I. Misra, "Detecting twenty-thousand classes using image-level supervision," ECCV, 2022. arXiv:2201.02605. [arXiv](https://arxiv.org/abs/2201.02605)
- [12] Y. Zang, W. Li, K. Zhou, C. Huang, C. C. Loy, "Open-vocabulary DETR with conditional matching," ECCV, 2022. arXiv:2203.11876. [arXiv](https://arxiv.org/abs/2203.11876)
- [15] C. Zhou, C. C. Loy, B. Dai, "Extract free dense labels from CLIP," ECCV, 2022. arXiv:2112.01071. [arXiv](https://arxiv.org/abs/2112.01071)
- [47] P. Huang, J. Han, D. Cheng, D. Zhang, "Robust region feature synthesizer for zero-shot object detection," CVPR, pp. 7622–7631, 2022. DOI: 10.1109/CVPR52688.2022.00747. [DOI](https://doi.org/10.1109/CVPR52688.2022.00747)
- [81] J. Ding, N. Xue, G.-S. Xia, et al., "Object detection in aerial images: A large-scale benchmark and challenges," IEEE TPAMI, 2022. arXiv:2102.12219. [arXiv](https://arxiv.org/abs/2102.12219)
- [83] X. Sun, P. Wang, Z. Yan, et al., "FAIR1M: A benchmark dataset for fine-grained object recognition in high-resolution remote sensing imagery," ISPRS J. Photogramm. Remote Sens., 2022. arXiv:2103.05569. [arXiv](https://arxiv.org/abs/2103.05569)
- [91] Z. Yuan, W. Zhang, K. Fu, X. Li, C. Deng, H. Wang, X. Sun, "Exploring a fine-grained multiscale method for cross-modal remote sensing image retrieval," IEEE TGRS, vol. 60, 2022. DOI: 10.1109/TGRS.2021.3078451. [DOI](https://doi.org/10.1109/TGRS.2021.3078451)
- [95] K. Yang, G.-S. Xia, Z. Liu, et al., "Asymmetric Siamese networks for semantic change detection in aerial images," IEEE TGRS, 2022. arXiv:2010.05687. [arXiv](https://arxiv.org/abs/2010.05687)
- [98] Y. Cong, S. Khanna, C. Meng, et al., "SatMAE: Pre-training transformers for temporal and multi-spectral satellite imagery," NeurIPS, 2022. arXiv:2207.08051. [arXiv](https://arxiv.org/abs/2207.08051)

### 2021

- [1] A. Radford, J. W. Kim, C. Hallacy, et al., "Learning transferable visual models from natural language supervision," ICML, 2021. arXiv:2103.00020. [arXiv](https://arxiv.org/abs/2103.00020)
- [74] K. J. Joseph, S. Khan, F. S. Khan, V. N. Balasubramanian, "Towards open world object detection," CVPR, 2021. arXiv:2103.02603. [arXiv](https://arxiv.org/abs/2103.02603)
- [85] J. Wang, Z. Zheng, A. Ma, X. Lu, Y. Zhong, "LoveDA: A remote sensing land-cover dataset for domain adaptive semantic segmentation," NeurIPS Datasets and Benchmarks, 2021. arXiv:2110.08733. [arXiv](https://arxiv.org/abs/2110.08733)
- [92] P. Zhu, L. Wen, D. Du, et al., "Detection and tracking meet drones challenge," IEEE TPAMI, 2021. arXiv:2001.06303. [arXiv](https://arxiv.org/abs/2001.06303)
- [96] L. Shen, Y. Lu, H. Chen, et al., "S2Looking: A satellite side-looking dataset for building change detection," Remote Sensing, 2021. arXiv:2107.09244. [arXiv](https://arxiv.org/abs/2107.09244)
- [200] Y. Long, G.-S. Xia, S. Li, W. Yang, M. Y. Yang, X. X. Zhu, L. Zhang, D. Li, "On creating benchmark dataset for aerial image interpretation: Reviews, guidances, and Million-AID," IEEE JSTARS, vol. 14, pp. 4205–4230, 2021. DOI: 10.1109/JSTARS.2021.3070368. [DOI](https://doi.org/10.1109/JSTARS.2021.3070368)

### 2020

- [79] K. Li, G. Wan, G. Cheng, L. Meng, J. Han, "Object detection in optical remote sensing images: A survey and a new benchmark," ISPRS J. Photogramm. Remote Sens., 2020. arXiv:1909.00133. [arXiv](https://arxiv.org/abs/1909.00133)
- [93] H. Chen, Z. Shi, "A spatial-temporal attention-based method and a new dataset for remote sensing image change detection," Remote Sensing, vol. 12, no. 10, art. 1662, 2020. DOI: 10.3390/rs12101662. [DOI](https://doi.org/10.3390/rs12101662)
- [97] Y. Lyu, G. Vosselman, G.-S. Xia, A. Yilmaz, M. Y. Yang, "UAVid: A semantic segmentation dataset for UAV imagery," ISPRS J. Photogramm. Remote Sens., 2020. arXiv:1810.10438. [arXiv](https://arxiv.org/abs/1810.10438)
- [197] C. Zhang, P. Yue, D. Tapete, L. Jiang, B. Shangguan, L. Huang, G. Liu, "A deeply supervised image fusion network for change detection in high resolution bi-temporal remote sensing images" (DSIFN), ISPRS J. Photogramm. Remote Sens., vol. 166, pp. 183–200, 2020. DOI: 10.1016/j.isprsjprs.2020.06.003. [DOI](https://doi.org/10.1016/j.isprsjprs.2020.06.003)
- [199] H. Li, X. Dou, C. Tao, Z. Wu, J. Chen, J. Peng, M. Deng, L. Zhao, "RSI-CB: A large-scale remote sensing image classification benchmark using crowdsourced data," Sensors, vol. 20, no. 6, art. 1594, 2020. DOI: 10.3390/s20061594. arXiv:1705.10450. [arXiv](https://arxiv.org/abs/1705.10450) · [DOI](https://doi.org/10.3390/s20061594)

### 2019

- [84] S. W. Zamir, A. Arora, A. Gupta, et al., "iSAID: A large-scale dataset for instance segmentation in aerial images," CVPR Workshops, 2019. arXiv:1905.12886. [arXiv](https://arxiv.org/abs/1905.12886)
- [89] P. Helber, B. Bischke, A. Dengel, D. Borth, "EuroSAT: A novel dataset and deep learning benchmark for land use and land cover classification," IEEE JSTARS, 2019. arXiv:1709.00029. [arXiv](https://arxiv.org/abs/1709.00029)
- [94] S. Ji, S. Wei, M. Lu, "Fully convolutional networks for multisource building extraction from an open aerial and satellite imagery data set," IEEE TGRS, vol. 57, no. 1, pp. 574–586, 2019. DOI: 10.1109/TGRS.2018.2858817. [DOI](https://doi.org/10.1109/TGRS.2018.2858817)

### 2018

- [80] G.-S. Xia, X. Bai, J. Ding, et al., "DOTA: A large-scale dataset for object detection in aerial images," CVPR, 2018. arXiv:1711.10398. [arXiv](https://arxiv.org/abs/1711.10398)
- [82] D. Lam, R. Kuzma, K. McGee, et al., "xView: Objects in context in overhead imagery," arXiv:1802.07856, 2018. [arXiv](https://arxiv.org/abs/1802.07856)
- [90] X. Lu, B. Wang, X. Zheng, X. Li, "Exploring models and data for remote sensing image caption generation," IEEE TGRS, 2018. arXiv:1712.07835. [arXiv](https://arxiv.org/abs/1712.07835)
- [195] Y. Chen, Y. Wang, P. Lu, Y. Chen, G. Wang, "Large-scale structure from motion with semantic constraints of aerial images" (UDD), PRCV, pp. 347–359, 2018. DOI: 10.1007/978-3-030-03398-9_30. [DOI](https://doi.org/10.1007/978-3-030-03398-9_30)
- [198] W. Zhou, S. Newsam, C. Li, Z. Shao, "PatternNet: A benchmark dataset for performance evaluation of remote sensing image retrieval," ISPRS J. Photogramm. Remote Sens., vol. 145, pp. 197–209, 2018. DOI: 10.1016/j.isprsjprs.2018.01.004. arXiv:1706.03424. [arXiv](https://arxiv.org/abs/1706.03424) · [DOI](https://doi.org/10.1016/j.isprsjprs.2018.01.004)
- [201] G. Christie, N. Fendley, J. Wilson, R. Mukherjee, "Functional map of the world" (fMoW), CVPR, pp. 6172–6180, 2018. DOI: 10.1109/CVPR.2018.00646. arXiv:1711.07846. [arXiv](https://arxiv.org/abs/1711.07846) · [DOI](https://doi.org/10.1109/CVPR.2018.00646)

### 2017

- [87] G. Cheng, J. Han, X. Lu, "Remote sensing image scene classification: Benchmark and state of the art," Proc. IEEE, 2017. arXiv:1703.00121. [arXiv](https://arxiv.org/abs/1703.00121)
- [88] G.-S. Xia, J. Hu, F. Hu, et al., "AID: A benchmark data set for performance evaluation of aerial scene classification," IEEE TGRS, 2017. arXiv:1608.05167. [arXiv](https://arxiv.org/abs/1608.05167)
- [192] Z. Liu, L. Yuan, L. Weng, Y. Yang, "A high resolution optical satellite image dataset for ship recognition and some new baselines" (HRSC2016), ICPRAM, pp. 324–331, 2017. DOI: 10.5220/0006120603240331. [DOI](https://doi.org/10.5220/0006120603240331)
- [193] J. Li, C. Qu, J. Shao, "Ship detection in SAR images based on an improved faster R-CNN" (SSDD), BIGSARDATA, pp. 1–6, 2017. DOI: 10.1109/BIGSARDATA.2017.8124934. [DOI](https://doi.org/10.1109/BIGSARDATA.2017.8124934)

### 2014

- [191] G. Cheng, J. Han, P. Zhou, L. Guo, "Multi-class geospatial object detection and geographic image classification based on collection of part detectors" (NWPU VHR-10), ISPRS J. Photogramm. Remote Sens., vol. 98, pp. 119–132, 2014. DOI: 10.1016/j.isprsjprs.2014.10.002. [DOI](https://doi.org/10.1016/j.isprsjprs.2014.10.002)

### 2012

- [194] F. Rottensteiner, G. Sohn, J. Jung, M. Gerke, C. Baillard, S. Benitez, U. Breitkopf, "The ISPRS benchmark on urban object classification and 3D building reconstruction" (Potsdam and Vaihingen), ISPRS Annals Photogramm. Remote Sens. Spatial Inf. Sci., vol. I-3, pp. 293–298, 2012. DOI: 10.5194/isprsannals-I-3-293-2012. [DOI](https://doi.org/10.5194/isprsannals-I-3-293-2012)

## License

Released under the MIT License. See [LICENSE](LICENSE).
