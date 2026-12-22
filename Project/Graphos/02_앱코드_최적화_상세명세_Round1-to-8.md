# Graphos-IOS 앱 코드 · 검색 엔진 · Core ML 최적화 상세 명세서 (Round 1 → Round 8)

> **기준 브랜치**: `Graphos-IOS` `feature/ios-photos-ui-polish` @ `2bcb1f9` (총 43 커밋, 37개 Swift 파일 ~6,500 LOC, Xcode 16/26 Release CI GREEN)
>
> 이 문서는 보고서의 **"3-3. 앱 코드 최적화"** 장에 파일별·라운드별 근거와 Before/After 아키텍처를 구체적으로 인용할 수 있도록 정리한 기술 명세서입니다.

---

## 1. 파일별 핵심 최적화 요약 (Top 10 핵심 모듈)

| 파일명 | 코드량 | 담당 역할 | 핵심 최적화 및 해결한 결함 |
|---|---:|---|---|
| `GraphosCoreMLModelProvider.swift` | 742 L | Core ML ANE 추론 · 전처리 · 쿼리 인코딩 | 대형 모델 상호배타 Lazy Load + `heavyModelLock` 직렬화(OOM 크래시 0건), 경량 모델(`≤768d`) 양쪽 인코더 RAM 동시 상주 + 락 분리, `vDSP` SIMD 픽셀 정규화, **EXIF 8방향 Zero-Copy 회전**(97 MB 스파이크 제거), `graphos_metadata.json` `<0.1ms` 경량 로드, 문서 프로토타입 `UserDefaults` 영구 캐시, 대소문자 보존 LRU 캐시(32개), 단일 패스 쿼리 인코딩(2× 고속), 한글-영문 약어 자동 분리(`"3d프린터"→"3D 프린터"`) + 일상 축약어(`"스벅/아아/카톡"`), Swift 6 `nonisolated` 락-세이프 메타 프로퍼티 |
| `HybridPhotoSearchEngine.swift` | 681 L | 하이브리드 랭킹 · OCR · 문서 게이트 · 2-Tier 컷오프 | `vDSP_dotpr` SIMD 고속 내적, **OCR 4대 P0 사각지대 수정**(1글자 명사 바이패스 금지, 영수증 카테고리 메타명사 분리, iOS UI 불용어 30종 제거, 묘사 문장 소프트 부스트), OCR 축약어 동치(`"스벅"↔"스타벅스"`), 코퍼스 자동 IDF 희귀도 필터(`DF ≤ 20%`), **3-Tier 문서/스크린샷 감점 게이트**(이중 감점 차단), **전체 보관함 `Q50/Q16` 배경 통계**(날짜 필터 통계 자폭 차단), `strongCount` Adaptive Top-Drop 2-Tier(`exact 300 + related 60`), 해상도별 `SearchCalibration.forModel` + `R8_balanced` |
| `SearchQueryParser.swift` | 611 L | 한국어/영어 자연어 메타데이터 파서 | 일(`2025년 8월 15일`)·월·계절·연도·상대기간(`최근 N일/N주 동안`, `오늘/어제/지난주/지난달`)·스크린샷(`캡처/캡쳐` 양쪽 표기)·즐겨찾기 분리, `"YYYY년 겨울"` 연초(1~2월)+연말(12~익년2월) 합집합 처리, 복합명사 보호(`"오늘의집"`, `"겨울왕국"`, `"봄버자켓"`, `"돌봄"`), **0ms 메타데이터 전용 패스트패스**, Swift 6 `nonisolated init`/`Equatable` |
| `MainViewModel.swift` | 712 L | 앱 상태 관리 · 검색 오케스트레이션 · 백그라운드 인덱싱 | 0ms 메타데이터 패스트패스 연동, `cachedSearchCandidates` 캐싱, `activeSearchID` 비동기 검색 취소/덮어쓰기 방지 가드, 인덱싱 중 `@Published` UI 리드로우 폭풍 제거, 최신 사진 우선 인덱싱 + 검색 중 일시정지(`0.5s` 경량 / `6.0s` 대형) |
| `PhotoToLabelService.swift` | 337 L | 사진 인덱싱 파이프라인 (이미지 디코드 → Core ML + OCR) | 프리페치 파이프라인, 스크린샷 `1280px` 고해상도 디코드(세로 긴 스크린샷 폰트 손실 방지), 저화질 Degraded 프레임 스킵 가드, 실패 재시도 및 증분 인덱싱(`ocr_only_v2`) |
| `PhotoOCRService.swift` | 194 L | Apple Vision 2단계 스마트 OCR | 일반 사진 2단계(`.fast` 사전 감지 → 글자 있을 때만 `.accurate`)로 무의미한 연산 대폭 절감, 스크린샷은 `skipFastDetector` + `minimumTextHeight=0.010` 직행, 전역 `confidence ≥ 0.35` 필터 |
| `PhotoIndexStorageManager.swift` | 172 L | SwiftData 로컬 임베딩·OCR 영구 저장소 | **`@ModelActor` 백그라운드 DB 스레드 분리**(인덱싱 중 메인 스레드 프레임 드롭 제거), 배치 쓰기(Batched Save), `modelSignature` 기반 자동 모델 변경 감지·재인덱싱 |
| `BackgroundIndexingCoordinator.swift` | 193 L | iOS `BGProcessingTask` 백그라운드 인덱싱 | 앱을 닫거나 다른 앱을 쓰는 동안에도 충전/유휴 시 자동 인덱싱 지속 + 만료 핸들러 안전 중단 |
| `SearchingView.swift` / `PhotoDetailView.swift` | 491 / 477 L | 검색 UI · 2-Tier 표시 · 상세 뷰 | 활성 메타데이터 필터 배지 칩, 접힘형 Tier 2 `"관련 사진 더보기"`, `[AI / OCR / TAG]` 점수 배지 토글, `PhotoDetailView` 다운샘플링(고해상도 원본 OOM 차단), `PhotoGridCell` 클로저 분리 |
| `scripts/convert_to_coreml.py` | 512 L | PyTorch → Core ML ANE 변환기 | `CoreMLFriendlyMHA`, `detect_outlier_start_layer`(off-by-one 수정), `Residual Equivariant Rescaling(1/16)`, `SafeFP16GELUTanh`, `SafeFP16LayerNorm(8x/16x)`, `Mixed` 모드(`Vision FP16 + Text int8_block`), 변환 전후 PyTorch FP32 vs Core ML 코사인 자동 검증 |

