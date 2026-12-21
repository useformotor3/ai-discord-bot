# CRA 서보 드라이브 개발 프로젝트 — 상황판

> 저장소: useformotor3/ai-discord-bot  
> 작업 브랜치: cra-project-foundation  
> 마지막 확인일: 2026-11-30

## 목적/범위
CRA를 모르는 개발자가 서보 드라이브 개발에 적용할 수 있는 공개 근거 기반 실무 지침과 통합 보고서 구축. CRA 전용이며 SIL 3 벤치마킹 제외. ST MCU 우선, TI 비교. Public 저장소에는 공개 자료만 저장.

## 실제 저장소 상태
- main과 작업 브랜치는 Git commit graph 기준 diverged 상태이며 archive/history 총량도 다르다(main 1,565; 작업 브랜치 990). commit graph 또는 archive 전체 동기화가 완료된 것으로 표현하지 않는다.
- 작업 브랜치 기준 archive/history 990/990, 경로 중복/누락/orphan 0 (2026-11-14 재확인).
- main 최신 확인 archive/history 1,565/1,565, 경로 중복/누락/orphan 0 (2026-11-14 재확인).
- main에서 확인된 6개 추가 자동 생성물을 원문 그대로 작업 브랜치에 보존.
- main state.json: date=2026-11-14, count=2 (일일 카운터; archive 총량 아님).
- 6개 자동 생성 보고서 표본에서 CRA 조항/직접 인용/제품 분류 오류 발견. [ARCHIVE_TRIAGE_MAIN_ONLY_6.md](ARCHIVE_TRIAGE_MAIN_ONLY_6.md)
- 브랜치 및 파일 정합성: [REPOSITORY_RECONCILIATION.md](REPOSITORY_RECONCILIATION.md)

## 운영 규칙
- 신규 세션은 START_HERE, AI_RULEBOOK, 상황판, 계획, 지식 인덱스, 보고서, 최근 세션 로그를 먼저 읽는다.
- 과거 기억/AI 답변보다 최신 GitHub 상태와 공식 근거 우선.
- 이전 AI 산출물도 검증 전 사실로 취급하지 않는다.
- 성공·실패·오류·재발 방지 기록.
- 문서·폴더 구조·스키마·자동화 코드 모두 개선 가능.
- 미검증 주장을 확정 보고서로 승격하지 않는다.

## 자동화 위험
- main.py의 모든 모델 실패 후 경고 문구를 정상 성공으로 저장하는 위험.
- 출처 URL/원문 위치/문서 버전 자동 검증 부재.
- 프로젝트 운영 문서를 prompt에 로드하지 않고 최근 history snippet 5개만 사용.
- Discord timeout/HTTP status 확인 부재.
- MAX_DAILY_QUOTA=1200은 공식 무료 한도 근거가 없는 임의 상수.
- 기존 research workflow에는 cron 예약 실행 없음.

