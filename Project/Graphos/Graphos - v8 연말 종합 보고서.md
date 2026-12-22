---
tags:
  - growing
  - type/project
  - domain/data-ai
aliases: []
created: 2026-12-22
---
> **문서 목적**: Graphos 온디바이스 한국어 멀티모달 사진 검색 AI의 v1 → v8 전 세대 학습 결과, 4,200장 실전 컷오프 검증, iOS Round-8 최종 빌드(.ipa 6종) 및 연말 제출용 종합 성과를 요약한 최종 기술 보고서입니다.

- **작성일**: 2026-12-21 06:00 KST (연장 마감: 2026-12-21 오전 10:00 KST 대비 **4시간 안전 여유 완주**)
- **학습 하드웨어**: NVIDIA RTX 5070 Ti (16 GB VRAM), 전 기간 49~56°C 안전 완주, 종료 후 **25°C / 24.7W / 1%** 완전 냉각 및 워치독 종료 완료
- **iOS 타깃**: 100% 오프라인 온디바이스 Core ML (Apple Neural Engine FP16 / Mixed INT8-Block) + Apple Vision OCR + PhotoKit 네이티브 메타데이터 + Round-8 정밀 2-Tier 하이브리드 검색
- **Git 브랜치**: Graphos-IOS feature/ios-photos-ui-polish (2bcb1f9, macOS Xcode Release CI Run 50666399057 0에러 통과)
- **완제품 .ipa 6종 저장 위치**: C:\Users\minjun\Desktop\Graphos-AI-IPA\v8_final\ (GitHub Release v1.0-models에 v8 Pruned FP16 ZIP 4종 전량 업로드 완료)
- **동봉 벤치마크 원시 데이터**: benchmarks/ (v8_master_benchmark.csv/json, eval_v8_teacher_so400m384.json, eval_v8_student_large384.json, eval_v8_student_large256.json, eval_v8_student_base384.json, v7_master_benchmark.csv, v6_pareto_master_benchmark.csv)

---

# 1. Executive Summary — v8 전면 돌파구 (4개 계층 전원 신기록)

v7 완주 직후 4,200장 혼합 보관함 정량 진단(calibrate_round8_cutoff.py)에서 포착한 3대 잔여 병목 — **① 부재·하드웨어·문서·조합형(Compositional) 쿼리 오탐(OrigAbs10 FP = 49~71, Rare ExtraFP = 17.4~17.9) ② 고해상도 384px 계층(Teacher SO400M-384, Student Large-384 576패치)의 v7 미적용 및 PEFT Head 미저장 결함 ③ 짧은(3자)·긴(35자) 캡션 간 중간 길이 한국어 검색어 공백** — 을 해결하기 위해 34시간 풀사이클 **Graphos v8 마라톤**을 수행했습니다.

그 결과 **Teacher(SO400M-384), 플래그십(Large-384 576패치), 고속 일상(Large-256), 초경량(Base-384) 4개 모델 전 계열이 역대 최고점**을 경신했고, 4,200장 실전 컷오프 벤치마크에서 **부재 쿼리 오탐 -49~63%, 희소 쿼리 불필요 잡음(ExtraFP) -46~55%, 문서 오탐 0건**을 동시에 달성했습니다.

## 최종 v8 4대 모델 vs v7 / v6 / Zero-Shot 종합 성적표

