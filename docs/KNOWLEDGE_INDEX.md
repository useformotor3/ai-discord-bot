# CRA 지식 인덱스 및 검증대장

이 파일은 기존 조사 아카이브와 앞으로 추가할 자료의 색인 기준이다. 현재 기존 자료의 개별 주장 검증은 아직 수행하지 않았다.

## 기존 저장소 자료 현황 (초기 관찰)
- `research_archive/`: cra-project-foundation 작업 브랜치에서 Markdown 990개 확인
- `history.json`: 990개 항목. archive 경로 990/990 일치, 중복 경로 0개 확인
- `state.json`: 날짜별 일일 카운터. 2026-11-11 기준 count=279이며 누적 보고서 수가 아님
- `main.py`: Gemini API를 이용한 CRA 조사 및 Discord 전송, Markdown 아카이브/상태 저장 로직
- `.github/workflows/run.yml`: workflow_dispatch 및 repository_dispatch 트리거. cron 예약 실행은 확인되지 않음
- 위 내용은 인벤토리/표본 감사 결과이며, 990개 문서의 모든 주장이 전수 검증된 것은 아니다. 대표 문서의 오류 사례는 [INITIAL_AUDIT.md](INITIAL_AUDIT.md)에 기록했다.

## 검증 상태 정의
| 상태 | 의미 |
|---|---|
| VERIFIED | 원문과 독립 근거를 확인 |
| PARTIALLY_VERIFIED | 일부 내용/근거만 확인 |
| UNVERIFIED | 아직 검증하지 않음 |
| CONFLICT | 출처 간 불일치 |
| OUTDATED | 개정·폐지·대체된 자료 |
| NOT_APPLICABLE | 제품별 적용성 검토 후 비적용 판단 |

## 자료 레지스트리 필드
| 필드 | 설명 |
|---|---|
| record_id | 고유 자료 ID |
| local_path | 저장소 내 파일 경로 |
| topic | CRA/제품분류/취약점/SBOM/업데이트/ST/TI 등 |
| document_title | 문서 제목 |
| publisher | 발행기관 |
| source_url | 원문 URL |
| source_type | 법령/표준/가이드/데이터시트/보안공지/내부 조사 |
| version_date | 문서 버전·발행일·개정일 |
| checked_at | 실제 확인일 |
| source_excerpt | 필요한 최소 원문 인용 또는 원문 위치 |
| interpretation | 한국어 해석 |
| related_claims | 연결된 주장 ID |
| verification_status | 검증 상태 |
| notes | 제한·충돌·후속 조치 |

## 주장 레지스트리 템플릿
| claim_id | 주장 | 유형 | 원문 근거 | 교차근거 | 적용성 | 상태 |
|---|---|---|---|---|---|---|
| CRA-CLM-0001 | 조사 후 입력 | 사실/해석/권고 | URL+조항 | 독립 출처 | 제품 조건 | UNVERIFIED |

## 핵심 공식 출처 후보
아래는 조사 시작점이며, 각 자료의 현재 버전과 해당 쟁점의 근거 적합성은 실제 검증 단계에서 확인한다.
- EUR-Lex — Regulation (EU) 2024/2847: https://eur-lex.europa.eu/eli/reg/2024/2847/oj
- European Commission — Cyber Resilience Act 정책 페이지: https://digital-strategy.ec.europa.eu/en/policies/cyber-resilience-act
- ENISA: https://www.enisa.europa.eu/
- CEN-CENELEC: https://www.cencenelec.eu/
- ETSI: https://www.etsi.org/
- STMicroelectronics: https://www.st.com/
- Texas Instruments: https://www.ti.com/

## 제조사 조사 레코드 기준
### ST
정확한 MCU 부품 번호가 확정되기 전에는 제품군 수준의 일반 조사로 표시한다. 부트 보안, 디버그 접근 제어, 키/보안 저장, 암호 가속, 펌웨어 업데이트 보호, 보안 공지, Errata, 제품 수명주기를 확인한다.

### TI
ST와 비교할 기능 범위와 제품군을 먼저 정의한다. 동급 기능이 확인되지 않으면 '비교 불가/자료 미확인'으로 표시하며 억지로 동등 비교하지 않는다.

## 확인된 공식 기준선 (2026-11-12)
- Regulation (EU) 2024/2847 Article 14: 적극 악용 취약점 및 중대 보안 사고 신고 의무. 24시간 조기 경보 및 72시간 후속 신고 등은 Article 14의 구체 항목에 따라 구분한다.
- Article 71: 일반 적용일 2027-12-11, Article 14는 2026-09-11부터 적용, Chapter IV는 2026-06-11부터 적용.
- Annex I Part II point (2): 기술적으로 가능한 경우 보안 업데이트를 기능 업데이트와 분리.
- Annex I Part II point (7): 안전한 업데이트 배포 메커니즘.
- Annex I Part II point (8): 보안 업데이트의 지체 없는 제공 및 원칙적인 무상 제공.
- Article 13(8): 지원 기간 결정 및 최소 5년 원칙(예상 사용기간이 5년보다 짧은 경우 예외).
- 제품의 Important Class I/II 여부는 제품 명칭만으로 단정하지 않고 Article 7, Annex III 및 Implementing Regulation (EU) 2025/2392의 핵심 기능/기술 정의로 판단한다.
- 공식 원문: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847
- 분류 기술 설명: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32025R2392

## 출처 메타데이터 결손 감사 (2026-11-12)
- 990개 전체 후보 추출에서 URL 후보 0개. 대표 6개 원본을 열어보니 Source 항목에 문서명/조항만 있고 canonical URL이 없는 패턴을 확인.
- 추출기 schema 1.1은 출처 섹션, claim/quote 행 번호, 위험 후보 문맥을 보존.
- 모든 후보는 UNVERIFIED. 출처 URL 누락 원인 및 수동 검증 큐: [ARCHIVE_SOURCE_GAP_AUDIT_2026-11-12.md](ARCHIVE_SOURCE_GAP_AUDIT_2026-11-12.md).

## 다음 색인 작업
1. 위험 플래그별 표본을 원문과 대조해 실제 오류/정상 주장을 분리
2. 출처 문서명에서 공식 canonical URL을 복원하고 정확한 조항/페이지 연결
3. 직접 인용을 원문과 대조하고 불일치 인용을 정정/삭제
4. 검증 레코드와 정정 이력을 별도 저장하고 원본 아카이브 보존