## 추가한 정합성 검사
- scripts/audit_archive.py: archive/history 경로, 중복, orphan, malformed history 검사. state.count는 일일 카운터로만 표시.
- tests/test_audit_archive.py: 정상/누락/고아/중복/잘못된 이력 항목 테스트 3개.
- .github/workflows/archive-audit.yml: 작업 브랜치 push 및 수동 실행 시 테스트와 strict audit 수행.
- 로컬 unittest: 3개 테스트 통과. GitHub Actions 최근 4회 실행의 audit job 및 단위 테스트/strict 검사 단계 모두 success 확인. [실행 이력](https://github.com/useformotor3/ai-discord-bot/actions/workflows/archive-audit.yml?query=branch%3Acra-project-foundation)

## CRA 근거 검증/전수 후보 추출
- [CRA_VERIFIED_BASELINE_2026-11-12.md](CRA_VERIFIED_BASELINE_2026-11-12.md): EUR-Lex Article 13/14/71, Annex I/II, Annex VII와 Commission reporting guidance를 원문 대조한 1차 기준선.
- ST AN5156 Rev 14 (June 2026), STM32Trust 및 TI MSPM0G3529-Q1 데이터시트(SLASFO2B, revised Oct 2025), TI SLAAE29A(Rev Dec 2025) 공식 자료를 확보. ST 부품번호가 없어 동급 비교는 미확정.
- scripts/extract_archive_claim_candidates.py schema 1.1 및 tests/workflow 최종 실행 성공. 990개에서 주장 후보 4,400개, Article 후보 1,224개 추출.
- 추출기에 출처 섹션, 주장 문단 행 번호, 인용 후보 행 번호, 위험 플래그별 문맥 스니펫(최대 3개)을 추가. 모든 항목은 UNVERIFIED.
- URL 후보 0개의 원인을 대표 원본 6개에서 확인: Source 영역은 법령 문서명/조항명 중심이고 canonical URL이 기록되지 않은 패턴. 표본은 원인 확인용이며 990개 전체의 URL 누락률을 대신하지 않는다.
- 상세: [ARCHIVE_SOURCE_GAP_AUDIT_2026-11-12.md](ARCHIVE_SOURCE_GAP_AUDIT_2026-11-12.md).
- 휴리스틱 플래그: SBOM 범위 과장 후보 305, 5년 고정 지원기간 표현 500, Article 14 신고 언급 201, Article 11 신고 오기 가능성 85, 제품 분류 단정 후보 190, Annex 구분 혼동 21, CRA 인증 의무 단정 16, 업데이트 분리 조건 누락 후보 4, Article 13(8) 지원기간 14. 오류 확정 수가 아니라 검토 우선순위 후보.
- 최초 구현의 URL 정규식 escaping 오류 및 테스트 fixture 길이 오류로 CI 실패를 경험. 로그에 근거해 수정 후 최종 extraction workflow와 archive integrity workflow success 확인.
- 전체 JSON은 reports/archive_claim_evidence_candidates.json에 GitHub Actions가 커밋함. Artifact run 43127072320도 success.

## 별도 인벤토리 파이프라인
- scripts/build_archive_inventory.py: 990개 archive에서 파일 SHA-256, 크기, 제목/헤딩, URL 후보, CRA 조항/Annex 후보, 주제 키워드 후보, history 메타데이터 추출.
- 모든 레코드는 UNVERIFIED_AI_ARCHIVE로 표시. 키워드 분류/URL 추출은 후보일 뿐 법령·링크·인용 정확성 검증이 아님.
- tests/test_build_archive_inventory.py: 메타데이터 추출/미분류/중복 이력 테스트.
- .github/workflows/archive-inventory.yml: 수동 실행 및 archive 변경 시 인벤토리 JSON을 30일 Artifact로 업로드. 최초 실행 상태 확인 중.

## 인벤토리 실행 결과
- 990개 파일, 990개 history 항목을 스캔.
- 주제 키워드 후보: SBOM/공급망 779, 취약점 처리 753, 보안 업데이트 723, 지원기간 406, 제품 분류 338, 사고 신고 259, 기술문서 253, 인증/암호 121, Secure Boot 97, 위협모델 97, 표준/시험 23, 미분류 10.
- 다중 라벨이며 단순 키워드 후보. 합계는 문서 수가 아니고 사실 검증 결과가 아님.
- 상세: [ARCHIVE_INVENTORY_2026-11-12.md](ARCHIVE_INVENTORY_2026-11-12.md)

## 메인 코드 변경 제안
- [CHANGE_PROPOSAL_MAIN_GEMINI.md](CHANGE_PROPOSAL_MAIN_GEMINI.md)에 main.py/Gemini prompt 개선안 작성.
- 사용자 승인 전 main.py, Gemini prompt, 운영 research workflow는 수정하지 않음.

## 수동 표본 감사
- 초기 5개 조사 파일 감사: 4 CONFLICT, 1 PARTIALLY_VERIFIED. [상세](ARCHIVE_MANUAL_SAMPLE_AUDIT_5_2026-11-12.md)
- 추가 9개 고위험 후보 감사: 7 CONFLICT, 2 PARTIALLY_VERIFIED. Article 10/11/14 혼동, 지원기간/무상 업데이트 조항 혼동, Class I 단정 및 Article 24/32 혼동 확인. [상세](ARCHIVE_MANUAL_AUDIT_9_2026-11-12.md)
- 당시 합계 14개 표본: 11 CONFLICT, 3 PARTIALLY_VERIFIED. 이후 추가 20개 감사 반영 누계는 34개: 25 CONFLICT, 9 PARTIALLY_VERIFIED. 무작위 표본이 아닌 위험 기반/시간순 표본이며 전체 990개 오류율을 의미하지 않는다.
- 출처 URL 누락 원인 표본 감사 및 전수 검증 큐: [ARCHIVE_SOURCE_GAP_AUDIT_2026-11-12.md](ARCHIVE_SOURCE_GAP_AUDIT_2026-11-12.md)

## 제품 경계 및 적용성 템플릿
- [SERVO_DRIVE_PRODUCT_BOUNDARY_TEMPLATE.md](SERVO_DRIVE_PRODUCT_BOUNDARY_TEMPLATE.md) 생성. Article 2/3 scope, digital connection, remote data processing, product boundary, core functionality 및 Annex III/IV 분류 입력을 수집하도록 구성.
- 제품 SKU, EU 판매 형태, 실제 연결성, 원격 기능, ST MCU 주문 코드가 확인되지 않아 현재 적용성/등급은 UNVERIFIED.

## 다음 작업
- [x] URL 후보 0개 원인 대표 6개 표본에서 확인, 출처 메타데이터 개선/검증 큐 문서화
- [x] 위험 플래그에서 추가 9개 고위험 문서 수동 감사 (7 CONFLICT, 2 PARTIALLY_VERIFIED)
- [ ] 위험 플래그별 추가 표본검사 및 실제 오류/정상 주장 구분
- [ ] 원문 인용 후보와 내부 텍스트 원문 대조표 작성
- [ ] main.py 실패 처리·근거 스키마·검증 게이트 변경 제안서 작성 (사용자 승인 전 수정 금지)
- [ ] 기존 990개 자료 전체 주제 분류 및 주장/출처 인벤토리
- [ ] CRA 공식 근거 전수 검증
- [ ] 서보 드라이브 적용성 분석
- [ ] ST MCU 정확한 부품 번호 확보 후 기능 검증
- [ ] TI 비교 및 통합 보고서 작성
- [ ] 브랜치 PR/병합 전 diff 및 충돌 검토

## 최근 CI/기준 상태 (2026-11-12)
- 최신 CRA Archive Integrity run 43128434351: completed/success. 최신 run의 테스트 및 strict archive/history consistency 단계 success.
- Claim Evidence Extraction run 43127855869: completed/success. Artifact ID 13903243617 생성.
- archive 990개 유지. main.py SHA-1 blob은 기존 값 86a7731aad5de8d75581fc953bcea2c44adf2f2b로 변경 없음.
- main branch 병합/운영 workflow 변경 없음.

## 상태
VERIFIED / PARTIALLY_VERIFIED / UNVERIFIED / CONFLICT / OUTDATED / NOT_APPLICABLE

마지막 갱신: 2026-11-12


## 추가 수동 감사 — 2026-11-12 (20개)
- [ARCHIVE_MANUAL_AUDIT_20_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_20_2026-11-12.md): 2026-11-11~12 위험 주제 구간에서 20개 문서를 공식 EUR-Lex 원문과 대조.
- 결과: 14 CONFLICT / 6 PARTIALLY_VERIFIED.
- 초기 5개 + 추가 9개 + 이번 20개 = 누계 34개, 25 CONFLICT / 9 PARTIALLY_VERIFIED.
- 모두 비무작위 위험 표본으로 전체 990개 오류율을 나타내지 않는다.
- 반복 오류: Article 10/11/14 오기, Article 24/31/32 혼동, Article 13(8) 지원기간 예외 방향, Annex I Part I/II 및 Annex II/III 혼동, 허위 직접 인용, 존재하지 않는 산업 자동화/서보 드라이브 Annex III 분류.
- 원본 research_archive 990개는 수정하지 않았다. main.py/Gemini prompt/운영 run workflow 미수정.
- 기준 원문 EUR-Lex Regulation (EU) 2024/2847: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847 (확인일 2026-11-12).

- 추가 감사 반영 후 CRA Archive Integrity workflow run [43130099298](https://github.com/useformotor3/ai-discord-bot/actions/runs/43130099298) completed/success. 단위 테스트와 strict archive/history consistency 단계 모두 통과.


## 제조사 MCU 보안 자료 기준선 / 주장 대장 (2026-11-12)
- [MANUFACTURER_SECURITY_SOURCE_REGISTER_2026-11-12.md](MANUFACTURER_SECURITY_SOURCE_REGISTER_2026-11-12.md): ST AN5156 Rev14 (June 2026), AN4992 Rev19 (July 2026), TI MSPM0G3529-Q1 SLASFO2B RevB (October 2025), TI SLAAE29A RevA 및 TI G-Series TRM revision index를 등록. 기능별 secure boot/update, debug/lifecycle, key storage, crypto/TRNG, memory isolation, manufacturing provisioning 비교.
- [CLAIM_EVIDENCE_LEDGER.md](CLAIM_EVIDENCE_LEDGER.md): source ID, canonical URL, version, source location, claim type, status, correction, product scope 스키마 및 제조사 기술 주장 15건(문서/인덱스 수준 VERIFIED 13건, PARTIALLY_VERIFIED 1건, UNVERIFIED 1건).
- TI MSPM0G3529-Q1은 구체적인 비교 예시 부품. 이 제품이 프로젝트 대상 또는 ST MCU의 동급 대체품이라는 뜻은 아님.
- TI의 MSPM0G3506 문서 인덱스에서 SLAAE29 RevB(2026-08-27), G-Series TRM RevF(2026-11-05) 목록을 확인. SLAAE29 RevB 본문 및 G3529-Q1 적용성은 아직 검증 전. 기존 RevA 기반 기술 설명은 이전 판본으로 한정.
- ST AN5156은 여러 STM32 시리즈를 다루므로 정확한 ST 주문 코드가 없으면 부품별 기능을 확정하지 않는다.
- TI 데이터시트의 PSA Level 1 “targeted”는 인증 취득 완료가 아니다. Automotive Q1/ASIL 관련 문구는 CRA 적합성 근거가 아니다.
- 원본 archive, main.py, Gemini prompt, 운영 research workflow 및 main branch는 수정하지 않음.

- 제조사 source register/claim ledger 반영 후 CRA Archive Integrity run [43133646074](https://github.com/useformotor3/ai-discord-bot/actions/runs/43133646074) completed/success. Unit tests 및 strict archive/history consistency 모두 통과.


## 2026-11-12 추가 진행 — 보안 하드웨어 참조 설계 및 TI 문서 재점검
- [서보 드라이브 CRA 보안 하드웨어 아키텍처](SERVO_DRIVE_CRA_SECURITY_HARDWARE_ARCHITECTURE.md) 생성: 12개 하드웨어 블록 후보, 6개 trust boundary, secure boot/update 흐름, 키/제조 프로비저닝, 10개 업데이트 시험, CRA 조항-설계-증거 매핑 포함.
- 문서는 제품별 설계 확정본이 아니다. ST MCU part number, 제품 SKU, 실제 인터페이스/업데이트/안전 경계가 없으므로 구현/적용성 상태는 UNVERIFIED.
- TI MSPM0G3529-Q1 제품 페이지에서 G-Series TRM 참조를 확인했고, TI MSPM0-DIAGNOSTIC-LIB 기술자료 인덱스에서 TRM Rev F (2026-11-05)를 확인. TRM 본문은 대용량으로 현재 도구에서 열람 실패하여 보안 장 세부 내용은 검증하지 않음.
- SLAAE29 Rev B는 공식 본문 재확보 실패. SLAAE29A Rev A만 본문 확인된 자료로 유지.
- 새 아키텍처 문서의 모든 CRA 설계 연결은 법령의 결과 요구를 개발 작업으로 번역한 권고이며, 특정 부품/알고리즘/회로를 CRA가 직접 요구한다고 표현하지 않음.


## 2026-11-12 추가 — 아카이브 34개 표본 정정 추적성
- [ARCHIVE_CLAIM_CORRECTION_LEDGER_2026-11-12.md](ARCHIVE_CLAIM_CORRECTION_LEDGER_2026-11-12.md) 생성: 원본 파일 경로·SHA-1·행 위치·주장 요약·정정 근거 룰·판정 상태 연결.
- 집계 검증 중 감사 ID 중복을 발견: A-013과 B-006은 동일한 `2026-11-11_230055.md` / SHA-1. 따라서 35개 감사 ID 행이 34개 고유 파일을 가리킨다.
- 고유 파일 기준 판정은 25 CONFLICT / 9 PARTIALLY_VERIFIED로 기존 34건 집계와 일치한다. 추가 9개 보고서의 10개 ID 중 1개가 추가 20개 표본과 중복.
- 원본 아카이브 34개는 수정하지 않았다. 이 작업은 표본 정정 추적성 구축이며 990개 전체 전수 검증이 아니다.


## 2026-11-12 — 34개 표본 법령 인용문 단위 감사
- 상세 결과: [ARCHIVE_QUOTE_LEVEL_AUDIT_2026-11-12.md](ARCHIVE_QUOTE_LEVEL_AUDIT_2026-11-12.md).
- 기존 감사 ID 35행을 원본 SHA-1 기준 34개 고유 파일로 대조했다. A-013/B-006은 동일 원본이므로 중복 집계하지 않는다.
- 각 원본의 법령 인용 후보를 EUR-Lex 공식 원문과 대조하고, 직접 인용/생략 인용/요약의 오표시/합성·창작 문구/조항 오기를 구분했다.
- 반복 오류: Article 10·11을 제조자 의무/신고로 오인, Article 14를 지원기간·무료 업데이트로 오인, Article 24를 기술문서/적합성 평가로 오인, Annex I Part I/II 혼동, 존재하지 않는 산업 자동화/서보 드라이브 Annex III 카테고리 생성.
- 지원기간 Article 13(8), 업데이트 무상 제공 Annex I Part II(8), 업데이트 분리 Part II(2), 신고 Article 14는 서로 다른 의무다. Annex I Part I(2)(g)는 데이터 최소화, (h)는 가용성 보호다.
- 감사 결과는 34개 위험 기반 표본에만 적용된다. 전체 990개 오류율로 일반화하지 않는다.
- 원본 research_archive, main.py, Gemini prompt, production run.yml은 수정하지 않았다. main merge 없음.


## 검증 품질 게이트 — 2026-11-12
- [검증 운영 프로토콜](VERIFICATION_PROTOCOL.md)을 프로젝트 공통 작업 기준으로 추가했다.
- VERIFIED 승격에는 공식 원문·정확한 버전/위치/문맥, 별도 재검증(Pass B), 반증 확인(Pass C), 제품 적용성 판단이 필요하다.
- 동일 AI의 반복 답변은 독립 검증으로 계산하지 않는다. 법령의 단일 권위 원문은 독립적인 문맥/조항 재확인으로 검증 절차를 남기며, 별도 출처가 원문을 반복하는 경우 독립 증거로 과장하지 않는다.
- 작업 순서는 P0 제품 범위/분류/핵심 의무/정확한 MCU → P1 설계·시험 → P2 보조 설명으로 고정했다.
- 이번 세션은 운영 프로토콜 문서화만 완료했다. 기존 34개 인용 감사 전체를 이 신규 Pass A/B/C 양식으로 재실행한 것은 아니다. 기존 인용 감사는 사람의 원문 대조 기록이며, 신규 프로토콜 기준으로는 재검증 보완이 남아 있다.


## Pass B/C 별도 재검증 — Batch 01
- 상세: [ARCHIVE_PASS_BC_AUDIT_BATCH_01_2026-11-12.md](ARCHIVE_PASS_BC_AUDIT_BATCH_01_2026-11-12.md).
- A-001–A-008 8개 원본의 인용 블록을 기존 감사 결론과 분리해 EUR-Lex 현행 법령 원문으로 재대조하고 예외/반대 근거를 확인했다.
- 8개 파일 중 인용 블록 전체가 VERIFIED인 파일은 0개. A-003의 SBOM 인용은 원문 일치, A-004의 secure-by-default/접근통제 인용은 대체로 일치, A-005의 CVD 취지는 일부 맞지만 신고 조항과 인용 번호가 잘못됐다. 나머지는 직접 인용 오기/합성 또는 위치 오류가 확인됐다.
- 중요 정정: Article 13(8)은 지원기간(최소 5년, 예상 사용기간이 더 짧으면 그 기간), 무상 업데이트는 Annex I Part II(8), 업데이트 분리는 Part II(2), 자동 업데이트 관련 제품 속성은 Part I(2)(c), 신고는 Article 14.
- Pass B/C는 동일 AI 세션 내 별도 원문 재확인 절차이며 제3자 독립 법률 검토가 아니다. VERIFIED 승격은 아직 없음.


## Pass B/C 별도 재검증 — Batch 02
- 상세: [ARCHIVE_PASS_BC_AUDIT_BATCH_02_2026-11-12.md](ARCHIVE_PASS_BC_AUDIT_BATCH_02_2026-11-12.md).
- A-009–A-015 및 B-001–B-002, 8개 파일의 Raw Text Quote를 EUR-Lex 현행 원문과 다시 대조했다.
- 8개 모두 직접 인용으로 재사용 불가 판정. 지원기간의 “whichever is shorter/longer” 혼동, Article 14 신고 대상 확대, Annex I Part I/II 구조 혼합이 반복됨.
- Batch 01과 Batch 02를 합쳐 Pass B/C 재검증 16/34개 고유 표본 진행. 이 수치는 문서 수이며 claim 수가 아니다. 동일 AI 세션의 별도 절차 검증이며 제3자 검토가 아니다.


## Pass B/C 별도 재검증 — Batch 03
- 상세: [ARCHIVE_PASS_BC_AUDIT_BATCH_03_2026-11-12.md](ARCHIVE_PASS_BC_AUDIT_BATCH_03_2026-11-12.md).
- B-003–B-010 8개 파일을 EUR-Lex 현행 원문으로 재검증했다. B-009의 secure-by-default 문구만 핵심 취지가 일치하나 위치/표현 수정 필요. 나머지는 직접 인용/조항/적용 범위에 오류가 확인됐다.
- B-010의 Class II 적합성 평가 근거는 Article 32(3)이며 Article 24가 아니다. Annex III Class II 카테고리 및 Article 7 core functionality 증거가 없어 서보 드라이브 Class II 단정은 미확정/근거 부족이다.
- Pass B/C 재검증 24/34개 고유 표본 진행. 10개 파일 남음. 동일 AI 세션의 별도 절차 검증이며 독립 제3자 검토는 아니다.


## Pass B/C 최종 재검증 완료 — 2026-11-12
- 상세 최종 요약: [ARCHIVE_PASS_BC_FINAL_SUMMARY_2026-11-12.md](ARCHIVE_PASS_BC_FINAL_SUMMARY_2026-11-12.md).
- 기존 감사 ID 35행에서 A-013/B-006 동일 원본을 제거한 34개 고유 파일 전체를 4개 배치로 재검증했다.
- 파일 단위 결과: VERIFIED 0, PARTIALLY_VERIFIED 6, REJECTED 28. 파일 내 일부 문구가 맞더라도 다른 인용/조항이 잘못된 경우 PARTIALLY_VERIFIED로 분류했다.
- 반복 오류: Article 13(8) 지원기간과 Part II(8) 무상 업데이트 혼동, Article 14 신고 대상 범위 과장, Annex I Part I/II 혼동, Article 31/32 및 Article 28/29/30 혼동, Annex III 산업 자동화/서보 드라이브 카테고리 창작.
- 범위는 34개 위험 기반 표본의 CRA 법령 인용이며 990개 전체 오류율이 아니다. 표준·제조사 인용 및 나머지 956개는 별도 검증 필요.
- 검증 절차는 동일 AI 세션의 별도 Pass B/C이며 제3자 독립 법률 검토가 아니다.


## 법령 요구사항 → HW/FW/시험 추적성 매트릭스
- [CRA_REQUIREMENTS_TO_SERVO_DRIVE_TRACEABILITY_MATRIX.md](CRA_REQUIREMENTS_TO_SERVO_DRIVE_TRACEABILITY_MATRIX.md) 생성.
- Annex I Part I 제품 속성 13개 항목, Part II 취약점 처리 8개 항목, Article 13 제조자 의무, Article 14 신고를 HW/FW/운영 통제·시험·합격 기준·증거 파일 후보로 연결.
- 법령 요구와 구현 권고를 구분하고, 제품별 입력이 없는 모든 row는 UNVERIFIED 유지.
- 이 매트릭스는 일반 참조 설계 초안이며 제품별 적용성/CRA 적합성 결론이 아니다.


## 위협 모델 및 시험·증거 대장 (2026-11-12)
- [THREAT_MODEL_SERVO_DRIVE_CRA.md](THREAT_MODEL_SERVO_DRIVE_CRA.md): 자산 10종(AST-01..10), 공격자 6유형(ACT-01..06), 신뢰 경계 8개(TB-01..08), 위협 18개(TH-01..18) 등록.
- [SECURITY_TEST_EVIDENCE_REGISTER.md](SECURITY_TEST_EVIDENCE_REGISTER.md): 위협별 시험 케이스, NOT_RUN 기본 상태, 증거 ID/파일명/메타데이터 규칙, 제품별 수치형 합격 기준 입력표 작성.
- 설계 후보와 법령 의무를 분리했으며, 특정 알고리즘/secure element/dual-bank/네트워크 분리 회로를 법령 직접 요구로 표시하지 않음.
- 실제 DUT/SKU/MCU/인터페이스/안전 경계/승인된 합격 기준 미확보. 시험 실행 및 제품별 위험도는 미확정(UNVERIFIED).

## 2026-11-12 통합 추적성 및 공식 자료 변경 감시
- [CRA_INTEGRATED_TRACEABILITY_MATRIX.md](CRA_INTEGRATED_TRACEABILITY_MATRIX.md) 생성: TR-01..TR-20을 법령 요구 → 자산/위협 → HW/FW 통제 후보 → TST 시험 → EV 증거 ID로 연결.
- [CRA_COMMISSION_GUIDANCE_REVIEW_2026-11-12.md](CRA_COMMISSION_GUIDANCE_REVIEW_2026-11-12.md) 생성: European Commission C(2026) 5252, 2026-07-27 공식 게시 사실과 적용 영향 등록. Annex 본문 페이지/문단별 검증은 PENDING.
- TI SLAAE29 Rev B(2026-08-27)와 G-Series TRM Rev F(2026-11-05)는 공식 인덱스 메타데이터만 확인. 본문 세부 내용은 열람/검증하지 않았으므로 미확인 유지.
- ST AN5156 Rev14/June 2026 공식 페이지 메타데이터 재확인. 정확한 ST MCU 부품 기능은 여전히 미확인.
- 주간 CRA·MCU 보안 자료 점검 자동화 등록: 매주 월요일 09:00 Asia/Seoul, 첫 예정 실행 2026-11-16.
- 모든 신규 매트릭스 행은 제품 적용성 UNVERIFIED, 시험 NOT_RUN. `main.py`, Gemini prompt, production workflow, main branch는 변경하지 않음.

## 2026-11-12 — 통합 연결성·자동 생성물 감사 추가

- 통합 매트릭스 검사: TR-01..TR-20 20개, 중복 0.
- 위협 모델 검사: AST 10개, TH 18개, 중복 0.
- 시험 대장 검사: TST 49개, 중복 0. 통합 매트릭스의 범위/축약 표기를 확장해 49/49 연결 확인. 실제 DUT 시험 결과는 전부 NOT_RUN.
- main 브랜치의 자동 생성 report #35(research_archive/2026-11-12_025041.md, blob f4bdaf84c19da80707b43f9db616712a7d17061d, commit f3eed0a20bfd9ee118561e8bcd0ae890d84ef6e2)를 EUR-Lex Annex I와 대조. 하드웨어 Secure Boot/TPM/SE/디지털 서명 의무 단정 및 Annex I Part I(2)(b)–(d) 직접 인용 번호/문구 오류 발견. 파일 판정 CONFLICT, 인용 블록 REJECTED.
- 상세: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_35_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_35_2026-11-12.md). main 원본/이력/상태는 변경하지 않음.
- TI SLAAE29 Rev B 본문을 공식 HTML에서 직접 확인. Revision history와 CSC/KEYSTORE/AESADV/TRNG 설명을 확인했으나, 문서 지원 부품 목록에는 MSPM0G3529-Q1이 없음. 따라서 Rev B의 플랫폼 예제를 G3529-Q1 기능으로 전용하지 않음.
- Commission C(2026) 5252 Annex는 공식 endpoint에서 도구 Unicode decoding error로 다시 열지 못함. 본문 페이지별 검증 미완료.
- main.py SHA-1 86a7731aad5de8d75581fc953bcea2c44adf2f2b, production run.yml SHA-1 65a8cadc8eac593f551e390698e367b1d161ecf1 확인. 변경 없음.
- main 병합 없음. 이 감사/문서 변경은 cra-project-foundation 브랜치에만 저장.

## 2026-11-12 — main-only report #36 감사

- main report #36: research_archive/2026-11-12_025529.md, blob SHA 0d5b3f17b13f8935a90c23400173e401a76e1953, commit 5cd4a18dbf5dc4712d669b29b8846af799f5efc1.
- EUR-Lex 원문 대조 결과: Article 14(신고)와 Annex I Part II(8)(무상 보안 업데이트) 혼동, Annex I Part I(2)(b),(c),(g) 오기, Secure Boot/Measured Boot/TPM 보편 의무 단정, 정식 법령 제목의 개정 법령 번호 오류.
- 파일 판정 CONFLICT, Raw Text Quote REJECTED. 상세: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_36_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_36_2026-11-12.md). main 원본 수정/병합 없음.

## 자동 조사 파이프라인 신뢰성 — #35/#36 증거 반영

- main-only report #35/#36에서 법령 조항 오기, 원문에 없는 Secure Boot 직접 인용, Article 14/무상 업데이트 혼동이 재현됨.
- [CHANGE_PROPOSAL_MAIN_GEMINI.md](CHANGE_PROPOSAL_MAIN_GEMINI.md)에 직접 인용 문자열 검증, Annex/Part/point 정합성, 법령 메타데이터 대조, 법령 의무와 설계 선택 분리, 회귀 테스트를 추가 제안했다.
- 제안 상태는 USER_APPROVAL_REQUIRED. main.py, Gemini prompt, 파서/검증 게이트, production workflow는 변경하지 않았다.

## 하드웨어 아키텍처 법령 매핑 정정 — 2026-11-12

- 재검사에서 CRA-HW-05의 confidentiality/integrity를 Part I(2)(f) 하나로 연결한 오류, CRA-HW-06의 availability/resilience를 Part I(2)(g)로 연결한 오류를 발견해 수정했다.
- 정확한 매핑: confidentiality (e), integrity (f), data minimisation (g), availability/DoS resilience (h), connected device/network impact (i).
- CRA-HW-11을 추가해 Part I(2)(g) 데이터 최소화 설계 검토를 별도 연결했다.
- TI SLAAE29 Rev B 직접 확인 결과와 MSPM0G3529-Q1 미포함 지원 부품 목록 주의사항도 아키텍처 문서에 반영했다. 제품별 기능 적용성은 UNVERIFIED.

## 하드웨어 설계 선택 매트릭스 추가

- [SERVO_DRIVE_CRA_SECURITY_HARDWARE_ARCHITECTURE.md](SERVO_DRIVE_CRA_SECURITY_HARDWARE_ARCHITECTURE.md)에 DEC-01..DEC-10 선택 매트릭스와 G-01..G-06 설계 동결 게이트를 추가했다.
- 단일/분리 MCU, boot trust anchor, Flash slot, debug/service, network boundary, key storage, power/reset, sensor, gate driver, manufacturing provisioning의 대안을 정리했다.
- 특정 부품/회로는 선택하지 않았다. 모든 DEC/Gate는 TBD/미충족이며 제품 SKU, 정확한 ST MCU, 실제 인터페이스, timing/safety 입력을 기다린다.

## main-only report #37–#39 감사 — 2026-11-12

- main 자동 생성 보고서 #37–#39 원문을 EUR-Lex와 대조했다. 3건 모두 CONFLICT, 합성/오위치 직접 인용은 REJECTED.
- 반복 오류: Article 11/13(2)/13(6)을 지원기간 또는 무상 업데이트 근거로 오용; Article 13(8) 지원기간과 Annex I Part II(8) 무상 업데이트 혼동; Annex I Part II를 (a)–(d)로 잘못 인용; Part I(2)(b)와 (c) 혼동.
- 정확한 법령 원문 위치: Article 13(2),(6),(8) lines 888–908; Annex I Part I(2)(b),(c) and Part II(1)–(8) lines 1747–1773.
- 상세: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_37_39_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_37_39_2026-11-12.md). 원본 main archive/history/state 수정 없음.

## 하드웨어 인터페이스 설계 계약 — IF-01..IF-09

- 하드웨어 아키텍처에 IF-01..IF-09 인터페이스 설계 계약을 추가했다: 외부 통신, 통신→모션 명령, MCU→Gate Driver, 센서/엔코더, NVM, 선택적 Secure Element, debug/service, power/reset/clock, 제조 프로비저닝.
- 각 인터페이스에 신뢰 경계, 설계 계약, 전기/물리 검토 항목, 기존 시험 연결을 정의했다.
- 회로도 리뷰 체크리스트 10개 항목 추가. 모든 제품별 상태는 UNKNOWN/UNVERIFIED이며 전압·절연·ESD·타이밍 수치는 임의로 정하지 않았다.


## Main-only reports #40–#55 감사 — 2026-11-12