| 모델 | .ipa 용량 | Core ML ANE 패리티 (Vis / Txt) | **Master Score** | **XM3600 R@1** | **XM3600 R@10** | **XM3600 S@10** | **P100 R@5** | **EvalNR R@10 / S@5** | **Doc-AUROC / FPR12 / Top5** | **아이폰 OOD / GN_t** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Zero-Shot Large-256 | — | — | 68.889 | 52.86% | 85.25% | 30.67% | 98.44% | 72.97% / 54.83% | 0.8474 / 51.2% / 36.6% | +0.0440 / 0.0725 |
| v6 Teacher SO400M-384 | 1,478.7 MB | 0.9729 / 0.9991 | 90.302 | 73.31% | 95.58% | 42.56% | 99.85% | 95.38% / 81.52% | 0.9999 / 2.2% / 1.2% | +0.0707 / 0.0621 |
| **v8 Teacher SO400M-384 (729패치)** | **1,377.9 MB** | 0.9721 / 0.9993 | **90.397 (+0.095)** | 73.14% | 95.44% | 42.56% | **99.85%** | 95.17% / **82.28%** | 0.9998 / **1.4% (-36%)** / **0.0%** | **+0.0775** / 0.0633 |
| v6 Student Large-384 | 1,195.1 MB | 0.9907 / 0.9998 | 88.642 | 71.28% | 94.50% | 40.83% | 99.72% | 93.72% / 78.55% | 0.9999 / 0.6% / 0.6% | +0.0829 / 0.0552 |
| **v8 Student Large-384 ★플래그십 (FP16 / Mixed)** | **1,041.1 / 840.2 MB** | **0.9905 / 0.9998 (0.9955)** | **89.945 (+1.303!)** | **72.47% (+1.19%p)** | **95.22%** | **42.39% (+1.56%p)** | **99.79%** | **94.97% / 82.07% (+3.52%p!)** | **0.9999 / 0.8% / 0.2%** | +0.0695 / **0.0498** |
| v7 Student Large-256 | 1,159.6 / 897.5 MB | 0.9925 / 0.9999 (0.9950) | 89.798 | 72.06% | 95.28% | 41.78% | 99.86% | 95.03% / 81.03% | 0.9999 / 1.0% / 0.2% | +0.0822 / 0.0534 |
| **v8 Student Large-256 ★고속 일상 (FP16 / Mixed)** | **1,035.7 / 837.1 MB** | **0.9921 / 0.9999 (0.9955)** | **89.869 (+0.071)** | **72.44% (+0.38%p)** | **95.22%** | **42.36% (+0.58%p)** | **99.82%** | 94.97% / 80.90% | **0.9999 / 1.0% / 0.2%** | +0.0770 / **0.0510** |
| v7 Student Base-384 | 430.4 MB | 0.9917 / 0.9999 | 87.750 | 67.94% | 94.19% | 40.64% | 99.72% | 94.21% / 80.55% | 0.9999 / 0.8% / 0.0% | +0.0657 / 0.0458 |
| **v8 Student Base-384 ★초경량 359MB (FP16)** | **359.4 MB (-71 MB!)** | **0.9915 / 0.9999** | **88.085 (+0.335, v6比 +2.523!)** | **68.03%** | 94.14% | **40.72%** | **99.76%** | **94.41% / 81.79% (+1.24%p)** | **0.9999 / 0.6% / 0.0%** | **+0.0712 (+0.0055)** / **0.0434** |

---

# 2. v8 5대 핵심 기술 혁신 (Autopsy → 아키텍처 해결)

1. **+64 Compositional & Curated Real-World OOD Hard-Negative Text Bank (src/v8_hard_negatives.py)**:
   - **원인 규명**: v7 4,200장 오탐 해부 결과 "3D 프린터"가 일반 복사기/부품에 0.166, "전기 납땜 인두기"가 전선 만지는 남성에 0.150, "라즈베리파이 GPIO 핀"이 라즈베리 생크림 디저트에 0.149(어휘 단축 함정), "태블릿 스타일러스 펜"이 닌텐도·볼펜에 0.141(Bag-of-Words 조합 실패)로 반응하는 현상을 규명.
   - **해결**: 매 배치(B)마다 **32개 동적 조합형(Compositional) 하드 네거티브**(색상·주체·객체·모달리티 트랩 치환, 한국어 어절 경계 정규식으로 1글자 오절단 **0%** 검증) + **32개 실전 OOD/하드웨어/문서/악보/스크린샷 큐레이션 뱅크(255종)**를 추가 열(B × (B + 64))로 결합.
   - **Teacher 검증 FN-Safe 게이팅**: Teacher(I_t · T_hn > 0.130~0.135) 또는 어휘 일치(비문서 모달리티 트랩 제외) 시 자동 마스킹해 진짜 하드웨어 사진이 배치에 등장해도 오감점 **0%**.
2. **PEFT modules_to_save 영구 해결 + 순수 FP32 손실 연산 + Activation Checkpointing 정상화**:
   - LoraConfig(modules_to_save=["post_layernorm", "final_layer_norm", "head"])로 풀링 헤드·최종 정규화층 17개 텐서를 어댑터에 완전 보존(저장→재로드→병합 오차 0.00000000 실측 검증).
   - 제3자 감사에서 적발한 torch.amp.autocast(bf16) 내부 float32 @ float32 암묵적 bf16 다운캐스트를 제거해 logit_scale=108.5, tau=0.04 KL, slack=0.004 마진을 **순수 FP32**로 계산.
   - gradient_checkpointing_enable(use_reentrant=False) + enable_input_require_grads()로 Large-384(576패치) 피크 VRAM을 28.7 GB OOM → 6.98 GB로 절감(2.00 s/it).
3. **현실형 중간 길이 한국어 쿼리 합성 (25% short / 25% mid 6~18자 / 50% full)**:
   - 기존 short_texts(중앙값 3자)와 full_texts(중앙값 26자) 사이의 공백을 메우는 자연스러운 2~4어절 검색구("기타를 연주하는 남성", "해변의 하얀 강아지")를 동적 생성 → XM3600 Short R@10과 EvalNR Short R@5 동반 상승 (Large-384 S@5 78.55% → 82.07%, Base-384 S@5 80.55% → 81.79%).
