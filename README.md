# cholec80-annotation

`cholec80` 데이터셋의 수술도구 bbox/tip 어노테이션 모음이다. 학습·평가에 쓰는 최종 레이블
(`annotation/`)과, 이를 만들 때 비교·채택한 자동 어노테이션 결과(`annotation-*/`)를 함께
보관한다.

모든 어노테이션은 [tooltip-annotator](https://github.com/doosik71/tooltip-annotator)의
스크립트가 생성하고, `scripts/annotation-editor.py`로 검토·보정한다.

## 배치 위치

이 저장소는 tooltip-annotator 작업 트리 안의 다음 경로에 클론한다.

```text
tooltip-annotator/data/dataset/cholec80/
```

tooltip-annotator는 `.gitignore`로 `data/` 전체를 제외하므로, 이 저장소는 바깥 저장소와
완전히 독립적으로 동작한다. 서브모듈이 아니다.

```bash
git clone https://github.com/doosik71/cholec80-annotation.git \
  tooltip-annotator/data/dataset/cholec80
```

`git clone`은 비어 있지 않은 디렉터리에는 클론하지 않으므로, 이미지 등을 생성하기 전에
먼저 클론한다.

## 구조

```text
cholec80/
├── annotation/          # 최종 레이블 (학습·평가 코드가 읽는 유일한 디렉터리)
├── annotation-manual/   # 사람이 보정한 프레임만 (아래 참고)
├── annotation-monai/    # segmentation mask 기반 자동 결과
├── annotation-yolo/     # yolov8stooltip 검출기 결과
├── annotation-detr/     # detrtooltip 검출기 결과
├── annotation-qwen/     # VLM(Qwen3-VL-8B-Instruct) 결과
├── annotation-opus/     # Claude Opus 결과 (일부 프레임만)
├── images/              # (추적 안 함) 프레임 이미지
├── segmentation/        # (추적 안 함) segmentation mask
└── screenshot/          # (추적 안 함) annotation-editor 스크린샷
```

각 `annotation*/` 디렉터리는 `train/`, `val/`, `test/` 하위 디렉터리에 `{stem}.json`을 둔다.
파일 이름은 대응하는 프레임 이미지(`images/{split}/{stem}.png`)와 같은 베이스명을 쓴다.

split은 비디오 단위로 나눈다: video01–32는 train, video33–40은 val, video41–80은 test.

| 디렉터리            | 쓰는 주체                    | 프레임 수 (train / val / test) | 재생성 |
| ------------------- | ---------------------------- | ------------------------------ | ------ |
| `annotation`        | `annotation-editor`          | 71,032 / 15,312 / 98,234       | 불가   |
| `annotation-manual` | `annotation-editor`          | 보정한 프레임만                | 불가   |
| `annotation-monai`  | `generate-annotation-monai`  | 71,032 / 15,312 / 98,234       | 가능   |
| `annotation-yolo`   | `generate-annotation-yolo`   | 71,032 / 15,312 / 98,234       | 가능   |
| `annotation-detr`   | `generate-annotation-detr`   | 71,032 / 15,312 / 98,234       | 가능   |
| `annotation-qwen`   | `generate-annotation-qwen`   | 71,032 / 15,312 / 98,234       | 가능   |
| `annotation-opus`   | `generate-annotation-opus`   | 일부 프레임만 (작업 진행 중)   | 가능   |

자동 어노테이션 스크립트는 각자 자기 `annotation-<이름>/`에만 쓰고, `annotation/`과
`annotation-manual/`은 건드리지 않는다. `annotation-editor`는 반대로 자동 결과를 읽기만 하고,
사람이 채택하거나 고친 결과를 `annotation/`(과 `annotation-manual/`)에 쓴다. 따라서
`annotation/`의 각 파일은 채택한 자동 결과 또는 수동 보정본이며, `source` 필드로 출처를 알 수
있다.

다음 파일은 `.gitignore`로 제외되어 로컬에만 존재한다.

- `split-manifest.json`: `generate-dataset`이 기록한 split 규칙과 split별 프레임 수.
- `annotation-opus-batches.json`: `generate-annotation-opus`가 제출한 Message Batch id와
  각 요청이 가리키는 프레임 목록. 같은 프레임을 중복 제출하지 않고 결과를 다시 수집하는 데 쓴다.

## 형식

```json
{
  "image": "video41_00000000.png",
  "width": 736,
  "height": 480,
  "source": "standalone/yolov8stooltip/data/model/cholec80/model.pt",
  "annotations": [
    {
      "bbox": { "x": 302, "y": 51, "width": 213, "height": 69 },
      "tip":  { "x": 303, "y": 116 }
    }
  ]
}
```

- `bbox`는 좌상단 좌표와 크기(픽셀), `tip`은 도구 끝점(픽셀)이다.
- `annotations`가 빈 배열이면 해당 프레임에 수술도구가 없다는 뜻이다.
- `source`는 결과를 만든 주체다: monai는 생성 스크립트 경로, yolo/detr은 모델 파일 경로,
  qwen/opus는 `qwen`/`opus`, 수동 보정본은 `manual`.

소스별 확장 필드:

| 필드        | 위치          | 사용처                     | 의미                                         |
| ----------- | ------------- | -------------------------- | -------------------------------------------- |
| `model`     | 최상위        | `qwen`, `opus`             | 사용한 모델 id                               |
| `label`     | 각 annotation | `qwen`, `opus`             | 도구 종류 (예: `grasper`)                    |
| `tip2`      | 각 annotation | `detr`, `qwen`, `opus`     | 벌어진 jaw 등 두 번째 끝점이 보일 때만 존재  |
| `edited_at` | 최상위        | `manual`                   | 편집기가 저장한 시각                         |

## annotation-manual

`annotation-manual/`은 사람이 직접 보정한 결과로, **어떤 스크립트로도 다시 만들어낼 수
없다.** 다른 어노테이션과 함께 이 저장소에서 관리한다.

여기에 파일이 있는 프레임은 사람의 판단이 우선한다. `annotation-editor`는 편집 내용을
`annotation-manual/`에 먼저 저장한 뒤 `annotation/`에 반영한다.

## 중요

- `annotation/`과 `annotation-manual/`은 사람의 검토·보정 결과를 담고 있어 재생성할 수 없다.
  자동 어노테이션을 다시 실행해도 이 두 디렉터리는 바뀌지 않는다.
- `annotation-*/` 자동 결과는 해당 스크립트와 모델로 언제든 재생성할 수 있다. 다만 모델 버전이나
  API 응답에 따라 결과가 달라질 수 있으므로, `annotation/`이 채택한 결과와 동일하다는 보장은 없다.