---

## 2. 라운드별 문제 → 원인 → 해결 → 정량 효과 (`Round 1 → Round 8`)

### Round 1~2: 초기 Core ML 엔진 도입 & OOM/잡음 긴급 진화
- **문제**: ① 앱 시작 시 1.1B ImageEncoder와 TextEncoder를 동시 로드해 검은 화면 후 즉시 OOM 크래시 ② `"기타를 들고 있는 사람"` 검색 시 메모지·타브 악보 대거 노출 ③ `"타이어"` 검색 시 굿노트 행렬 캡처 노출.
- **해결**:
  - 상호배타 Lazy Loading(시작 메모리 `0 MB`) + `UIApplicationDidReceiveMemoryWarning` 자동 언로드.
  - 느슨한 OCR `.contains()` 폐기 → 공백·구두점 기반 **단어 경계 `ocrWordSet`** + **코퍼스 IDF 희귀도(`DF ≤ 20%`)** + 한국어 명령형 어미 제거(`"~ 찾아줘"`, `"~ 찍은 사진"`).
  - 2단계 스마트 OCR(`.fast` → `.accurate`) + `BGProcessingTask` + 로딩창 사전 안내 UI.

### Round 3: 시스템 성능 극대화 + 1·2차 독립 제3자 감사
- **최적화 적용 (`768cd08`, `74c04d7`, `19c0a5b`)**:
  - CPU 스칼라 루프 픽셀 정규화 → **`vDSP_vfltu8` + `vDSP_vsmsa` SIMD 벡터화**.
  - 별도 비트맵 버퍼 복사 EXIF 회전(20~97 MB 스파이크) → **`CGContext` 단일 드로우 패스 Zero-Copy EXIF 8방향 회전**.
  - 경량 모델(`≤768d`)은 Image/Text 인코더 **RAM 동시 상주 + 락 분리**로 인덱싱 중 즉시 검색 가능.
  - `graphos_metadata.json`(`<200B`) 분리로 앱 기동 시 메인 스레드 JSON 파싱(`<0.1ms`), 문서 프로토타입 `UserDefaults` 영구 캐시(첫 검색 `0ms`).
- **제3자 사후 감사로 잡은 치명 버그**:
  - `obtainImageModel` 내부에서 `stateLock`을 잡은 채 `resolveCompiledURL()`을 호출해 발생하던 **`NSLock` 재진입 데드락** 원천 제거.
  - 대형 모델의 언로드→로드→추론을 `heavyModelLock` 단일 락으로 직렬화해 멀티스레드 OOM 레이스 제거.
  - EXIF `.leftMirrored` / `.rightMirrored` 아핀 행렬 부호 오류 교정.

