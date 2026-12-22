---
tags:
  - growing
  - type/project
  - domain/data-ai
aliases: []
created: 2026-12-22
---
> **사용법**: 이 문서는 프로젝트 최종 보고서(Word / Notion / PDF / PPT) 작성 시 바로 목차와 본문 뼈대로 쓸 수 있도록 구성한 마스터 초안입니다. 각 장에 동봉된 고해상도 차트(Images/Graphos/fig1~fig5.png)와 정량표([[Graphos - 정량 지표 통합표]], tables/v1_to_v8_all_metrics.csv), 앱 코드 최적화 상세 명세([[Graphos - 앱 코드 최적화 명세]])를 그대로 삽입해 완성할 수 있습니다.

---

# 1. 프로젝트의 목적 (Project Purpose & Motivation)

## 1-1. 배경 및 문제의식
스마트폰 보급 이후 개인이 보유한 사진첩 규모는 수천~수만 장으로 폭발했지만, **원하는 과거 사진을 다시 찾는 경험**은 여전히 불편합니다.
1. **기존 갤러리 검색의 한계**: 날짜·위치·고정된 소수 카테고리(예: "강아지", "음식")에만 의존하여 "기타를 들고 있는 사람", "작년 여름 바다", "스벅 영수증", "3D 프린터"처럼 **복합적인 한국어 자연어·상황·문서 텍스트**를 검색하지 못하거나, 굿노트 필기·카카오톡 캡처 같은 잡음 사진이 대거 섞여 나옵니다.
2. **클라우드 AI의 프라이버시 및 비용 문제**: Google Photos나 외부 VLM API(GPT/Gemini Vision)에 개인 사진첩 수천 장을 전송하는 방식은 **사생활(신분증·영수증·가족사진·채팅 캡처) 유출 우려**가 크고, 서버 추론·스토리지 비용이 사용자 수에 비례해 폭증합니다.
3. **기기 종속성 문제**: Apple Intelligence(FoundationModels) 등 OS 최신 내장 AI는 A18+ 칩셋(iPhone 15 Pro/16 이상) 등 최신 기기로 제한되어 범용성이 떨어집니다.

## 1-2. 프로젝트 핵심 목표
**"외부 서버 통신 0%, 프라이버시 100% 보장, 모든 iOS/Android 기기에서 작동하는 한국어 자연어 온디바이스 사진 검색 앱 Graphos 구축"**

- **100% 오프라인 온디바이스 AI**: 사진 임베딩 추출, 텍스트 쿼리 인코딩, 광학 문자 인식(OCR), 메타데이터 필터링 전 과정을 스마트폰 로컬(Apple Neural Engine / Android ONNX)에서 완결.
- **한국어 일상·문서 특화 고정밀 검색**: 한국어 구어체, 축약어("스벅", "아아", "카톡"), 조합형 묘사("기타를 들고 있는 사람"), 날짜/스크린샷 복합 쿼리("어제 캡쳐본", "작년 여름 바다")를 정확히 이해하되, **문서/필기 오탐과 부재 쿼리 환각(Hallucination)을 최소화**.
- **실사용 속도·용량·안정성 균형(Pareto Frontier)**: 앱 크래시(OOM) 0건, 백그라운드 인덱싱 지원, 사용자 기기 사양에 따라 선택 가능한 경량(359 MB) ~ 플래그십(840~1,041 MB) 모델 라인업 확보.

---

# 2. 초기 계획 및 아키텍처 전환 (Initial Plan & Architectural Pivot)

## 2-1. 초기 설계(v0, 2026년 하반기)의 구조와 한계
프로젝트 초기(Graphos-IOS 초기 구현, NLPService.swift / PhotoToLabelService.swift)는 Apple 기본 프레임워크를 조합한 **2단계 태그 매칭 파이프라인**으로 설계되었습니다:
1. **인덱싱**: VNClassifyImageRequest(Apple Vision 분류기)로 각 사진에서 고정 1,303개 영어 태그(예: "dog", "bottle", "barcode")를 추출해 DB 저장.
2. **검색**: 사용자가 자연어를 입력하면 FoundationModels(LanguageModelSession)에 보관함 전체 태그 목록을 프롬프트로 주입해 includedLabels / excludedLabels JSON을 생성한 뒤, DB 태그 문자열 일치로 필터링.

그러나 실기기 검증 결과 **5가지 구조적 병목**이 드러났습니다:

| 한계 영역 | 초기 설계(v0)의 실제 실패 사례 | 구조적 원인 |
|---|---|---|
| **① 하드웨어 종속** | iPhone 15 이하 / Apple Intelligence 미지원 환경에서 검색 결과 무조건 nil | FoundationModels의 A18+ 칩셋 강제 제약 |
| **② 고정 어휘 1,303단어** | "3D 프린터", "아두이노", "삼겹살", "기타를 들고 있는 사람" 검색 불가 ("기프티콘"→"barcode" 우회 프롬프트 의존) | 닫힌 분류 클래스(Closed-Vocabulary) 구조 |
| **③ 번역·중의성 실패** | "병 사진"→"illness" 오번역, "bottles" vs "bottle" 단·복수 불일치로 0건 반환 | 한국어→영어 태그 문자열 매칭의 취약성 |
| **④ 텍스트/문서 불가** | 영수증 상호명, 강의 필기, 카톡 대화 내용 검색 불가 | 시각 분류기 단독 사용(OCR 미통합) |
| **⑤ 크로스플랫폼 불가** | Android 팀과 모델·검색 품질 공유 불가능 | Apple OS 전용 API 종속 |

## 2-2. 핵심 아키텍처 전환 계획 (v1 → v8 로드맵)
위 한계를 근본 해결하기 위해 **오픈-보캐뷸러리 멀티모달 임베딩 + 하이브리드 검색 아키텍처**로 전면 전환했습니다:
1. **AI 백본 전환**: 고정 태그 분류기 폐기 → 사진과 한국어 문장을 동일 벡터 공간에 매핑하는 **Dual-Encoder SigLIP 2** 채택 (iOS Core ML ANE + Android ONNX 동시 지원).
2. **도메인 특화 학습 & 지식 증류**: 한국어 실사·랜드마크·음식·문서·영수증 **282,900장** 대규모 코퍼스 구축 → 1.1B 대형 Teacher(SO400M-384) 육성 → 고속 온디바이스 Student(Base-384 / Large-256 / Large-384) 증류.
3. **하이브리드 검색 엔진**: PhotoKit 네이티브 메타데이터(날짜·스크린샷·즐겨찾기) + SigLIP 2 시각 벡터(vDSP SIMD) + Apple Vision 2단계 스마트 OCR(IDF 희귀도 필터) + 3-Tier 문서 게이트 + 통계 2-Tier 컷오프.

### 시각 인코더 선택: 대형 커널 CNN vs ViT 아키텍처 트레이드오프
기존 CNN(3×3 지역 필터)이 사진 끝과 끝의 전역 관계를 파악하려면 많은 층을 거쳐야 하는 한계를 해결하기 위해, **① CNN 필터(커널) 크기를 확대하는 대안(Large-Kernel CNN: ConvNeXt 7×7, RepLKNet 31×31)** 과 **② ViT(패치 분할 + Self-Attention) 전환** 두 선택지의 트레이드오프를 검토했습니다.

| 비교 항목 | 선택지 A: 대형 커널 CNN (필터 확대) | 선택지 B: ViT 전환 (SigLIP 2, 채택) |
|---|---|---|
| 전역 관계 파악 | 수용장 확대는 가능하나 가장자리 유효 수용장(ERF) 감쇠 | 첫 층부터 사진 끝과 끝 패치 간 전역 관계 직접 연산 |
| 연산 성격 | 학습 후 가중치 고정(Static), 위치 기반 동일 패턴 필터링 | 입력 사진 내용에 따라 객체 간 연결을 실시간 조정(Dynamic) |
| 조합·관계 질의 | 단일 사물·질감 인식은 강하나 다중 객체 관계 묘사에 한계 | "기타를 들고 있는 사람" 등 객체 간 의미 관계 정렬에 강점 |
| 해상도·연산 비용 | 커널 크기(K) 확대 시 파라미터 K² 급증 및 과적합 위험 | 패치가 크면 세부 뭉개짐, 자잘하면 Self-Attention O(N²) 폭증 |
| 앱 실사용 영향 | 초기 인덱싱은 가볍지만 자연어 멀티모달 정확도 상한 제한 | O(N²) 비용은 초기 1회 인덱싱에만 발생, 검색 속도(수 ms)는 동일 |

특히 **인덱싱(쓰기) 비용과 검색(읽기) 비용이 분리**되는 검색 앱 특성상, ViT의 O(N²) 패치 연산(Large-256 256패치 6.5만 쌍 vs Large-384 576패치 33.2만 쌍 vs SO400M-384 729패치 53.1만 쌍)은 사진당 최초 1회 백그라운드 인덱싱에만 영향을 미치고, DB에 고정 차원 벡터가 저장된 이후의 실제 검색 속도는 동일합니다. 따라서 초기 1회 비용을 감수하고 영구적인 조합형 자연어 정확도와 텍스트 Transformer와의 구조적 통일성을 취하는 ViT(SigLIP 2)를 최종 채택했습니다.