## 2026-11-12 공식 원문 대조 — CRA 1차 기준선
- 상세 기록: [CRA_VERIFIED_BASELINE_2026-11-12.md](CRA_VERIFIED_BASELINE_2026-11-12.md)
- EUR-Lex 공식 원문: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847
- Article 13(2)–(4): 제품 의도된 용도/합리적으로 예견 가능한 사용/운영 환경 등을 고려한 위험평가와 기술문서 반영.
- Article 13(5)–(7): 제3자 구성요소 due diligence, 취약점 처리·기록.
- Article 13(8): 지원기간은 예상 사용기간/제품 특성/사용자 기대 등을 반영. 최소 5년 원칙이나 예상 사용기간이 5년 미만이면 그 기간 예외. 지원기간 산정 근거는 Annex VII 기술문서에 포함.
- Article 13(9): 지원기간 중 배포한 각 보안 업데이트는 발행 후 최소 10년 또는 지원기간 잔여기간 중 더 긴 기간 동안 이용 가능.
- Annex I Part II(1): 기계 판독 가능한 SBOM, 최소 top-level dependencies 포함. Recital 77은 SBOM 공개 의무가 없다고 설명하며 Annex VII(8)은 시장감시당국의 정당한 요청 등 조건에 따른 제출을 규정.
- Annex I Part II(2): 기술적으로 가능한 경우 보안 업데이트를 기능 업데이트와 분리.
- Annex I Part II(8): 보안 업데이트를 지체 없이 배포하고 맞춤형 제품 관련 제조자-사업 사용자 간 별도 합의 예외를 제외하고 무상 제공.
- Annex I Part I(2)(b),(d),(j): secure-by-default, 접근통제, 공격표면 최소화.
- Article 14: actively exploited vulnerability 및 severe incident 신고. Commission 페이지는 2026-09-11부터 적용, 조기경보 24시간, 72시간 통지 및 유형별 최종 보고를 확인.
- Article 71(2): Article 14는 2026-09-11, CRA 일반 적용은 2027-12-11.
- 공식 출처: Commission reporting obligations https://digital-strategy.ec.europa.eu/en/policies/cra-reporting

## ST MCU 공식 기술 기준선
- ST AN5156 Rev 14, June 2026: https://www.st.com/content/st_com/en/technical-documents/an5156-introduction-to-security-for-stm32-mcus-stmicroelectronics.html
- STM32 제품군별 메모리/디버그/부트/암호 기능을 설명하지만 개별 기능은 제품군과 정확한 부품번호별로 확인해야 한다.
- STM32Trust: https://www.st.com/content/st_com/en/ecosystems/stm32trust.html
- 정확한 사용 MCU 부품번호 미확인. 제품별 지원 여부는 미검증.


## 전체 archive 주장 후보 추출 결과 (2026-11-12)
- JSON: [reports/archive_claim_evidence_candidates.json](../reports/archive_claim_evidence_candidates.json)
- 990개 파일에서 claim candidate 4,400 blocks, Article candidate 1,224개, URL candidate 0개.
- 휴리스틱 플래그: SBOM 범위 305, 5년 고정지원 표현 500, Article 14 언급 201, Article 11 신고 오기 후보 85, Article 13(8) 14, Annex 혼동 21, CRA 인증 의무 오해 16, 업데이트 분리 조건 후보 4, 제품 분류 단정 190.
- 플래그는 확정 오류가 아니다. 중복 카운트 가능. 각 문서와 공식 원문을 대조해야 한다.
- URL 후보 0개는 과거 자료의 source field가 문서명 위주였을 가능성을 시사한다. 출처 링크 복원 작업이 필요하다.
- GitHub Actions run: https://github.com/useformotor3/ai-discord-bot/actions/runs/43127072320


## 수동 표본 감사
- [ARCHIVE_MANUAL_SAMPLE_AUDIT_5_2026-11-12.md](ARCHIVE_MANUAL_SAMPLE_AUDIT_5_2026-11-12.md): 초기 5개 파일을 EUR-Lex와 대조, 4 CONFLICT / 1 PARTIALLY_VERIFIED.
- 전체 오류율을 나타내는 무작위 표본은 아니다. 발견한 오류 유형을 전수 검증 규칙으로 전환하는 데 사용한다.


## 추가 수동 감사 — 2026-11-12
- [ARCHIVE_MANUAL_AUDIT_9_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_9_2026-11-12.md): 추가 9개 고위험 후보, 7 CONFLICT / 2 PARTIALLY_VERIFIED.
- 앞선 초기 5개 감사와 합계 14개 표본: 11 CONFLICT / 3 PARTIALLY_VERIFIED. 무작위 표본이 아니므로 전체 archive 오류율로 일반화하지 않는다.
- 추가 확인한 고위험 혼동: Article 10/11/14, Article 24/32, support period vs free updates, all-vulnerability reporting vs Article 14 scope, product Class I/II core-functionality classification.
- 제품 분류는 Article 7 + Implementing Regulation (EU) 2025/2392의 core-functionality 기준으로 판단한다.


## 서보 드라이브 제품 경계 기준
- [SERVO_DRIVE_PRODUCT_BOUNDARY_TEMPLATE.md](SERVO_DRIVE_PRODUCT_BOUNDARY_TEMPLATE.md): Article 2/3 적용 범위, 제품 경계 후보, remote data processing, Annex III/IV core functionality 분류 입력 템플릿.
- 서보 드라이브 명칭만으로 CRA 적용 또는 Important Class I/II를 확정하지 않는다. 완제품과 별도 판매 구성요소, MCU 자체를 분리해 검토한다.