### Round 4: 메인 스레드 UI 부드러움 확보 (`b1a71bd`, `1349794`)
- **문제**: 수천 장 백그라운드 인덱싱 중 SwiftData 저장과 `@Published` 상태 갱신이 메인 스레드를 점유해 120Hz 스크롤이 끊김.
- **해결**: SwiftData 임베딩 I/O를 **`@ModelActor` 전용 백그라운드 액터**로 완전 분리하고, `PhotoGridCell`의 `MainViewModel` 직접 관찰을 클로저 주입으로 해체해 불필요한 전체 그리드 리드로우 폭풍 제거.

### Round 5: 미점검 10개 파일 전수 제3자 감사 (`72a2c56`)
- **적발 및 수정**:
  - `convert_to_coreml.py`의 `detect_outlier_start_layer()`가 아웃라이어 출력 층 `idx` 자체가 아니라 다음 층 `idx + 1`을 반환해야 하는데 `idx`를 반환하던 **off-by-one 버그** 교정(`L9 → L10`).
  - `PhotoDetailView`의 무제한 원본 이미지 로드 OOM 차단(디스플레이 해상도 다운샘플링).
  - `SearchingView`의 빠른 연속 타이핑 시 이전 느린 검색 결과가 최신 결과를 덮어쓰던 비동기 레이스(`activeSearchID` 가드) 제거.

### Round 6: 쿼리 인코딩 2배 고속화 & 모델별 실측 캘리브레이션 (`962d608`)
- **발견**: 프롬프트 Ablation 실측 결과, 짧은 한국어 키워드를 직접 학습한 `v5/v6` 이후에는 `"~ 사진"` 앙상블(2회 인코딩)보다 **단일 원문 인코딩**이 Short R@10도 더 높고 텍스트 추론 지연도 **2배 빠름**.
- **해결**: 영문 약어 정규화가 발생한 경우에만 50:50 결합, 평상시는 단일 패스 인코딩 + 3단계 `SearchCalibration` 적용.

### Round 7: 검색 엔진 아키텍처 전면 개편 + 제3자 감사 P0 7건/P1 7건 (`62feebe`, `461b7d4`)
- **구조 혁신**:
  - `SearchQueryParser.swift` 신설 → 날짜·계절·상대기간·스크린샷·즐겨찾기 파싱 + **0ms 메타데이터 패스트패스**.
  - `HybridPhotoSearchEngine.swift` → Apple Photos 방식 **2-Tier(`exact 300 + related 60`)**, **전체 보관함 `Q50/Q16` 통계**, `strongCount` 조건부 `top3` Adaptive Top-Drop (광범위 재현율 **`20.7% → 49.7%`**, 문서 오탐 **0건**), 3-Tier `isScreenshot` 문서 게이트, OCR 4대 P0 사각지대 수정.
  - `Graphos_UITests.swift`에 Swift Testing 회귀 단위 테스트 구축.
- **제3자 사후 감사 P0 7건/P1 7건 수정**: 1글자 단독 쿼리(`"차/표/비/개/집"`) OCR 바이패스 차단, `softMetaBoost`가 OOD `zMax` 게이트를 오염시키던 버그 수정, `SafeFP16PostLN`과 `ResidualRescale` 이중 `1/256` 축소 언더플로우 차단.

### Round 8: `v8` 실측 정밀도 최적화 & 제3자 감사 (`2bcb1f9`)
- **구조 개선**:
  - 한국어 실사용 표기 **`"캡쳐"` / `"캡쳐본"`** + **`"최근 N주 동안"`** 완벽 지원.
  - 한글-영문 약어 자동 공백 분리(`"3d프린터"→"3D 프린터"`, `"qr코드"→"QR 코드"`, 영어 `"airplane"`/`"macbook"` 오절단 차단) + 일상 축약어(`"스벅"`, `"아아"`, `"카톡"`, `"치맥"`, `"인스타"`) 임베딩 보강 및 OCR 동치 구제(`"스벅 영수증"`).
  - 해상도·차원별 `SearchCalibration.forModel(embeddingDim:imageSize:)` + 4,200장 실측 최적 **`R8_balanced`** 적용 → 희소 잡음 `ExtraFP` **`-46~55%`**, 부재 오탐 **`-49~63%`**, 광범위 정밀도 **`46.9~50.1%`**, 문서 오탐 **0건** 달성.
- **제3자 감사 P0 수정**: Swift 6 `SWIFT_DEFAULT_ACTOR_ISOLATION=MainActor` 환경에서 `Task.detached`가 `GraphosCoreMLModelProvider.imageSize`를 무락으로 읽던 격리 위반·데이터 레이스를 `readMetadataSnapshot()` 기반 `nonisolated` 계산 프로퍼티로 완전 해결 (Xcode Release CI `#50666399057` 1분 12초 GREEN 통과).