## 2-3. 초기 목표(KPI) vs 최종 달성 결과 대조표

| 평가 항목 | 초기 목표 (계획) | 최종 달성치 (v8 + Round-8) | 달성 여부 |
|---|---|---|:---:|
| 오프라인 동작 및 기기 호환 | 100% 오프라인, 구형 iPhone 포함 | iOS 17/18 전 기기 100% 오프라인 ANE 실행 + Android ONNX export | **초과 달성** |
| 실사용 풀 검색 정확도 (Pool-100 R@5) | ≥ 95.0% | **99.76% ~ 99.85%** (v8 Base-384 ~ Teacher) | **초과 달성** |
| 비오염 국제 실사 (XM3600-KO R@10) | ≥ 90.0% | **94.14% ~ 95.44%** (Zero-Shot 85.25% 대비 +10.2%p) | **초과 달성** |
| 문서/굿노트 오탐 차단 (Doc Top-5 침입) | ≤ 5.0% | **0.0% ~ 0.2%** (Doc-AUROC 0.9999, 4,200장 광범위 문서 오탐 **0건**) | **초과 달성** |
| Core ML 변환 무손실 패리티 (cos) | ≥ 0.985 | Vision **0.9905 ~ 0.9921** / Text **0.9955 ~ 0.9999** (ANE 고속 유지) | **초과 달성** |
| 앱 용량 파레토 라인업 | ≤ 1.0 GB 단일 모델 | **359 MB (Base-384) · 837~840 MB (Mixed) · 1,036~1,041 MB (FP16)** 6종 완제품 | **초과 달성** |

---

# 3. 최적화 총정리 (Optimization Deep Dive)

*(보고서의 핵심 메인 섹션입니다. 4개 축으로 나눠 정량 그래프와 함께 제시하세요.)*

## 3-1. AI 모델 학습 · 데이터 · 지식 증류 최적화 (v1 → v8)

![[fig1_v1_to_v8_accuracy_progression.png]]

![[fig2_pareto_size_vs_accuracy.png]]

![[fig5_distillation_fidelity_and_doc_gate.png]]

8세대(v1 → v8)에 걸쳐 단순 데이터 증량이 아닌 **정량 오류 해부(Autopsy) → 가설 수립 → 손실함수/배치/아키텍처 교정 → Ablation 검증** 사이클을 반복했습니다:

1. **데이터셋 확장 및 비오염 평가 체계 구축 (v1 → v6)**:
   - 학습 코퍼스를 26.9k (v1) → 138.9k (v3) → **282.9k (v6~v8)** 로 확장 (COCO-KO 편향을 30% 이하로 제한하고 DataComp 필터링 LAION-KO, PixMo-Docs, 한국어 일상·랜드마크·한식·영수증·필기 결합).
   - 학습과 0% 겹치는 국제 실사 평가셋 **XM3600-KO (3,600장)** + held-out 문서 600장(eval_ood_v6) + 실제 아이폰 OOD 크롭 13장으로 구성된 **4-Suite 통합 평가 벤치마크** 확립.
2. **거짓 네거티브(FN) 충돌 해결 & 문서 도메인 분리 (v5 → v7)**:
   - 단순 최근접 이웃 클러스터링(v5_hn)이 같은 개념끼리 밀어내며 OOD 마진을 +0.060 → +0.039로 훼손하는 **False Negative 충돌**을 실험으로 규명.
   - 사전학습 임베딩의 비등방성(p50=0.56, p98=0.726)을 발견해 **Dual-Gate FN-Free Focal SigLIP** (I_t·I_t > 0.82 | I_t·T_t > 0.155 | same_text) + **황금 혼동 대역([0.68, 0.79]) Semi-Hard Batch Packing** + **문서 교차 오답 1.65× 부스트** + **logit_scale/bias 동결** 적용 → Doc Top-5 침입률 36.6% → 0.0~0.2% 박멸.
3. **실시간 양방향 교차모달 지식 증류 (v6 → v7)**:
   - v6의 Vision-Only 증류는 학생의 TextEncoder에 Teacher 감독이 0%였음.
   - v7에서 **Teacher Image Embeddings(282,900×1152)는 디스크 캐시**, GPU에는 **Frozen Teacher TextEncoder만 1.318 GB 상주**시켜 실시간 양방향 Soft-Logit KL(I→T & T→I, τ=0.04) + 비대칭 FP 오버슈트 마진 손실을 구현 → CrossModal_KL 0.1546 → 0.1186, OffDiag_r 0.8607 → 0.8980, v7 Large-256이 1.1B Teacher의 P100 R@5 (99.85%)를 99.86%로 추월.