## 2026-11-12 — 20개 고위험 아카이브 수동 감사
- 상세 판정/원본 SHA/정정 기준: [ARCHIVE_MANUAL_AUDIT_20_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_20_2026-11-12.md).
- 20개 결과: 14 CONFLICT, 6 PARTIALLY_VERIFIED. 초기 5개 및 추가 9개 포함 누계 34개: 25 CONFLICT, 9 PARTIALLY_VERIFIED.
- 핵심 공식 조항 맵: 지원기간 Article 13(8), 종료일 고지 Article 13(19)/Annex II(7), SBOM Annex I Part II(1), 업데이트 분리 Part II(2), CVD Part II(5)–(6), 안전한 배포 Part II(7), 무상 보안 업데이트 Part II(8), 신고 Article 14, 제품 적합성 평가 Article 32, 기술문서 Article 31, open-source stewards Article 24.
- 제품 속성 보안은 Annex I Part I(2)(b)/(d)/(f)/(j). Article 7/Annex III의 core functionality 기준 없이 서보 드라이브 전체를 Class I/II로 단정하지 않는다.
- 모든 과거 archive 주장은 여전히 개별 검증 전까지 UNVERIFIED이며, 표본 결과를 전체 오류율로 일반화하지 않는다.


## 제조사 MCU 보안 자료 / claim evidence ledger (2026-11-12)
- 제조사 source register 및 기능별 비교: [MANUFACTURER_SECURITY_SOURCE_REGISTER_2026-11-12.md](MANUFACTURER_SECURITY_SOURCE_REGISTER_2026-11-12.md).
- 구조화된 주장/근거 대장: [CLAIM_EVIDENCE_LEDGER.md](CLAIM_EVIDENCE_LEDGER.md).
- ST AN5156 Rev14 June 2026: 제품군별 보안 기능, RDP/product state, WRP/PCROP/HDP/MPU/firewall/TrustZone, SB/SFU, SFI, 암호·난수 가이드. 특정 MCU 지원 여부는 exact part datasheet/reference manual/errata 확인 필수.
- TI MSPM0G3529-Q1 SLASFO2B RevB Oct 2025: §8.18 secure boot/update, debug security, AES-128/256, firewalls, up to four AES keys, CSC, monotonic counter, TRNG. §8.19–8.21 TRNG/AESADV/Keystore 상세.
- TI SLAAE29A RevA Dec 2025의 CSC/secure boot/secure storage 구조를 확인. TI 공식 G3506 자료목록에서 RevB Aug 27 2026 및 G-Series TRM RevF Nov 5 2026이 최신 문서로 표시됨. RevB 본문과 G3529-Q1 적용성은 추가 확인 대기.
- TI 제품 페이지의 PSA L1 certification targeted 표현은 인증 완료 증거가 아니다. Automotive Q1 / ASIL targeted는 CRA 적합성 판단과 별개.
- ST 실제 MCU 주문 코드 미확정이므로 ST 기능은 제품군 자료 기준선이며 부품별 검증은 UNVERIFIED.


## 2026-11-12 추가 — 서보 드라이브 보안 하드웨어 참조 설계
- [서보 드라이브 CRA 보안 하드웨어 아키텍처](SERVO_DRIVE_CRA_SECURITY_HARDWARE_ARCHITECTURE.md): 참조 블록, trust boundary, secure boot/update 흐름, 키 프로비저닝, CRA 조항-설계-시험 증거 매핑, 시험 체크리스트. 제품별 사실은 전부 UNVERIFIED로 유지.
- TI MSPM0G3529-Q1 제품 페이지는 G-Series TRM을 참조하며, TI MSPM0-DIAGNOSTIC-LIB 기술자료 표는 G-Series TRM Rev F (2026-11-05)를 표시한다. 전체 본문은 도구의 크기 제한으로 열지 못했으므로 Rev F 보안 장 내용은 미검증.
- TI SLAAE29A Rev A는 기존에 확인한 참고 자료로 유지. SLAAE29 Rev B 본문은 이번 세션에서 공식 원문 확보 실패, UNVERIFIED.
- TI 공식 인덱스: https://www.ti.com/tool/MSPM0-DIAGNOSTIC-LIB


## 기존 CRA 아카이브 표본 정정 대장
- [ARCHIVE_CLAIM_CORRECTION_LEDGER_2026-11-12.md](ARCHIVE_CLAIM_CORRECTION_LEDGER_2026-11-12.md): 34개 고유 원본 표본의 SHA-1, 원문 행 위치, 주장 요약, 법령 정정 룰, 판정 상태 연결. 감사 ID 35개 중 A-013/B-006 중복 1개를 SHA-1 기준 제거. 고유 파일 판정 25 CONFLICT / 9 PARTIALLY_VERIFIED.
- 이 결과는 비무작위 표본이며 990개 전체 오류율로 일반화하지 않는다. 원본 archive는 불변으로 유지한다.


## 2026-11-12 — CRA 법령 인용문 단위 감사
- 상세: [ARCHIVE_QUOTE_LEVEL_AUDIT_2026-11-12.md](ARCHIVE_QUOTE_LEVEL_AUDIT_2026-11-12.md).
- 34개 고유 원본의 법령 인용 후보를 EUR-Lex 원문과 대조했다. A-013/B-006은 같은 원본이므로 한 번만 계산한다.
- 직접 인용과 요약을 구분하고, 조항 오기 및 합성 문구를 식별했다. 특히 Article 13(8) 지원기간, Annex I Part II(8) 무상 업데이트, Part II(2) 업데이트 분리, Article 14 신고를 서로 구분한다.
- Article 10은 역량 증진, Article 11은 일반 제품 안전, Article 24는 오픈소스 소프트웨어 스튜어드, Article 31은 기술문서, Article 32는 적합성 평가다.
- 이 결과는 위험 기반 34개 표본에 한정되며, 전체 990개 archive의 전수 검증이 아니다.


## Pass B/C 재검증 배치
- [ARCHIVE_PASS_BC_AUDIT_BATCH_01_2026-11-12.md](ARCHIVE_PASS_BC_AUDIT_BATCH_01_2026-11-12.md): A-001–A-008 재검증.
- EUR-Lex 현행 CRA에서 Article 13(8) 지원기간, Article 13(9) 업데이트 보존, Annex I Part I(2)(c) 자동 업데이트, Part II(2) 업데이트 분리, Part II(8) 무상 제공, Article 14 신고를 재확인.
- 동일 AI의 별도 Pass B/C 절차이며 독립 제3자 검토가 아니다. 배치 내 모든 파일은 일부 오류/부분 일치가 있어 전체 VERIFIED 없음.