- main 자동 생성 보고서 #40–#55의 원문을 commit diff에서 확인하고 EUR-Lex Regulation (EU) 2024/2847과 대조했다.
- 파일 단위 판정: PARTIALLY_VERIFIED 2건 (#40 secure-by-default/attack-surface, #49 secure decommissioning/user-data removal), CONFLICT 14건. 직접 인용으로 재사용 가능한 완전 VERIFIED 파일은 0건.
- 반복 오류: Article 11/10/13(4)/13(6)/13(8)/14 혼동, Annex I Part I와 Part II 혼합, Part II(8) 무상 업데이트와 Article 13(8) 지원기간 혼동, Article 14 신고대상 범위 확대, 존재하지 않는 문장/번호의 인용, 특정 구현(RSA/ECDSA, dual-bank, hot-patch, zero downtime, STO/SIL core separation)을 법적 의무로 단정.
- 중요 정정: secure decommissioning은 Annex II point 8(d) 및 영구 데이터/설정 제거는 Annex I Part I(2)(m)에 근거가 있다. 다만 Annex VII가 아니라 Annex II이며 cryptographic erasure 자체가 일률적으로 명시된 것은 아니다.
- 정확한 매핑은 Article 13(8)=support period, Article 14=actively exploited vulnerability/severe incident reporting, Annex I Part II(7)=secure update distribution, Part II(8)=free security updates(맞춤형 제품에 대한 제조자-사업 사용자 별도 합의 예외), Annex II point 8(d)=secure decommissioning instructions.
- 상세: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_40_55_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_40_55_2026-11-12.md). 원본 main archive/history/state, main.py, Gemini prompt, production workflow는 수정하지 않았다.
- 공식 EUR-Lex source lines checked: Article 13 lines 888–905; Article 14 lines 939–964; Annex I lines 1743–1773; Annex II lines 1776–1794. Commission C(2026) 5252 official publication page confirms 27 July 2026 publication and non-binding nature.


## Commission guidance / TI TRM Rev F follow-up — 2026-11-12

- Commission C(2026) 5252 Annex structured text was inspected via a transcription page that identifies the official PDF filename and SHA-256 and states it was verified against the PDF; official Commission page confirms publication 2026-07-27 and non-binding status. Support-period guidance points 125–127: 5 years is not the default; use expected-use rationale, and industrial control systems often have longer expected use. Core-functionality points 139–145 reinforce that product category cannot be inferred from the presence of a component alone. Reporting points 209–210 reinforce Article 14's limited reporting scope and continuation after support ends. Commission PDF remains authoritative.
- TI official product page confirms MSPM0 G-Series TRM Rev F dated 2026-11-05. Full PDF is about 25 MB and could not be opened in this environment. Revision metadata VERIFIED; security chapter/register-level content NOT_VERIFIED. No Rev F feature/register claim added.
- Protected files independently compared on main and cra-project-foundation: main.py blob SHA 86a7731aad5de8d75581fc953bcea2c44adf2f2b; .github/workflows/run.yml blob SHA 65a8cadc8eac593f551e390698e367b1d161ecf1. Both match across branches.
- Latest audit commit status endpoint returned no statuses; do not claim CI passed.


## TI MSPM0 G-Series TRM Rev F 접근 재점검 — 2026-11-12

- TI MSPM0G3507 공식 제품 페이지의 Technical documentation 목록에서 MSPM0 G-Series 80-MHz TRM Rev F / 2026-11-05를 재확인했다. 같은 목록에 MSPM0G350x/G150x Errata Rev H (2026-08-14), Cybersecurity Enablers in MSPM0 MCUs Rev B (2026-08-27)도 표시된다.
- TI 페이지의 MSPM0G3507 기능 요약에는 MPU, flash ECC, SRAM parity option, AES, TRNG, CRC, SWD 및 security descriptors가 표시된다. 이는 MSPM0G3507 페이지의 정보일 뿐 다른 SKU, 특히 MSPM0G3529-Q1에 자동 전이하지 않는다.
- TRM HTML viewer는 25,348,105 bytes로 렌더링 제한을 초과하고 PDF 직접 열기도 실패했다. Rev F metadata VERIFIED, Rev F body/security chapter/register details NOT_VERIFIED.
- TI SLAAE29 Rev B supported-device scope의 G3529-Q1 적용성 미확정 경고 유지. G3529-Q1 기능을 주장하려면 해당 SKU의 데이터시트·TRM·errata를 별도로 확인한다.
- 상세 source register §9 및 claim ledger TI-TRM-REVF-001..TI-SLAAE29B-APPL-001 참조.


## Main-only reports #56–#59 감사 — 2026-11-12

- 정정: 이전 점검에서 #55를 최신으로 기록했으나, 후속 commit search에서 main의 #56–#59가 확인되었다. 현재 main HEAD는 report #59 commit ee5c75840ee4868c7d3f56f3895c8bc7b50cfe44.
- #56 CONFLICT: Article 14 신고 범위를 actively exploited vulnerability 및 severe incident로 구분하지 않고 확대, 자동보고/수신기관 경로를 과장, 취약점 final report 14일과 severe incident final report 1개월의 차이를 누락.
- #57 PARTIALLY_VERIFIED: CVD 정책 및 contact address 요구사항 자체는 실재하지만 정확한 근거는 Annex I Part II(5),(6), user-facing single point of contact는 Annex II point 2. 보고서의 Part I Section 2 인용 및 원문 인용은 부정확.
- #58 PARTIALLY_VERIFIED: Secure-by-default Annex I Part I(2)(b), access control (d), attack surface (j)는 실재. 다만 모든 보조 포트/debug를 무조건 비활성화하거나 최초 부팅 비밀번호 변경을 법문이 직접 강제한다고 단정할 수 없음.
- #59 CONFLICT: Article 13(2)는 위험평가; 지원기간은 Article 13(8); 무상 보안 업데이트는 Annex I Part II(8); secure-by-default는 Part I(2)(b). 서로 다른 요건과 인용을 혼합.
- 배치 판정: PARTIALLY_VERIFIED 2 / CONFLICT 2 / fully VERIFIED 0. 상세 감사 및 4개 atomic claim row 추가.
- 공식 EUR-Lex 확인: Article 14 lines 939–975; Annex I lines 1743–1773; Annex II lines 1776–1794.
- 원본 main archive/history/state, main.py, Gemini prompt, production workflow는 수정하지 않았다.


## Repository integrity check after #56–#59 audit

- main HEAD remains report #59: ee5c75840ee4868c7d3f56f3895c8bc7b50cfe44.
- Current compare: cra-project-foundation is 319 commits ahead and 62 behind main (diverged). No sync, merge or rebase performed.
- main.py blob SHA matches both branches: 86a7731aad5de8d75581fc953bcea2c44adf2f2b.
- .github/workflows/run.yml blob SHA matches both branches: 65a8cadc8eac593f551e390698e367b1d161ecf1.
- Latest work-branch commit: 26be6cbaa1285a7e6bf616d8a2af899b428f964b. Combined status returned an empty statuses array; CI result is unknown/not reported.


## Main-only reports #60–#78 audit — 2026-11-12

- 새 commit sequence 확인으로 main의 최신 자동 생성 보고서가 #78임을 확인했다. #60–#78 원본 diff 19건을 가져와 EUR-Lex Regulation (EU) 2024/2847 원문과 대조했다.
- 결과: 6 PARTIALLY_VERIFIED (#60, #61, #63, #73, #76, #77), 13 CONFLICT, 0 fully VERIFIED. 모든 Raw Text Quote 블록은 verbatim 재사용 불가로 판정.
- 반복 오류: Article 11/13(6)/(7)/(8)/14 혼동, Part I(2)(g) 데이터 최소화를 취약점 업데이트로 오인, Part II(1)/(2)/(7)/(8) 혼합, 지원기간 5년 예외 누락, secure-by-default/attack-surface의 설계 선택을 보편적 법적 명령으로 과장, 합성·비문언 인용.
- 핵심 정정: support period=Article 13(8), CVD=Annex I Part II(5), contact address=Part II(6), secure distribution=Part II(7), free updates=Part II(8), secure-by-default=Part I(2)(b), attack surface=Part I(2)(j), data minimisation=Part I(2)(g), access control=Part I(2)(d).
- 상세 감사: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_60_78_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_60_78_2026-11-12.md). 원본 main archive/history/state는 수정하지 않았다.
- EUR-Lex checked: Article 13 lines 888–908; Article 14 lines 939–975; Annex I lines 1743–1773; Annex II lines 1776–1794.
- No merge/rebase/sync. No main.py/Gemini prompt/production workflow/run.yml edits. CI status not yet rechecked; do not claim pass.


## Main-only report #79 audit — 2026-11-12

- #79 commit 61d596354e1e4a700915306cecb1bc29f0828698 was discovered after #60–#78 batch completion.
- Verdict: PARTIALLY_VERIFIED. Article 14 reporting and 24-hour early warning are relevant, but the report broadens the reportable category, mislabels the 72-hour notification as a final notification, and misattributes/non-verbatim quotes Article 14(2).
- Correct active-vulnerability sequence: early warning ≤24h; vulnerability notification ≤72h; final report ≤14 days after corrective/mitigating measure becomes available. Severe incident has a separate 24h/72h/one-month track.
- Detailed audit: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_79_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_79_2026-11-12.md). Original main archive remains unchanged.
- Latest main report now #79; compare main vs work branch is diverged 329 ahead / 82 behind. No sync/merge/rebase.
- main.py and production run.yml blob hashes remain 86a7731aad5de8d75581fc953bcea2c44adf2f2b and 65a8cadc8eac593f551e390698e367b1d161ecf1 on main. Latest work-branch status query returned empty statuses; CI remains unknown.


## TI MSPM0G3529-Q1 functional safety evidence — 2026-11-12

- Located TI SFFS983A Rev A *Functional Safety Manual for MSPM0Gx51x and MSPM0Gx52x*, dated October 30, 2026; supported-device header explicitly includes MSPM0G3529-Q1.
- §2 states SEooC, developed to relevant ISO 26262:2018 requirements, systematic integrity ASIL D and random-fault mechanisms up to ASIL B. This is component-level evidence, not SIL 3 certification or a complete servo-drive claim.
- §4.3 assumptions include integrator-selected diagnostics from FMEDA/safety manual, host-provisioned actuator-disable mechanism, host communication-loss supervision, FTTI >10 ms, MPFDTI <8 h, random ASIL B and systematic ASIL D assumptions.
- §4.3 explicitly classifies DEBUG, RTC, AES, TRNG, KEYSTORE, MATHACL and DFT as QM/non-safety-critical for this safety concept; do not count them as safety mechanisms. Unprotected SRAM bank is excluded from safety-critical contexts; TI recommends no flash programming during safety-critical tasks.
- §6 lists 74 diagnostic/safety mechanism entries, but implementation and diagnostic coverage remain application/system integrator responsibilities.
- Detailed review: [TI_MSPM0G3529_Q1_FUNCTIONAL_SAFETY_REVIEW_2026-11-12.md](TI_MSPM0G3529_Q1_FUNCTIONAL_SAFETY_REVIEW_2026-11-12.md). Source register §10 and claim ledger TI-SAFETY-001..005.
- TRM Rev F remains metadata-only; full body/security register details remain NOT_VERIFIED. No SIL 3 equivalence inferred.


## Final repository integrity check — 2026-11-12 15:29 KST

- Latest main HEAD remains report #79: 61d596354e1e4a700915306cecb1bc29f0828698. No #80+ report appeared in the latest commit search.
- Compare status: cra-project-foundation is diverged, 347 commits ahead / 82 behind main. No sync, merge or rebase performed.
- Protected file hashes match across branches: main.py 86a7731aad5de8d75581fc953bcea2c44adf2f2b; .github/workflows/run.yml 65a8cadc8eac593f551e390698e367b1d161ecf1.
- Latest work branch HEAD: 9c23c6922570593bf6c47eca66f02e1d2ec9ea06. Combined status returned an empty statuses array; CI/test pass is not established.


## TI safety mechanism integration mapping — 2026-11-12

- Created [TI_SAFETY_MECHANISM_SERVO_DRIVE_INTEGRATION_MATRIX_2026-11-12.md](TI_SAFETY_MECHANISM_SERVO_DRIVE_INTEGRATION_MATRIX_2026-11-12.md).
- Maps TI SFFS983A mechanism families (ADC/comparator/CPU/memory/flash/DMA/GPIO/PWM/watchdog/clock/BOR/CAN-FD/common-cause) to servo-drive IF-01..IF-09 and candidate evidence.
- All entries are design/test proposals only and NOT_RUN. No diagnostic coverage or system safety metric is inferred. Exact FMEDA and product-specific verification remain open.


## Main-only report #80 audit — 2026-11-12

- New main report #80 discovered at commit 78e73cb118d8bd9ca4ab7ec1433afe02c5b3eb12 after #79.
- Verdict: PARTIALLY_VERIFIED. Secure-by-default, access-control and attack-surface themes are supported by Annex I Part I(2)(b),(d),(j), but the report's Section 1(a)–(d) quote is composite/misnumbered and universal debug/port/password/Secure Boot mandates are overstated.
- Detailed audit: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_80_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_80_2026-11-12.md). Claim row CRA-ARCH-080-001 added. Original main archive remains unchanged.
- Latest main report now #80; continue checking for new commits before concluding an audit batch.


## Main-only reports #81–#121 audit — 2026-11-12

- Source main HEAD: #121, commit d0ba9802e4b7fead4192263d8ebd08f44a7c547e. Reports #81–#121 are 41 consecutive archive commits; full added report text was inspected from commit diffs.
- File-level verdicts: 33 CONFLICT / 8 PARTIALLY_VERIFIED / 0 VERIFIED. All 41 Raw Text Quote blocks rejected for verbatim reuse. This is a consecutive risk batch, not a random sample or archive-wide error rate.
- Detailed report: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_81_121_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_81_121_2026-11-12.md).
- Main recurring defects: Article 13(8) support period conflated with Annex I Part II(8) free updates; under-five-year expected-use exception reversed/omitted; Article 14 misattributed as general vulnerability reporting/free-update clause; fabricated Annex I subpoints and composite raw quotes; universal Secure Boot/signature/rollback/default-password/port-disable mandates overstated.
- Correct map: Article 13(8) support period; Article 13(9) update retention after issuance; Annex I Part I(2)(b),(c),(d),(j) secure default/updates/access/attack surface; Annex I Part II(1)–(8) vulnerability handling; Article 14 actively exploited vulnerability and severe incident reporting; Annex II(2) contact point; Annex II(8)(d) secure decommissioning information.
- No source archive/history/state, main.py, Gemini prompt, production workflow, run.yml or main branch modifications. No merge/rebase/sync. No tests run; no CI PASS claimed.
- Branch compare at audit start: diverged, work branch 364 ahead / 124 behind main. Do not use old branch counts after new commits; recheck after final documentation updates.


## Main-only report #122 audit — 2026-11-12
- New main report #122 discovered at commit 39d614a760aebc98ce16fb534ddd75ddbcc5c1e3; source file research_archive/2026-11-12_100532.md.
- Verdict: CONFLICT. Secure-by-default/access-control/attack-surface themes are relevant, but Annex I Part I/II numbering and the Raw Text Quote are wrong/composite. Forced first-use password change, unique credentials, universal port disabling and RBAC are not prescribed as universal implementations by the cited text.
- Correct map: Annex I Part I(2)(b)=secure-by-default/reset; (d)=access control; (j)=attack surface. CVD=Part II(5), user-facing contact information=Annex II(2).
- Detailed audit: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_122_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_122_2026-11-12.md).
- Original main archive/history/state unchanged. No protected code/prompt/workflow changes, no merge/rebase/sync. No tests/CI PASS claimed.


## 최종 상태 확인 — 2026-11-12
- main HEAD: #122, 39d614a760aebc98ce16fb534ddd75ddbcc5c1e3.
- cra-project-foundation HEAD: 16115ac5e58277308f7fc34a84219c48886ed52f.
- Branch compare: diverged, 작업 브랜치 379 ahead / 125 behind. No merge/rebase/sync.
- Protected blob SHA 일치: main.py 86a7731aad5de8d75581fc953bcea2c44adf2f2b; .github/workflows/run.yml 65a8cadc8eac593f551e390698e367b1d161ecf1. main과 작업 브랜치에서 동일.
- 최신 work commit combined status는 빈 statuses array. CI/test PASS는 확인되지 않았고 주장하지 않는다.
- Daily archive audit automation enabled, next run 2026-11-13 09:00 Asia/Seoul. Weekly official-source monitor remains separate.
- docs/CHANGE_PROPOSAL_MAIN_GEMINI.md에 #81–#122 증거와 P0/P1 acceptance criteria 추가. 제안만 업데이트; main.py/prompt/parser/production workflow 미수정, USER_APPROVAL_REQUIRED 유지.


## Main-only report #123 audit — 2026-11-12
- New main report #123: commit 1f9dc5e28d760ce5b47efda0e897a0a540d33ecb; source research_archive/2026-11-12_101044.md.
- Verdict CONFLICT. User information/instructions is a valid CRA topic, but the report misattributes the duty to Article 13(7) instead of 13(18), fabricates an Annex II Part I/II structure and composite quote, oversimplifies support-period wording, and asserts servo-drive Important Product Class II without category evidence.
- Correct map: Article 13(18) (user information/instructions, paper/electronic, clarity/language, retention); Article 13(19) (support end-date at purchase and feasible end-of-support notification); Article 13(17) contact; Annex II(1)–(9), especially (7), (8)(a)–(f), (9). Article 13(7) is systematic documentation of cybersecurity aspects.
- Detailed audit: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_123_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_123_2026-11-12.md). Claim row CRA-ARCH-123-001.
- No main archive/history/state, main.py, Gemini prompt, production workflow or run.yml modification; no merge/rebase/sync. No tests/CI PASS claimed.


## User information documentation workstream — 2026-11-12
- Created docs/SERVO_DRIVE_CRA_USER_SECURITY_INFORMATION_CHECKLIST.md, mapping Article 13(16)–(19) and Annex II(1)–(9) into a practical evidence checklist.
- All product-specific rows remain NOT_STARTED. No SKU, product boundary, interface, data storage, update behavior, support-period evidence or Annex III category assessment has been supplied.
- This is a working template, not a conformity declaration or evidence that the product meets CRA.


