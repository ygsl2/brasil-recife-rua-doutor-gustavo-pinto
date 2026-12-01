# Brasil, Recife, Rua Doutor Gustavo Pinto

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24731889.svg)](https://doi.org/10.5281/zenodo.24731889)

**FloodCar in-vehicle road-flood dataset.** Every frame of one smartphone video recorded from inside a car in
Recife, Pernambuco (PE), Brazil, in two versions: the original frame and the frame processed by the
FloodCar road-condition model (instance masks, class and confidence). The original video is attached to the
release. Faces and vehicle licence plates are blurred in every file.

Urban drive along Rua Doutor Gustavo Pinto, in the Jardim São Paulo neighbourhood, through a flooded stretch of
the street, with parked and oncoming cars and pedestrians on the sidewalk. This is the drive used to evaluate
the FloodCar system (per-frame segmentation with 5 s window aggregation) in the authors' paper.

| Property | Value |
|---|---|
| Country / state / city | Brazil / Pernambuco (PE) / Recife (Jardim São Paulo) |
| Road | Rua Doutor Gustavo Pinto (urban street) |
| GPS at the start of the recording | -8.0815, -34.9351 (altitude 31.5 m) |
| Recording date | 2026-09-12 |
| Device | smartphone, rear camera, filming the road through the windshield |
| Frames | 2,543 (`frame_0000.jpg` … `frame_2542.jpg`) |
| Frame rate | 59.94 FPS |
| Duration | 42.4 s |
| Resolution | 1080 × 1920 px (portrait) |
| Licence | [CC BY 4.0](LICENSE) |

## Contents

```text
original/     2,543 JPEG frames (quality 95), as recorded, with faces and licence plates blurred
processado/   the same 2,543 frames with the FloodCar segmentation drawn on top
anonimizacao.json   frame count, frame rate, size and number of blurred areas
CITATION.cff  citation metadata
```

**Video:** [`brasil-recife-rua-doutor-gustavo-pinto.mov`](https://github.com/ygsl2/brasil-recife-rua-doutor-gustavo-pinto/releases/download/v1.0.1/brasil-recife-rua-doutor-gustavo-pinto.mov) in the [v1.0.1 release](https://github.com/ygsl2/brasil-recife-rua-doutor-gustavo-pinto/releases/tag/v1.0.1). It is the original recording
with the same blurring, original audio and the original metadata (date and GPS). Videos are attached to
releases instead of the repository because GitHub limits repository files to 100 MB.

Frame `frame_NNNN.jpg` is frame number `NNNN` (counting from 0) of the video. Its time is about
`NNNN / 59.94` s; smartphone videos have a slightly variable frame rate, so use the video for exact
timestamps.

**Ground truth used in the paper:** by visual inspection, the lane ahead is flooded from 12.0 s to 38.3 s
(frames ≈ 719–2295).

## Processed frames (`processado/`)

Each frame was segmented independently (no temporal aggregation) with the FloodCar model:

| Item | Value |
|---|---|
| Model | FloodCar **v5c**, YOLOv8n-Seg (instance segmentation, ≈3.4 M parameters) |
| Training | COCO-pretrained `yolov8n-seg.pt`, 640 px, AdamW (lr0 = 0.00125), batch 16, up to 150 epochs with early stopping (patience 30), Ultralytics 8.4.190 |
| Inference | 640 px, confidence threshold τ = 0.40 |
| Classes | `flooded`, `attention` (attention point), `wet`, `dry` |

Each detection is drawn as a coloured mask, a box and the label `class confidence`. The masks were computed on
the **unblurred** frame and drawn on the blurred one, so blurring does not change the detections. The model
weights are not part of this dataset.

## Privacy

Faces, the head of every detected person and vehicle licence plates were blurred (pixelation followed by a
Gaussian blur) in the original frames, the processed frames and the video. Detectors: YOLOv11 licence plates
(`morsetechlab/yolov11-license-plate-detection`), YOLOv11n faces (`AdamCodd/YOLOv11n-face-detection`) and
YOLOv8n COCO persons. Areas found in the 3 previous and 3 following frames are also blurred, to cover frames in
which a detector misses. 52,428 areas were blurred in total.

The results reported by the authors were obtained on the unblurred frames, which are available from the
authors for research purposes upon request. Traffic signs are not blurred. If you appear in this dataset and
want an area removed, please open an issue.

## How to cite

de Lima, Y.G.S., Cavalcanti, D.J.M.: Brasil, Recife, Rua Doutor Gustavo Pinto: FloodCar in-vehicle road-flood dataset (v1.0.1). Zenodo (2026). https://doi.org/10.5281/zenodo.24731889

```bibtex
@misc{floodcar_brasil_recife_rua_doutor_gustavo_pinto,
  author       = {de Lima, Yulle Gustavo Siqueira and Cavalcanti, David Junio Mota},
  title        = {Brasil, Recife, Rua Doutor Gustavo Pinto: FloodCar in-vehicle road-flood dataset},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v1.0.1},
  doi          = {10.5281/zenodo.24731889},
  url          = {https://doi.org/10.5281/zenodo.24731889}
}
```

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): you may share and adapt the data for any
purpose, including commercially, as long as you cite the dataset as above.

---

### PT-BR

Todos os quadros de um vídeo gravado por celular de dentro de um carro em Recife – PE, Brasil, na Rua Doutor Gustavo Pinto (Jardim São Paulo), num trecho alagado da rua, em duas versões: o quadro original (`original/`) e o quadro processado
pelo modelo FloodCar v5c (`processado/`, máscaras, classe e confiança, τ = 0,40). É o percurso usado na avaliação do FloodCar no artigo dos autores. O vídeo original está anexado à
[release v1.0.1](https://github.com/ygsl2/brasil-recife-rua-doutor-gustavo-pinto/releases/tag/v1.0.1). Rostos e placas de veículos estão borrados em todos os arquivos. Licença CC BY 4.0:
pode usar, inclusive comercialmente, desde que cite o dataset.