## Pass B/C 재검증 인덱스
- Batch 01: [A-001–A-008](ARCHIVE_PASS_BC_AUDIT_BATCH_01_2026-11-12.md)
- Batch 02: [A-009–A-015, B-001–B-002](ARCHIVE_PASS_BC_AUDIT_BATCH_02_2026-11-12.md)
- 공통 정정: Article 13(8) 지원기간, Annex I Part II(8) 무상 업데이트, Part II(2) 기능 업데이트 분리, Article 14 신고를 서로 다른 의무로 구분. 지원기간 “whichever is shorter”를 일반 규칙으로 쓰지 않는다.


## Pass B/C 재검증 인덱스
- Batch 01: [A-001–A-008](ARCHIVE_PASS_BC_AUDIT_BATCH_01_2026-11-12.md)
- Batch 02: [A-009–A-015, B-001–B-002](ARCHIVE_PASS_BC_AUDIT_BATCH_02_2026-11-12.md)
- Batch 03: [B-003–B-010](ARCHIVE_PASS_BC_AUDIT_BATCH_03_2026-11-12.md)
- Batch 04 예정: B-011–B-020.
- 핵심 조항 매핑: 지원기간 Article 13(8), 업데이트 보존 Article 13(9), 신고 Article 14, 기술문서 Article 31, 적합성 평가 Article 32, DoC Article 28, CE 원칙 Article 29/부착 Article 30.


## Pass B/C 최종 요약
- [34개 고유 표본 최종 재검증 요약](ARCHIVE_PASS_BC_FINAL_SUMMARY_2026-11-12.md): VERIFIED 0 / PARTIALLY_VERIFIED 6 / REJECTED 28.
- 배치 보고서: [01](ARCHIVE_PASS_BC_AUDIT_BATCH_01_2026-11-12.md), [02](ARCHIVE_PASS_BC_AUDIT_BATCH_02_2026-11-12.md), [03](ARCHIVE_PASS_BC_AUDIT_BATCH_03_2026-11-12.md), [04](ARCHIVE_PASS_BC_AUDIT_BATCH_04_2026-11-12.md).
- 법령 정정 기준: Article 13(8)/(9), Article 14, Annex I Part I/II, Article 31/32, Article 28/29/30의 정확한 구분을 유지.


## 서보 드라이브 요구사항 추적성 매트릭스
- [CRA_REQUIREMENTS_TO_SERVO_DRIVE_TRACEABILITY_MATRIX.md](CRA_REQUIREMENTS_TO_SERVO_DRIVE_TRACEABILITY_MATRIX.md): Annex I Part I/II 및 Articles 13–14를 HW/FW/운영 통제·시험·증거 후보에 연결.
- 현재는 일반 참조 설계 초안. 제품 SKU/MCU 주문 코드/통신 구성/안전 아키텍처가 미확인이라 제품별 적용과 시험은 UNVERIFIED.


## 위협 모델 및 시험·증거 추적성 (2026-11-12)
- [일반 서보 드라이브 CRA 위협 모델](THREAT_MODEL_SERVO_DRIVE_CRA.md): AST-01..10 자산, ACT-01..06 공격자, TB-01..08 신뢰 경계, TH-01..18 시나리오 및 통제 후보.
- [보안 시험·증거 대장](SECURITY_TEST_EVIDENCE_REGISTER.md): TST-* 시험 ID, NOT_RUN 기본 상태, EV-* 증거 ID, 필수 메타데이터와 제품별 합격 기준 입력값.
- 위협·통제·시험은 일반 참조 모델이다. 실제 제품 인터페이스/MCU/안전 경계가 확인되기 전 위험 등급·제품 적용성·시험 PASS를 확정하지 않는다.


## 통합 추적성 및 2026 Commission guidance
- [통합 CRA 추적성 매트릭스](CRA_INTEGRATED_TRACEABILITY_MATRIX.md): TR-01..20을 법령, 자산/위협, HW/FW, TST, EV로 연결.
- [Commission C(2026) 5252 가이드 검토](CRA_COMMISSION_GUIDANCE_REVIEW_2026-11-12.md): 공식 게시 메타데이터 VERIFIED, Annex 본문 상세 검증 PENDING.
- 제조사 revision 메타데이터: ST AN5156 Rev14/June 2026; TI SLAAE29 Rev B/Aug 27 2026 및 G-Series TRM Rev F/Nov 5 2026의 공식 인덱스 표시 확인. TI 최신 revision 본문 내용은 미검증.
- [주장·근거 대장](CLAIM_EVIDENCE_LEDGER.md)에 EU-GUIDE-001, TI-012/013, ST-002 메타데이터 claim을 등록. 메타데이터 검증을 기능 claim 검증으로 확대 해석하지 않는다.

## 2026-11-12 추가 검증 기록

- 통합 매트릭스 참조 검사: TR 20개, TH 18개, AST 10개, TST 45개. 모든 매트릭스 시험 ID/range는 시험 대장에 존재. 실제 시험은 NOT_RUN.
- main-only report #35는 Secure Boot/TPM/SE/디지털 서명 하드웨어 의무를 CRA가 일률 요구한다고 잘못 단정하고, Annex I Part I(2)(b)–(d)의 항목을 잘못 인용했다. 감사: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_35_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_35_2026-11-12.md).
- TI SLAAE29 Rev B HTML 본문 직접 확인: https://www.ti.com/document-viewer/lit/html/SLAAE29. Revision history/CSC/KEYSTORE/AESADV/TRNG 내용은 문서 수준 VERIFIED. 단, 머리말의 supported-device list에 MSPM0G3529-Q1이 없으므로 G3529-Q1에 대한 직접 적용성은 UNVERIFIED.
- Commission guidance C(2026) 5252 게시 사실은 VERIFIED, Annex PDF 본문 페이지/문단 검증은 다운로드 도구 오류로 PENDING.

## main-only report #36 검증

- main 자동 생성 report #36은 Article 14를 무상 업데이트 조항으로 오인하고, Annex I Part I(2)(b),(c),(g)의 문구/번호를 잘못 인용했으며, Secure Boot/Measured Boot/TPM을 보편 의무로 단정했다. 정식 CRA 제목의 개정 법령 번호도 오기했다.
- 감사 문서: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_36_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_36_2026-11-12.md). CONFLICT / quote REJECTED. main 원본 보존.

## 자동 조사 품질 게이트 변경 제안

