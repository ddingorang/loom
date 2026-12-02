# ai-models — 퍼스널 컬러 진단 모델 가중치

`backend_ai` 의 `/color/diagnose` 가 쓰는 가중치입니다 (S15P31A104-99).
코드는 `backend_ai/app/core/config.py` 의 환경변수로 경로를 받습니다.

```
COLOR_CHECKPOINT=<repo>/ai-models/convnext_base_20261105_v2/best_model.pth
FACER_WEIGHTS_DIR=<repo>/ai-models/facer
COLOR_DEVICE=cpu   # GPU 없는 EC2 기준
```

| 파일 | 크기 | 용도 |
|---|---|---|
| `convnext_base_20261105_v2/best_model.pth` | 334MB | **v2 (현재)** — v1을 한국인 140명으로 헤드만 fine-tune, 피부만 마스킹(RGB-M-skin). 겨울 쏠림 해소 (S15P31A104-110) |
| `convnext_base_20261105_v2/model_info.json` | 0.7KB | 클래스 순서 · img_size · 정규화 값 · data_variant (체크포인트와 같은 폴더 필수) |
| `convnext_base_20261028_v1/best_model.pth` | 334MB | v1 (롤백용) — 원본 ConvNeXt 12톤 체크포인트, 얼굴+머리 마스킹(RGB-M) |
| `convnext_base_20261028_v1/model_info.json` | 0.5KB | v1 메타데이터 |
| `facer/mobilenet0.25_Final.pth` | 1.7MB | retinaface 얼굴 검출기 |
| `facer/face_parsing.farl.lapa.main_ema_136500_jit191.pt` | 617MB | FaRL LaPa 얼굴 파싱 (TorchScript) |

## 가중치 다운로드

GitHub 저장소에는 용량 문제로 가중치 파일(`.pth` · `.pt`)을 포함하지 않았습니다. 아래 링크에서 받아 표의 경로에 그대로 두세요.

| 모델 | 다운로드 | 저장 위치 |
|---|---|---|
| v2 (현재) | [Google Drive](https://drive.google.com/file/d/173Uz_iaheIoqUWUy3xo7yx-xMEdoHxJc/view?usp=sharing) | `ai-models/convnext_base_20261105_v2/best_model.pth` |
| v1 (롤백용) | [Google Drive](https://drive.google.com/file/d/1f0Z_r7OOLBNEfG2bFRRxcE9QAlDa5ucf/view?usp=sharing) | `ai-models/convnext_base_20261028_v1/best_model.pth` |
| retinaface 얼굴 검출기 | [Google Drive](https://drive.google.com/file/d/19ILgOn4oMQ73hrotX7HdnVOMSy_oRpzf/view?usp=sharing) | `ai-models/facer/mobilenet0.25_Final.pth` |
| FaRL LaPa 얼굴 파싱 | [Google Drive](https://drive.google.com/file/d/1ajm3j2bKtrZgUxpW2ACfItDOTIrNl2ca/view?usp=sharing) | `ai-models/facer/face_parsing.farl.lapa.main_ema_136500_jit191.pt` |


- 마스킹 변형은 체크포인트/`model_info.json` 의 `data_variant` 를 코드가 읽어 자동 적용 — v1↔v2 전환은 `COLOR_CHECKPOINT` 경로 교체만으로 끝남
- `backend_ai/` 밖에 두는 이유: Jenkins AI 스테이지의 docker build 컨텍스트 · 변경 감지에 가중치가 섞이지 않게 하기 위함 (`backend/Jenkinsfile`)
- 컨테이너에는 이미지에 굽지 않고 볼륨으로 마운트합니다 (loom-ansible)
