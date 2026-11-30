# CRA·서보 드라이브 보안 설계 공식 자료 주간 점검
## 2026-11-30

- 점검일: 2026-11-30 (KST)
- 저장소/브랜치: [useformotor3/ai-discord-bot](https://github.com/useformotor3/ai-discord-bot/tree/cra-project-foundation) / cra-project-foundation
- 점검 시작 HEAD: da0e68b0edb0836f5604dd7a23bd11b20594ef10
- 범위: EUR-Lex CRA 법령·정오표·관련 위임/시행규정, European Commission 최종 가이드·FAQ·공지, ENISA CRA SRP, CRA 표준화 진행, ST STM32 보안 문서, TI MSPM0 보안 문서
- 방법: 발행기관 원문/공식 제품 문서의 문서번호·개정판·발행일·변경 위치를 우선 확인했다. PDF 내부 revision history와 제품 문서 카탈로그 메타데이터가 다르면 둘 다 기록하고, 불일치를 임의로 해소하지 않았다.
- 증거 상태: VERIFIED = 공식 원문에서 확인, PARTIAL = 공식 목록/메타데이터는 확인했으나 본문 비교 불완전, UNVERIFIED = 제품 SKU/주문 코드 또는 원문 불일치 때문에 적용성을 확정할 수 없음.
- 안전 범위: 이 문서는 CRA 전용이다. research_archive 원본은 수정하지 않았다. main.py, Gemini 프롬프트, 실행 흐름, production workflow, main 브랜치 및 병합은 변경하지 않았다. 시험은 실행하지 않았으며 어떤 시험도 PASS로 표시하지 않았다.

## 1. 핵심 요약

1. **CRA 법령 본문:** EUR-Lex의 사용 가능한 통합본은 2024-11-20판이다. CRA 본문에 영향을 주는 영어 정오표는 R(02), R(04)가 확인되며, 이후 R(05)~R(08)은 각각 슬로바키아어·프랑스어·독일어·슬로베니아어 언어판 정정이다. 최신 정오표는 2026-10-09 R(08), 슬로베니아어판이다. R(02)는 Article 64(10)의 단락 참조를, R(04)는 Article 67의 조문 참조를 정정한다.
2. **추가 법령:** Regulation (EU) 2025/327(EHDS) Article 104가 CRA Articles 13(4), 31(3), 32(5a)를 개정하지만 2027-03-26부터 적용되며, Article 12 고위험 AI 제품 및 EHR 시스템 관련 범위다. 일반 서보 드라이브에 대한 직접 적용은 확인되지 않았다.
3. **제품 분류:** Implementing Regulation (EU) 2025/2392는 보안 기능이 있는 마이크로컨트롤러 등 Annex III 제품 범주의 기술 설명을 제공한다. MCU가 서보 드라이브에 내장되었다는 사실만으로 서보 드라이브 전체가 MCU 제품 범주가 되는 것은 아니다. 제품의 핵심 기능과 별도 시장 출시 여부를 확인해야 한다.
4. **Commission:** Commission 페이지의 문서 식별자는 C(2026) 6013(2026-07-27 발행, 2026-11-18 갱신), EUR-Lex 레코드 번호는 C/2026/7851, OJ 인용은 C/2026/6013(2026-11-17), CELEX는 52026XC06013이다. 2026-07-27 배포본과 2026-11-17 OJ 게재본의 본문 차이는 UNVERIFIED로 남겼다.
5. **ENISA SRP:** AR User Manual v1.3 페이지가 2026-11-04 갱신되었다. SRP FAQ 페이지의 표시 갱신일은 2026-10-15이나 Q34/Q35가 [NEW], Q24가 [UPDATED]로 표시된다. FAQ Q26은 72시간 카운터가 법정 인지시점이 아니라 24시간 Early Warning 제출 후 48시간으로 계산되어 조기 overdue 표시가 가능하고, AEV Final Report 카운터는 아직 없다고 명시한다. 제조사는 플랫폼 카운터보다 CRA의 실제 법정 기산점을 따라야 한다.
6. **표준화:** ETSI Work Programme 2026-11-29판에서 EN 304 623(boot managers)과 EN 304 625(physical/virtual network interfaces)는 Public Enquiry 이후 검토 단계다. 2026-10-30 목표일은 지났지만 이 두 항목은 아직 최종 승인 일정이 남아 있다. OJ 인용/추정적 적합성(presumption of conformity)은 확인되지 않아 사용 근거로 삼지 않는다.
7. **ST:** AN5156 Rev15(2026-10-05), AN4992 Rev20(2026-11-02), AN6007 Rev10(2026-11-18)이 PDF 내부 개정 이력에서 확인되었다. 세 문서의 HTML 카탈로그 표기는 각각 Rev14, Rev19, Rev9로 뒤처져 있어 PDF 내부 revision history를 우선 기록했다.
8. **TI:** SLAAE29B Rev B(2026-08-27), G-Series TRM SLAU846 Rev F(2026-11-05), L-Series TRM SLAU847 Rev F(2026-03-20), G-Series Errata SLAZ758E Rev E(2026-07-28), L-Series Errata SLAZ755D Rev D(2026-07-30), Gx51x datasheet SLASFA2C Rev C(2026-09-01), L222x/L122x datasheet SLASF94A Rev A(2024-10-01)를 확인했다. G-Series Rev E는 AES_ERR_02/DMA_ERR_02/FLASH_ERR_09 등을 갱신하고, L-Series Rev D는 CPU_ERR_04/FLASH_ERR_09/RST_ERR_02 등을 갱신한다. 정확한 주문 코드가 없어 적용성은 UNVERIFIED다.
9. **시험:** TST-MCU-ERR-01, TST-MCU-ERR-02, TST-SFI-01/02, TST-COMP-01, TST-OPS-05를 등록했으며 모두 NOT_RUN이다.

## 2. EUR-Lex 법령 및 정오표

### 2.1 기본 법령과 통합본

- Regulation (EU) 2024/2847, OJ L 2024/2847, 2024-11-20.
- EUR-Lex 통합본: 2024-11-20. 이번 점검에서 이보다 뒤의 통합본은 확인하지 못했다.
- 공식 원문: [ELI consolidated text, 20 November 2024](https://eur-lex.europa.eu/eli/reg/2024/2847/2024-11-20/eng)
- CRA Article 14 보고 의무는 2026-09-11부터 적용 중이다. 2027-12-11 일반 적용일만 기다리면 안 된다.

### 2.2 확인된 정오표

| 정오표 | 발행일 / 언어 | 확인된 정정 | 서보 드라이브 영향 |
|---|---|---|---|
| R(01) | 2024-12-05 / EN | Regulation 제목의 편집상 정정 | 제품 HW/FW 영향 없음 |
| R(02) | 2025-07-02 / 모든 언어 | Article 64(10)의 “paragraphs 3 to 9” 참조를 “paragraphs 2 to 9”로 정정 | 제재/법률 참조 정합성. 설계 시험 영향 없음 |
| R(03) | 2025-10-03 / FR, HU | 프랑스어·헝가리어판 정정 | 영어 본문 영향 없음 |
| R(04) | 2025-10-17 / 모든 언어 | Article 67의 잘못된 조문 참조를 Article 72로 정정 | 법률 교차참조. HW/FW 영향 없음 |
| R(05) | 2026-02-23 / SK | 슬로바키아어판 정정 | 영어 본문 영향 없음 |
| R(06) | 2026-03-25 / FR | Annex III point 6의 프랑스어 표현을 network management systems 의미로 정정 | 영어 본문 영향 없음. 번역본 기반 분류 문서의 용어 정합성 확인 |
| R(07) | 2026-08-06 / DE | 독일어 Article 7, 13, 17, 55 및 Annex VIII 표현 정정 | 영어 본문 영향 없음 |
| R(08) | 2026-10-09 / SL | 슬로베니아어 Article 3(17), 14(7)(c), 21, 22 표현 정정 | 영어 본문 영향 없음. 현재 확인된 최신 정오표 |

공식 ELI 링크:
- [R(01), 2024-12-05, EN](https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2024-12-05/oj/eng)
- [R(02), 2025-07-02, EN](https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2025-07-02/oj/eng)
- [R(03), 2025-10-03, FR](https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2025-10-03/oj/fr) / [HU](https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2025-10-03/oj/hu)
- [R(04), 2025-10-17, EN](https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2025-10-17/oj/eng)
- [R(05), 2026-02-23, SK](https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2026-02-23/oj/sk)
- [R(06), 2026-03-25, FR](https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2026-03-25/oj/fr)
- [R(07), 2026-08-06, DE](https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2026-08-06/oj/de)
- [R(08), 2026-10-09, SL](https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2026-10-09/oj/sl)

### 2.3 관련 개정·위임·시행 규정

| 문서 | 공식 날짜/상태 | 확인 내용 | 서보 드라이브 적용성 |
|---|---|---|---|
| Regulation (EU) 2025/327, EHDS, Article 104 | 관련 개정 적용 2027-03-26 | CRA Articles 13(4), 31(3), 32(5a) 개정. Article 12 고위험 AI 제품 및 EHR 시스템의 교차 법령 평가/기술문서 조정 | 일반 서보 드라이브에는 직접 영향 확인 안 됨 |
| Commission Delegated Regulation (EU) 2025/1535 | 2025-07-29 | Regulation 168/2013 적용 대상인 일부 L-category vehicle 제품의 CRA 적용 제외 범위 명세 | 산업용 서보 드라이브에는 적용 근거 없음 |
| Commission Implementing Regulation (EU) 2025/2392 | 2025-11-28 채택, OJ 2025-12-01 | 중요·핵심 제품 범주의 기술 설명. 보안 기능이 있는 microprocessor/microcontroller 등의 분류 기준 포함 | MCU SKU 및 제품의 핵심 기능을 확인해야 함. 내장 MCU만으로 서보 드라이브 전체가 MCU 범주가 된다고 결론내리지 않음 |
| Commission Delegated Regulation (EU) 2026/881 | 2025-12-11 채택, OJ 2026-04-20, 발효 2026-05-10 | CRA Article 14(9) 관련 통지의 전파 지연에 관한 보안상 조건. CVD, 민감 정보, SRP/CSIRT 보안 위험 등 예외 사유 | 제조사의 24h/72h/Final Report 제출 기한을 늦추는 규정이 아님. PSIRT/CSIRT 전파 지연 절차에 영향 |
| 2026/881 corrigendum | 2026-06-09 / DE | 독일어판 정정 | 영어 본문 영향 없음 |
| COM(2026)590, Public Procurement Act proposal | 제안 단계, 미채택 | Article 147(11)이 CRA Article 5 삭제를 제안 | 현행 의무가 아님. 공공조달 법률 관계이며 HW/FW 설계 변경으로 반영하지 않음 |

공식 링크:
- [Regulation (EU) 2025/327](https://eur-lex.europa.eu/eli/reg/2025/327/oj/eng)
- [Delegated Regulation (EU) 2025/1535](https://eur-lex.europa.eu/eli/reg_del/2025/1535/oj/eng)
- [Implementing Regulation (EU) 2025/2392](https://eur-lex.europa.eu/eli/reg_impl/2025/2392/oj/eng)
- [Delegated Regulation (EU) 2026/881](https://eur-lex.europa.eu/eli/reg_del/2026/881/oj/eng)
- [2026/881 German corrigendum](https://eur-lex.europa.eu/eli/reg_del/2026/881/corrigendum/2026-06-09/oj/de)
- [COM(2026)590 proposal](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:52026PC0590)

## 3. European Commission 가이드·FAQ

### 3.1 CRA Guidance

- Commission page: [Guidance to support timely CRA implementation](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-new-guidance-support-timely-cyber-resilience-act-implementation)
- OJ publication: [OJ C/2026/6013, 2026-11-17](https://eur-lex.europa.eu/eli/C/2026/6013/oj/eng)
- Commission 페이지의 문서 식별자: C(2026) 6013 (페이지 발행 2026-07-27, 마지막 갱신 2026-11-18).
- EUR-Lex 레코드 번호: C/2026/7851; OJ 인용: C/2026/6013, 2026-11-17; CELEX 52026XC06013. 이전 문구 “C(2026)7851”은 잘못된 표기였으며 C/2026/7851로 정정한다.
- 2026-07-27 배포본 C(2026)5252와 2026-11-17 OJ 게재본 사이의 조항별 본문 비교는 공식 PDF 다운로드가 이 실행에서 완료되지 않아 UNVERIFIED다.
- Guidance는 해석 지원 자료이며 Regulation 본문을 대체하지 않는다.

### 3.2 Commission FAQ

- 공식 FAQ 파일: [FAQs on the CRA Implementation](https://ec.europa.eu/newsroom/dae/redirection/document/123307)
- 확인 버전: v1.4, 2026-09-04.
- Version history의 v1.4 변경 위치: FAQ 5.5, open-source software stewards의 보고 의무 설명.
- FAQ 5.5는 open-source software stewards의 Article 24(3) 보고 의무가 2027-12-11부터 적용됨을 설명한다.
- FAQ 5.4는 제3자 구성요소의 취약점이 최종 제품에 영향을 미치는 경우 제품 제조자의 보고/조치 책임을 설명한다.
- FAQ §4.5.2는 Article 13(8)의 지원기간 최소 5년을 확인한다. 제품의 예상 사용이 5년 미만이면 지원기간은 예상 사용기간에 대응한다. 산업 제어 시스템은 5년보다 훨씬 오래 사용되는 경우가 많으므로 5년을 설계 목표나 상한으로 삼으면 안 된다. 실제 서보 드라이브 지원기간은 예상 사용기간·사용자 기대·제품 특성·핵심 제3자 구성요소를 반영해 결정해야 한다.
- FAQ §4.3.3은 제품이 다른 제품에 통합될 부품이거나, 자동 업데이트가 운용을 방해할 수 있는 전문/산업 환경에서 사용되어 사용자가 자동 업데이트를 합리적으로 기대하지 않는 경우 자동 업데이트 요구가 적용되지 않을 수 있음을 설명한다. 다만 취약점 안내와 보안 업데이트의 지체 없는 제공, 안전한 배포는 계속 필요하다.

## 4. ENISA CRA Single Reporting Platform

- [CRA SRP main page](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp)
- [CRA SRP FAQ](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions)
- [CRA SRP AR User Manual page](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/cra-srp-ar-user-manual)
- AR User Manual: v1.3, 페이지 갱신일 2026-11-04. v1.2 원문과의 조항별 diff는 이번 점검에서 확보하지 못했으므로 UNVERIFIED.
- FAQ 페이지 표시 갱신일: 2026-10-15. Q24는 [UPDATED], Q34와 Q35는 [NEW]로 표시되어 있으나 Q34/Q35의 별도 게시일은 표시되지 않는다.
- 운영상 중요 사항:
  - Article 14 제조자 보고 의무는 2026-09-11부터 적용 중이며, 2027-12-11 이전 시장 출시 제품도 CRA 범위에 해당하면 적용 대상이 될 수 있다.
  - 24시간 Early Warning, 72시간 Notification, AEV는 시정/완화 조치 이용 가능일로부터 14일 이내 Final Report, severe incident는 72시간 통지 후 1개월 이내 Final Report.
  - SRP 현재 단계는 Article 14 의무 보고를 지원한다. Article 15 자발적 보고 기능은 아직 제공되지 않는다.
  - Primary AR 1명, Secondary AR 최대 20명. Secondary AR의 Primary 역할 claim은 CSIRT 검토/승인이 필요하다.
  - FAQ 26: 현재 72시간 카운터는 Early Warning 제출 후 48시간을 기준으로 표시하여, 실제 인지시점부터 72시간이 지나기 전에 overdue로 표시될 수 있다. AEV Final Report 카운터도 현재 구현되어 있지 않다. 제조자는 SRP 카운터가 아니라 실제 인지시점/조치 가능일을 기준으로 법정 기한을 관리해야 한다.
  - FAQ 25: SRP 장애 시 복구를 기다려 SRP 제출을 완료해야 하며, 즉시 연락이 필요하면 지정 CSIRT에 직접 연락하되 SRP 복구 후 플랫폼 제출도 완료해야 한다.
  - FAQ 34: 잘못 제출한 통지의 취소/무효화는 제조자가 직접 수행하는 것이 아니라 해당 CDaC가 처리한다.
  - FAQ 35: Article 17(5)에 따라 ENISA가 EUVD 공개를 위해 제조자에게 확인 연락할 수 있고, 필요 시 CVE ID 할당도 지원할 수 있다.
- 설계 영향: HW/FW 변경이 아니라 PSIRT, 취약점 접수, SBOM 추적, 담당자 권한, 기한 계산, EUVD/CVE 협업 절차의 운영 영향이다. TST-OPS-05를 NOT_RUN으로 추가했다.

## 5. CRA 표준화 진행 상태

- ETSI 17개 vertical final draft 공개/승인 절차 공지: [ETSI, 2026-08-13](https://www.etsi.org/newsroom/press-releases/etsi-launches-approval-process-for-17-european-standards-supporting-the-cyber-resilience-act/)
- [ETSI Work Programme, 2026-11-29, Version 2.3.3](https://portal.etsi.org/webapp/WorkProgram/TUBEReport.asp?SearchPage=TRUE&butExpertSearch=Search&includeNonActiveTB=FALSE&optDisplay=ALL&qCLUSTER=19&qEND_CURRENT_STATUS_CODE=11+WI%3BM58&qINCLUDE_MOVED_ON=&qREPORT_TYPE=TUBE&qSORT=TB&qSTOP_FLG=N&titleType=all)
- 관련 상태:
  - EN 304 623, Cybersecurity requirements for boot managers: 2026-11-24 Draft Review after Public Enquiry, final deliverable 등록 계획 2026-12-14, VA 계획 2026-12-17.
  - EN 304 625, Cybersecurity requirements for physical and virtual network interfaces: 2026-11-25 Draft Review after Public Enquiry, final deliverable 등록 계획 2027-01-15, VA 계획 2027-01-18.
- 2026-10-30 수직 표준 목표일은 지났지만 위 두 항목은 아직 검토/승인 일정이 남아 있다. OJ 인용 여부를 확인하지 못했으므로 현재 presumption of conformity를 주장하지 않는다.
- 서보 드라이브 관련성: EN 304 623은 secure boot/boot manager 설계 검토에, EN 304 625는 Ethernet/fieldbus 등 물리·가상 네트워크 인터페이스 검토에 기술 참고가 될 수 있다. 다만 제품 범주 적용성은 별도 확인해야 한다.

## 6. STMicroelectronics STM32 문서

| 문서 | 확인 버전/날짜 | 확인된 변경 위치 | 서보 드라이브 영향 및 시험 |
|---|---|---|---|
| [AN5156](https://www.st.com/resource/en/application_note/dm00493651.pdf) | Rev 15, 2026-10-05 | Revision history의 Rev 15 항목. STM32G5 계열 추가, debug port/boot protection/SFI/secure manager 및 보안 기능·수명주기 설명 갱신 | MCU 선택, secure boot, debug/RDP, key storage, crypto engine 검토. TST-UPD-01~06, TST-DBG-01~02, TST-KEY-01~03 |
| [AN4992](https://www.st.com/resource/en/application_note/an4992-introduction-to-secure-firmware-install-sfi-for-stm32-mcus-stmicroelectronics.pdf) | Rev 20, 2026-11-02 | Section 4.2.1에 Step 8 추가. STM32U3 내부 Flash 경로에서 Area W CSV를 사용해 ST trusted factory에서 wrapping된 private key를 요청하고 user Flash에 저장하는 흐름 | STM32U3를 선택한 경우 제조 프로비저닝·키 보관·공급망 신뢰 경계에 높은 영향. TST-SFI-01/02, TST-KEY-01/03. STM32U3 적용성은 UNVERIFIED |
| [AN5056](https://www.st.com/resource/en/application_note/dm00414677.pdf) | Rev 10, 2026-04-17 | Section 7.5 추가: ITCM/TCM ELF section 처리 시 prepareimage.py가 0x08000000 미만 주소의 section을 이미지 생성에서 제외해야 하는 사례 | ITCM/TCM 사용 시 secure firmware image packaging/linker 설정 영향. TST-SFI-01, TST-UPD-02/03/06 |
| [AN6007](https://www.st.com/resource/en/application_note/an6007-getting-started-with-stirot-st-immutable-root-of-trust-for-stm32h5-mcus-stmicroelectronics.pdf) | Rev 10, 2026-11-18 | Revision history의 Rev 10 항목. XML 파일/부록 E~H 형식 갱신 | STiRoT 빌드·프로비저닝 설정 파일 호환성 영향. 보안 알고리즘 변경으로 단정하지 않음. TST-SFI-01/02, TST-UPD-01/05 |
| [AN4838](https://www.st.com/resource/en/application_note/an4838-introduction-to-memory-protection-unit-management-on-stm32-mcus-stmicroelectronics.pdf) | Rev 11, PDF revision history 2025-12-03 | Rev 11에서 STM32C5 계열 관련 내용/예제 갱신. 이번 점검에서 신규 revision 없음 | MPU 접근 제어 설계 참고. 선택 MCU가 확인되기 전 적용성 UNVERIFIED |
| [RM0481](https://www.st.com/resource/en/reference_manual/dm00733993-.pdf) | Rev 6, 제품 문서 페이지 2026-11-22 | STM32H5 계열 Reference Manual 최신 목록 및 Rev 6 PDF 확인 | H5 계열을 선택한 경우 레지스터/부트/보호 기능 검토. 실제 제품 적용성 UNVERIFIED |
| [DS14258](https://www.st.com/resource/en/datasheet/stm32h563ig.pdf) | Rev 6, 발행일 UNVERIFIED | STM32H562/H563 계열의 예시 데이터시트로 확인 | 주문 코드가 없으므로 제품 데이터시트로 대체하지 않음 |
| [ES0565](https://www.st.com/resource/en/errata_sheet/es0565-stm32h562xx563xx573xx-device-errata-stmicroelectronics.pdf) | PDF Rev 9, 2026-11-02; HTML 문서 페이지는 Rev 8로 뒤처짐 | Rev 9 Revision history: Table 2와 Table 3에 device variant 4 추가 및 상태표 갱신 | Rev 9 본문은 VERIFIED. Rev 9 자체는 기존 보안 errata 설명을 새로 추가하지 않음. H562/H563/H573의 실제 silicon/SFSP/order code 적용성은 UNVERIFIED |

**ST 메타데이터 불일치 기록**
- AN5156 HTML 카탈로그는 Rev 14로 표시되지만 공식 PDF revision history는 Rev 15(2026-10-05)다.
- AN4992 HTML 카탈로그는 Rev 19로 표시되지만 공식 PDF revision history는 Rev 20(2026-11-02)다.
- AN6007 HTML 카탈로그는 Rev 9로 표시되지만 공식 PDF revision history는 Rev 10(2026-11-18)이다.
- AN4838의 페이지 갱신일과 PDF revision history 날짜가 일치하지 않는다. 문서 개정일은 PDF 내부 Rev 11 / 2025-12-03으로 기록했다.
- ES0565는 HTML 페이지 Rev 8과 공식 직접 PDF Rev 9가 다르다. PDF Rev 9(2026-11-02)의 Revision history는 device variant 4를 Table 2/3에 추가했다고 명시한다. 이전 Rev 7 정적 파일 획득 결과는 최신본이 아니며 Rev 9 PDF로 대체한다. 실제 부품 적용성은 SKU/silicon revision/SFSP 확인 전까지 UNVERIFIED다.

## 7. Texas Instruments MSPM0 문서

| 문서 | 확인 버전/날짜 | 확인된 변경 위치 | 서보 드라이브 영향 및 시험 |
|---|---|---|---|
| [SLAAE29, Cybersecurity Enablers in MSPM0 MCUs](https://www.ti.com/lit/an/slaae29b/slaae29b.pdf) | Rev B, 2026-08-27 | Revision history: MSPM0L211x/G511x/G321x 지원 범위·보안 기능표 갱신, secure boot vector 시작 주소 256-byte alignment, AESADV DMA element size별 성능 정보 추가 | linker/vector table, bootloader, crypto DMA 설정 영향. TST-UPD-01~06, TST-KEY-01~03 |
| [MSPM0 G-Series TRM, SLAU846](https://www.ti.com/document-viewer/lit/html/SLAU846) | Rev F, 2026-11-05 | TI 제품 문서 목록에서 최신 Rev F 확인. 대용량 본문 전체 revision-history 비교는 UNVERIFIED | G-Series를 선택하면 security/flash/debug/peripheral 레지스터 검토. TST-MCU-ERR-01, TST-DBG-01/02 |
| [MSPM0 L-Series TRM, SLAU847](https://www.ti.com/document-viewer/lit/html/SLAU847) | Rev F, 2026-03-20 | TI 제품 문서 목록에서 최신 Rev F 확인. SLAAE29 Rev B의 일부 참고문헌은 Rev E로 남아 있어 교차참조 갱신 필요 | L-Series 선택 시 최신 Rev F를 기준으로 설계 검토. TST-MCU-ERR-01 |
| [MSPM0L222x/L122x Errata, SLAZ755](https://www.ti.com/lit/pdf/SLAZ755) | Rev D, 2026-07 | Revision history: CPU_ERR_04, FLASH_ERR_09, GPIO_ERR_06, I2C_ERR_15, RST_ERR_02, SPI_ERR_10, SYSCTL_ERR_05/06, SYSOSC_ERR_04/05/06 변경 | Flash bank/보호, GPIO gate-enable, SPI/I2C 센서, reset/clock 및 control-loop 영향 검토. TST-MCU-ERR-01, TST-NVM-01/03, TST-SNS-01/03, TST-AVL-01, TST-CMD-01/04 |
| [MSPM0G3105 product page](https://www.ti.com/product/MSPM0G3105) | MSPM0G310x datasheet Rev D, 2025-10-08 | 제품 페이지의 G350x/G150x Errata Rev H는 G310x와 다른 제품군 | G350x/G150x errata를 G310x에 적용하지 않음 |
| [MSPM0L2228 product page](https://www.ti.com/product/MSPM0L2228) | MSPM0L222x/L122x datasheet Rev A, 2024-10-01 | 해당 제품군의 Errata Rev D 별도 확인 | 실제 L222x/L122x 선택 시에만 적용 |
| [MSPM0G5117 product page](https://www.ti.com/product/MSPM0G5117) | MSPM0G511x datasheet Rev A, 2025-12-19; Errata Rev A, 2026-09-09 | G511x 전용 자료 | G511x 주문 코드가 확인되기 전 적용성 UNVERIFIED |
| [MSPM0G1518 product page](https://www.ti.com/product/MSPM0G1518) | MSPM0Gx51x datasheet Rev C, 2026-09-01; Errata Rev E, 2026-07-06 | Gx51x 전용 자료 | Gx51x 주문 코드가 확인되기 전 적용성 UNVERIFIED |


| [MSPM0 G-Series datasheet SLASFA2C](https://www.ti.com/product/MSPM0G3519) | Rev C, 2026-09-01 | MSPM0Gx51x 대표 데이터시트. 정확한 주문 코드별 기능표와 silicon revision 확인 필요 | TI 비교 기준 자료. ST MCU에 기능을 전용하지 않음 |
| [MSPM0 L-Series datasheet SLASF94A](https://www.ti.com/product/MSPM0L2228) | Rev A, 2024-10-01 | MSPM0L222x/L122x 대표 데이터시트 | L-Series 비교 기준 자료. 정확한 주문 코드별 적용성 UNVERIFIED |
| [MSPM0 G-Series Errata SLAZ758](https://www.ti.com/document-viewer/lit/html/SLAZ758) | Rev E, 2026-07-28 | Revision history: AES_ERR_02, DMA_ERR_02, FLASH_ERR_09 등 갱신. AES_ERR_02: SYSPLL에서 MCLK≠ULPCLK이면 AES DMA가 완료되지 않을 수 있음. FLASH_ERR_09: 특정 swap 정책에서 BANK1 static write protection이 실패하고 bank erase로 보호 영역이 지워질 수 있음. KEYSTORE_ERR_01은 STATUS.VALID로 슬롯 유효성을 확인하도록 안내 | crypto/image verification, DMA, protected Flash/slot, key storage. TST-MCU-ERR-02, TST-SFI-01/02, TST-NVM-01/03 |
| [MSPM0 G-Series TRM SLAU846](https://www.ti.com/document-viewer/lit/html/SLAU846) | Rev F, 2026-11-05 | 최신 공식 문서 버전 확인. 대용량 전체 본문 Rev E→F diff는 UNVERIFIED | G-Series를 선택한 경우에만 레지스터/보호 기능 대조 |
| [MSPM0 L-Series TRM SLAU847](https://www.ti.com/document-viewer/lit/html/SLAU847) | Rev F, 2026-03-20 | 최신 공식 문서 버전 확인. 전체 본문 revision diff는 UNVERIFIED | L-Series를 선택한 경우에만 레지스터/보호 기능 대조 |

**TI 설계 경계**
- SLAAE29 Rev B는 Code Security Controller(CSC)가 이미 Flash에 로드된 application firmware의 secure boot 검증을 수행하는 것과, firmware update 관리 기능을 구분한다. Secure boot만으로 업데이트 transport, slot switching, rollback, power-loss recovery가 완성된다고 간주하지 않는다.
- SLAAE29B의 supported-device list에는 MSPM0G3529-Q1이 포함되지 않는다. 반면 SLAZ758E Errata 지원 목록에는 G3529-Q1이 포함된다. 따라서 SLAAE29B의 CSC/KEYSTORE 예제를 G3529-Q1에 자동 전용하지 않는다.
- Hardware monotonic counter, secure key storage, debug authentication 등은 MSPM0 전체 제품군 공통 기능으로 간주하지 않는다. 정확한 주문 코드와 silicon revision을 대조해야 한다.
- SLAAE29의 L-Series TRM Rev E 참조는 현재 제품 문서 목록의 Rev F와 불일치한다. 최신 TRM을 우선한다.

## 8. 서보 드라이브 설계 영향 요약

| 영향도 | CRA 조항/근거 | HW/FW/운영 블록 | 시험 ID | 결론 |
|---|---|---|---|---|
| 높음(조건부) | Annex I Part I, Part II; Article 13 | MCU secure boot, Flash/option bytes, bootloader, update manager, key storage, debug port | TST-UPD-01~06, TST-DBG-01/02, TST-KEY-01~03, TST-NVM-01~03, TST-SFI-01/02 | ST/TI MCU 선택 후 기능·errata 대조 필요 |
| 높음(조건부) | Article 13; Annex I Part I/II | MCU peripheral errata: GPIO/PWM, SPI/I2C, Flash, clock/reset, DMA | TST-MCU-ERR-01, TST-NVM-01/03, TST-SNS-01/03, TST-AVL-01, TST-CMD-01/04 | 주문 코드·silicon revision 없으므로 적용성 UNVERIFIED |
| 높음(운영) | Articles 14, 16, 17 | PSIRT, vulnerability intake, SBOM, incident triage, SRP AR, CSIRT coordination, EUVD/CVE | TST-OPS-03, TST-OPS-05, TST-SUP-02, TST-OPS-04 | Article 14는 이미 적용 중. SRP 카운터 버그를 고려한 내부 타이머 필요 |
| 중간(조건부) | Annex I Part I; M/606 표준화 | secure boot/boot manager, Ethernet/fieldbus network interface | TST-UPD-01~06, TST-NET-01~03, TST-CMD-01~04 | EN 304 623/625는 아직 검토 단계. 최종 표준/적합성 추정으로 간주하지 않음 |
| 낮음(법률) | Article 64(10), Article 67 정오표 | 규정 준수 문서/법률 참조 | 해당 없음 | 제품 HW/FW 변경 없음 |

## 9. 미확인 사항 및 제한

1. 제품 SKU, ST MCU 주문 코드, TI MSPM0 주문 코드, silicon revision이 제공되지 않았다. 따라서 특정 MCU의 secure boot, TrustZone, RDP, SFI, key storage, monotonic counter, AES/TRNG/PKA, debug authentication, errata 적용성 및 제품 위험도는 모두 UNVERIFIED다.
2. ES0565 PDF Rev 9(2026-11-02)는 직접 확인했으나 HTML 페이지는 Rev 8로 뒤처진다. 문서 revision은 Rev 9로 확정했고, 실제 부품/silicon/SFSP 적용성만 UNVERIFIED로 유지한다.
3. Commission 2026-11-17 OJ 가이드와 2026-07-27 배포본의 조항별 본문 차이는 UNVERIFIED다.
4. ENISA AR User Manual v1.3과 v1.2의 조항별 diff는 이전 공개본 확보가 안 되어 UNVERIFIED다.
5. ETSI EN 304 623/625의 최종 승인 및 OJ 인용 여부는 다음 점검에서 재확인한다.
6. 어떤 시험도 실행하지 않았다. 시험 상태는 NOT_RUN이며 PASS로 표시하지 않았다.

## 10. GitHub 반영

- 반영 브랜치: cra-project-foundation
- 시작 HEAD: da0e68b0edb0836f5604dd7a23bd11b20594ef10
- 출처 ID: SRC-CRA-20261130-001 ~ SRC-CRA-20261130-021
- 클레임 ID: CLM-CRA-20261130-001 ~ CLM-CRA-20261130-027
- 시험 ID: TST-MCU-ERR-01, TST-MCU-ERR-02, TST-SFI-01/02, TST-COMP-01, TST-OPS-05 (모두 NOT_RUN)
- traceability ID: TR-23, TR-24, TR-25
- 갱신 파일: START_HERE, PROJECT_STATUS, MASTER_PLAN, KNOWLEDGE_INDEX, MASTER_REPORT, MASTER_REPORT_INDEX, CLAIM_EVIDENCE_LEDGER, SECURITY_TEST_EVIDENCE_REGISTER, CRA_INTEGRATED_TRACEABILITY_MATRIX, CRA_REQUIREMENTS_TO_SERVO_DRIVE_TRACEABILITY_MATRIX, SESSION_LOG.
- research_archive, main.py, Gemini 프롬프트, 실행 흐름, workflow 파일, main 브랜치는 변경하지 않았다.
- 코드/production workflow 변경 및 시험 실행은 수행하지 않았다.


## 11. ID consistency audit

- New source IDs SRC-CRA-20261130-001~021 and claim IDs CLM-CRA-20261130-001~027 are unique and date-scoped.
- New test IDs TST-MCU-ERR-01, TST-MCU-ERR-02, TST-SFI-01/02, TST-COMP-01, TST-OPS-05 and trace IDs TR-23/TR-24/TR-25 were checked for collisions and are unique in their respective registers.
- One legacy claim-ID collision remains: ST-002 is assigned to both the general STM32 per-device feature-availability claim and the AN5156 HTML catalog metadata claim. The latter is superseded for current revision selection by the AN5156 Rev15 PDF evidence. It was not renumbered to avoid breaking historical references.

## 12. 2026-11-30 second-pass verification and corrections

### 12.1 Commission FAQ v1.4 — support period, update strategy and component due diligence
- Official FAQ v1.4 (2026-09-04), §4.5.2, states the Article 13(8) support-period floor is **at least five years**. If expected use is shorter than five years, the support period corresponds to that expected use. Industrial control systems are often used significantly longer; five years is not a target or universal cap.
- §4.3.3 clarifies that automatic-update requirements do not apply to products primarily intended to be integrated as components, and may not apply where users would not reasonably expect automatic updates, including professional/industrial environments where automatic installation could interfere with operations. This does **not** remove the obligations to inform users of vulnerabilities, provide security updates without delay, and distribute them securely.
- §4.4.2 lists risk-based component due-diligence examples: check CE/DoC where applicable, update history, EUVD/public vulnerability databases, SBOM, support period and intended purpose; perform appropriate fuzzing, penetration testing, firmware analysis, side-channel analysis, red-team exercises, network-traffic analysis and sensor-spoofing tests.
- Servo-drive impact: plan a controlled, authenticated maintenance-window update path rather than assuming unattended auto-installation; keep security-fix release and user notification timely; record the support-period rationale and lifecycle of the MCU, bootloader, RTOS, crypto library, fieldbus stack and feedback-sensor components.
- A new component due-diligence assessment/test definition TST-COMP-01 is registered as NOT_RUN. The listed technical tests are Commission examples, not individually mandated test methods.

### 12.2 ST ES0565 current PDF verified
- Official direct PDF: [ES0565 Rev 9](https://www.st.com/resource/en/errata_sheet/es0565-stm32h562xx563xx573xx-device-errata-stmicroelectronics.pdf), revision date 2026-11-02. The HTML technical-document page still displays Rev 8; the PDF revision history is the current-document evidence.
- Rev 9 updates Table 2 and Table 3 and adds silicon device variant 4 to both. It does not add a new security erratum in Rev 9 itself.
- The current H5 errata body still includes security-relevant limitations such as IWDG_SW clearing potentially causing debug-authentication or STiRoT failure, debug-authentication provisioning constraints when TrustZone is disabled, and SAES key-register transfer ordering. These are H5-specific and may depend on SFSP version and silicon revision; they are not evidence that the project's unidentified ST MCU has these features or defects.
- Previous statement “catalog Rev 9 versus static PDF Rev 7” is superseded. Current state: PDF Rev 9 verified; HTML page Rev 8 stale; product applicability UNVERIFIED.

### 12.3 TI MSPM0 comparison — datasheets and errata
| Family / document | Current version and date | Revision changes / security-relevant content | Servo-drive design impact |
|---|---|---|---|
| MSPM0Gx51x datasheet SLASFA2C | Rev C, 2026-09-01 | Official MSPM0G3519 product page lists this current datasheet | Representative Gx51x only; no transfer to ST or other TI SKUs |
| MSPM0G-Series Errata SLAZ758E | Rev E, 2026-07-28 | Rev D→E updates AES_ERR_02, DMA_ERR_02, FLASH_ERR_09 and multiple GPIO/reset/clock advisories. AES_ERR_02 says AES DMA does not complete when MCLK is sourced from SYSPLL and MCLK differs from ULPCLK; software-triggered DMA or CPU/interrupt operation is the documented workaround. FLASH_ERR_09 describes a conditional BANK1 static-write-protection/bank-erase failure. KEYSTORE_ERR_01 directs checking STATUS.VALID rather than interpreting STATUS.STAT as key presence. | Crypto verification/DMA, protected Flash slots, key lifecycle and update recovery. Exact device applicability still requires order code and silicon revision |
| MSPM0L222x/L122x datasheet SLASF94A | Rev A, 2024-10-01 | Official MSPM0L2228 product page lists Rev A as the current datasheet | Representative L-series only |
| MSPM0L222x/L122x Errata SLAZ755D | Rev D, 2026-07-30 | Rev C→D updates CPU_ERR_04, FLASH_ERR_09, GPIO_ERR_06, I2C_ERR_15, RST_ERR_02, SPI_ERR_10, SYSCTL_ERR_05/06 and SYSOSC advisories. CPU_ERR_04 describes cached Flash data returning zero after a hard-fault recovery; workaround is to disable and re-enable I-cache. FLASH_ERR_09 is conditional on device/Flash density and swap policy; do not infer it affects every L222x/L122x. KEYSTORE_ERR_01 says use STATUS.VALID for key-slot validity. | Boot-fault recovery, protected Flash/slot, key-store state and peripheral/control-loop regression |
| G-Series TRM SLAU846F / L-Series TRM SLAU847F | Rev F, 2026-11-05 / 2026-03-20 | Current official document-viewer metadata confirmed; full Rev E→F body diff remains UNVERIFIED | Register-level design only after exact TI SKU selection |
| MSPM0 cybersecurity app note SLAAE29B | Rev B, 2026-08-27 | Supported-device list includes selected Gx51x/L-series devices but not MSPM0G3529-Q1; the G-Series Errata SLAZ758E does list G3529-Q1 | Do not transfer SLAAE29B CSC/KEYSTORE examples to G3529-Q1 without its own supported feature evidence |

The TI documents are comparison/reference material only. The project has stated ST MCU use; no TI MSPM0 selection has been established.

### 12.4 Corrected Commission guidance identifiers
- Commission page document label: C(2026) 6013; page publication date 2026-07-27 and last-updated date 2026-11-18.
- EUR-Lex record number: C/2026/7851; Official Journal citation: OJ C/2026/6013, 2026-11-17; CELEX: 52026XC06013.
- The prior wording “C(2026)7851” was a formatting error. The July distribution and November OJ publication body-level diff remains UNVERIFIED because a complete pair of official PDFs was not obtained for a line-by-line comparison.

### 12.5 Traceability and test impact
| CRA clauses / guidance | Servo-drive block or process | Test IDs | Impact / status |
|---|---|---|---|
| Article 13(5); Annex I Part II(1),(2),(7),(8) | MCU, bootloader, RTOS, crypto library, fieldbus stack, feedback sensor and supplier/component inventory | TST-COMP-01, TST-SFI-01/02, TST-UPD-01~06 | High conditional: due diligence and component support/update evidence required; NOT_RUN |
| Article 13(8),(9); Annex I Part I(2)(c), Part II(2),(7),(8) | Support policy, update manager, authenticated package distribution, maintenance window, customer advisory | TST-COMP-01, TST-UPD-01~06, TST-OPS-05 | High lifecycle impact: at least five years except expected use below five years; industrial use may require longer; NOT_RUN |
| Article 13 risk assessment; Annex I Part I(2)(f); Part II(2),(7) | MCU AES/DMA, key store, Flash write protection, bank/slot switching, fault recovery, debug lifecycle | TST-MCU-ERR-01, TST-MCU-ERR-02, TST-SFI-01/02, TST-NVM-01/03, TST-DBG-01/02 | High conditional: vendor errata must be mapped to exact silicon; NOT_RUN |
| Articles 14, 16, 17; ENISA SRP FAQ | PSIRT, SRP AR, CSIRT, legal deadline clock, cancellation/EUVD/CVE escalation | TST-OPS-05 | Operational; NOT_RUN |

### 12.6 Remaining UNVERIFIED items
1. Servo-drive model/SKU, intended purpose, placing-on-market boundary and expected service life.
2. Exact ST MCU order code, silicon revision, SFSP version, enabled security features and current device errata applicability.
3. Any TI MSPM0 selection/order code; TI remains reference-only.
4. Commission guidance July-to-November full-text delta and ENISA AR User Manual v1.3-to-v1.2 full diff.
5. All newly added tests remain NOT_RUN. No test was executed and no PASS status was assigned.
