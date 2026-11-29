# Third-party notices

## Task images

The task gallery includes attributed, display-sized images and model outputs for the sources below. Enhancement compares a low-dose abdominal CT slice with the saved denoised result. Report generation pairs a frontal chest radiograph with the saved model impression. The VQA example shows the preview’s MedXpertQA-MM image pair and the model-selected answer. [MedXpertQA dataset and MIT license](https://huggingface.co/datasets/TsinghuaC3I/MedXpertQA).

| Task | Source and credit | Displayed example |
| --- | --- | --- |
| 001_Enh_LDCT | McCollough et al., [AAPM Low Dose CT Grand Challenge](https://doi.org/10.1002/mp.12345), Mayo Clinic/AAPM. [Dataset](https://www.aapm.org/GrandChallenge/LowDoseCT/). | Low-dose CT input and denoised output at the same display window. |
| 002_Cls_HAM10000 | Tschandl, Rosendahl and Kittler, [HAM10000](https://doi.org/10.1038/sdata.2018.161). Dataset: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). | ISIC_00000001, one dermoscopy input. |
| 003_Syn_MSD | Antonelli et al., [Medical Segmentation Decathlon](https://doi.org/10.1038/s41467-022-30695-9), pancreas task. Dataset and this display derivative: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). | MSDPSR_0001, a coronal slice of the benchmark's degraded input volume. |
| 004_Det_WRI-DX | Nagy et al., [GRAZPEDWRI-DX](https://doi.org/10.1038/s41597-022-01328-z), Medical University of Graz. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). | GRAZPEDWRI_00000001, one pediatric wrist input radiograph. |
| 005_Seg_TS | Wasserthal et al., [TotalSegmentator](https://doi.org/10.1148/ryai.230024). [Dataset](https://zenodo.org/records/10047263), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). | TSG_00000001, a coronal input CT slice. |
| 006_Rep_CXP | Chambon et al., [CheXpert Plus](https://arxiv.org/abs/2405.19538), Stanford AIMI. [Dataset access and terms](https://aimi.stanford.edu/datasets/chexpert-plus). | Frontal chest X-ray and model-generated impression. |

Display derivatives use CT windows, rescaling, false-color predicted masks and overlays. Images retain the applicable source licenses. The teaser compares participant predictions.

MedXpertQA MIT notice: Copyright (c) 2025 TsinghuaC3I. Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: the above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Provider icons

Provider SVG icons embedded in `data.json` are from
[`@lobehub/icons-static-svg` 1.91.0](https://github.com/lobehub/lobe-icons).

MIT License

Copyright (c) 2023 LobeHub

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

OpenAI, Anthropic, DeepSeek, Gemini, NVIDIA, Qwen, Z.ai and MiniMax icons were reused from the AutoMedBench Lite Space at revision f4bc842e8a8e683d75a083ff1782c53719c5a391. Grok and Kimi SVGs were retrieved from the same LobeHub project on 2026-11-06. Brand marks belong to their respective owners. The VERA mark is an original project monogram for this preview, not an official provider logo.