4. **v8 4대 최종 돌파구 (+64 HN Bank · modules_to_save · 순수 FP32 손실 · 384px 전 계층 업그레이드)**:
   - **+64 Compositional & Curated OOD Hard-Negative Text Bank (B × (B + 64))**: "3D 프린터" vs 복사기, "라즈베리파이" vs 라즈베리 디저트, "기타 들고 있는 사람" vs 악보 같은 어휘 단축·조합형 오탐을 손실 행렬에서 직접 교정(Teacher FN-safe 게이팅으로 오감점 0%) → 동일 컷오프 기준 부재 쿼리 오탐 **-59%** 급감!
   - **PEFT modules_to_save 영구 해결**: v6/v7에서 adapter_model.safetensors가 풀링 헤드·정규화층을 침묵 드롭하던 결함을 modules_to_save=["post_layernorm", "final_layer_norm", "head"]로 영구 해결(저장→재로드 오차 0.00000000).
   - **순수 FP32 손실 + 현실형 중간 길이 쿼리 합성 + Cross-Trajectory Model Soup & Stage-2 Polish**: 4개 계층 전원 역대 최고점 경신 (v8 Teacher 90.397, **v8 Large-384 89.945 (+1.303)**, v8 Large-256 89.869, **v8 Base-384 88.085 (+2.523 vs v6)**).

## 3-2. Core ML ANE 배포 & 양자화 공학

![[fig4_coreml_ane_parity_and_quantization.png]]

1. **무손실 어휘 가지치기 (Vocab Pruning)**: Gemma 256,000 어휘 중 한/영/바이트폴백 **81,875개(32.0%)** 만 남겨 **cos = 1.000000 완전 무손실**로 모델 용량 ~350 MB 절감.
2. **27층 ViT Apple Neural Engine FP16 오버플로우 수학적 해결 (scripts/convert_to_coreml.py)**:
   - v3에서 Core ML FP16 변환 시 cos = 0.9688로 붕괴하던 원인이 9층 이후 잔차 아웃라이어 |x| = 2,150.57의 LayerNorm 분산 제곱(4.62M >> 65,504 FP16 max)과 GELU x³(32.5M) 오버플로우임을 규명.
   - v4의 FLOAT32 우회가 ANE를 꺼뜨려 10배 느려진 문제를, LayerNorm의 스케일 불변성(LN(x/16) == LN(x))을 이용한 **Residual Equivariant Rescaling(1/16)** + **SafeFP16GELUTanh(clamp ±6)** + **SafeFP16LayerNorm(8x/16x)** 으로 해결 → **ANE FP16 10~15× 풀스피드 복원 + Vision 0.9905~0.9921 / Text 0.9998~0.9999 무손실 패리티 달성**.
3. **실측 기반 Mixed 양자화 채택**: Vision int8_block(32)은 0.9315로 기각, Text int8_block(32)(0.9955)만 적용하는 Mixed 모드로 Large-384를 1,041 MB → 840 MB (-201 MB), Large-256을 1,036 MB → 837 MB (-199 MB)로 경량화.

## 3-3. iOS 앱 코드 & 하이브리드 검색 엔진 최적화 (Round 1 → Round 8)

![[fig3_realworld_4200_cutoff_precision.png]]
> **상세 코드 명세**: [[Graphos - 앱 코드 최적화 명세]] 참조

- **메모리·안정성**: 대형 모델 상호배타 Lazy Load + heavyModelLock 직렬화(앱 시작 OOM 크래시 0건), 경량 Base 양쪽 인코더 RAM 동시 상주 + 락 분리, EXIF 8방향 Zero-Copy 회전(97 MB RAM 스파이크 제거), @ModelActor DB 스레드 분리, BGProcessingTask 백그라운드 인덱싱, PhotoDetailView 다운샘플링.
- **속도**: vDSP SIMD 픽셀 정규화·벡터 내적, 2단계 스마트 OCR(.fast → .accurate, 스크린샷은 1280px 직행), 문서 프로토타입 UserDefaults 영구 캐시(첫 검색 0ms), 단일 패스 쿼리 인코딩(텍스트 지연 2배 단축), 메타데이터 전용 쿼리 **0ms 패스트패스**.
- **검색 정밀도·재현율 (4,200장 혼합 보관함 실측)**:
  - SearchQueryParser.swift 신설(날짜·일/월/계절/상대기간·스크린샷 캡처/캡쳐·즐겨찾기·복합명사 보호).
  - 한글-영문 약어 자동 분리("3d프린터"→"3D 프린터", 영단어 "airplane" 보호) + 일상 축약어("스벅", "아아", "카톡") 임베딩·OCR 동치 구제.
  - OCR 4대 P0 사각지대 수정 + 3-Tier 문서 게이트 + 전체 보관함 Q50/Q16 통계 + strongCount Adaptive Top-Drop 2-Tier(R8_balanced):
    - 광범위 재현율 **20.7% → 43.4% / 50.4%** (정밀도 **46.9~50.1%**, 문서 오탐 **0건**!)
    - 희소 500쿼리 불필요 잡음 ExtraFP **17.36장 → 7.74장 (-55%)** (T1+2 적중률 98.8%)
    - 부재 OOD 10쿼리 오탐 **49~71건 → 19~26건 (-49~63%)**