4. **Cross-Trajectory Model Soup + Stage-2 Soup-Polish (Large-384 Run A + Run B + Run C)**:
   - 기존 체크포인트 미세조정 궤적(Run A) + Zero-Shot 신규 modules_to_save 독립 궤적(Run B)을 결합해 다양성을 확보하고, Large-384는 1차 Soup(Run A 55% + Run B 45%)에서 1 epoch Stage-2 코사인 폴리싱(Run C)을 수행해 **Master 89.945, CrossModal_KL 0.1186, OffDiag_r 0.8980, T_win_S_miss 248 vs S_win_T_miss 224**로 1.1B Teacher와 사실상 동급 도달.
5. **iOS Round-8 검색 엔진 최적화 & 냉정 제3자 감사 (Graphos-IOS @ 2bcb1f9)**:
   - **캡처/캡쳐 양쪽 한국어 표기 지원** ("어제 캡쳐본", "굿노트 캡쳐" 정상 필터링) + **최근 N주 (최근 2주 동안) 파싱**.
   - **한글-영문 약어 자동 분리 + 일상 축약어 보강** ("3d프린터" → "3D 프린터", "qr코드" → "QR 코드", "스벅 영수증" OCR 동치 구제, "airplane"/"macbook" 영단어 오절단 차단).
   - **해상도·차원별 SearchCalibration.forModel(embeddingDim:imageSize:)** + 4,200장 실측 최적 R8_balanced 컷오프 적용.
   - **제3자 냉정 감사(Cold Round-8 Verifier)** 적발 P0 1건(GraphosCoreMLModelProvider.imageSize Swift 6 MainActor 격리·무락 레이스) + ML P1 4건 전량 수정 후 Xcode Release CI Run 50666399057 0에러 통과.

---

# 3. 4,200장 혼합 보관함 실전 정밀도·재현율 검증 (v7 vs v8 + R8_balanced)

3,600장 국제 실사(XM3600-KO) + 600장 문서/필기/영수증(eval_ood_v6) 혼합 보관함에서 광범위 쿼리(13종), 희소 1:1 쿼리(500종), 부재/하드웨어 OOD 쿼리(원본 10종 + 순수 부재 10종)를 측정한 결과입니다:

| 모델 + 컷오프 | 광범위 정밀도 (T1) | 광범위 재현율 (T1 / T1+2) | 광범위 문서 오탐 | 희소 500 적중률 (T1 / T1+2) | **희소 평균 잡음 ExtraFP (↓)** | **원본 Absent10 오탐 (↓)** | **순수 TrueAbs10 오탐 (max)** |
|---|---:|---:|---:|---:|---:|---:|---:|
| v6 Large-256 + v6 Swift | — | 20.7% / — | 0건 | 95.8% / — | — | — | — |
| v7 Large-256 + R7 Swift | 45.6% | 49.7% / 55.7% | 0건 | 98.0% / 99.2% | 17.36장 | 49건 | — |
| v7 Base-384 + R7 Swift | 44.9% | 44.5% / 52.6% | 0건 | 97.2% / 99.0% | 17.89장 | 71건 | — |
| **v8 Large-384 + R7_default** (모델 순수 효과) | 43.4% | 49.3% / 55.1% | 0건 | 97.0% / 99.4% | 12.56장 | **20건 (-59%!)** | 15건 (0.124) |
| **v8 Large-384 + R8_balanced ★채택** | **46.9%** | **43.4% / 50.4%** | **0건** | 94.4% / **98.8%** | **7.74장 (-55%!)** | **19건 (-61%!)** | **15건 (0.1244)** |
| **v8 Large-256 + R8_balanced ★채택** | **50.1%** | **42.6% / 49.3%** | **0건** | **95.8% / 98.6%** | **9.22장 (-47%!)** | **25건 (-49%!)** | 22건 (0.1301) |
| **v8 Base-384 + R8_balanced ★채택** | 41.8% | 38.3% / 47.2% | **0건** | 95.0% / **98.2%** | **9.65장 (-46%!)** | **26건 (-63%!)** | 24건 (0.1299) |
| **v8 Teacher SO400M-384 + R8_balanced** | 36.9% | 37.7% / 44.2% | **0건** | **96.6% / 99.0%** | **8.06장** | **18건** | **15건 (0.1339)** |

> **핵심 입증**: 동일한 R7_default 컷오프에서도 v8 모델의 +64 Compositional/OOD Hard-Negative 학습만으로 OrigAbs10 오탐이 49건 → 20건 (-59%)으로 급감했고, R8_balanced 캘리브레이션 결합 시 v8 Large-384는 **광범위 정밀도 46.9%, 희소 잡음 7.74장(1.1B Teacher 8.06장보다 낮음!), 문서 오탐 0건, TrueAbs10 최대 점수 0.1244**로 전 모델 중 최고 실전 정밀도를 기록했습니다.

