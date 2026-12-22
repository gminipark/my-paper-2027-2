# Visual-WSD / WSD-ViG 문헌 분석 및 최신 논문 업데이트

- **업데이트 기준일:** 2026-12-22
- **공유 폴더 재확인:** `\\163.180.175.31\gmpark\논문\WSD` 확인 결과 신규 추가 파일 없음(기존 6개 파일 동일).
- **로컬 분석 원문(`references/`):**
  - `11558_WSD_ViG_A_Dataset_for_Wo.pdf` (15 pages, ACL ARR 2026 October Submission #11558)
  - `11558_WSD_ViG_A_Dataset_for_Wo_Explanation Of Revisions PDF.pdf` (8 pages)
  - `WSD-ViG_ A Dataset for Word Sense Disambiguation with Visual Grounding _ OpenReview.pdf` (5 pages)
- **검증 원칙:** 외부 신규 논문은 arXiv Atom API·ACL Anthology 공식 `.bib`·검색 결과의 초록/공식 메타데이터에서 **직접 확인된 사실만** 기록했다. PDF 전문을 아직 내려받지 않은 외부 논문은 세부 실험 수치를 추측하지 않고 초록/메타데이터에 명시된 범위만 기재했다.

---

## 1. 기준 원문 요약: WSD-ViG (`references/`)

- **제목:** *WSD-ViG: A Dataset for Word Sense Disambiguation with Visual Grounding*
- **저자/제출처:** Junho Park, Gyu-Min Park, Seong-Bae Park / ACL ARR 2026 October Submission #11558 (Preferred Venue: COLING, Preprint: no) *(출처: `OpenReview.pdf`, p.1)*
- **핵심 태스크:** SemEval-2023 V-WSD의 단의어(monosemous)를 필터링하고, 텍스트만으로는 모호한 합성 문장($a_{\text{sen}}$)과 이미지($c$)를 결합해 WordNet synset을 선택하는 전통적 WSD 정식화 *(출처: `11558_WSD_ViG_A_Dataset_for_Wo.pdf`, §1, §3, pp.1–4)*
- **데이터 규모:** 총 4,061건(train 3,622 / 3,327 words, test 439 / 246 words; V-WSD train 12,869건 중 28.14%만 유지, test 463건 중 439건 유지) *(출처: Table 1, §4.1, p.5)*
- **주요 정량 결과 (zero-shot CoT, test set 439건):**
  - 4개 공개 VLM 평균 정확도: $a_{\text{sen}}$ only **67.67%** → $a_{\text{sen}}+c$ **93.11%** → $a_{\text{sen}}+c+R$ **94.25%** / Human baseline **97.33%** *(출처: Table 4, p.6)*
  - `gemma-3-27b-it` 모달리티 비교: $a_{\text{sen}}$ **73.06 ±0.002%**, image-only($c$) **93.47 ±0.008%**, $c+a_{\text{sen}}$ **95.52 ±0.004%** ($p < 0.05$) *(출처: Table 7, p.8)*
  - 4B VLM 파인튜닝 효과: `gemma-3-4b-it` 89.98% → 94.31%, `Qwen3-VL-4B-Instruct` 90.66% → 93.39% *(출처: Table 3, p.6)*
  - POS/Sense 자동 구축 정확도: `gemma-3-27b-it` POS 98.86%, Eq.(2) 93.39%, Eq.(5)(+R) 95.44% *(출처: Table 2, p.6)*
- **현재 `References`에 이미 인용된 WSD/V-WSD 핵심 문헌 (p.9):**
  - Barnard & Johnson (2005, ImCor), Gella et al. (2016, VerSe), Loureiro & Jorge (2019), Huang et al. (2019, GlossBERT), Song et al. (2021), Raganato et al. (2023, SemEval-2023 Task 1 V-WSD), Kritharoula et al. (2023, EMNLP), Kibria et al. (2024, CoNLL), Wei & King (2024, LREC-COLING), Sumanathilaka et al. (2025, Beyond English Workshop), Navigli (2026, AAAI 40(46):39753–39762).
- **OpenReview 주요 리뷰 쟁점 (요약, `OpenReview.pdf`, pp.2–4):**
  - `gemma-3-27b-it`가 학습 데이터 라벨링·RAG 구축과 평가에 동시 사용되는 순환성(circularity) 우려 (Reviewer e7Ce, p.2)
  - $a_{\text{sen}}$만으로도 평균 67.67% 달성(누수) vs image-only($c$)만으로 93.47% 달성(시각 shortcut) (Reviewer e7Ce, Z3kH, tPt4, pp.2–4)
  - 인간 **text-only** 베이스라인 부재, 439건 소규모 평가의 신뢰구간/유의성 검정 부재, gold 제작자 재평가(retest) 효과 (Reviewer Z3kH, p.3)
  - WordNet 근접 동의어(over-granularity) 문제 미완화 및 $R$(Google Vision RIS) 고정/재현성 미명시 (Reviewer Z3kH, p.3)
  - 단일 출처(SemEval V-WSD) 의존에 따른 확장성 주장 보강 필요 (Reviewer Z3kH, p.3)

---

## 2. 신규 최신 문헌 업데이트 (2024–2026, 원문 미인용)

### A. Visual-WSD / 멀티모달 모호성 직접 관련

1. **Bhattacharya et al. (2026.02)** — *Visual Word Sense Disambiguation with CLIP through Dual-Channel Text Prompting and Image Augmentations*
   - **저자:** Shamik Bhattacharya, Daniel Perkins, Yaren Dogan, Vineeth Konjeti, Sudarshan Srinivasan, Edmon Begoli
   - **출처:** `arXiv:2602.06799v1` (2026-02-06, 9p, pending journal/workshop submission) — https://arxiv.org/abs/2602.06799
   - **핵심 방법론:** 해석 가능한 CLIP 기반 VWSD 프레임워크. 텍스트 임베딩은 WordNet 동의어를 결합한 semantic/photo 이중 채널 프롬프트 앙상블로 보강하고, 이미지 임베딩은 test-time augmentation(TTA)으로 정제 후 코사인 유사도로 매칭.
   - **보고 수치 (초록):** SemEval-2023 VWSD에서 MRR **0.7227 → 0.7590**, Hit Rate **0.5810 → 0.6220**.
   - **주요 발견/한계:** 이중 채널 프롬프트는 저지연·고효과이나, 공격적 이미지 증강은 이득이 미미했고 노이즈가 섞인 WordNet 정의문·다국어 프롬프트 앙상블은 오히려 의미 구체성을 희석함.

2. **Nilukshi & Sumanathilaka (2026.02)** — *Bridging Lexical Ambiguity and Vision: A Mini Review on Visual Word Sense Disambiguation*
   - **저자:** Shashini Nilukshi, Deshan Sumanathilaka
   - **출처:** `arXiv:2602.01193v1` (2026-02-01, Accepted at **IEEE TIC 2026**) — https://arxiv.org/abs/2602.01193
   - **핵심 내용:** 2016–2025년 VWSD 연구(feature/graph 기반 → CLIP 대조학습 → diffusion 기반 text-to-image → LLM 보조 추론)를 종합한 미니 서베이.
   - **보고 수치/결론 (초록):** 파인튜닝 CLIP 및 LLM 강화 VWSD는 zero-shot 베이스라인 대비 MRR 최대 **6–8%** 향상. 여전히 문맥 제한, 고빈도 의미 편향, 다국어 데이터 부족, **더 나은 평가 프레임워크 부재**를 핵심 미해결 과제로 지목(→ WSD-ViG의 동기 강화에 직접 인용 가능).

3. **Qiao, Zhang & Hu (2025.12)** — *Quantum Visual Word Sense Disambiguation: Unraveling Ambiguities Through Quantum Inference Model*
   - **저자:** Wenbo Qiao, Peng Zhang, Qinghua Hu
   - **출처:** `arXiv:2512.24687v1` (2025-12-31) — https://arxiv.org/abs/2512.24687
   - **핵심 방법론:** 여러 출처 gloss의 의미적 불확실성·편향을 줄이기 위해 양자 중첩(superposition)에서 착안한 비지도 **Q-VWSD**(및 고전 컴퓨터용 휴리스틱 버전) 제안.
   - **보고 내용 (초록):** 고전 확률 모델의 양자 일반화 형태이며, 비특화 LLM 생성 gloss를 효과적으로 활용해 기존 SOTA 고전 기법을 능가(정확한 수치는 PDF 전문 확인 필요).

4. **Laba & Hryniv (2026.07)** — *From Sparse to Sense-Grounded: Wikipedia Training for Ukrainian Visual-WSD*
   - **저자:** Yurii Laba, Rostyslav O. Hryniv
   - **출처:** **CoNLL 2026**, pp. 501–514, ACL Anthology `2026.conll-main.29` (DOI: `10.18653/v1/2026.conll-main.29`) — https://aclanthology.org/2026.conll-main.29/
   - **선행 논문:** Laba et al. (2024.05), *Ukrainian Visual Word Sense Disambiguation Benchmark*, UNLP @ LREC-COLING 2024, pp. 61–66 (`2024.unlp-1.8`, DOI: `10.63317/3pn6eqt8c2n9`).
   - **핵심 방법론:** 우크라이나어 Visual-WSD 벤치마크를 **87 → 381건**(172 고유 lemma)으로 확장하고, Wikipedia 기반 확장 가능한 **sense-grounded** 학습 데이터 구축 기법 2종(*SenseWiki-UA*, *RA-Wiki-UA*)을 제안해 다국어 CLIP을 경량 파인튜닝.
   - **보고 수치 (초록):** 두 Wikipedia 데이터셋 결합 시 **HIT@1 37.00% → 43.05%**.
   - **시사점:** SemEval V-WSD 외에 **Wikipedia 기반 독립 이미지 풀**로 Visual-WSD 학습/평가 데이터를 구축한 최신 ACL 계열 선례.

5. **Hromei, Scaiella, Croce & Basili (2026)** — *UniTor at EVWSD-ITA: Zero-Shot Visual Word Sense Disambiguation via Visual Question-Answering*
   - **저자:** Claudiu D. Hromei, Antonio Scaiella, Danilo Croce, Roberto Basili
   - **출처:** **EVALITA 2026** (ACL Anthology 색인) — EVWSD-ITA (Enhanced Visual Word Sense Disambiguation for Italian) shared task 시스템 논문.
   - **핵심 방법론:** 10개 후보 이미지 중 정답을 고르는 이탈리아어 세분화 VWSD(BabelNet 기반 co-hyponym 등 **hard negative** 포함)에 대해, 완전 zero-shot **generate-and-verify** 파이프라인 제안: ① LLM으로 판별적 긍정/부정 시각 질문 + 합성 설명 생성 → ② VQA 모델로 토큰 수준 신뢰도 집계(지역 검증) → ③ CLIP 전역 매칭 점수와 결합.
   - **시사점:** WSD-ViG의 향후 베이스라인(또는 RAG 대안) 및 "hard negative" 설계 논의와 직결됨. *(정확한 Anthology ID 및 수치는 원문 PDF 확인 필요.)*

---

### B. 인접 WSD 평가 병목 및 멀티모달 어휘 모호성 연구

6. **Philippov et al. (2026.07)** — *English Word Sense Disambiguation in 2026: When the Labels Become the Bottleneck*
   - **저자:** Vassili Philippov, Amro Salman, Dmitrii Andreev, Penny Hands, Emil Kaiumov, Pavel Katunin, Anton Nikolaev
   - **출처:** `arXiv:2609.17554v1` (published 2026-07-19, 48p) — https://arxiv.org/abs/2609.17554 (리더보드: `https://glitetech.github.io/sensebench/`)
   - **핵심 내용:** Maru2022 `ALL_NEW` 위에 인간 검증 교정 레이어(`lexEN-v1`: 211개 라벨 수정, 56개 삭제)와 `SenseBench`(57개 모델, 192 runs) 구축. SemCor 재라벨링 후 BEM/ESCHER/ConSeC 재학습 시 미접촉 테스트셋에서도 F1 수 점 상승; 298M bi-encoder `Glite LENS` 공개(Raganato ALL **83.6**, Maru ALL_NEW **87.4**).
   - **보고 수치/핵심 발견 (초록):** `lexEN-v1`에서 최전선 LLM은 **~95%(최고 95.6%)**에 수렴. 어려운 문항에서 세분화된 WordNet sense는 전문가 간에도 불일치(**3인 Fleiss $\kappa$ = 0.537**)가 크며, **coarsening(의미 병합)** 시 평가자 일치도와 모델 정확도가 동반 상승(4개 중 3개 인벤토리에서 최상위 모델이 전문가 일치도 대역 내 진입).
   - **시사점:** WSD-ViG 리뷰어(Z3kH)가 지적한 **WordNet near-synonym over-granularity 문제**에 대한 가장 강력한 2026년 최신 근거이자, coarsened/cluster-level 보조 지표 도입의 정당화 문헌!

7. **Gehring, Meyer & Roth (2026.07)** — *SemEval-2026 Task 5: Rating Plausibility of Word Senses in Ambiguous Stories through Narrative Understanding*
   - **저자:** Janosch Gehring, Selina Meyer, Michael Roth
   - **출처:** **SemEval-2026**, pp. 3691–3703, ACL Anthology `2026.semeval-1.448` (DOI: `10.18653/v1/2026.semeval-1.448`) — https://aclanthology.org/2026.semeval-1.448/
   - **핵심 내용:** **AmbiStory** 데이터셋(4–5문장 단편 이야기 내 동음이의어)을 통해 단일 정답 WSD 대신 **1–5점 Likert 척도 의미 그럴듯함(plausibility) 예측** 정식화.
   - **시사점:** 텍스트만으로는 모호한 맥락을 다룬 최신 SemEval 동향. 다만 시각 모달리티 없이 텍스트 서사 단서로 해석하며, 연속적 plausibility를 다룸(WSD-ViG와의 명확한 차별점).

8. **Pickard et al. (2025.07)** — *SemEval-2025 Task 1: AdMIRe - Advancing Multimodal Idiomaticity Representation*
   - **저자:** Thomas Pickard, Aline Villavicencio, Maggie Mi, Wei He, Dylan Phelps, Marco Idiart
   - **출처:** **SemEval-2025**, pp. 2597–2609, ACL Anthology `2025.semeval-1.330` — https://aclanthology.org/2025.semeval-1.330/
   - **핵심 내용:** 영어·브라질 포르투갈어 관용표현의 문자적/관용적 의미를 정적 이미지 랭킹(Subtask A)과 이미지 시퀀스 다음 이미지 예측(Subtask B)으로 평가. 상위 시스템은 LLM/VLM의 MoE·다중 투표 구조로 인간 수준 도달.
   - **시사점:** SemEval-2023 V-WSD 이후의 대표적 멀티모달 의미 모호성 shared task(관용구 중심이므로 단일 어휘 WordNet sense disambiguation인 WSD-ViG와 차별됨).

9. **Basile, Siciliani, Musacchio & Semeraro (2025.03)** — *Exploring the Word Sense Disambiguation Capabilities of Large Language Models*
   - **저자:** Pierpaolo Basile, Lucia Siciliani, Elio Musacchio, Giovanni Semeraro
   - **출처:** `arXiv:2503.08662v1` (2025-03-11) — https://arxiv.org/abs/2503.08662
   - **핵심 내용:** XL-WSD 및 BabelNet을 확장해 LLM 적합형 2개 서브태스크(① 정의 생성, ② 사전 정의된 후보 의미 중 선택)를 설계. zero-shot LLM은 기존 SOTA를 넘지 못하나, 중간 규모 파인튜닝 모델이 기존 SOTA를 상회.
   - **참고(동명 유사 문헌 주의):** Yae, Skelly, Ranly & LaCasse (2025, *Neural Computing and Applications* 37(6):4093–4110)도 유사 제목으로 LLM WSD 성능을 분석했으므로 혼동 금지.

---

## 3. 핵심 비교표

| 논문 | 연도/출처 | 태스크 정식화 | 데이터셋/규모 | 핵심 방법론 | 보고 수치 (초록·원문 확인분) | 한계 / WSD-ViG 대비 시사점 |
|---|---|---|---|---|---|---|
| **WSD-ViG** (기준 원문) | 2026.10 / ARR #11558 | 텍스트($a_{\text{sen}}$)+이미지($c$) → WordNet synset 선택 | 4,061건 (train 3,622 / test 439, V-WSD 파생) | 5단계 자동 구축 + Google Vision RIS RAG + zero-shot CoT / 4B FT | 4 VLM avg: 67.67% → 93.11% → 94.25% (Human 97.33%); Gemma3 img-only 93.47% | 시각 shortcut·인간 text-only 부재·WordNet 세분성·단일 소스 지적 |
| **Bhattacharya et al.** | 2026.02 / arXiv:2602.06799 | 단문+단어 → 후보 이미지 랭킹 (V-WSD) | SemEval-2023 VWSD | CLIP + 이중 채널 프롬프트(WordNet 동의어) + 이미지 TTA | MRR 0.7227→0.7590, Hit 0.5810→0.6220 | 여전히 이미지 검색 정식화. 노이즈 정의문 희석 주의 |
| **Nilukshi & Sumanathilaka** | 2026.02 / arXiv:2602.01193 (IEEE TIC) | 서베이 (2016–2025 VWSD) | 다수 벤치마크 종합 | CLIP·diffusion·LLM 기반 VWSD 흐름 분류 | FT CLIP/LLM 강화 시 MRR +6–8% | 평가 프레임워크 부족 지적 → WSD-ViG 필요성 근거 |
| **Qiao et al.** | 2025.12 / arXiv:2512.24687 | 비지도 V-WSD | VWSD (초록 기준 구체 수치 미기재) | 양자 중첩 기반 Q-VWSD + 고전 휴리스틱 | 기존 고전 기법 상회 (정량치 PDF 확인 필요) | gloss 편향 완화 아이디어; WSD-ViG 후보 sense 간 편향과 연결 |
| **Laba & Hryniv** | 2026.07 / CoNLL (`2026.conll-main.29`) | 우크라이나어 V-WSD | 87 → 381건 (172 lemma) + Wikipedia | SenseWiki-UA, RA-Wiki-UA 구축 + 다국어 CLIP FT | HIT@1 37.00% → 43.05% | V-WSD 외 독립 Wikipedia 풀 확장 선례 |
| **Hromei et al. (UniTor)** | 2026 / EVALITA (EVWSD-ITA) | 이탈리아어 세분화 V-WSD (hard negative 포함) | EVWSD-ITA (10개 후보 이미지) | Zero-shot generate-and-verify (LLM 질문→VQA→CLIP) | 표준 CLIP 대비 큰 폭 개선 (정량치 PDF 확인 필요) | hard negative 필터링·VQA 검증 파이프라인 참고 |
| **Philippov et al.** | 2026.07 / arXiv:2609.17554 | 텍스트 WSD 평가/재라벨링 | lexEN-v1, SenseBench (57 models) | 인간 교정 레이어 + SemCor 재라벨링 + coarsening | Frontier LLM ~95.6%, 전문가 $\kappa$=0.537 | WordNet 과세분성 근거 및 coarse 보조 지표 도입 참고 |
| **Gehring et al.** | 2026.07 / SemEval-2026 Task 5 | 단편 서사 동음이의어 plausibility 점수 예측 | AmbiStory (4–5문장 스토리) | 1–5점 연속 척도 평가 | (태스크 개요, PDF 확인 필요) | 텍스트 모달리티 한정, 단일 정답 대신 연속 평가 |
| **Pickard et al.** | 2025.07 / SemEval-2025 Task 1 | 멀티모달 관용표현 이미지 랭킹/시퀀스 | AdMIRe (영어·포르투갈어) | LLM/VLM MoE·다중 투표 구조 | 상위 시스템 인간 수준 도달 | 관용구 중심(단일 어휘 WordNet WSD와 상이) |
| **Basile et al.** | 2025.03 / arXiv:2503.08662 | 텍스트 WSD (정의 생성/후보 선택) | XL-WSD + BabelNet 확장 | zero-shot 및 중간 규모 LLM 파인튜닝 | FT 모델이 기존 SOTA 상회 (정량치 PDF 확인 필요) | 텍스트 한정이나 WordNet/BabelNet 후보 선택 실험 비교 축 |

---

## 4. WSD-ViG 리비전(OpenReview 대응) 연결 포인트

1. **Related Work 최신화 (2025–2026 공백 해소):** 현재 `References`에는 V-WSD 후속 직접 연구가 `Kritharoula et al. (2023)`에서 멈춰 있음. 최소 **Nilukshi & Sumanathilaka (2026, IEEE TIC)**, **Bhattacharya et al. (2026)**, **Qiao et al. (2025)**, **Laba & Hryniv (2026, CoNLL)**, **Hromei et al. (2026, EVWSD-ITA)**를 추가하고, 인접 멀티모달/모호성 shared task로 **SemEval-2025 Task 1 (AdMIRe)**와 **SemEval-2026 Task 5 (AmbiStory)**를 짧게 대비하면 최신성이 크게 강화됨.
2. **WordNet 과세분성(Reviewer Z3kH #3) 방어·보강:** **Philippov et al. (2026, arXiv:2609.17554)**가 어려운 문항에서 전문가 간 Fleiss $\kappa$=0.537을 보고하고 coarsening 효과를 실증했으므로, strict WordNet 평가와 함께 **근접 동의어 클러스터(coarsened) 보조 지표**를 추가할 학술적 근거로 직접 활용 가능.
3. **단일 출처 한계(Reviewer Z3kH #5) 대응 아이디어:** **Laba & Hryniv (2026, CoNLL)**의 Wikipedia 기반 sense-grounded 수집 방식을 참고해 V-WSD 외 소규모 독립 이미지 풀 검증 실험을 설계할 수 있음.
4. **후속 확인 필요 항목:** 위 신규 논문 중 정량 수치가 초록에 없는 `arXiv:2512.24687`, `arXiv:2503.08662`, `EVWSD-ITA` 시스템 논문, `SemEval-2026 Task 5` 등은 본문 인용 전 PDF 원문 확보 및 직접 대조가 필요함.