## 3-4. 크로스플랫폼(Android ONNX) & 무인 CI/CD · 안전 인프라
- **Android 지원**: SigLIP 2 양자화 ONNX(W8A32) 추출 및 Android 루트 통합.
- **무료 macOS Apple Silicon CI/CD (.github/workflows/ios-build.yml)**: Mac 없이 Windows 데스크톱에서도 커밋·디스패치만으로 PyTorch → Core ML 변환 → 코사인 패리티 검증 → Xcode Release 빌드 → Unsigned .ipa 아티팩트까지 전 자동화(6~12분).
- **장기 무인 학습 안전 인프라**: gpu_safety_watchdog.py(80°C 경고 / 85°C 자동 차단, 전 기간 RTX 5070 Ti 49~56°C 안전 완주), ASRock BIOS AC Power Loss = Power On, Tailscale --unattended, OpenSSH 원격 운영 환경 구축.

---

# 4. 실패·기각 실험 오답 노트 & 제3자 감사(Cold Audit) 검증 이력

*(심사위원이 가장 높이 평가하는 "엔지니어링 성숙도" 증명 섹션입니다.)*

## 4-1. 정량 근거로 기각·교정한 5대 실패 사례
1. **v5_hn 최근접 이웃 클러스터링** → OOD 마진 +0.0601 → +0.0389 악화(False Negative 충돌 실증) → Dual-Gate FN-Free + [0.68, 0.79] Semi-Hard로 전환.
2. **Multi-Crop 6-Crop Late Interaction** → 실측 정답 +0.0000, 오탐 +0.015~+0.049 악화 + 6~100× 비용 증가 → 정량 기각, 대신 576패치 Large-384 단일 패스 고해상도로 해결.
3. **Vision int8_block(32) 양자화** → Apple Silicon 실측 0.9315 < 0.985 → 기각, Mixed(Vision FP16 + Text int8_block 0.9955) 채택.
4. **PEFT modules_to_save 미등록 침묵 드롭(v6/v7)** → 재로드 시 -0.44 손실 적발 → modules_to_save 명시 및 0.00000000 패리티 단위 검증 도입.
5. **autocast(bf16) 내부 FP32 행렬곱 암묵적 다운캐스트(v8)** → float32 @ float32가 bf16으로 내려가 logit_scale=108.5에 양자화 오차를 유발함을 제3자 감사로 적발 → 손실 계산 전량 autocast 블록 외부 순수 FP32로 분리.

## 4-2. 독립 제3자 감사(Cold Third-Party Audit) 4회 수행 이력
자신이 작성한 코드의 맹점을 제거하기 위해 독립된 검증 에이전트로 총 4회 냉정 감사를 실시했습니다:
- **Round 3 (1차 + 사후 교차 감사)**: obtainImageModel NSLock 재진입 데드락, heavyModelLock 미보호 OOM 레이스, EXIF Mirrored 2방향 행렬 부호 오류 적발 및 전량 수정.
- **Round 5 (미점검 10파일 감사)**: convert_to_coreml.py detect_outlier_start_layer off-by-one(L9→L10), PhotoDetailView 원본 해상도 OOM, SearchingView 비동기 결과 덮어쓰기 레이스 수정.
- **Round 7 (사후 검증)**: P0 7건 + P1 7건(1글자 단독 OCR 바이패스, softMetaBoost의 OOD 게이트 오염, SafeFP16PostLN과 ResidualRescale 이중 축소 언더플로우, SearchQueryParser 2글자 조사 "에서/중에" 등) 전량 수정.
- **Round 8 (iOS & ML 동시 감사)**: Swift 6 MainActor 격리 위반·imageSize 무락 레이스(P0), v8_hard_negatives.py 1글자 경계 치환 10.5% 비문 생성(P1), autocast(bf16) 손실 다운캐스트(P1), 31 GB 호스트 state_map CPU RAM 38 GB OOM 위험(P1) 사전 차단.