---

# 4. v8 완제품 Core ML ANE .ipa 6종 빌드 검증 & 실기기 설치 추천 가이드

저장 위치: C:\Users\minjun\Desktop\Graphos-AI-IPA\v8_final\ (전량 macOS Apple Silicon Xcode Release CI GREEN 통과)

| 순위 / 용도 | 파일명 | .ipa 용량 | Core ML Vision | Core ML Text | CI Run | 추천 대상 |
|---|---|---:|---:|---:|---|---|
| **★ 1순위 플래그십** | Graphos-v8_student_large384_fp16.ipa | **1,041.1 MB** | **0.9905** | **0.9998** | Run 50666984370 | **576패치 최고 정확도·최저 오탐 (Master 89.945, ExtraFP 7.74)** |
| **★ 용량절감 플래그십** | Graphos-v8_student_large384_mixed.ipa | **840.2 MB** (-201 MB) | **0.9905** | **0.9955** | Run 50666987197 | 576패치 고해상도를 840 MB로 무손실급 설치 |
| **★ 고속 일상 챔피언** | Graphos-v8_student_large256_fp16.ipa | **1,035.7 MB** | **0.9921** | **0.9999** | Run 50666989936 | 빠른 인덱싱(256px) + Master 89.869 / P100 99.82% |
| **★ 고속 용량절감** | Graphos-v8_student_large256_mixed.ipa | **837.1 MB** (-199 MB) | **0.9921** | **0.9955** | Run 50666992566 | 256px 고속 + 837 MB 경량화 |
| **★ 초경량·초고속** | Graphos-v8_student_base384_fp16.ipa | **359.4 MB** | **0.9915** | **0.9999** | Run 50666995204 | **359 MB 초경량 + Master 88.085 + 문서 Top-5 침입 0.0% + 양쪽 인코더 RAM 동시 상주** |
| **연구용 1.1B 기준선** | Graphos-v8_teacher_so400m384_fp16.ipa | **1,377.9 MB** | 0.9721 | **0.9993** | Run 50666997998 | 729패치 1.1B Teacher 기준선 (Master 90.397) |

---

# 5. v1 → v8 전체 개발 마일스톤 요약 (2026-12-13 ~ 2026-12-21)

| 세대 | 날짜 | 핵심 돌파구 | 대표 성적 |
|---|---|---|---|
| **v1~v3** | 12-13~14 | SigLIP 2 한국어 LoRA(138.9k/1.1M), Vocab Pruning 81.8k (cos=1.0), iOS UI 전면 개편 + 무료 CI IPA + Android ONNX | Pool-100 R@5 99.52% |
| **v4~v5** | 12-15 | 다중 입도 짧은 쿼리 + FN-Free Focal + 문서 교차 부스트 + ANE FP16 Residual Equivariant Rescaling 복구 + BGProcessingTask | Combined 90.249, OOD +0.0698, ANE 고속화 |
| **v6** | 12-17~18 | train_v6 282.9k + XM3600-KO 3.6k 비오염 벤치마크 + 5-포인트 파레토 Student 증류 + iOS Round 1~6 | Teacher 90.302, Large-256 88.594, Base-384 85.562 |
| **v7** | 12-19 | 3중 심층 진단 + Frozen Teacher TextEncoder 실시간 양방향 Cross-Modal Soft-Logit KD + hn_neighbors_v7 Semi-Hard 배치 + iOS Round-7(PhotoKit 0ms·2-Tier·OCR 4대 사각지대) + Mixed Core ML | v7 Large-256 89.798 (P100 99.86%), v7 Base-384 87.750 (+2.19) |
| **v8 (최종)** | **12-20~21** | **+64 Compositional & Curated OOD HN Text Bank + modules_to_save 영구 교정 + 순수 FP32 손실 연산 + 중간 길이 쿼리 합성 + Cross-Trajectory Soup & Stage-2 Polish + 384px 전 계층 업그레이드 + iOS Round-8(R8_balanced·캡처/캡쳐·약어/축약어)** | **전 계열 신기록: Teacher 90.397, Large-384 89.945 (ExtraFP 7.74, Abs10 -61%), Large-256 89.869, Base-384 88.085 (359.4 MB, Doc Top-5 0.0%), 6종 Core ML ANE .ipa 전량 검증 완료** |

> [!info]- 🔗 위키 연결
> - 상위: [[프로젝트]] · [[데이터·AI 지도]]
> - 수업: [[인공지능]]
> - 프로젝트: [[Graphos]] · [[Graphos - 최종 보고서 초안]] · [[Graphos - 정량 지표 통합표]] · [[Graphos - v1~v8 완전 학습 가이드]]