## Main-only report #124 audit — 2026-11-12
- Main report #124: commit 17eebdb0af513ae2b6800e13d55b798d095631cc; source research_archive/2026-11-12_101546.md.
- Verdict CONFLICT. Topic is valid, but vulnerability handling is mislocated in Annex I Part I Section 2 (actual Annex I Part II(1)–(8)); Raw Text Quote is synthetic/wrongly numbered. Universal cryptographic-signature and fail-safe recovery architecture mandates are overstated.
- Correct map: Part I(2)(c) applicable auto-update default/opt-out/notification/postponement; Part II(5) CVD; (6) vulnerability info/contact; (7) secure distribution; (8) timely/free updates with tailor-made business-user exception; Article 13(17)/Annex II(2) single contact.
- Detailed audit: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_124_2026-11-12.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_124_2026-11-12.md). Claim row CRA-ARCH-124-001.
- No main source/protected code/prompt/workflow changes; no merge/rebase/sync. No tests/CI PASS claimed.


## Final integrity check after report #124 — 2026-11-12
- Latest main archive report: #124, commit 17eebdb0af513ae2b6800e13d55b798d095631cc.
- Final work branch HEAD at check: c42031d47a9069859e3016da405b215982f0bb57.
- Branches remain diverged: cra-project-foundation 405 ahead / 127 behind main. No merge/rebase/sync.
- Protected files unchanged across branches: main.py SHA 86a7731aad5de8d75581fc953bcea2c44adf2f2b; .github/workflows/run.yml SHA 65a8cadc8eac593f551e390698e367b1d161ecf1.
- Reports #123 and #124 each audited CONFLICT; audit docs and ledger rows CRA-ARCH-123-001/124-001 added. Annex II user-information checklist template created. Gemini pipeline change proposal updated with evidence/acceptance criteria only; USER_APPROVAL_REQUIRED remains.
- No tests run; no CI PASS claimed. Original main archive/history/state and production code/prompt/workflow unchanged.


## Pipeline proposal update — 2026-11-12

- Latest main auto-archive report at this check: #128, main HEAD `15ceea4b9477b8c0928352a5b4228c0508e88daa`.
- Audited reports #125–#128 from their individual commit diffs; all four are CONFLICT. Detailed record: `docs/ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_125_128_2026-11-12.md`.
- Added review-only Gemini prompt v2: `docs/PROPOSED_GEMINI_PROMPT_V2.md`.
- Expanded `docs/CHANGE_PROPOSAL_MAIN_GEMINI.md` with the #125–#128 evidence and a narrowed first implementation: Gemini command/output contract + JSON validation + fail-closed model failure handling. The proposal explicitly keeps context-memory redesign, model selection/fallback, quota policy, Discord/workflow, and archive/history/state schema outside the first change.
- Work branch was `1eb77fd7b36b97c6a031464a611c90530ab088d1` before documentation commits in this session. Branch comparison at that point: diverged, 407 ahead / 131 behind. Recheck final HEAD/count after documentation updates.
- Protected `main.py` blob remains `86a7731aad5de8d75581fc953bcea2c44adf2f2b` on both branches at last read; run.yml SHA and final branch status pending final integrity check.
- No production prompt, main.py, parser, workflow, archive/history/state, or main branch changes. No tests run and no CI PASS claimed.
- Implementation remains USER_APPROVAL_REQUIRED; current user instruction was applied to preparing and recording the proposal, not bypassing the explicit diff approval gate in AI_RULEBOOK §12.



## 승인된 Gemini 파이프라인 1차 구현 — 2026-11-12

- 사용자 명시 승인에 따라 `cra-project-foundation`에서만 1차 구현했다. 상세 변경/제한/테스트 기록: [CHANGE_PROPOSAL_MAIN_GEMINI.md §14](CHANGE_PROPOSAL_MAIN_GEMINI.md).
- `main.py`는 `prompts/CRA_RESEARCH_PROMPT_V2.txt`를 읽고 `cra_report_contract.py`의 JSON schema/validator/renderer를 거친 유효 보고서만 성공 경로에 전달한다.
- 모든 모델 호출 실패, 빈 응답, 잘못된 JSON, 필수 필드/enum 오류, 원문 없는 직접 인용, VERIFIED 승격은 fail-closed. 실패 시 non-zero 종료하며 Discord/archive/state/history 성공 경로보다 앞에서 중단한다.
- mock 회귀 테스트 13개 추가. committed source/test 내용을 격리 Python 런타임에서 재현한 결과 17/17 PASS; `py_compile` 3/3 파일 통과.
- 테스트는 fake client만 사용. Gemini API/네트워크/유료 호출 0회. GitHub Actions CI 결과는 별도 확인 전까지 UNVERIFIED.
- 제외 유지: 모델 ID/순서, quota constant, 최근 5개 snippet context(중복 방지 참고용 전달 유지), Discord 전송 로직, archive/history/state schema, `.github/workflows/run.yml`, main branch. 실제 Gemini structured-output 모델 호환성은 API 호출 없이 확인하지 못했다.
- `main` 병합/동기화, merge/rebase는 수행하지 않았다.

### 최종 integrity check
- 작업 브랜치 HEAD `fefee7f71cee13fce819b43ce23106cec6f2974b`; main 대비 diverged, 435 ahead / 135 behind. merge/rebase/sync 없음.
- main `main.py` SHA는 `86a7731aad5de8d75581fc953bcea2c44adf2f2b` 그대로, 작업 브랜치 SHA는 `997952702fdd9d2472468b82e6efdd65b2bb4376`.
- `.github/workflows/run.yml`은 양 브랜치 SHA 동일 `65a8cadc8eac593f551e390698e367b1d161ecf1`.
- 최신 commit status checks는 빈 배열. CI PASS 확인 전까지 미확인 상태로 유지.

## GitHub Actions 검증 완료 및 다음 설계 단계 — 2026-11-13