---

# 5. 앞으로 최적화 가능한 부분 (Future Improvements & Roadmap)

## 5-1. 단기 개선 과제 (즉시 착수 가능, High ROI)
1. **사용자 실사진 앨범 End-to-End 정성·정량 평가**:
   - XM3600 같은 공개 벤치마크를 넘어, 실제 사용자 아이폰 앨범(1,000~5,000장, 개인 일상·전자부품·굿노트·카톡 혼합)에 v8 4종 + Round-8 컷오프를 직접 돌려 **실제 첫 화면 정밀도(Precision@15), 부재 쿼리 0건 통과율, 실전 실패 케이스**를 수집하고 SearchCalibration을 미세 튜닝.
2. **UI/UX 최종 마감 & PR 4 머지**:
   - iOS 기본 사진 앱 대비 미세 UI 불일치(그리드 간격·애니메이션·상세뷰 제스처) 정비, 검색 결과 내 [AI / OCR / TAG] 디버그 토글 정리 및 main 브랜치 병합.
3. **인덱싱 배치 추론(Batch Inference) 가속**:
   - 현재 Core ML ImageEncoder는 shape=(1, 3, H, W) 단건 추론. iOS 18 ANE에서 batch=4~8 배치 추론 모델(또는 MLBatchProvider)을 병렬 공급하면 초기 수천 장 인덱싱 시간을 추가 **1.5~2.2× 단축** 가능.

## 5-2. 중기 개선 과제 (검색 능력의 차원을 넓히는 기능 확장)
1. **GPS 메타데이터 역지오코딩(Reverse Geocoding) & 위치 검색 통합**:
   - PHAsset.location 좌표를 오프라인 한국 행정구역(시/군/구/동·주요 랜드마크) 폴리곤 DB와 매칭해 "제주도 바다", "강남역 카페", "작년 부산 여행"을 0ms 공간 필터 + 시맨틱 검색으로 결합 (현재 날짜·스크린샷·즐겨찾기와 완벽히 동일한 0-마이그레이션 구조!).
2. **온디바이스 인물·얼굴 클러스터링 (VNDetectFaceRectanglesRequest + Face Embedding)**:
   - Apple Vision 얼굴 검출 + 경량 얼굴 임베딩을 결합하면 "민준이랑 찍은 사진", "엄마 생일" 같은 개인 고유 인물 검색까지 완전 오프라인 구현 가능.
3. **이미지-이미지(Image-to-Image) 유사 사진 검색 & 중복/흐린 사진 정리**:
   - 이미 SwiftData에 모든 사진의 L2 정규화 SigLIP 2 벡터가 저장되어 있으므로, **추가 모델 용량 0 MB**로 "이 사진과 비슷한 사진 찾기" 및 "연사 중복 사진 묶기(cos > 0.94)" 기능을 즉시 구현 가능!
4. **SQLite/Accelerate 벡터 인덱스(HNSW/IVF) 도입**:
   - 현재 수천 장 규모에서는 vDSP_dotpr 선형 스캔이 1~2ms로 충분하지만, 사진이 **5만~10만 장**을 넘어가면 양자화 벡터(PQ/SQ8) 또는 경량 IVF 인덱스로 메모리 점유(10만 × 1024 × 4B = 400 MB → 100 MB)와 검색 지연을 4배 절감 가능.

## 5-3. 장기 개선 과제 (차세대 온디바이스 AI 고도화)
1. **QAT(Quantization-Aware Training) 기반 INT4 / 6-bit Palettization**:
   - v7에서 사후 양자화(PTQ) Vision int8_block이 0.9315로 하락했던 한계를, **학습 단계에서 가짜 양자화(FakeQuant)를 넣는 QAT**로 극복하면 Large-384를 **450~550 MB** 로 절반 압축하면서도 cos > 0.990을 유지할 수 있음.
2. **하드웨어/전문 도메인 실제 이미지 데이터셋 보강**:
   - train_v6.jsonl 내 아두이노(14장), 메인보드(9장), 그래픽카드(4장), 프린터(239장) 등 공대/일상 소수 도메인 실사 이미지를 OpenImages/LVIS/자체 크롤링으로 5,000~10,000장 보강하면 "3D 프린터"류 정밀도가 한 단계 더 도약.
3. **온디바이스 초소형 VLM(예: 1~2B 4-bit) 선택적 2단계 리랭커(Reranker)**:
   - 1단계 SigLIP 2가 10ms 만에 뽑은 상위 10장 후보에 대해서만, 복잡한 논리/관계 질문("기타를 들고 있지만 치고 있지는 않은 사람", "영수증 중 1만 원 이상인 것")을 초소형 VLM이 정밀 재정렬(Rerank)하는 **Retrieve-then-Rerank** 2단계 아키텍처로 진화.