- main-only report #35/#36의 원문 대조 결과를 반영해 [CHANGE_PROPOSAL_MAIN_GEMINI.md](CHANGE_PROPOSAL_MAIN_GEMINI.md)에 직접 인용 exact-match, 법령 조항 위치, 법령 제목/개정 법령 메타데이터, 의무-설계 선택 분리 및 회귀 테스트를 추가했다.
- 제안은 USER_APPROVAL_REQUIRED이며 실제 main.py/Gemini prompt/production workflow 변경은 없다.

## 하드웨어 아키텍처 조항 매핑 정정

- 하드웨어 아키텍처 문서의 CRA-HW-05/06 법령 매핑 오류를 수정했다. 기밀성=(e), 무결성=(f), 데이터 최소화=(g), 가용성/DoS=(h), 연결된 기기·네트워크 영향=(i).
- Part I(2)(g) 데이터 최소화 항목을 CRA-HW-11로 별도 추가했다.
- TI SLAAE29B는 문서 수준 본문 확인 완료, 그러나 supported-device list에 MSPM0G3529-Q1은 없어 해당 부품 적용성은 별도 확인 필요.

## 하드웨어 설계 선택 매트릭스

- 하드웨어 참조 아키텍처에 DEC-01..DEC-10 선택 매트릭스와 G-01..G-06 설계 동결 게이트를 추가했다.
- 각 항목은 대안/판단 기준/연계 시험을 갖지만 실제 선택은 TBD. 제품 SKU와 ST MCU 전체 주문 코드 없이 부품/회로를 임의 확정하지 않는다.

## main-only reports #37–#39 감사

- main의 #37–#39는 지원기간 Article 13(8), 무상 보안 업데이트 Annex I Part II(8), CVD Part II(5), contact Part II(6)를 혼동하거나 오인용했다.
- #38의 Annex I Part II (a)–(d) quote는 원문 구조와 불일치, #39의 Part I(2)(b) quote는 실제 (c) 업데이트 요건을 (b)로 잘못 매핑.
- 상세: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_37_39_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_37_39_2026-11-12.md). EUR-Lex lines 888–908, 1747–1773 기준.

## 하드웨어 인터페이스 설계 계약

- [SERVO_DRIVE_CRA_SECURITY_HARDWARE_ARCHITECTURE.md](SERVO_DRIVE_CRA_SECURITY_HARDWARE_ARCHITECTURE.md)에 IF-01..IF-09 인터페이스 계약 및 회로도 리뷰 체크리스트를 추가했다.
- 통신→모션 명령, gate driver, 센서, NVM, Secure Element, debug/service, power/reset, 제조 프로비저닝의 경계를 문서화했으며 제품별 전기 수치/부품/핀맵은 미확인이다.