- 최신 1차 구현 커밋 `aabffb6022f328caf24df58e9fa551da9b69a4d7`의 GitHub Actions run [#43205954271](https://github.com/useformotor3/ai-discord-bot/actions/runs/43205954271) 확인.
- Job `audit`: success. `python -m unittest discover -s tests -v` 결과 전체 26 tests, 0 failures, 0 errors. CRA contract test 17개 포함.
- `python scripts/audit_archive.py --strict` 성공: archive 990, history 990, missing/orphan/duplicate paths 0, consistent=true.
- 이 CI 결과는 mock/fixture 기반 검증이며 실제 Gemini API 호출이나 production execution을 검증한 것은 아님.
- Google 공식 SDK 문서에서 `response_json_schema`와 `response_mime_type=application/json` 구성을 확인. 모델 문서상 `gemini-3.5-flash-lite`는 stable 및 structured outputs 지원. `gemini-flash-latest`는 latest alias 규칙이 hot-swap 가능하므로 실제 계정/API 접근성 및 정확한 대상 버전은 API 호출 없이 확정하지 않음.
- 다음 단계 설계만 진행: [CRA Source Evidence Pipeline v1 proposal](PROPOSED_SOURCE_EVIDENCE_PIPELINE_V1.md). 공식 allowlist 기반 원문 수집, hash/provenance, exact quote/locator validation, human review gate.
- 새 fetcher/schema v3/prompt v3/main.py/workflow/실제 외부 fetch/Gemini API는 별도 승인 전 미구현.
- 현재 work branch HEAD (proposal 추가 후): `4392fe27a9b3fb98e107a50764893fcfd4d77e11`. main branch 변경/merge/rebase/sync 없음.

### 2026-11-13 최종 브랜치 상태
- Work HEAD: `5f205748f1437ac059e70b947800edc9b5b26786`; main 대비 diverged, 459 ahead / 283 behind. merge/rebase/sync 미실시.
- main `main.py` SHA `86a7731aad5de8d75581fc953bcea2c44adf2f2b` unchanged; work branch implementation SHA `997952702fdd9d2472468b82e6efdd65b2bb4376`.
- `.github/workflows/run.yml` 양 브랜치 SHA 동일 `65a8cadc8eac593f551e390698e367b1d161ecf1`.
- 이전 구현 commit run #43205954271은 전체 26 tests PASS. 문서 변경 후 최신 HEAD run #43328023696은 마지막 조회 시 in_progress.


## 공식 출처 수집 Phase A 구현 (2026-11-13)
- 사용자 승인 범위인 Phase A만 `cra-project-foundation`에 구현: `source_evidence.py`, `tests/test_source_evidence.py`.
- registry는 EUR-Lex CRA 원문, ST AN5156/AN4992/AN5447, TI MSPM0G3529-Q1 데이터시트, TI SLAAE29A, TI SFFS983A의 고정 source_id와 공식 canonical URL을 제공한다.
- fetcher는 임의 URL 입력을 받지 않고 source_id만 허용한다. HTTPS, 정확한 hostname, DNS public-IP, credential URL/비표준 port 차단, same-host redirect만 허용, timeout, streamed byte cap, MIME/status 검사를 적용한다.
- 성공 응답은 원문 바이트 SHA-256 및 publisher/title/document ID/revision/fetched time/status/MIME/size metadata를 반환한다. 원문 바이트는 메모리 반환만 하며 저장소에 저장하지 않는다.
- mock-only 테스트 추가. 실제 네트워크 fetch, Gemini API, production import/integration은 수행하지 않았다. CI 상태는 별도 확인 후 갱신한다.
- Phase B(HTML/XML/PDF extraction/locator), Phase C(schema/prompt), Phase D(quote validator), Phase E(live fetch)는 승인 대기. `main.py`, prompt, 운영 workflow, main branch, archive/history/state는 변경 금지 유지.


## Source Evidence Phase A — CI 검증 완료 (2026-11-13)
- 최신 Phase A 코드/test HEAD `21efe17ac151dcdb630abeed20769e4224ec3356`의 GitHub Actions [#43330278366](https://github.com/useformotor3/ai-discord-bot/actions/runs/43330278366): completed/success.
- `python -m unittest discover -s tests -v`: **45 tests, 0 failures, 0 errors**. 신규 source evidence test 18개 포함.
- `python scripts/audit_archive.py --strict`: archive 990 / history 990, missing 0, orphan 0, duplicate 0, malformed 0, `consistent=true`.
- Registry immutable, default requests session ignores ambient proxy env, TLS verification explicitly enabled. No actual network fetch or Gemini API request.
- 보안 한계: DNS public-IP check는 연결 전 사전검사이며 IP pinning이 아니므로 DNS TOCTOU 잔여 위험이 있다. 운영 사용 전 IP-pinned transport 또는 egress firewall 검토 필요.
- 이 CI 성공은 mock/fixture 검증이지 공식 URL fetch 성공, 실제 문서 추출, CRA claim 검증 또는 production 동작 증명이 아니다.


## Source Evidence Phase B 구현 (2026-11-13)
- `source_extraction.py` 및 `tests/test_source_extraction.py`를 작업 브랜치에 별도 추가.
- HTML: 보이는 텍스트/title 추출, script/style/noscript/svg 제외, 입력/출력 크기 제한, raw/text SHA-256.
- EUR-Lex XML: DTD/entity 거부, Article/Annex/Part/paragraph/point 계층 locator 후보 생성. 상태는 `CANDIDATES_EXTRACTED`이며 법적 검증 완료가 아님.
- EUR-Lex HTML: 텍스트 기반 Article/Annex 후보만 생성하고 `CANDIDATES_ONLY`로 표시. 계층은 XML 우선.
- PDF: pypdf 호환 reader를 통한 1-based page text 추출. pypdf는 optional lazy dependency로 두고 workflow/requirements 변경 없음. OCR/스캔 페이지는 미지원.
- 모든 parser는 등록된 source_id만 받고 bytes 입력만 처리한다. 네트워크 요청/파일 저장/실제 문서 다운로드 없음.
- CI는 현재 Phase B HEAD 기준 검증 대기. 실 EUR-Lex serialization 및 실제 제조사 PDF 추출 품질은 아직 검증되지 않음.
- Phase C evidence bundle/schema v3/prompt v3, Phase D exact quote validator, Phase E live fetch는 별도 승인 전 금지.


## Source Evidence Phase B — CI 검증 완료 (2026-11-13)
- Phase B code/test HEAD `14666beefec6441df0a169aec81fa5c93d04fc22`, Actions [#43331128802](https://github.com/useformotor3/ai-discord-bot/actions/runs/43331128802): completed/success.
- 전체 unittest **55 tests, 0 failures, 0 errors**. Phase B parser 테스트 10개 포함.
- Strict archive audit: archive/history 990/990, missing/orphan/duplicate/malformed 0, `consistent=true`.
- diff 재확인: `main.py` unchanged, run workflow SHA main/work 동일, Gemini prompt 및 contract 미수정. `main.py`에서 extraction module import 없음.
- 실제 EUR-Lex/ST/TI 문서 접속·파싱은 수행하지 않음. PDF adapter는 fake reader로만 검증, pypdf optional lazy dependency는 설치/실문서 테스트 미실시. OCR 미지원.


## Daily CRA archive audit queue update — 2026-11-13
- 기준점: main report #128, commit `15ceea4b9477b8c0928352a5b4228c0508e88daa`; 최신 확인 main HEAD `173c4d29ee62c0e96cfadf93824d6807ef2d148a` (report #6).
- 기준점 이후 166개 Auto-archive commit 및 166개 신규 `research_archive` 파일을 확인했다: #129–#288 및 일일 count reset 이후 #1–#6. compare 변경 파일은 archive 166 + `history.json` + `state.json` = 168개.
- 23개 파일은 모델 과부하/조사 지연 경고만 포함한다. 나머지 파일도 아직 개별 Pass A/B/C 감사를 수행하지 않았으므로 모든 항목은 NEW / NOT_YET_AUDITED, 파일 판정 UNVERIFIED, 인용문·개별 주장 판정 NOT_YET_AUDITED다.
- 신규 대기열: [CRA_ARCHIVE_AUDIT_QUEUE.md](CRA_ARCHIVE_AUDIT_QUEUE.md). P0/P1/P2/P3 우선순위와 보고서별 commit SHA, 파일, 원문 시각, 주제 및 검증 쟁점을 기록했다.
- EUR-Lex Regulation (EU) 2024/2847 Article 13(8)/(9), Article 14, Article 71(2), Annex I Part I/II, Annex II 1–9, Article 7/Annex III를 원문과 주변 문맥으로 사전 확인했다. Commission C(2026) 5252 게시 정보 및 ENISA SRP/FAQ도 공식 페이지에서 확인했다. 이는 개별 보고서 VERIFIED 판정이 아니다.
- main archive/history/state는 읽기 전용. main.py, Gemini prompt, 운영 자동화 코드, run.yml 및 main 브랜치 수정 없음. merge/rebase/sync 없음. 문서 등록만 수행했으며 테스트는 실행하지 않았다.


## Source Evidence Pipeline — Phase C implementation (2026-11-13)
- User explicitly approved the Phase C design scope. Added `evidence_bundle.py`, `cra_report_contract_v3.py`, `schemas/cra_research_v3.schema.json`, and `prompts/CRA_RESEARCH_PROMPT_V3.txt` on the work branch.
- Added `tests/test_evidence_bundle.py` and `tests/test_cra_report_contract_v3.py`.
- Bundle builder joins Phase A fetch metadata/raw bytes with Phase B extraction results, checks source registry identity, HTTP 200, same-host HTTPS final URL, MIME, byte count, raw/text SHA-256, and emits deterministic Evidence IDs. Excerpts are bounded (2,000 chars each; max 200 entries; max 100,000 total chars).
- v3 contract validates claim-level Evidence IDs against the bundle; unknown/duplicate IDs, invalid structure and `VERIFIED`/`PARTIALLY_VERIFIED` promotion are rejected. Rendering derives `BUNDLE_LINKED_UNVERIFIED` / `NO_EVIDENCE`.
- v2 contract/prompt and production `main.py`/workflow were not changed; no production import/integration. No live fetch, Gemini API call, paid service or billing change.
- Important limit: hash checks establish internal integrity consistency, not publisher authenticity or semantic/legal correctness. Evidence ID linkage is not verification. Phase D exact quote/context validation and human review remain separate.
- CI status: pending exact final commit observation. Do not mark Phase C tests/CI passed until the Actions run is confirmed.


### Final integrity check after queue refinement — 2026-11-13
- Latest main remains report #6, HEAD `173c4d29ee62c0e96cfadf93824d6807ef2d148a`; baseline compare remains 166 reports / 166 archive files / 168 changed paths.
- Queue re-read and refined: 166 entries, priority distribution P0 111 / P1 32 / P2 0 / P3 23. #1 and general Annex I topic #223 were reclassified to P0 and P1 respectively; every item remains NEW / NOT_YET_AUDITED, file verdict UNVERIFIED, quote/claim verdict NOT_YET_AUDITED.
- Final work branch HEAD `b3ff22437c8cac7124fa94e9bdda0bc52ae5563a`; compare to main: diverged, work 510 ahead / 297 behind. No merge/rebase/sync.
- Protected blob check: main.py main `86a7731aad5de8d75581fc953bcea2c44adf2f2b`, work `997952702fdd9d2472468b82e6efdd65b2bb4376` (pre-existing approved work-branch implementation; unchanged by this run); `.github/workflows/run.yml` both branches `65a8cadc8eac593f551e390698e367b1d161ecf1`.
- The work branch also received 10 concurrent Phase C-related commits during this run, adding/updating `cra_report_contract_v3.py`, `evidence_bundle.py`, `prompts/CRA_RESEARCH_PROMPT_V3.txt`, `schemas/cra_research_v3.schema.json`, and two test files. This audit run did not create, modify, review, or infer approval for those changes; no protected production file was changed by this run.
- Documentation-only audit changes in this run. No tests executed and no CI PASS claimed.


## Main report #7 — 2026-11-13
- Current main HEAD `bd50257a80c0524402c70a7da420043ecfa0f490` (Auto-archive: Research report #7); archive `research_archive/2026-11-13_003055.md`, commit `bd50257a80c0524402c70a7da420043ecfa0f490`, original Date `2026-11-13 00:30:55` (timezone unspecified).
- Since baseline report #128, main now has 167 new archive reports (#129–#288 and #1–#7), plus `history.json` and `state.json` updates. State count is 7.
- Queue verified at 167 unique entries: P0 111 / P1 33 / P2 0 / P3 23. Report #7 is P1 and remains NEW / NOT_YET_AUDITED; file verdict UNVERIFIED.
- Preliminary EUR-Lex comparison flags a non-verbatim Annex I Part I(2)(b) quote and Article 13(2) misreference in #7. Full Pass A/B/C is pending; see queue entry for the precise source note.


## Phase C final verification — 2026-11-13
- Fixed the CI-discovered indentation error in `evidence_bundle.py` (the excerpt hashing and append now remain inside the segment loop; removed the misplaced redundant total counter).
- Exact code commit tested: `6344b576db64438e9a2ebfe5acdcc74afeac479e`.
- GitHub Actions run #43338094337: SUCCESS — [CRA Archive Integrity](https://github.com/useformotor3/ai-discord-bot/actions/runs/43338094337).
- Full unit suite: 79 tests, all passed.
- Strict archive audit: archive_count 990; history_entry_count 990; archive_missing_history [], history_orphans [], duplicate_history_paths [], malformed_history_entry_indexes []; consistent=true.
- Protected file SHAs rechecked on the work branch: `main.py` `997952702fdd9d2472468b82e6efdd65b2bb4376`; production `.github/workflows/run.yml` `65a8cadc8eac593f551e390698e367b1d161ecf1`; v2 prompt `14e9ce8618bc447a371dc28fc725cda3636470c5`; v2 contract `e0c1f1db353f664ae8c817c2f335d3a6efef4076`. All unchanged from pre-Phase-C baselines.
- No production import/integration, no main-branch modification, no merge/rebase/sync, no live fetch or Gemini API call.
- Phase C code/test/strict archive verification is COMPLETE. Production integration and Phase D remain separate and require their own design/approval.


## Next phase proposal — Phase D design only (2026-11-13)
- Created `docs/PHASE_D_EXACT_QUOTE_VALIDATION_DESIGN.md`.
- Proposal covers deterministic exact-excerpt reconstruction from Phase A raw bytes + Phase B extraction, locator provenance classification, bounded context packets, human review records, separate machine/human statuses and fail-closed behavior.
- Important boundary: exact match means exact contiguous text in the normalized extraction output, not proof of visual PDF fidelity, legal meaning, semantic claim support or product applicability.
- No code/schema/prompt/production workflow changes were made for Phase D. Implementation awaits separate explicit approval.


## Phase D implementation — 2026-11-13
- User explicitly approved the Phase D implementation scope on 2026-11-13.
- Added isolated `evidence_quote_validator.py` and `tests/test_evidence_quote_validator.py`; implementation details: [PHASE_D_IMPLEMENTATION.md](PHASE_D_IMPLEMENTATION.md).
- Machine checks rebuild Phase C Evidence Bundle from the supplied Phase A raw bytes + Phase B extraction result, compare provenance/content, classify locator candidates, detect non-unique segment/quote positions, and produce bounded context.
- Added claim-to-Evidence-ID validation and a bounded human-review packet with empty reviewer fields; candidate acceptance requires quote/locator/context/claim-support PASS and completed countercheck.
- Legal status and product applicability remain UNVERIFIED. Machine EXACT_MATCH is only normalized-extraction integrity, not publisher authenticity, PDF visual fidelity, legal interpretation or semantic claim support.
- No network/file writes, OCR, dependency/workflow changes or production integration.
- Exact-head full test/strict archive CI verification pending; do not treat implementation as verified until run result is inspected.


## Phase E design proposal — 2026-11-13
- 설계: [PHASE_E_CONTROLLED_FETCH_AND_EXTRACTION_DESIGN.md](PHASE_E_CONTROLLED_FETCH_AND_EXTRACTION_DESIGN.md).
- 현재 Phase A fetcher는 fixed source_id registry, HTTPS/host/port, DNS public-IP preflight, same-host redirect, timeout, MIME/status/size/hash controls를 갖지만, DNS preflight와 requests의 실제 연결 사이에 재조회가 가능해 DNS TOCTOU 잔여 위험이 있다.
- 이를 live fetch 차단 조건으로 지정했다. E1에서 연결 시점 IP pinning + 원래 hostname 기반 TLS SNI/certificate verification을 구현하고, E2 adversarial offline tests를 통과해야 한다.
- Phase B real EUR-Lex/ST/TI parsing fidelity 미검증. PDF CI는 fake reader만 사용했고 pypdf real document/OCR은 미검증/미지원.
- E1/E2 구현은 별도 사용자 승인 대기. E3 실제 URL fetch/extraction은 E1/E2 CI 통과 후에도 별도 승인 필요.
- 본 설계 작성 중 실제 URL fetch/Gemini API 호출/비용 발생/production integration은 수행하지 않음.
- Phase D final baseline HEAD: `1b543af653435a25f89feea7f80abdf370ecda7f`; Phase E design commit: `b0d5e5eda3ffadaaa8438e711af72789417d9f48`. Branch: `cra-project-foundation`. No main merge/rebase/sync.


## Main-only archive reports #8–#12 audit — 2026-11-13
- Reports #8–#12 원문 5개를 main read-only로 확인하고 EUR-Lex 현행 Regulation (EU) 2024/2847과 Pass A/B/C 대조. 상세: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_8_12_2026-11-13.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_8_12_2026-11-13.md).
- 결과: 5 CONFLICT / 0 PARTIALLY_VERIFIED / 0 VERIFIED. 5개 Raw Text Quote 블록 모두 직접 인용으로 재사용 불가.
- 반복 오류: secure-by-default를 Annex I Part II/Class II로 잘못 배치, draft text를 current-law quote로 사용, forced first-boot password/JTAG/all-port disablement를 보편 의무로 과장, Article 13(8) support period와 Annex I Part II(8) free updates 혼합, Article 14 신고 범위 확대.
- 교정 기준: Annex I Part I(2)(b) secure-by-default/reset; Part I(2)(d) access control; Part I(2)(j) attack surface; Part II(2),(5),(6),(7),(8) vulnerability handling; Article 13(8)/(9)/(17); Article 14 actively exploited vulnerability/severe incident scope.
- queue에 #8–#12 상세 판정 추가. 현재 main tip report #27; #13–#27은 queue 미등록/감사 미완료로 남김. 전체 archive 오류율로 일반화하지 않음.


## Phase E E1/E2 implementation status — 2026-11-13
- **E1 + E2 COMPLETE / CI VERIFIED.** User-approved work branch implementation only.
- Runtime transport is standard-library only: `source_transport.py`. It connects to validated literal IPs while preserving original hostname TLS SNI/certificate verification and Host header. No DNS re-resolution in transport; no proxy; no automatic redirects; TCP connect fallback only among the same validated IP list.
- `source_evidence.py` revalidates DNS on every same-host redirect hop and now rejects unsupported content encoding, malformed Content-Length and truncated responses.
- CI exact code/test HEAD `d355aefb74f2b1b9159de98827fac8600fb68d4c`, run [#43367432101](https://github.com/useformotor3/ai-discord-bot/actions/runs/43367432101): **126 tests OK**; archive/history 990/990; no missing/orphan/duplicate/malformed records; consistent=true.
- Tests are offline. Local TLS fixture routes test public-looking IPv4/IPv6 literals to loopback only inside the test process. Real DNS, external IPv6 routing, transparent proxy/network egress, expired-certificate fixture and publisher authenticity are not proven.
- No actual EUR-Lex/ST/TI URL fetch, Gemini API, production integration, `main.py`, production `run.yml`, v2 prompt/contract or main branch change.
- E3 real official-source fetch/extraction fidelity remains NOT RUN and requires separate explicit user approval.
- Details: `docs/PHASE_E_IMPLEMENTATION.md`.


## 2026-11-13 — Archive audit #13–#27 and Phase E3 gate
- Audited main-only reports #13–#27 from their exact auto-archive commits and archive blobs. Result: **15 CONFLICT / 0 PARTIALLY_VERIFIED / 0 VERIFIED**; 0/15 Raw Text Quote blocks accepted as current-law verbatim quotations.
- Common material errors: Article 11/14 confusion; support period vs free updates vs update availability; Annex I Part I vs Part II; Annex II vs Annex VII technical documentation; unsupported Class I/II classification; blanket first-boot password/MFA/JTAG/port-disablement mandates.
- Detailed evidence: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_13_27_2026-11-13.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_13_27_2026-11-13.md). The batch is non-random and not a representative error rate. Product applicability remains UNVERIFIED.
- E3 approval package: [PHASE_E3_APPROVAL_PACKAGE.md](PHASE_E3_APPROVAL_PACKAGE.md). Design only; no live fetch, no Gemini/API call and no production integration. E3 requires explicit phrase “E3 실행 승인”.
- Protected files and main branch remain outside this documentation-only change. No tests/CI PASS claimed for this audit batch.


## 2026-11-13 — 실제 보고서 산출물 발행
- 제1권: `docs/CRA_SERVO_DRIVE_COMPLIANCE_REPORT_V1.md` — CRA 적용성, Article 13/14, Annex I/II, 일정, 우선순위, 공식 출처.
- 제2권: `docs/SERVO_DRIVE_CRA_IMPLEMENTATION_PLAN_V1.md` — 제품 경계, Article 14 신고 절차, HW/FW 인터페이스, 업데이트, SBOM/CVD, 시험 및 완료 게이트.
- 기존 `docs/MASTER_REPORT.md`는 기존 본문을 보존하면서 새 보고서 링크를 추가했다. 기존 본문은 검증 완료로 간주하지 않는다.
- `docs/PROTECTED_CODE_CHANGE_PROPOSAL_V1.md`에 운영 코드/프롬프트 개선 제안과 테스트·롤백 계획을 작성했다. `main.py`, 운영 workflow, Gemini prompt는 변경하지 않았다.
- 법령 일정 기준: Commission 공식 페이지상 신고 의무 2026-09-11 적용, CRA 일반 전면 적용 2027-12-11. Article 14 운영 준비는 P0.
- 제품 SKU, intended purpose, EU 공급 형태, 실제 MCU order code, 네트워크/서비스 기능, 업데이트 경로 미확정. 제품별 적합성·분류·MCU 기능은 UNKNOWN/UNVERIFIED.
- 시험 대장에 기록된 시험은 설계 후보이며 실제 제품 시험은 NOT_RUN.
- 다음 작업: 추적성 매트릭스 통합·검사, main 1,347개 아카이브의 정확한 기준 SHA 고정 및 inventory 재생성, PSIRT tabletop 문서, 사용자 입력값 확보.

- 마스터 보고서 인덱스 `docs/MASTER_REPORT_INDEX.md` 및 Article 14 PSIRT SOP `docs/CRA_ARTICLE14_PSIRT_RESPONSE_SOP_V1.md` 생성.
- PSIRT 역할/연락처/실제 제품 정보는 TBD, tabletop exercise는 NOT_RUN.


## 수집 코드 감사 결과 — 2026-11-13
- 현재 fetcher/transport/parser는 mock/fixture 검증 기반이며 실제 공식 원문 fetch는 NOT RUN.
- registry revision/date는 코드 상수이며 실제 문서 표지/개정정보와 자동 대조하지 않는다.
- HTML decode replacement, generic HTML text extraction, PDF optional backend 및 fake PDF tests의 한계가 확인됨.
- fetch result와 extraction result를 claim/report에 연결하는 evidence bundle이 아직 없다.
- 상세: `docs/SOURCE_COLLECTION_CODE_AUDIT_AND_CHANGE_PROPOSAL_V1.md`.
- 권장 다음 단계 C1+C2: strict decode/degradation diagnostics, observed identity/revision, evidence bundle/manifest/hash linkage. Offline tests only; 구현 승인 대기.
- E3 live fetch, production main/prompt/workflow 변경은 별도 승인 전 수행하지 않는다.


## C1+C2 구현 상태 — 2026-11-13
- `source_extraction.py` strict decoding; invalid byte sequences fail closed, BOM/declared charset strict decoding only.
- PDF extraction page_count/empty_page_count/quality_status diagnostics.
- `source_bundle.py` deterministic bundle; source/hash integrity checks; expected/observed document ID/revision; bounded excerpts.
- `schemas/source_evidence_bundle.schema.json` v1.0.0 contract.
- Tests added for invalid encoding, declared charset, PDF quality, hash/source mismatch and identity/revision states.
- CI intermediate failures were used to identify and correct decoder indentation/BOM handling and test fixture locator issue. Do not count those intermediate runs as success.
- Latest CI run pending: 43380860467 on SHA 0ee797dcc3e7d52b3167c8f11bf373a283f7a480; tests step observed success, archive audit still running at time of update.
- Live official fetch NOT RUN; real document identity/extraction fidelity UNVERIFIED; report builder integration NOT IMPLEMENTED.
- Details: `docs/C1_C2_SOURCE_EVIDENCE_IMPLEMENTATION_REPORT.md`.


## 조사 자료 이중 검증 정책
- 필수 기준: `docs/RESEARCH_DOUBLE_CHECK_STANDARD.md`.
- 향후 모든 조사 자료는 원문/개정판/locator/문맥 확인 후 독립 공식 출처로 교차검증한다.
- 교차검증 미완료 자료는 VERIFIED로 승격하지 않는다.
- C1+C2 CI code/test SHA `0ee797dcc3e7d52b3167c8f11bf373a283f7a480`: 135 tests OK, strict archive 990/990 consistent.
- Documentation CI run `43380949421` on SHA `1c298b28f80ea06dc3ee7859d009fc59f6c2b926`: success.


## 2026-11-13 Phase D hardening — implementation update

- Scope: Phase D validator, its tests, Phase D implementation note, this status board, master plan, session log and START_HERE only.
- Added bundle-hash + Evidence ID inventory linkage between quote validation and human-review packet construction; inconsistent or incomplete inventories fail closed.
- Added per-claim evidence status. Any non-`EXACT_MATCH` evidence blocks candidate-support eligibility in the review packet.
- Replaced free-form counter-evidence with structured countercheck target / evidence examined / conclusion fields and minimum-length checks; rejected future UTC timestamps.
- Reviewer identity/independence are explicitly not machine-authenticated. Hashes are not signatures.
- Exact-head tests, strict archive audit and GitHub Actions result: pending. Do not treat the earlier Phase D CI as verification of this new HEAD.


### Phase D hardening — verification closed

- Final exact code/test HEAD `b8a5952427dbfbfc3c6dfeca0a593a360591141e`: GitHub Actions #43384495713 SUCCESS.
- Full suite 140/140 passed; strict archive audit 990/990, missing/orphan/duplicate/malformed 0, consistent=true.
- Two failed intermediate CI attempts were corrected; only the final exact-head run is the passing verification.
- Protected production/prompt/contract/schema/bundle files retained their pre-change blob SHAs. No merge/rebase/sync with `main`.
- Next priority is substantive report production and claim-level evidence validation, not further process-only expansion.


## 2026-11-13 — 현재 운영 기준 재설정 (AI_CONTINUITY_BOARD 우선)

- 단일 인수인계/실행 기준: [AI_CONTINUITY_BOARD.md](AI_CONTINUITY_BOARD.md). 신규 세션은 반드시 읽고 현재 Git 상태와 대조한다.
- 범위 명확화: 현재 CRA 서보 드라이브 프로젝트 전용. SIL 3 벤치마킹은 범위 밖이며, 과거 로그의 관련 표현은 현재 목표가 아니다.
- 결과물 우선: 매 작업에 가능하면 보고서/표/설계/claim audit 산출물을 남긴다. 코드 수정은 금지하지 않으며, 결과물의 신뢰성·재현성 향상에 필요하면 수행한다.
- 2026-11-14 기준 main HEAD `291b1c93905d41c9bba83b4510c3e5ef43f86e95`; archive/history 1,565/1,565; state date/count 2026-11-14 / 2 (daily counter). main read-only.
- main reports #8–#62 수동 감사 완료: 55건, 40 CONFLICT / 15 PARTIALLY_VERIFIED / 0 VERIFIED, direct quote reuse 0/55. 연속·비무작위 표본이며 전체 archive 오류율이 아니다.
- 최신 실질 산출물: Claim Evidence Ledger 345개 신규 원자 주장 및 45개 Canonical ID; 이전 legacy claim 99개는 매핑 대기. 다음 P0는 제1권·제2권·SOP·매트릭스·시험 대장 전수 대조 후 #63–#67 감사.
- Phase D hardening final code/test 140/140 및 archive 990/990 성공; 문서 최신화 HEAD도 CI #43384628893에서 140/140 및 990/990 성공. 최신 결과/한계는 AI_CONTINUITY_BOARD와 SESSION_LOG 참조.
- E3 live fetch 및 보호 파일/production integration/main merge는 별도 승인 전 실행 금지.


## 2026-11-13 — main reports #33–#37 감사 업데이트
- 신규 [#33–#37 감사 보고서](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_33_37_2026-11-13.md): 5 CONFLICT, direct quote reuse 0/5.
- 누적 #8–#37 감사 30건 모두 CONFLICT, direct quote reuse 0/30. 연속 비무작위 배치이므로 전체 archive 오류율로 일반화하지 않는다.
- 다음 대상 #38부터. main 원본은 읽기 전용.


## CI after CRA audit documentation update
- HEAD `5fcd433436cc6261284d1bc8bbf648ae78af9b2e`, Actions #43386808125 SUCCESS; 140 tests passed; strict archive/history 990/990, missing/orphan/duplicate/malformed 0, consistent=true.

## 2026-11-13 — main reports #38–#42 감사

- 상세: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_38_42_2026-11-13.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_38_42_2026-11-13.md).
- 결과: 4 CONFLICT / 1 PARTIALLY_VERIFIED / 0 VERIFIED; 직접 인용 재사용 0/5.
- Historical snapshot (superseded): main report #93 / HEAD `e9bc84bfb5ccc7c18a69298cbd8f88376691b18c`, state93, history1,368. Current main baseline is report #125.
- 누적 #8–#42: 35건, 34 CONFLICT / 1 PARTIALLY_VERIFIED / 0 VERIFIED. 비무작위 연속 표본이므로 전체 오류율 아님.
- 다음 배치 #43–#47. main read-only 유지.



## 최신 커밋/검증 상태 보정 — 2026-11-13
- Current work branch head is dynamic; re-fetch the branch endpoint at session start. Last verified compare status: diverged, diverged; ahead/behind values dynamic.
- Historical main snapshots #93/1,368 and #125/1,400 are superseded by 2026-11-14 snapshot: archive/history 1,565/1,565.
- 최신 감사 #38–#42: 4 CONFLICT / 1 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5.
- exact HEAD CI: run 미발견, commit status pending/0 statuses. 이번 문서 업데이트 CI는 미실행/미확인으로 기록한다. 이전 성공 CI를 현 HEAD 검증으로 간주하지 않는다.

## 2026-11-13 — main reports #43–#47 감사

- 상세: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_43_47_2026-11-13.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_43_47_2026-11-13.md).
- 결과: 3 CONFLICT / 2 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5.
- main 최신: `a3d5b567f216f5e001e643513ee7ce87443a806d`, report #98, archive/history 1,373/1,373.
- 누적 #8–#47: 40건, 36 CONFLICT / 4 PARTIALLY_VERIFIED / 0 VERIFIED. 연속·비무작위 표본.
- 제품 분류 정정: CRA Annex III Class II에 IACS/PLC/servo drive가 열거되지 않는다. Article 7 core functionality 및 Implementing Regulation (EU) 2025/2392 technical description을 적용해야 한다.
- 다음 배치 #48–#52.

## 2026-11-13 — 제품 분류/접근통제 매트릭스 v0.1

- 신규 실무 산출물: [CRA_PRODUCT_CLASSIFICATION_AND_ACCESS_CONTROL_MATRIX.md](CRA_PRODUCT_CLASSIFICATION_AND_ACCESS_CONTROL_MATRIX.md).
- 범위: Article 7/Annex III/Implementing Regulation 2025/2392 분류 절차, Article 32 평가 경로, Annex I Part I 2(d) 접근통제 요구, 위험기반 구현 후보 및 시험 증거.
- 제품별 적용성은 SKU/의도된 목적/제품 경계가 확보되지 않아 UNVERIFIED.



## 2026-11-13 — 문서 구조·보고서 통합 원칙 반영

- 사용자 의도 재확인: 검증·수정한 내용을 최종 CRA 보고서와 매뉴얼에 취합하는 것이 핵심 결과다. 문서가 과도하게 분리되어 탐색이 어려워지는 것을 방지해야 하며, 그렇다고 모든 내용을 한 파일로 합치는 것은 아니다.
- 신규 [CRA 문서 구조·전체 목차·링크 안내](CRA_DOCUMENT_ARCHITECTURE_AND_NAVIGATION.md)를 작성했다. 문서 계층, 정본 우선순위, 세션 읽기 순서, 보고서·SOP·아키텍처·매트릭스·감사자료 링크를 정의했다.
- START_HERE, AI_RULEBOOK, AI_CONTINUITY_BOARD, MASTER_REPORT_INDEX, MASTER_REPORT, MASTER_PLAN에 사용자 의도와 문서 통합 규칙을 연결했다.
- 현재까지 문서 구조를 만든 것은 과거 감사 결과가 모든 최종 보고서에 통합되었다는 뜻이 아니다. 제1권·제2권·마스터 보고서·Claim Evidence Ledger·정정 대장의 상호 대조와 누락 통합은 다음 P0 작업이다.
- 이 문서 업데이트는 문서 운영 체계 반영이며, 법령 검증·제품별 적용성·DUT 시험·CI 성공을 새로 입증하지 않는다.


## 2026-11-13 — 상위 보고서 내용 통합 착수

- 제1권, 제2권, MASTER_REPORT를 직접 재열람해 #43–#47 감사 정정이 상위 문서에서 어떻게 설명되는지 확인했다.
- 제1권에 Annex III Class I category 14와 Class II category 4의 MCU 구분, MCU 자체의 기술 설명/시장 공급과 완제품 드라이브 분류의 구분, Article 32 평가 경로, Annex I Part I 2(d) 접근통제 해석 및 매트릭스·PSIRT SOP 연결을 추가했다.
- 제2권에 제품 분류/접근통제 매트릭스, PSIRT SOP, HW 아키텍처, 통합 추적성 매트릭스의 역할별 링크를 추가했다.
- MASTER_REPORT의 MCU category 14 문구를 완제품 통합만으로 분류가 자동 결정되지 않는다는 점을 명확히 했다.
- 이 통합은 #43–#47 관련 정정 일부에 대한 첫 반영이다. Claim Evidence Ledger/정정 대장과 제1권·제2권의 전체 요구사항을 대조하는 전수 동기화는 미완료.


## 2026-11-13 — main reports #48–#52 감사 및 법령 정정 통합

- main 최신 관찰: HEAD aaded0f4d0b84a1891b5801a6048c4de92511822 (report #107); state count 107; history 1,382 entries. archive tree count는 이번에 별도 확인하지 않았다.
- #48–#52 감사 결과: 3 CONFLICT / 2 PARTIALLY_VERIFIED / 0 VERIFIED; 직접 인용 재사용 0/5.
- 누적 #8–#52: 45건, 39 CONFLICT / 6 PARTIALLY_VERIFIED / 0 VERIFIED. 비무작위 연속 표본이며 전체 archive 오류율이 아니다.
- 상세 감사 및 SHA: [ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_48_52_2026-11-13.md](ARCHIVE_MANUAL_AUDIT_MAIN_ONLY_48_52_2026-11-13.md).
- Claim Evidence Ledger에 5개 원자 주장 correction record를 추가했다.
- 제1권에 Article 14(8)의 제한적 machine-readable user notification과 Article 13(6) component vulnerability reporting 방향을 명확히 한다. 제2권 공급망·PSIRT 실행계획에도 같은 해석을 반영한다.
- 제품별 적용성/분류는 SKU, 제품 경계, intended purpose, MCU 주문 코드 미확정으로 UNVERIFIED. DUT 시험 NOT_RUN.


## 2026-11-13 최신 Git 기준선 — main #107

- main HEAD: aaded0f4d0b84a1891b5801a6048c4de92511822 (Auto-archive report #107).
- main state.json: 2026-11-13 / count 107 (당일 카운터); history.json: 1,382 entries. Archive recursive tree count는 별도 재확인하지 않았다.
- cra-project-foundation history.json: 990 entries; state.json: 2026-11-12 / count 3 (당일 카운터).
- branch compare: diverged; work branch ahead 690 / behind 398; merge base b425b6db591e34abe003522157cf97ecf2240d9f.
- main은 읽기 전용이며 merge/rebase/sync하지 않는다. archive tree 개수는 history count와 동일하다고 추정하지 않는다.
- 기준선 시점 문서 작업 HEAD는 ad7b2732b5a554842772be8cabb23ba29d270ae4였고, 이후 START_HERE 및 MASTER_REPORT 정정 commit f42fa408858f8160fb5a379a052294c36cc0465d와 91372b411ccb037602c59e4a88791119b04a7a73가 추가되었다. 최종 tip의 CI는 별도 확인 전까지 미실행/미확인이다.


## 2026-11-13 — 한국어 정본 정책

- 사용자 명시 지시: 프로젝트 최종 보고서·매뉴얼·SOP·설계·시험 자료의 기본 언어는 한국어다.
- 법령/표준 공식 명칭, 조항 번호, 제조사 문서명, 부품번호, 원문 인용, 코드 및 고정 상태값은 영어 원문을 유지할 수 있다.
- 영어 문서의 최종 산출물 정본은 한국어로 전환하되, 원문 근거·기술적 의미·추적 ID·검증 상태는 보존한다.
- 행동강령 제15절, 문서 지도 제11절을 운영 기준으로 삼는다.


## 2026-11-13 — 반복 감사 정정 통합 상태

- 법령 기준선에 #13–#42 반복 오류 패턴을 공통 정정 규칙으로 추가했다.
- 제1권·제2권·요구사항 추적성 매트릭스에 법령 조항과 설계 후보의 구분을 반영했다.
- Claim Evidence Ledger의 과거 감사 레코드에는 아직 보고서 #8–#12에 대한 명시적 주장 ID 연결이 부족하다. 이를 완료된 것으로 간주하지 않는다.


## 2026-11-13 — 반복 감사 정정 통합 상태

- 법령 기준선에 #13–#42 반복 오류 패턴을 공통 정정 규칙으로 추가했다.
- 제1권·제2권·요구사항 추적성 매트릭스에 법령 조항과 설계 후보의 구분을 반영했다.
- Claim Evidence Ledger의 과거 감사 레코드에는 아직 보고서 #8–#12에 대한 명시적 주장 ID 연결이 부족하다. 이를 완료된 것으로 간주하지 않는다.


## 2026-11-13 — #8–#52 파일 중심 Claim ID 연결

- #8–#62 55개 원본 보고서의 날짜·archive 경로·blob SHA·판정·중심 정정 요약을 Claim Evidence Ledger에 고유 ID로 등록했다.
- #8–#12 원본 감사 문서와 SHA를 재확인했다. 5건 모두 CONFLICT, 직접 인용 재사용 0/5.
- 세부 주장/인용 블록 단위의 완전한 원자 분해는 미완료이며, 파일 중심 레코드 등록과 구분한다.


## 2026-11-13 — #53–#57 감사 상태 및 누적 정정

- main 최신 관찰: HEAD 8ebc3cdc361a1b694e4ad18b5d85cc6dec5d1f35 (#112), state count 112, history 1,387 entries. archive tree count는 별도 조회하지 않았다.
- #53–#57: 1 CONFLICT / 4 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5.
- #38 재검토 결과: Annex I Part I(2)(m)의 안전하고 쉬운 데이터·설정 영구 제거 가능성 요구를 누락했던 기존 감사 판정을 PARTIALLY_VERIFIED로 정정.
- #8–#47: 40건, 36 CONFLICT / 4 PARTIALLY_VERIFIED. #8–#52: 45건, 39 CONFLICT / 6 PARTIALLY_VERIFIED. #8–#57: 50건, 40 CONFLICT / 10 PARTIALLY_VERIFIED / 0 VERIFIED, 직접 인용 재사용 0/50.
- 제품별 적용성은 SKU·제품 경계·저장 구조·실제 MCU 정보 미확정으로 UNVERIFIED. 실제 DUT 시험 NOT_RUN.


## 2026-11-13 최종 Git/감사 기준선 확인

- main HEAD: `8ebc3cdc361a1b694e4ad18b5d85cc6dec5d1f35` (Auto-archive report #112).
- main state.json: date 2026-11-13 / count 112. main history.json: 1,387 entries. Recursive archive tree count는 이번에 별도 확인하지 않았다.
- cra-project-foundation history.json: 990 entries. state.json: 2026-11-12 / count 3 (당일 카운터).
- 브랜치 비교: diverged, 작업 브랜치 ahead 783 / behind 403, merge base `b425b6db591e34abe003522157cf97ecf2240d9f`. main은 읽기 전용이며 merge/rebase/sync 금지.
- 작업 브랜치 최신 확인 HEAD 직전 기준: `45be8357c676a1c15e672d4b381474943211230e`. 이후 continuity board 갱신이 수행되므로 최종 tip은 해당 갱신 commit으로 확인한다.
- 정확한 HEAD의 GitHub Actions run/status: 조회 결과 workflow runs 0, combined statuses 0. CI는 미실행/미확인으로 기록한다.
- 보호 파일 7개 SHA는 기준선과 동일하며 이번 작업에서 변경되지 않았다.


## 2026-11-13 최신 작업 브랜치 검증 — Ledger #8–#57 추적대장 확장 후

- 작업 브랜치 최신 확인 HEAD: `e1b9ee24f1fe185a0fe8e9945a59836ba74246c7` (Claim Evidence Ledger 확장).
- 해당 commit 변경 파일: `docs/CLAIM_EVIDENCE_LEDGER.md`만.
- 해당 exact HEAD의 GitHub Actions workflow runs 0, combined statuses 0. CI 미실행/미확인.
- main HEAD #112와 비교: diverged, 작업 브랜치 ahead 788 / behind 403, merge base `b425b6db591e34abe003522157cf97ecf2240d9f`.
- main read-only, merge/rebase/sync 금지. 보호 파일 7개 SHA 변경 없음.

## 2026-11-13 최신 상태 — main #118 / 감사 #58–#62 완료

- main HEAD: \`75add8711d0254da7dea1766bb42f80fc04d36ee\` (Auto-archive report #118).
- main state.json: 2026-11-13 / count 118 (당일 카운터); history.json 1,393 entries. recursive archive tree count는 별도 확인하지 않았다.
- main reports #58–#62: 5 PARTIALLY_VERIFIED / 0 CONFLICT / 0 VERIFIED; direct quote reuse 0/5.
- 누적 #8–#62: 55건, 40 CONFLICT / 15 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/55. 비무작위 연속 표본이며 전체 archive 오류율이 아니다.
- 원자 Claim ID 21개를 Claim Evidence Ledger에 추가했다. 제품별 적용성은 UNVERIFIED, 실제 DUT 시험은 NOT_RUN.
- 법령 정정: CVD Part II(5), 신고 연락 주소 Part II(6), free updates Part II(8); Article 14 두 신고 트랙과 24h/72h/14일/1개월 기한; logging Part I 2(l), availability/DoS Part I 2(h).
- 관련 독자용 보고서·제2권·PSIRT SOP·법령 기준선·요구사항 매트릭스·마스터 인덱스에 정정 반영.
- main은 read-only. main merge/rebase/sync 금지.
- main과 작업 브랜치 compare: diverged, work ahead 791 / behind 409, merge base \`b425b6db591e34abe003522157cf97ecf2240d9f\`.
- 이번 변경은 문서 전용이다. 코드 테스트 결과 또는 CI PASS로 표현하지 않는다. exact documentation HEAD의 Actions/status는 별도 확인 전까지 미확인.
- 다음 P0: #8–#57 개별 주장·인용 원자 분해와 제1권/제2권/SOP/매트릭스 전수 대조. 이후 main-only #63–#67.

## 2026-11-13 사후 main 기준선 갱신 — report #125

- #58–#62 감사 시점 main 기준선은 report #118 / history 1,393 entries였다.
- Historical 2026-11-13 snapshot: main report #125 / archive-history 1,400/1,400; superseded by 2026-11-14 archive/history 1,565/1,565.
- #119는 아직 감사하지 않았다. 다음 main-only 배치는 #63–#67이며 시작 시 최신 main HEAD/state/history를 다시 확인한다.
- main과 작업 브랜치는 diverged 상태다. ahead/behind 수치는 작업 중 계속 바뀌므로 다음 세션에서 동적으로 재조회한다. merge/rebase/sync 금지.
- 이 기록은 #58–#62 원본 감사 기준선(#118)을 바꾸지 않는다.

## 2026-11-13 — #8–#12 원자 주장 분해 완료

- #8–#12 원본 경로/blob SHA와 기존 Pass A/B/C 감사 결과를 main에서 다시 대조했다.
- Claim Evidence Ledger에 원자 Claim ID 32개를 추가했다.
- 파일 단위 결과는 5 CONFLICT / 0 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5로 유지.
- 개별 VERIFIED는 법령 문장만 확인한 상태이며 제품별 적용성·Class I/II 분류는 UNVERIFIED, DUT 시험 NOT_RUN.
- 다음 원자 분해 배치는 #13–#17. #18–#57까지 순차적으로 Claim ID·공식 원문 locator·정정·반증을 연결한다.

## 2026-11-13 — #13–#17 원자 주장 분해 완료

- #13–#17 원본 5건의 경로/blob SHA를 main에서 재확인했다.
- Claim Evidence Ledger에 원자 Claim ID 29개를 추가했다.
- 파일 단위 판정은 5 CONFLICT / 0 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5로 유지.
- 개별 법령 사실 VERIFIED와 원본 보고서 전체 CONFLICT를 분리했다. 제품별 적용성·분류 UNVERIFIED, DUT 시험 NOT_RUN.
- 다음 원자 분해 배치는 #18–#22.

## 2026-11-13 — #18–#22 원자 주장 분해 완료

- #18–#22 원본 5건의 경로/blob SHA를 main에서 재확인했다.
- Claim Evidence Ledger에 원자 Claim ID 29개를 추가했다.
- 파일 단위 판정은 5 CONFLICT / 0 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5로 유지.
- 개별 법령 사실 VERIFIED와 원본 보고서 전체 CONFLICT를 구분. 제품별 적용성·분류 UNVERIFIED, DUT 시험 NOT_RUN.
- 다음 원자 분해 배치는 #23–#27.

## 2026-11-13 — #23–#27 원자 주장 분해 완료

- #23–#27 원본 5건의 경로/blob SHA를 main에서 재확인했다.
- Claim Evidence Ledger에 원자 Claim ID 30개를 추가했다.
- 파일 단위 판정은 5 CONFLICT / 0 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5로 유지.
- 개별 법령 사실 VERIFIED와 원본 보고서 전체 CONFLICT를 구분. 제품별 적용성·분류 UNVERIFIED, DUT 시험 NOT_RUN.
- 다음 원자 분해 배치는 #28–#32.

## 2026-11-13 — #28–#32 원자 주장 분해 완료

- #28–#32 원본 5건의 경로/blob SHA를 main에서 재확인했다.
- Claim Evidence Ledger에 원자 Claim ID 33개를 추가했다.
- 파일 단위 판정은 5 CONFLICT / 0 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5로 유지.
- 개별 법령 사실 VERIFIED와 원본 보고서 전체 CONFLICT를 구분. 제품별 적용성 UNVERIFIED, DUT 시험 NOT_RUN.
- 다음 원자 분해 배치는 #33–#37.

## 2026-11-13 — #33–#37 원자 주장 분해 및 Article 7/32 법령 재확인

- #33–#37 원본 5건의 경로/blob SHA를 main에서 재확인했다.
- Claim Evidence Ledger에 원자 Claim ID 33개를 추가했다.
- 파일 단위 판정은 5 CONFLICT / 0 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5로 유지.
- Commission Implementing Regulation (EU) 2025/2392를 EUR-Lex에서 직접 확인해 Annex III product-category technical description 및 core-functionality 기준을 추가 반영했다.
- Article 32/Annex VIII conformity assessment, Article 28 DoC, Article 30 CE, Article 31/Annex VII technical documentation으로 정정.
- 서보 드라이브 Class I/II 적용성 UNVERIFIED, DUT 시험 NOT_RUN. 다음 원자 분해 배치는 #38–#42.

## 2026-11-13 — #38–#42 원자 주장 분해 완료

- #38–#42 원본 5건의 경로/blob SHA를 main에서 재확인했다.
- Claim Evidence Ledger에 원자 Claim ID 33개를 추가했다.
- 파일 단위 결과는 #38 정정 반영 후 3 CONFLICT / 2 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5.
- Annex I Part I(2)(m) 영구 삭제 가능성과 Annex II(8)(d) 폐기 지침을 분리해 반영했다. 제품별 데이터 저장 구조 및 적용성 UNVERIFIED, DUT 시험 NOT_RUN.
- 다음 원자 분해 배치는 #43–#47.

## 2026-11-13 — #43–#47 원자 주장 분해 완료

- #43–#47 원본 5건의 경로/blob SHA를 main에서 재확인했다.
- Claim Evidence Ledger에 원자 Claim ID 37개를 추가했다.
- 파일 단위 결과 3 CONFLICT / 2 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5 유지.
- Article 7/Annex III product classification, Article 32 conformity assessment, Article 64 penalty tiers, Annex I Part I 2(d) access control, Article 13(8)/(9) 및 Part II(4)–(8)을 정정.
- 실제 서보 드라이브 분류 UNVERIFIED, DUT 시험 NOT_RUN. 다음 원자 분해 배치는 #48–#52.

## 2026-11-13 — #48–#52 원자 주장 분해 완료

- #48–#52 원본 5건의 경로/blob SHA를 main에서 재확인했다.
- Claim Evidence Ledger에 원자 Claim ID 36개를 추가했다.
- 파일 단위 결과 3 CONFLICT / 2 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5 유지.
- Article 14(8), Annex I Part II(4)–(8), Article 13(5)–(7) 공급망 구성요소 의무를 분리했다.
- 제품별 적용성 UNVERIFIED, DUT 시험 NOT_RUN. 다음 원자 분해 배치는 #53–#57.

## 2026-11-13 — #53–#57 원자 주장 분해 완료

- #53–#57 원본 5건의 경로/blob SHA를 main에서 재확인했다.
- Claim Evidence Ledger에 원자 Claim ID 32개를 추가했다.
- 파일 단위 결과 1 CONFLICT / 4 PARTIALLY_VERIFIED / 0 VERIFIED; direct quote reuse 0/5 유지.
- #8–#62 전체 55개 보고서의 원자 claim decomposition 345개를 완료했다. 55개 파일 레코드와 합쳐 400개 unique ID, 중복 0개. 다음은 제1권/제2권/SOP/매트릭스/시험 증거 대장 전수 대조다.
- 제품별 적용성 UNVERIFIED, DUT 시험 NOT_RUN.

## 2026-11-13 authoritative snapshot — #8–#62 audit and claim normalization

- Historical 2026-11-13 snapshot: main report #125 / archive-history 1,400/1,400; superseded by 2026-11-14 archive/history 1,565/1,565; main remains read-only.
- main-only audit scope #8–#62: 55 consecutive, non-random reports; file-level results **40 CONFLICT / 15 PARTIALLY_VERIFIED / 0 VERIFIED**; direct quote reuse **0/55**. This is not a statistical error rate for the full archive.
- Claim Evidence Ledger: 55 file-level source records + 345 atomic claims = **400 unique IDs**, duplicate IDs 0. All 345 atomic claims have one or more Canonical IDs. Canonical register defines 45 requirements; 42 are referenced by new atomic claims, and 3 are forward-mapped to matrix requirements; 99 legacy claims have candidate mappings pending independent review.
- #8–#57 (50 reports) and #58–#62 (5 reports) have completed atomic decomposition. Individual legal facts marked VERIFIED do not promote a conflicting source file to VERIFIED.
- Product-specific applicability, Class I/II classification, exact MCU order code and DUT test results remain UNVERIFIED/NOT_RUN.
- Current P0: independently review 99 legacy candidate mappings, then sentence-level reconcile Volume 1/2, PSIRT SOP, classification matrix, threat model and test register. After that audit main-only daily reports #1–#5 for 2026-11-14.
- No production code, main.py, production workflow, Gemini V2 prompt/contract or main branch was changed. E3 live source fetch remains unexecuted. This batch is documentation-only.

## 2026-11-13 — Logging / Secure Data Lifecycle

- Annex I Part I(2)(l), Part I(2)(m), and Annex II(8)(d) are cross-mapped to canonical IDs and both traceability matrices.
- Added TST-ERASE-01..04 (secure erase, secure transfer where supported, interruption/failure recovery, user decommissioning instructions). All NOT_RUN.
- TST-LOG-01/02 remain the logging evidence; both NOT_RUN. TST-NVM-01..03 are not erase substitutes.
- Threat model uses AST-11 / TH-19; implementation plan and hardware architecture include storage inventory, bounded logging, and secure data lifecycle design candidates.

## 2026-11-13 current Git baseline — main #125 / work branch divergence

- main HEAD: report #125, SHA \`92e8ca7aa4a86b38627a1d8e9535e5b0463a8392\`; state.json count 125 (daily counter), history.json 1,400 entries; current main tree \`7679729e1b128eacf26034346dafb29aa8da610b\`.
- Work branch \`cra-project-foundation\` HEAD: \`ced168745cd19400ba29131a495c3bf5c3f924eb\`.
- Git compare main..work branch: **diverged**, diverged; ahead/behind values dynamic, merge base \`b425b6db591e34abe003522157cf97ecf2240d9f\`. Do not merge, rebase, sync or write to main. This divergence includes historical branch differences and is not created by this documentation-only continuation.
- Main archive source revalidation: all 55 audited file paths and blob SHAs for reports #8–#62 match the current main tree (55/55, missing 0, mismatches 0).
- Latest push CI on current work-branch HEAD: run 43408438728 SUCCESS; 140 tests passed; strict archive audit 990/990, unique paths 990, missing/orphan/duplicate/malformed 0, consistent=true. The branch workflow's state.count=3 is a daily counter, not an archive total. No PR-triggered workflow run and no PR was created.
- Current branch commits in this continuation are documentation-only; no additional production code changes were made here. Existing branch-vs-main code differences remain unmerged and must be reviewed separately.

## 2026-11-14 — current repository and traceability baseline

- main HEAD at baseline: \`291b1c93905d41c9bba83b4510c3e5ef43f86e95\`; archive/history 1,565/1,565; missing/orphan/duplicate 0. main state date 2026-11-14, count 2 (daily counter).
- cra-project-foundation baseline HEAD: \`89ce7f1160ad91ab2801bd5bbbecb96ca004ca9f\`; archive/history 990/990. Branch graph diverged from main, ahead 1,000 / behind 581 at that snapshot. Re-fetch live refs before each session; no merge/rebase/sync.
- Latest branch push CI at baseline: run 43531794670 SUCCESS; strict audit 990/990, missing/orphan/duplicate/malformed 0. CI checks archive integrity, not CRA product compliance.
- Traceability reconciliation: both matrices cover all 45 Canonical Requirements; 49/49 test IDs are mapped; all 49 tests NOT_RUN.
- Ledger before 2026-11-14 report #4: 55 file +345 atomic (#8–#62) +99 legacy =499 unique IDs. After report #4: 56 file +351 new atomic +99 legacy =506 unique IDs; duplicate definitions 0. 99 legacy crosswalks are CANDIDATE pending independent review. #48–#52 summary rows use SUMMARY labels, not Claim IDs.
- Next P0: independently review the 99 legacy candidate crosswalks and finish sentence-level reconciliation across Volume 1/2, PSIRT SOP, classification matrix, threat model and test register. Next archive audit begins at 2026-11-14 daily reports #1–#5 after the P0 mapping pass.
- Product-specific applicability, Important Product classification and exact MCU order code remain UNVERIFIED; all DUT tests NOT_RUN. main.py, production workflow, Gemini prompt, schema and evidence bundle unchanged.


## 2026-11-14 — main CRA archive queue refresh (#1–#3)

- main HEAD: a761c5a8ad9029b1f1bce85265130e755aa39352 (Auto-archive report #3). Previous main #2 HEAD 291b1c93905d41c9bba83b4510c3e5ef43f86e95 대비 1 commit ahead; diff는 report #3 archive 신규 추가, history.json 1 entry 추가, state.json count 2→3.
- main history.json: 1,566 entries; state.json date=2026-11-14, count=3 (일일 카운터). report #1–#3 원문 파일은 main에서 개별 fetch 완료. archive tree 전체 recursive count는 별도 재검증하지 않음.
- CRA_ARCHIVE_AUDIT_QUEUE에 2026-11-14 report #1–#3 등록 완료. #1/#2는 이전 main #2 snapshot에 있었으나 queue 누락을 보정했고, #3은 그 이후 새로 추가됨. #1 P0, #2/#3 P1.
- 파일 단위 판정은 세 건 모두 UNVERIFIED / NEW / NOT_YET_AUDITED. 사전 원문 대조에서 #1 SBOM 적용범위·Annex VII 인용, #2 secure-by-default Raw Text Quote 및 포트/비밀번호 보편 의무 주장, #3 Secure Boot 의무화·Annex I 인용 구조에 충돌 후보를 기록. 전체 Pass A/B/C 감사와 원자 주장 분해는 미완료.
- EUR-Lex Regulation (EU) 2024/2847 OJ L 20.11.2024의 Annex I Part I/II, Annex II, Article 31, Annex VII, Annex VIII 관련 문맥을 확인. 제조사 자료는 실제 ST MCU 주문 코드 미확정으로 검증 보류; IEC 62443-4-2 SR mapping도 UNVERIFIED.
- main read-only. 이번 실행에서 main.py, Gemini prompt, 운영 자동화 코드, .github/workflows/run.yml 또는 main 브랜치 파일을 수정하지 않음. merge/rebase/sync 없음. 테스트 미실행.

## 2026-11-14 — main report #4 queue update

- main HEAD: 03b3ecaaa506c00146f5cb9d5855e6a66c3ef1c7 (report #4). #3 → #4는 1 commit이며 report #4 archive, history.json, state.json이 변경됐다.
- main history.json: 1,567 entries; state.json count=4 (일일 카운터). #4 원문 파일 fetch 완료; 전체 archive tree count는 재열거하지 않음.
- CRA_ARCHIVE_AUDIT_QUEUE에 2026-11-14 report #1–#4 등록. #1/#2는 queue 누락 보정, #3/#4는 main #2 기준선 이후 추가된 보고서. #4는 #2와 secure-by-default/초기 인증 주제가 중복된다.
- #4 사전 원문 확인: Annex I Part I(2)(b),(d),(j)는 secure-by-default/access control/attack-surface 요구를 뒷받침하지만, 고정 기본 비밀번호 금지·최초 사용 강제 변경·모든 미사용 포트 차단을 보편적 구현으로 직접 지정하지 않는다. Raw Text Quote는 번호와 문구가 원문과 불일치하는 후보.
- #1–#4 파일 단위 판정은 모두 UNVERIFIED / NEW / NOT_YET_AUDITED. #1 P0, #2–#4 P1. 전체 Pass A/B/C 및 제품별 적용성 검증은 미완료.
- main read-only; main.py, Gemini prompt, 운영 자동화 코드, .github/workflows/run.yml 및 main 브랜치 변경 없음. merge/rebase/sync 없음. 테스트 미실행.

## 2026-11-14 live recheck — 00:19 UTC

- main HEAD: \`03b3ecaaa506c00146f5cb9d5855e6a66c3ef1c7\`; archive/history 1,567/1,567; state.json date/count 2026-11-14 / 4 (daily counter).
- work branch HEAD at check: \`f0fbb4954b0853987ce9f918733e5f6858150483\`; archive/history 990/990.
- compare main...cra-project-foundation: diverged, ahead 1,049 / behind 583. This is a snapshot; re-fetch live refs before every session. No merge/rebase/sync.
- latest push CI run \`43533348296\` on the checked branch HEAD: SUCCESS; strict archive audit 990/990, missing/orphan/duplicate/malformed 0. Archive integrity only, not product compliance.
- main daily report #4 is now registered in \`CRA_ARCHIVE_AUDIT_QUEUE.md\`; reports #1–#4 are queued for manual Pass A/B/C review. #4 overlaps #2 on secure-by-default and initial authentication; audit the overlap instead of treating it as a new requirement.


## 2026-11-14 report #4 manual audit

- main-only report #4 audited against EUR-Lex Regulation (EU) 2024/2847: file verdict CONFLICT, Raw Text Quote 0/1, 6 atomic claims (4 PARTIALLY_VERIFIED, 2 CONFLICT).
- Report #4 overlaps #2; no new Canonical Requirement. Ledger after #4: 56 file records +351 new atomic claims +99 legacy claims = 506 unique IDs, duplicate definitions 0.
- Next: independent review of 99 legacy candidate crosswalks and audit reports #1–#3/#5. Report #4 queue status AUDITED.


## 2026-11-14 report #5 manual audit

- Main-only report #5 audited against EUR-Lex: file verdict CONFLICT, Raw Text Quote 0/2, 6 atomic claims (3 PARTIALLY_VERIFIED, 3 CONFLICT). #5 duplicates #2/#4 and adds no new Canonical Requirement.
- Corrected Article 10/13 and Annex I Part I(2)(a)/(b)/(j) locators. Queue #5 AUDITED; #1–#3 remain pending.
- Ledger after #4/#5: 57 file +357 new atomic +99 legacy =513 unique CRA-ARCH IDs, duplicate definitions 0. 99 legacy crosswalks CANDIDATE pending independent review.

## 2026-11-14 live main recheck — 00:25 UTC

- main HEAD: \`4a38d85a1cd6c50dfec0ab2c2f0c9b5931d5ea8d\`; archive/history 1,569/1,569; state date/count 2026-11-14 / 6 (daily counter).
- Reports #1–#6 are now present in the 2026-11-14 daily archive. Manual audit status: #4 and #5 AUDITED; #1–#3 and #6 pending. #2/#4/#5 overlap on secure-by-default/initial authentication; #6 is Secure Boot/HWRoT.
- main remains read-only. Re-fetch main HEAD/history/state and original blob SHAs before each audit batch.
- Work branch HEAD and CI are dynamic; re-fetch after the latest queue update. No merge/rebase/sync.

## 2026-11-15 main archive recheck
- main HEAD: `fa76fc44a190d2452cd8c5774711ab0efd74aa2f` (Auto-archive report #12).
- 이전 감사 대기열 기준선은 2026-11-14 report #4 `03b3ecaaa506c00146f5cb9d5855e6a66c3ef1c7`.
- 기준선 이후 296개 자동 아카이브 commit 및 296개 신규 archive 파일을 확인했고 history.json/state.json 변경을 대조했다. history.json 1,863 entries; state.json 2026-11-15/count 12 (일일 카운터).
- 기존 대기열의 2026-11-14 #5/#6은 exact path 기준으로 제외하고 294개를 추가 등록: 2026-11-14 #7–#288 (282건), 2026-11-15 #1–#12 (12건).
- 1차 triage: P0 156 / P1 134 / P2 0 / P3 4. 전 항목 NEW / NOT_YET_AUDITED, 파일 UNVERIFIED, quote/claim NOT_YET_AUDITED, 제품 적용성 UNVERIFIED.
- 작업 브랜치 HEAD at start of documentation update: `3d040fe4efeb8b3befa82e8c4df1e0ab359d839b`; main 대비 상태 diverged, ahead 1096, behind 879.
- main은 읽기 전용. main.py, Gemini prompt, 운영 자동화, .github/workflows/run.yml 수정 없음. merge/rebase/sync 없음. 테스트/CI 미실행.

## 2026-11-15 state.json last_health_check caveat
- Latest main state.json was re-opened after the queue/document commits: `date=2026-11-15`, `count=12`, `last_health_check=2026-11-14T21:15:39.725042`.
- The `last_health_check` value is older than the current archive additions; this run did not update it and does not treat it as evidence of a current successful health check.


## 2026-11-16 — main archive #8/#9 감사 대기열 정합화

- main 최신 확인 HEAD: `5f5d83f584639eb712d23d48444f8eee8618b24d` (Report #9, 2026-11-16T00:40:55Z).
- 이전 대기열 기준점: Report #7 `34684a441277d6ca68a307562717f0eb2fc6614f`. #7→#9 비교는 ahead 2 / behind 0, 변경 파일 4개(archive 2 + history.json + state.json).
- Report #8은 기존 복구 기록 `CRA_ARCHIVE_AUDIT_QUEUE_RECOVERY_2026-11-16.md`에 있었으나 canonical queue에 재통합되지 않은 상태였다. #8을 canonical queue로 옮기고 #9를 추가해 중복 없이 정합화했다. Queue commit: `495d29d62d41d0c7b8165016e4f6f6fc03deb1a8`.
- main `history.json`: 2,148 entries. `state.json`: 2026-11-16 / count 9 (일일 카운터). `last_health_check=2026-11-15T21:20:38.480365`는 최신 archive 이후의 정상 헬스체크 증거가 아니다.
- 신규 queue 항목: #8 P1 (Secure by Default/초기 인증), #9 P0 (취약점 처리/무상 보안 업데이트). 두 항목 모두 NEW / NOT_YET_AUDITED, 파일 UNVERIFIED, Raw Text Quote/개별 주장 NOT_YET_AUDITED, 제품 적용성 UNVERIFIED.
- EUR-Lex Regulation (EU) 2024/2847 OJ 20.11.2024를 직접 열어 Article 13(1)–(9), Annex I Part I(1)–(2), Part II(2),(7),(8)의 문맥을 확인했다. #9의 Article 11 제조사 의무 인용은 조항 제목과 충돌하고, 인용문은 Article 13(8) 지원기간과 Annex I Part II(8) 무상 업데이트를 합성한 후보이며, 5년 미만 예상 사용기간 예외를 누락한다. #8의 secure-by-default 주제는 관련성이 있으나 최초 비밀번호 변경/MFA/모든 포트 차단은 보편적 명시 구현수단으로 단정하지 않는다.
- 제품 SKU, intended purpose/core functionality, 실제 네트워크·업데이트 경로 및 ST MCU 주문 코드가 없어 제품별 CRA 적용성·Class I/II·제조사별 기능은 UNVERIFIED.
- 이번 실행에서 main.py, Gemini prompt, 운영 자동화 코드, `.github/workflows/run.yml`, main 브랜치는 수정하지 않았다. main/work merge/rebase/sync 없음. 테스트/CI 미실행이며 PASS로 기록하지 않는다.
- 상세 원문·주장 쟁점 및 commit/path/blob SHA는 [CRA_ARCHIVE_AUDIT_QUEUE.md](CRA_ARCHIVE_AUDIT_QUEUE.md)에 기록했다.


## 2026-11-16 — main report #10 추가 등록

- main 최신 확인 HEAD: `8c8faa1dd68273b2c7bdc47ff3589fa14b6994e7` (Report #10, commit UTC 2026-11-16T00:45:50Z).
- 이전 main 기준점 #9 `5f5d83f584639eb712d23d48444f8eee8618b24d` 이후 1 commit, 변경 파일은 archive #10 + history.json + state.json.
- history.json 2,149 entries; state.json date=2026-11-16/count=10 (일일 카운터). last_health_check=2026-11-15T21:20:38.480365는 최신 archive 이후 헬스체크 증거가 아니다.
- #10 P0로 canonical queue에 등록했다. 주제는 무상·신속 보안 업데이트, CVD, 핫 패칭, Article 14 신고. 상태 NEW / NOT_YET_AUDITED; 파일 UNVERIFIED; quote/atomic claim NOT_YET_AUDITED; 제품 적용성 UNVERIFIED.
- EUR-Lex 원문에서 Annex I Part II(1),(2),(5)–(8), Annex VII point 2(b), Article 13, 14, 16을 확인했다. CVD 정책 및 기술문서 포함은 근거가 있으나, 보고서의 Part II(1)(a)·Article 11(7) 직접 인용은 조항 위치/문구 오류 후보. Article 14는 AEV 및 severe incident 신고로 한정되며 모든 취약점 신고가 아니다. Hot-patching은 보편적 명시 의무가 아니다.
- ENISA SRP FAQ(2026-10-15 update)를 열어 신고 대상·기한·경로를 확인했다. SRP 메인 페이지는 2026-11-04 v1.3 업그레이드 및 문서 갱신 중이라고 안내하므로 FAQ의 최신성 한계를 함께 기록했다.
- European Commission C(2026) 5252 안내 페이지(2026-07-27, non-binding)는 열었으나 Annex 다운로드는 Unicode decoding 오류로 열람하지 못했다. 섹션 단위 검증은 하지 않았다.
- 상세 근거/링크/미확인 쟁점은 [CRA_ARCHIVE_AUDIT_QUEUE.md](CRA_ARCHIVE_AUDIT_QUEUE.md). 전체 Pass A/B/C는 미완료.

 
## 2026-11-17 자동 CRA 아카이브 점검 스냅샷
- main HEAD: `0dde26ebac80a789c7a9d9e26560abad54606d32` (Report #5). 기준선 #10: `8c8faa1dd68273b2c7bdc47ff3589fa14b6994e7`.
- 신규 보고서 249건: 2026-11-16 #11–#254 (244), 2026-11-17 #1–#5 (5). 249개 원문 전부 fetch 성공 및 주제 요약 추출. 기존 대기열 경로 중복 0건.
- history.json 2,149→2,398(+249); state.json 2026-11-17 count=5. last_health_check=2026-11-16T21:25:35.167421은 새 보고서 생성보다 앞서므로 최신 health check 증거 아님.
- 정본 대기열 갱신: [docs/CRA_ARCHIVE_AUDIT_QUEUE.md](CRA_ARCHIVE_AUDIT_QUEUE.md). 249개 모두 NEW/NOT_YET_AUDITED, file UNVERIFIED. 우선순위 P0 193 / P1 54 / P2 2 / P3 0 (주제 기반 triage).
- 표본 원문 대조에서 Article 11/13 혼동, Annex I Part I/II 위치 오류, 합성 인용, Article 13(8) 예외 왜곡, Article 14 범위 혼동, Annex I(2)(j) 오인용 및 서보 드라이브 Class II 단정 후보를 확인. 전체 Pass A/B/C 미완료.
- 공식 자료: EUR-Lex Regulation (EU) 2024/2847; Commission C(2026) 5252 (2026-07-27, non-binding); ENISA SRP FAQ updated 2026-10-15, SRP v1.3 upgrade 2026-11-04 후 문서 갱신 중; ST AN5156 Rev14 (2026-06), AN4992 Rev19 (2026-07).
- main.py 및 run.yml의 main branch blob이 #10 기준선 이후 변경됨: main.py `86a7731...`→`f28dbc5...`; run.yml `65a8cad...`→`743c230...`. 이번 실행은 main 파일을 읽기만 했고 변경하지 않았다. 작업 브랜치 main.py는 `9979527...`, run.yml은 `65a8cad...`.
- 작업 브랜치의 문서만 갱신한다. main.py, Gemini prompt, run.yml, 운영 코드 변경 금지. merge/rebase/sync 금지. 테스트/CI 미실행.


---

## 2026-11-30 공식 자료 점검

**상태:** 공식 자료 점검 완료 / 제품별 적용성은 UNVERIFIED / 시험 미실시.

- 상세 결과: [CRA Official Source Watch 2026-11-30](CRA_OFFICIAL_SOURCE_WATCH_2026-11-30.md)
- 법령: CRA 2024/2847의 영어 정오표 R(02), R(04) 및 최신 언어판 정오표 R(08)을 반영했다. EHDS 개정과 관련 위임·시행규정의 적용 범위를 구분했다.
- Commission/ENISA: OJ C/2026/6013 게재를 확인했다. ENISA SRP FAQ의 72시간 카운터 제한과 Q34/Q35 운영 변경을 PSIRT 작업에 반영해야 한다.
- 표준: ETSI EN 304 623/625는 2026-11-29 기준 Public Enquiry 이후 검토 단계다. OJ 인용/적합성 추정은 확인되지 않았다.
- ST: AN5156 Rev15, AN4992 Rev20, AN6007 Rev10 PDF 내부 개정 이력을 확인했다. 카탈로그와 PDF의 버전 불일치는 증거등록부에 기록했다.
- TI: SLAAE29 Rev B, G/L TRM Rev F, MSPM0L222x/L122x Errata Rev D를 확인했다.
- 미확인: 제품 SKU, ST MCU 주문 코드, TI MSPM0 주문 코드, silicon revision, 실제 하드웨어/펌웨어 구성.
- 시험: TST-MCU-ERR-01, TST-SFI-01, TST-SFI-02, TST-OPS-05는 NOT_RUN. 기존 시험도 이번 실행에서 수행하지 않았다.
- 저장소 반영: cra-project-foundation에 문서 전용 변경을 반영했다. research_archive, 코드, production workflow, main은 수정하지 않았다.


- ID audit (2026-11-30): new SRC/CLM/TST/TR IDs are unique. One legacy ST-002 collision remains documented in CLAIM_EVIDENCE_LEDGER; not renumbered to preserve historical references.

## 2026-11-30 second-pass official-source verification

- Commission FAQ v1.4 §4.5.2를 직접 확인해 기존 support-period 요약을 정정했다. Article 13(8)의 최소 5년은 기본 하한이며, 예상 사용기간이 5년 미만인 경우에만 해당 예상 사용기간으로 단축된다. 산업 제어 시스템은 5년보다 훨씬 오래 사용될 수 있다.
- FAQ §4.3.3에 따라 산업 환경에서 자동 설치가 합리적으로 기대되지 않거나 운용을 방해할 수 있는 경우 자동 업데이트 설치가 적용되지 않을 수 있다. 다만 취약점 안내, 보안 업데이트의 지체 없는 제공 및 안전한 배포는 유지된다.
- FAQ §4.4.2의 구성요소 due-diligence 예시(CE/DoC, update history, EUVD, SBOM, support period, fuzz/penetration/firmware/side-channel/red-team/network-traffic/sensor-spoofing)를 서보 드라이브 구성요소 검토에 연결했다.
- ST ES0565 PDF Rev 9 (2026-11-02)를 직접 확인했다. Rev 9는 device variant 4를 Table 2/3에 추가한다. HTML 페이지는 Rev 8로 뒤처진다. 실제 MCU 적용성은 UNVERIFIED.
- TI 비교 범위에 G-Series Errata SLAZ758E Rev E, L-Series Errata SLAZ755D Rev D, G/L datasheets 및 TRM Rev F를 보강했다. AES/DMA, KEYSTORE, Flash protection, cache/HardFault 관련 errata를 보안 부팅·업데이트·키 저장 회귀 후보에 연결했다. TI는 참고자료일 뿐 프로젝트 MCU로 간주하지 않는다.
- Commission guidance 식별자를 정정했다: C(2026) 6013, EUR-Lex record C/2026/7851, OJ C/2026/6013 (2026-11-17), CELEX 52026XC06013. July-to-November 본문 diff는 UNVERIFIED.
- 새 출처 SRC-CRA-20261130-018~021, 새 클레임 CLM-CRA-20261130-021~027, 새 시험 TST-MCU-ERR-02/TST-COMP-01, 새 trace TR-25를 등록했다. 시험은 전부 NOT_RUN.
- 제품 SKU, ST MCU 주문 코드, silicon revision, SFSP version, 제품 서비스 수명, BOM이 없으므로 제품별 기능·위험·분류·errata 적용성은 UNVERIFIED.
- 문서 전용 변경만 작업 브랜치에 반영한다. research_archive, main.py, Gemini 프롬프트, 실행 흐름, production workflow, main은 변경하지 않으며 병합/CI/시험을 수행하지 않는다.


## 2026-12-07 official source watch
- 상세 결과: [CRA_OFFICIAL_SOURCE_WATCH_2026-12-07.md](CRA_OFFICIAL_SOURCE_WATCH_2026-12-07.md).
- EUR-Lex CRA 법령/기존 2025/327, 2025/2392, 2026/881을 재확인. 이번 공개 검색에서 신규 개정·정오표·후속 위임/시행규정 확정 증거는 확인하지 못함; exhaustive legislative-procedure audit는 아님.
- ENISA FAQ 표기 2026-10-15, AR Manual v1.3 November 2026/페이지 갱신 2026-11-04. Article 15 voluntary reporting은 초기 SRP release 미지원.
- ST: AN5156 Rev15 (2026-10-05) 확인. STM32G5 catalog lists RM0514 v1.0, ES0656/ES0657 v1.0 (2026-10-28); detailed errata PDF content not verified.
- TI: G3519 datasheet Rev C, TRM Rev F, errata Rev E; L2228 datasheet Rev A, TRM Rev F, errata Rev D. G errata date mismatch (past register vs product page) remains UNVERIFIED.
- No new product claim promoted to VERIFIED. Product SKU/ST order code/BOM absent; applicability UNVERIFIED. TST-MCU-ERR-02, TST-SFI-01/02, TST-OPS-05 remain NOT_RUN.
- Document-only update. research_archive, main.py, Gemini prompts, execution flow, production workflow and main untouched; no merge/CI/hardware test.


## 2026-12-14 official source watch
- 상세 근거: [CRA_OFFICIAL_SOURCE_WATCH_2026-12-14.md](CRA_OFFICIAL_SOURCE_WATCH_2026-12-14.md).
- Commission은 CRA conformity-assessment FAQ를 2026-12-11 게시. 다운로드 PDF 접근 실패로 문서 내부 내용/개정번호/질문별 해석 UNVERIFIED.
- TI MSPM0G3519 제품 페이지에서 SLAU846 G-Series TRM Rev G(2026-12-09) 확인. 이전 프로젝트 기록 Rev F(2026-11-05) 대비 카탈로그 revision 상승. PDF 본문 diff UNVERIFIED.
- ST 공식 STM32 mainstream 목록에서 ES0677 STM32C5 계열 Errata Rev 2.0(2026-12-09) 확인. PDF 내부 errata와 프로젝트 MCU 적용성 UNVERIFIED.
- STM32G5 RM0514/ES0656/ES0657 v1.0(2026-10-28), ENISA FAQ 2026-10-15, AR Manual v1.3(Nov 2026; 페이지 2026-11-04 갱신) 유지.
- 신규 SRC-CRA-20261214-001~004, CLM-CRA-20261214-001~004. TST-CA-01 계획 상태 NOT_RUN; 기존 시험도 NOT_RUN.
- EUR-Lex에서 신규 CRA 개정/정오표를 제한된 검색 범위에서 확정하지 못함. 전수 입법절차 감사가 아님.
- 제품 SKU/ST MCU 주문 코드/BOM 부재로 제품별 적용성·위험·기능·errata 적용성 UNVERIFIED. 문서 전용 작업이며 보호 범위 변경/병합/CI/시험 없음.


## 2026-12-21 source watch
- TI SLAU846G is opened and its title-page revision string confirms December 2026; exact Rev F→G delta remains UNVERIFIED.
- ST ES0596 v11.0 (2026-12-15) and SA0094 v1.0 (2026-12-07) are official catalogue metadata only; PDF detail UNVERIFIED.
- Commission conformity-assessment FAQ published 2026-12-11; official PDF could not be opened. Articles 32–51 interpretation UNVERIFIED.
- EUR-Lex R(07) German corrigendum (2026-08-06) surfaced; it does not concern English. ENISA access blocked; no-change status UNVERIFIED.
- New source/claim IDs SRC-CRA-20261221-001~004 / CLM-CRA-20261221-001~004. TST-CA-01 NOT_RUN; product applicability UNVERIFIED.