4. **Android NPU(Qualcomm QNN / Samsung ENN / NNAPI) 최적화**:
   - 현재 CPU/ONNX W8A32 수준인 Android 파이프라인에 iOS와 동일한 Round-8 HybridPhotoSearchEngine 컷오프·OCR 로직과 NPU Delegate를 이식해 양 플랫폼 100% 품질 통일.

---

# 6. 보고서 완성도를 높이는 추가 첨부 아이디어 & 심사 Q&A 방어 스크립트

## 6-1. 보고서에 추가하면 평가 점수가 확 올라가는 4가지 요소
1. **실기기 아이폰 비교 스크린샷(Before vs After 3쌍)**:
   - ① "3D 프린터" (v3 잡음 다수 → v8 깔끔한 차단/정확 매칭)
   - ② "타이어" (v4 굿노트 행렬 오탐 → v8 문서 오탐 0건)
   - ③ "작년 여름 바다" / "어제 캡쳐본" (v8 날짜/스크린샷 필터 배지 칩 + 2-Tier "관련 사진 더보기")
2. **프라이버시·비용 비교표 (Graphos 온디바이스 vs 클라우드 API)**:
   - 사진 5,000장 인덱싱 + 월 300회 검색 기준: 외부 VLM API 호출 시 월 수만 원 + 개인 사진 서버 전송 vs Graphos **서버 비용 0원 · 외부 네트워크 전송 0 Byte**.
3. **재현 가능성(Reproducibility) 부록**:
   - GitHub Actions CI Run ID(Run 50666984370 등 6종), Git 커밋 해시(2bcb1f9), GitHub Release(v1.0-models), 학습 하이퍼파라미터 표 명시 → *"말뿐인 수치가 아니라 전부 CI와 코드로 재현 가능한 공학적 결과"* 입증.
4. **역할 분담 및 개발 타임라인 간트 차트 / 마일스톤 표** (12/13 v1 → 12/21 v8, 43 커밋, 45 학습/평가 스크립트, 37 Swift 파일).

## 6-2. 교수님 / 심사위원 예상 송곳 질문 10선 & 데이터 기반 모범 답변

1. **Q. Apple 기본 사진 앱 검색이나 Google Photos와 뭐가 다른가요?**
   - **A.** Google Photos는 사진을 클라우드 서버에 올려야 하므로 프라이버시 우려가 있고 오프라인에서 못 씁니다. Apple 기본 사진 앱은 최신 기기(Apple Intelligence) 의존성이 크고 커스텀 한국어 검색·문서 분리 로직을 제어할 수 없습니다. Graphos는 **100% 오프라인·기기 무관·안드로이드 확장 가능**하며, 한국어 구어체/축약어(스벅, 캡쳐본)와 문서 오탐 차단(Doc Top-5 0.0%)에 특화되었습니다.
2. **Q. R@10이 95~99%라고 하는데, 실제 앱에서도 99% 정확도로 나오나요?**
   - **A.** 아닙니다. 저희도 그 한계를 직시해 R@10을 최종 기준으로 쓰지 않았습니다. R@10은 순위 지표일 뿐이고 실사용은 컷오프·부재 쿼리·광범위 재현율이 핵심입니다. 그래서 **4,200장 혼합 보관함(국제 실사 3,600 + 문서 600)에서 실제 앱 컷오프를 그대로 시뮬레이션**해 광범위 정밀도 46.9~50.1%, 문서 오탐 0건, 희소 잡음 ExtraFP -55%, 부재 쿼리 오탐 -61%를 별도로 검증했습니다.
3. **Q. 왜 CLIP이 아니라 SigLIP 2를 선택했나요?**
   - **A.** CLIP은 Softmax 분모 때문에 수만 장의 거대 배치가 필요하지만, SigLIP 2는 쌍별 Sigmoid BCE라 단일 GPU(RTX 5070 Ti 16 GB)에서도 안정적으로 학습됩니다. 무엇보다 칸별 가중치 제어가 가능해 **Dual-Gate FN 마스킹, 문서 교차 1.65× 부스트, +64 하드 네거티브 텍스트 뱅크**를 자연스럽게 결합할 수 있었습니다.
