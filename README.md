# AI 신약 재창출 모델 벤치마크 (Drug Repurposing Benchmark)

지식 그래프(Knowledge Graph) 기반의 약물–질병 연관성 예측 모델들을 동일한 데이터셋에서 학습·평가하고, 그 예측 결과와 성능을 비교한 저장소입니다. 최종적으로 5개 모델을 가중 결합한 앙상블 모델로 특정 질병(고혈압)에 대한 약물 재창출 후보를 도출합니다.

## 과제 정의

- **목표**: 질병–약물 쌍의 연관성 점수를 예측하여, 기존 약물을 새로운 질병 치료에 재활용(drug repurposing)할 후보를 발굴
- **데이터 규모**: 모든 예측 행렬이 동일하게 **190개 질병 × 4,300개 약물**
- **평가 방식**: 5-fold 교차검증 (fold당 예측 행렬 1개 + 종합 성능 파일)
- **기반 지식 그래프**: `KG_admat_dgc.txt` — 질병(행) × 약물(열) 인접행렬(0/1), 탭 구분

## 모델별 성능 (5-fold 평균 AUROC)

| 모델 | 출처 | AUROC | AUPRC | 비고 |
|------|------|-------|-------|------|
| **AMDGT** | Knowledge-Based Systems, 2024 | **0.977** | 0.162 | 단일 모델 최상위 |
| **DREAMWalk** | Nature Communications, 2023 | 0.968 | 0.164 | |
| **DC-VGAE** | — | ~0.79 | — | |
| **SVGA** | — | ~0.87 (final) | — | `1124`는 구버전(~0.54) |
| **DRHGCN** | Briefings in Bioinformatics, 2021 | 0.83 | 0.016 | 평가 정렬 방식에 따라 편차 |
| **TxGNN** | Nature Medicine, 2024 | 0.786 (binary 평균) | — | 평가 기준 상이, 해석 주의 |
| **Ensemble** | (본 저장소) 5개 모델 가중 결합 | **0.977 ± 0.001** | 0.178 ± 0.025 | 최종 모델 |

> AUPRC가 전반적으로 낮은 것은 양성(known association) 클래스가 매우 희소한 클래스 불균형 때문입니다. 모델 비교 시 AUROC와 AUPRC를 함께 보아야 합니다.

### 앙상블 가중치 (`Ensemble/ensemble_result_5models.csv`)

| 모델 | 가중치 |
|------|--------|
| AMDGT | 0.249 |
| DREAMWalk | 0.247 |
| SVGA | 0.213 |
| DRHGCN | 0.169 |
| TxGNN | 0.123 |

## 디렉터리 구조

```
.
├── KG_admat_dgc.txt              # 기반 지식 그래프 (질병 × 약물 인접행렬)
├── 신약개발_오버뷰.pptx           # 모델/논문 개요 슬라이드
│
├── AMDGT (ADMDGT/)               # 모델별 폴더 — 공통 구조
│   ├── *_prediction_{1..5}.csv   #   fold별 예측 점수 행렬 (190 × 4300)
│   └── *_result.csv              #   fold별 종합 성능 (AUROC/AUPRC/Acc/F1)
├── DREAMWalk/
├── DRHGCN/
├── TxGNN_exported_scores/
├── DC-VGAE/
├── SVGA/
│   ├── 1124/                     #   구버전 (AUROC ~0.54)
│   ├── 1126/                     #   개선 버전
│   └── final/                    #   최종 버전 (예측 파일은 1126과 동일)
│
└── Ensemble/                     # 5개 모델 가중 결합 앙상블
    ├── Ensemble_prediction_{1..5}.csv
    ├── Ensemble_result.csv
    ├── ensemble_result_5models.csv          # 모델별 성능 + 가중치
    ├── ensemble_5fold_cv_results.csv
    ├── hypertension_top100_drugs_Ensemble.csv  # 고혈압 약물 재창출 Top 100
    └── info.txt
```

## 데이터 포맷

### 예측 행렬 (`*_prediction_N.csv`)
- 행: 질병 (191행 = 헤더 1 + 질병 190개)
- 열: 약물 (4,301열 = 질병명 컬럼 1 + 약물 4,300개)
- 값: 해당 질병–약물 쌍의 예측 연관성 점수
- 첫 컬럼 헤더는 모델마다 상이 (`disease`, `disease_name`, `Unnamed: 0`, 빈 값 등)

### 응용 예시 (`Ensemble/hypertension_top100_drugs_Ensemble.csv`)
고혈압(hypertension)에 대한 앙상블 점수 상위 100개 약물.

| 컬럼 | 설명 |
|------|------|
| `Rank` | 점수 순위 |
| `Drug` | 약물명 |
| `Score` | 앙상블 예측 점수 |
| `Known_Drug` | 기존 알려진 적응증 여부 (1=기존, 0=신규 후보) |

## 참고

- 본 저장소는 학습 코드가 아닌 **예측 결과 산출물(CSV/XLSX)과 성능 요약** 중심입니다.
- `SVGA/final`과 `SVGA/1126`의 예측 파일은 내용이 동일하며 결과 요약(xlsx)만 다릅니다.