## Main-only reports #40–#55 audit
- [Audit #40–#55](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_40_55_2026-11-12.md): 2 PARTIALLY_VERIFIED / 14 CONFLICT at file level; no file fully cleared for verbatim legal quotation.
- Key legal mapping: Article 13(8) support period; Article 14 reporting of actively exploited vulnerabilities and severe incidents; Annex I Part II(7) secure update distribution and Part II(8) free updates; Annex II point 8(d) secure decommissioning instructions; Annex I Part I(2)(m) permanent data/settings removal.
- Claim rows CRA-ARCH-040-001 through CRA-ARCH-055-001 added to CLAIM_EVIDENCE_LEDGER.md.


## TI TRM Rev F metadata re-check
- TI MSPM0G3507 product page lists G-Series TRM Rev F dated 2026-11-05; HTML viewer exceeds size limit (25,348,105 bytes), so body/register details remain NOT_VERIFIED.
- MSPM0G3507 page-level AES/TRNG/CRC/MPU/ECC/SRAM parity/SWD descriptors are not transferable to MSPM0G3529-Q1 or other variants without exact part documentation.
- Source register §9; claim ledger TI-TRM-REVF-001..TI-SLAAE29B-APPL-001.


## Main-only reports #56–#59 audit
- [Audit #56–#59](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_56_59_2026-11-12.md): #56 CONFLICT, #57 PARTIALLY_VERIFIED, #58 PARTIALLY_VERIFIED, #59 CONFLICT.
- Correct mapping: Article 14(1)–(4) separate actively exploited vulnerability and severe incident tracks; Annex I Part II(5),(6) CVD/contact; Annex II point 2 user-facing single point of contact; Annex I Part I(2)(b),(d),(j) secure-by-default/access/attack surface; Part II(8) free updates.
- Claim rows CRA-ARCH-056-001 through CRA-ARCH-059-001 added.


## Main-only reports #60–#78 audit
- [Audit #60–#78](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_60_78_2026-11-12.md): 6 PARTIALLY_VERIFIED / 13 CONFLICT / 0 fully VERIFIED; no quote block cleared for verbatim reuse.
- Correct mapping: Article 13(8) support period; Article 14 mandatory reporting; Annex I Part II(5) CVD, (6) vulnerability contact, (7) secure distribution, (8) free updates; Part I(2)(b) secure-by-default, (d) access control, (g) data minimisation, (j) attack surface.
- Claim rows CRA-ARCH-060-001 through CRA-ARCH-078-001 added to CLAIM_EVIDENCE_LEDGER.md.


## Main-only report #79 audit
- [Audit #79](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_79_2026-11-12.md): PARTIALLY_VERIFIED. The 24h early-warning concept is valid, but reportable scope, 72h/final-report staging, quote and paragraph attribution are incorrect.
- Correct Article 14 tracks: actively exploited vulnerability 24h / 72h / final ≤14 days after corrective measure available; severe incident 24h / 72h / final within one month after incident notification.
- Claim CRA-ARCH-079-001 added.


## TI MSPM0G3529-Q1 functional safety evidence
- [TI MSPM0G3529-Q1 Functional Safety Manual Review](TI_MSPM0G3529_Q1_FUNCTIONAL_SAFETY_REVIEW_2026-11-12.md): SFFS983A Rev A supported-device list includes exact G3529-Q1.
- Manual states component-level systematic integrity ASIL D and random-fault mechanisms up to ASIL B; this is not SIL 3 certification/equivalence.
- Key integration assumptions: host-supervised communication loss, host-provisioned actuator-disable mechanism, integrator-selected diagnostics, FTTI >10 ms, MPFDTI <8 h.
- QM/non-safety-critical IPs include DEBUG, RTC, AES, TRNG, KEYSTORE, MATHACL and DFT; do not count as safety mechanisms.
- Claim ledger TI-SAFETY-001..005 and TI-TRM-REVF-004; TRM Rev F body remains NOT_VERIFIED.


## TI functional safety integration matrix
- [TI SFFS983A → Servo-Drive Safety Integration Matrix](TI_SAFETY_MECHANISM_SERVO_DRIVE_INTEGRATION_MATRIX_2026-11-12.md): maps diagnostic mechanism families to IF-01..IF-09, candidate verification and evidence.
- All mapped tests are PROPOSED / NOT_RUN; FMEDA values, diagnostic coverage and exact part-specific applicability remain open.


## Main-only report #80 audit
- [Audit #80](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_80_2026-11-12.md): PARTIALLY_VERIFIED. Secure-by-default/access/attack-surface concepts valid; quote misnumbered/composite and implementation mandates overstated.
- Claim row CRA-ARCH-080-001 added.


## Main-only reports #81–#122 audit
- [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_81_121_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_81_121_2026-11-12.md): #81–#121, 41 files; 33 CONFLICT / 8 PARTIALLY_VERIFIED / 0 VERIFIED; all 41 Raw Text Quote blocks rejected for verbatim reuse.
- [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_122_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_122_2026-11-12.md): #122, CONFLICT.
- Legal baseline map: Article 13(8)/(9), Article 14, Annex I Part I(2), Annex I Part II(1)–(8), Annex II(2)/(8)(d). See detailed audit docs and claim ledger CRA-ARCH-081-001..CRA-ARCH-122-001.


## Main-only report #123 audit
- [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_123_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_123_2026-11-12.md): CONFLICT. Article 13(7) is systematic cybersecurity documentation; user information/instructions is Article 13(18), support end-date display is Article 13(19), and Annex II is numbered 1–9 (not Part I/II).
- User-document checklist anchors: Annex II(1)–(9), especially point 7 (support type/end date), point 8(a)–(f) (secure commissioning, data-security effects, update installation, decommissioning/data removal, auto-update opt-out, integrator information), point 9 (SBOM location only if manufacturer chooses to make SBOM available).
- “Digital Product Passport” is not a CRA Annex II statutory label; servo drive Class II status remains UNVERIFIED without Annex III product-category/core-function evidence.
- Claim ledger row CRA-ARCH-123-001.


## CRA Annex II user information checklist
- [SERVO_DRIVE_CRA_USER_SECURITY_INFORMATION_CHECKLIST.md](SERVO_DRIVE_CRA_USER_SECURITY_INFORMATION_CHECKLIST.md): working template mapping Article 13(16)–(19) and Annex II(1)–(9) to servo-drive user information, integration instructions, evidence and verification status.
- Product-specific entries remain NOT_STARTED/UNVERIFIED. “Digital Product Passport” is not the CRA Annex II statutory label; Class II status cannot be inferred from “servo drive” alone.


## Main-only report #124 audit
- [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_124_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_124_2026-11-12.md): CONFLICT. Vulnerability handling is Annex I Part II(1)–(8), not Part I Section 2; quoted text is synthetic; cryptographic signature and recovery architecture are risk-based design candidates, not universal named CRA mandates.
- Legal map: Part I(2)(c) applicable automatic-update default and user controls; Part II(5) CVD; (6) vulnerability information/contact; (7) secure update distribution; (8) timely/free updates with tailor-made business-user exception; Article 13(17)/Annex II(2) single contact.
- Claim ledger row CRA-ARCH-124-001.


## 2026-11-13 — CRA main archive audit queue
- [CRA Main Archive Audit Queue](CRA_ARCHIVE_AUDIT_QUEUE.md): 166 newly detected main reports (#129–#288 and #1–#6), source commit/path/time/topic, P0–P3 triage, and per-report verification issues. All entries are NEW / NOT_YET_AUDITED; file verdicts remain UNVERIFIED until Pass A/B/C.

## 2026-11-15 신규 main 아카이브 대기열
- main HEAD `fa76fc44a190d2452cd8c5774711ab0efd74aa2f`; history.json 1,863 entries; state.json 2026-11-15/count 12 (daily counter).
- Previous queue baseline: report #4 `03b3ecaaa506c00146f5cb9d5855e6a66c3ef1c7`.
- Since that baseline 296 archive commits/files were added; exact-path dedup excluded existing #5/#6 and registered 294 new items: 2026-11-14 #7–#288 and 2026-11-15 #1–#12.
- Topic/Priority are first-pass extracts from history.json snippets. Full report claim extraction and Pass A/B/C remain pending.
- All new files UNVERIFIED; Raw Text Quote and atomic claims NOT_YET_AUDITED; product applicability UNVERIFIED. Queue: docs/CRA_ARCHIVE_AUDIT_QUEUE.md.


## 2026-11-16 — CRA archive #8/#9 legal pre-memo (not full audit)

- Official source reopened: [EUR-Lex Regulation (EU) 2024/2847, OJ L 20.11.2024](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847).
- Article 13(1): manufacturer design/development/production conformity obligation. Article 13(2): cybersecurity risk assessment. Article 13(8): support period based on expected use, generally at least five years, but shorter where expected use is under five years. Article 13(9): each security update remains available at least 10 years after issuance or for the remainder of support period, whichever is longer.
- Annex I Part I(2)(b): secure-by-default, subject to tailor-made product/business-user agreement; (2)(c): security updates and applicable automatic-update default/user controls; (2)(d): unauthorised-access protection; (2)(j): attack-surface limitation.
- Annex I Part II(2): vulnerability remediation and, where technically feasible, separation of security/function updates; (7): secure update distribution; (8): no-delay, free-of-charge security updates unless otherwise agreed for a tailor-made product with a business user.
- #8 and #9 queue records include pre-memos only. They are not VERIFIED and do not constitute full Pass A/B/C or product-specific applicability decisions. See [CRA_ARCHIVE_AUDIT_QUEUE.md](CRA_ARCHIVE_AUDIT_QUEUE.md).

- European Commission C(2026) 5252 publication page (27 July 2026) confirms that the non-binding guidance addresses support periods, reporting obligations and risk assessment. The official Annex download could not be decoded in this run; no section-level Commission guidance claim is verified. See the #9 pre-memo in CRA_ARCHIVE_AUDIT_QUEUE.md.


## 2026-11-16 — main report #10 legal/source pre-memo (not full audit)

- [EUR-Lex Regulation (EU) 2024/2847](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847): Article 13(8) support-period rule and Article 13(9) update-availability retention are distinct; Annex I Part II(1) is SBOM, (2) remediation/separate security updates where technically feasible, (5) CVD policy, (6) vulnerability contact, (7) secure distribution, (8) no-delay/free updates subject to tailor-made business-user agreement; Annex VII point 2(b) includes CVD policy, vulnerability-reporting contact address and secure-update-distribution technical solution in technical documentation.
- Article 14(1)–(8) mandatory reports concern actively exploited vulnerabilities and severe incidents, not every discovered vulnerability. Reports are submitted through the Article 16 SRP to the coordinator CSIRT and simultaneously accessible to ENISA; CSIRTs provide necessary information to market surveillance authorities.
- [ENISA CRA SRP FAQ](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions), updated 15 October 2026, was opened for route/deadline details. The SRP page says version 1.3 upgrade on 4 November 2026 and supporting docs are being updated; verify the latest v1.3 instructions before operational use.
- [European Commission C(2026) 5252 page](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-new-guidance-support-timely-cyber-resilience-act-implementation), 27 July 2026, non-binding; Annex download failed Unicode decoding in this run, so no Annex paragraph-level verification.
- Report #10 remains NEW / NOT_YET_AUDITED and UNVERIFIED at file level; see CRA_ARCHIVE_AUDIT_QUEUE.md. These are source pre-memos, not full Pass A/B/C.

 
## 2026-11-17 CRA 원문 재확인 및 신규 아카이브 인덱스
- 신규 대기열: 2026-11-16 #11–#254 및 2026-11-17 #1–#5, 총 249건. 원문 249개 모두 읽어 주제 요약을 추출했다. 중복 경로 0건.
- 정본: [CRA_ARCHIVE_AUDIT_QUEUE.md](CRA_ARCHIVE_AUDIT_QUEUE.md). 모든 신규 파일 UNVERIFIED; Raw Text Quote/개별 주장 NOT_YET_AUDITED.
- EUR-Lex Regulation (EU) 2024/2847: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847
  - Article 13(1) 설계·개발·생산 의무; (2) 위험평가; (8) 지원기간은 예상 사용기간을 반영하고 일반적으로 최소 5년, 예상 사용이 5년 미만이면 예상 사용기간에 대응; (9) 보안 업데이트 가용성 최소 10년 또는 잔여 지원기간 중 긴 기간.
  - Article 14(1)–(8): actively exploited vulnerability 및 product-security severe incident; 24h early warning, 72h notification, AEV final report 14일 after corrective/mitigating measure available, incident final report 1개월 after 72h notification; CSIRT coordinator/SRP/ENISA.
  - Annex I Part I(2)(b),(c),(d),(e),(f),(j),(m)와 Part II(1)–(8)를 혼동하지 않는다. Part II(8) 무상 업데이트는 tailor-made product/business-user agreement 예외가 있다.
  - Annex II(9) 사용자 SBOM 접근정보는 제조자가 SBOM을 사용자에게 제공하기로 결정한 경우에만 적용. Annex VII 2(b)는 SBOM/CVD/contact/secure update distribution 기술문서 정보.
  - Annex III 중요 제품 분류는 core functionality 기준. 서보 드라이브라는 제품명만으로 Class I/II를 추정하지 않는다.
- Commission C(2026) 5252 안내(2026-07-27): https://digital-strategy.ec.europa.eu/en/library/commission-publishes-new-guidance-support-timely-cyber-resilience-act-implementation — 비구속적 지침, 제품 범위·실질적 변경·지원기간·신고·위험평가 설명.
- ENISA SRP: https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp — 2026-11-04 v1.3 upgrade, 문서 갱신 중.
- ENISA FAQ: https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions — Updated 2026-10-15.
- ST AN5156 Rev14 (June 2026): https://www.st.com/content/st_com/en/technical-documents/an5156-introduction-to-security-for-stm32-mcus-stmicroelectronics.html
- ST AN4992 Rev19 (July 2026): https://www.st.com/content/st_com/en/technical-documents/an4992-introduction-to-secure-firmware-install-sfi-for-stm32-mcus-stmicroelectronics.html — supported MCU list 확인 전에는 SFI 기능을 특정 SKU에 적용하지 않는다.


---

## 2026-11-30 주간 공식 자료 점검

- [CRA Official Source Watch 2026-11-30](CRA_OFFICIAL_SOURCE_WATCH_2026-11-30.md) — EUR-Lex 정오표/관련 규정, Commission 가이드·FAQ, ENISA SRP, ETSI Work Programme, ST STM32 및 TI MSPM0 문서 버전·영향·미확인 사항.
- Evidence namespace: SRC-CRA-20261130-001~021; CLM-CRA-20261130-001~027.
- Traceability: TR-23 MCU 보안/errata, TR-24 Article 14 SRP 운영, TR-25 component due diligence/support/update lifecycle.
- Test IDs: TST-MCU-ERR-01, TST-MCU-ERR-02, TST-SFI-01/02, TST-COMP-01, TST-OPS-05 — 모두 NOT_RUN.
- 제품 SKU와 MCU 주문 코드가 없으므로 기능·위험·errata 적용성은 UNVERIFIED.

- ID integrity note: new dated SRC/CLM IDs and TST/TR IDs are unique; one historical ST-002 collision is documented, not silently renumbered.

## 2026-11-30 second-pass source verification and claim corrections

- [Commission CRA FAQ v1.4](https://ec.europa.eu/newsroom/dae/redirection/document/123307), 2026-09-04:
  - §4.5.2: Article 13(8) support period is at least five years, except where expected use is less than five years; industrial control systems are often used significantly longer.
  - §4.3.3: automatic installation may not be applicable to products primarily integrated as components or professional/industrial products where users would not reasonably expect automatic updates or automatic installation may disrupt operations. Security updates must still be provided without delay and securely, with vulnerability information.
  - §4.4.2: component due diligence may include CE/DoC, security-update history, EUVD/public vulnerability records, SBOM, support period, intended purpose and risk-appropriate fuzz/penetration/firmware/side-channel/red-team/network-traffic/sensor-spoofing tests. These are examples, not a mandatory fixed test suite.
- [ST ES0565 Rev 9 PDF](https://www.st.com/resource/en/errata_sheet/es0565-stm32h562xx563xx573xx-device-errata-stmicroelectronics.pdf), 2026-11-02: current PDF revision is Rev 9; HTML page remains Rev 8. Rev 9 adds silicon device variant 4 to Tables 2 and 3. Product-specific H5 applicability remains UNVERIFIED.
- TI comparison documents: Gx51x datasheet SLASFA2C Rev C (2026-09-01), G errata SLAZ758E Rev E (2026-07-28), G TRM SLAU846F Rev F (2026-11-05), L222x/L122x datasheet SLASF94A Rev A (2024-10-01), L errata SLAZ755D Rev D (2026-07-30), L TRM SLAU847F Rev F (2026-03-20), cybersecurity app note SLAAE29B Rev B (2026-08-27). TI remains reference-only; exact product applicability UNVERIFIED.
- TI errata candidates: G AES_ERR_02 (AES DMA not completing under the stated SYSPLL/MCLK condition), FLASH_ERR_09 (conditional BANK1 protection/bank erase), KEYSTORE_ERR_01 (use STATUS.VALID for key-slot validity); L CPU_ERR_04 (cache/HardFault recovery) and conditional FLASH_ERR_09. Do not assume every advisory applies to every device in a family.
- Commission guidance identifiers: C(2026) 6013 on the Commission page; EUR-Lex record C/2026/7851; OJ C/2026/6013 dated 2026-11-17; CELEX 52026XC06013. The July-to-November body diff remains UNVERIFIED.
- New evidence: SRC-CRA-20261130-018~021; claims CLM-CRA-20261130-021~027; tests TST-MCU-ERR-02/TST-COMP-01; trace TR-25.
- No product SKU, ST MCU order code, silicon revision, SFSP version, expected service life or BOM is known. Product-specific features, classification, risk and errata applicability remain UNVERIFIED. All tests remain NOT_RUN.


## Official source watch — 2026-12-07
- [CRA Official Source Watch 2026-12-07](CRA_OFFICIAL_SOURCE_WATCH_2026-12-07.md) is the dated evidence summary.
- EUR-Lex: [Regulation (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng); existing related acts [2025/327](https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX%3A32025R0327), [2025/2392](https://eur-lex.europa.eu/eli/reg_impl/2025/2392/oj/eng), [2026/881](https://eur-lex.europa.eu/eli/reg_del/2026/881/oj/eng). No newer CRA amendment/corrigendum/act confirmed in this limited run.
- Commission implementation factpage [CRA timeline](https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation); C(2026) 6013 [guidance page](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-new-guidance-support-timely-cyber-resilience-act-implementation). Full prior/current body diff remains UNVERIFIED.
- ENISA [SRP FAQ](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions) page date 2026-10-15; [AR Manual v1.3 PDF](https://www.enisa.europa.eu/sites/default/files/2026-11/SRP%20-%20User%20Manual%20-%20ARs%20v1.3.pdf), November 2026, page last updated 2026-11-04. Voluntary Article 15 reporting unavailable in initial release.
- ST [AN5156 Rev15](https://www.st.com/resource/en/application_note/dm00493651.pdf), 2026-10-05. [STM32G5 documentation catalog](https://www.st.com/en/microcontrollers-microprocessors/stm32g5-series/documentation.html) lists RM0514 v1.0 and ES0656/ES0657 v1.0, 2026-10-28. PDF content/errata details still to inspect.
- TI [MSPM0G3519](https://www.ti.com/product/MSPM0G3519): datasheet Rev C 2026-09-01, TRM Rev F 2026-11-05, Errata Rev E (page date 2026-07-06); [MSPM0L2228](https://www.ti.com/product/MSPM0L2228): datasheet Rev A 2024-10-01, TRM Rev F 2026-03-20, Errata Rev D 2026-07-27. G errata date conflict with previous register remains UNVERIFIED.
- Product-specific MCU capability/applicability remains UNVERIFIED; tests NOT_RUN.


## Official source watch — 2026-12-14
- Commission [CRA conformity-assessment FAQ announcement](https://digital-strategy.ec.europa.eu/en/library/frequently-asked-questions-implementation-conformity-assessment-regime-under-cyber-resilience-act), published 2026-12-11. Official page confirms publication/audience; PDF endpoint inaccessible during this run, so document contents and revision metadata are UNVERIFIED.
- TI [MSPM0G3519 official page](https://www.ti.com/product/MSPM0G3519) lists [SLAU846 G-Series TRM](https://www.ti.com/lit/pdf/SLAU846) Rev G dated 2026-12-09; previous tracked Rev F dated 2026-11-05. Body diff UNVERIFIED.
- ST [STM32 mainstream documentation index](https://www.st.com/en/microcontrollers-microprocessors/stm32-mainstream-mcus/documentation.html) lists ES0677 STM32C5 errata Rev 2.0, updated 2026-12-09. PDF details and product applicability UNVERIFIED.
- ST [STM32G5 documentation index](https://www.st.com/en/microcontrollers-microprocessors/stm32g5-series/documentation.html): RM0514 v1.0, ES0656 v1.0 and ES0657 v1.0 dated 2026-10-28; no newer revision observed.
- ENISA [SRP FAQ](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions) remains updated 2026-10-15; [AR Manual v1.3](https://www.enisa.europa.eu/sites/default/files/2026-11/SRP%20-%20User%20Manual%20-%20ARs%20v1.3.pdf) November 2026, page updated 2026-11-04.
- EUR-Lex [CRA legal act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847): displayed current consolidated version date 2024-11-20. Limited search did not confirm a newer CRA amending/corrigendum act after tracked 2026-10-09 item; not exhaustive.
- [Full 2026-12-14 watch report](CRA_OFFICIAL_SOURCE_WATCH_2026-12-14.md). Product-level applicability remains UNVERIFIED; tests NOT_RUN.


## 2026-12-21 additions
- [CRA Official Source Watch 2026-12-21](CRA_OFFICIAL_SOURCE_WATCH_2026-12-21.md): TI SLAU846G (Dec 2026), ST ES0596 v11.0 (2026-12-15), ST SA0094 v1.0 (2026-12-07), Commission conformity FAQ (2026-12-11). Primary PDF details explicitly marked UNVERIFIED where not opened.