4. **Q. 1.1B Teacher(SO400M-384)를 바로 앱에 넣지 않고 왜 Student로 증류했나요?**
   - **A.** 1.1B Teacher는 .ipa가 1.38 GB로 무겁고 729패치라 인덱싱이 느리며, 27층 아웃라이어 때문에 Core ML FP16 패리티가 0.9721에 머뭅니다. 반면 **v8 Student Large-384(576패치)는 840 MB (Mixed)에 Core ML 패리티 0.9905, 실전 잡음 ExtraFP 7.74로 오히려 Teacher(8.06)보다 깨끗**하고, **v8 Base-384는 359 MB 초경량에 양쪽 인코더 동시 상주**가 가능합니다.
5. **Q. v6 → v7 → v8에서 가장 효과가 컸던 단일 기법은 무엇인가요?**
   - **A.** 목적에 따라 두 가지입니다. ① **순위/정확도(Master Score)** 측면에서는 v7의 **Frozen Teacher TextEncoder(1.32 GB) 실시간 양방향 Cross-Modal Soft-Logit KD**가 Base-384 +2.19, Large-256 +1.20으로 가장 컸고, ② **실사용 오탐/부재 쿼리 억제** 측면에서는 v8의 **+64 Compositional & Curated OOD HN Text Bank** 가 동일 컷오프에서 부재 오탐을 -59% 줄였습니다.
6. **Q. Core ML 변환 시 LayerNorm FP16 오버플로우를 어떻게 해결했나요?**
   - **A.** LayerNorm의 스케일 불변성(LN(x/16) == LN(x))을 활용해 아웃라이어 시작 층 직후 잔차 스트림을 1/16로 축소하고 하위 층 out_proj/fc2 가중치도 1/16로 나누는 **Residual Equivariant Rescaling**을 적용했습니다. FP32 수학적 동치(cos=1.0)를 유지하면서 제곱값을 4.62M → 18,063 (<< 65,504)로 줄여 ANE FP16 10~15× 속도와 0.992 정밀도를 동시 확보했습니다.
7. **Q. 굿노트 필기나 영수증이 일반 검색에 섞이는 문제는 어떻게 해결했나요?**
   - **A.** **모델 + 검색 엔진 2중 방어**입니다. ① 학습 시 자연 사진↔문서 교차 오답에 1.65× 부스트 + 64 HN 뱅크에 굿노트/악보/카톡 쿼리를 넣어 Doc Top-5 침입률을 36.6% → 0.0~0.2%로 낮췄고, ② 앱에서는 시각 문서 프로토타입 + PHAsset.isScreenshot + OCR 80자 이상 **3-Tier 감점 게이트**와 **OCR IDF 희귀도 필터**로 4,200장 광범위 검색 문서 오탐 **0건**을 달성했습니다.
8. **Q. 왜 이미지 인코더에 INT8 양자화를 쓰지 않았나요?**
   - **A.** 실제 Apple Silicon macOS CI에서 int8_block(32)을 측정한 결과 Vision은 코사인 유사도가 0.9315로 급락(0.985 기준 미달)했지만, Text는 0.9955로 거의 무손실이었습니다. 따라서 추측이 아닌 실측 근거로 Vision FP16 + Text int8_block의 **Mixed 모드(-200 MB)** 만 채택했습니다.
9. **Q. 아이폰에서 사진 수천 장을 인덱싱할 때 배터리·메모리·발열 문제는 없나요?**
   - **A.** 대형 모델은 Image/Text 인코더를 상호배타 Lazy Load + heavyModelLock 직렬화해 OOM 크래시를 원천 차단했고, EXIF 회전은 Zero-Copy 단일 패스로 97 MB RAM 스파이크를 없앴습니다. 또한 최신 사진 우선 인덱싱 + BGProcessingTask로 충전 중 백그라운드 처리하며, 2단계 OCR(.fast→.accurate)로 불필요한 연산을 대폭 줄였습니다.
10. **Q. 학습 데이터가 공개 데이터 위주인데, 개인 앨범의 특수한 사진에는 한계가 있지 않나요?**
    - **A.** 맞습니다. 그래서 단기 로드맵 1순위로 실제 사용자 앨범 End-to-End 평가를 계획했고, 중장기적으로는 공대/일상 소수 도메인 실사 보강, GPS 오프라인 역지오코딩, 얼굴 클러스터링, 그리고 기존 저장 벡터를 재활용한 이미지-이미지 유사 검색으로 확장할 계획입니다.

> [!info]- 🔗 위키 연결
> - 상위: [[프로젝트]] · [[데이터·AI 지도]]
> - 수업: [[인공지능]]
> - 프로젝트: [[Graphos]] · [[Graphos - 정량 지표 통합표]] · [[Graphos - 앱 코드 최적화 명세]] · [[Graphos - v1~v8 완전 학습 가이드]]
