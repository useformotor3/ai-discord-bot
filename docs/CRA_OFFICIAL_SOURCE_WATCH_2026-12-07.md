# CRA 공식자료 주간 점검 — 2026-12-07

## 요약
점검 기준일: 2026-12-07. 공식 발행기관 자료를 대상으로 신규 법령/가이드 및 제조사 문서 카탈로그의 revision 변화를 확인했다. 검색 스니펫만으로 문서 변경 내용을 확정하지 않았으며, PDF 내부 revision history 또는 공식 제품 문서표를 우선했다.

## 1. EUR-Lex / CRA 법령
- [Regulation (EU) 2024/2847 공식 ELI](https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng): 이번 검색에서 새로운 통합본 또는 신규 CRA 개정/정오표를 확인하지 못함. EUR-Lex 검색 레코드는 현재 consolidated text를 02024R2847-20241120로 표시한다. 신규 개정 없음이라는 결론은 이번 검색에서 확인 가능한 공개 레코드 범위에 한정한다.
- [Regulation (EU) 2025/327, Article 104](https://eur-lex.europa.eu/legal-content/EN/ALL/?uri=CELEX:32025R0327): CRA Article 13(4), Article 31(3) 등을 EHDS 관련 제품에 대해 수정하는 이미 확인된 개정. 이번 점검에서 새 변경은 확인하지 못함.
- [Implementing Regulation (EU) 2025/2392](https://eur-lex.europa.eu/eli/reg_impl/2025/2392/oj/eng): 중요한/핵심 제품의 기술적 분류 기준. Core functionality 중심이며 기능 일부를 수행한다는 사실만으로 범주가 확정되지 않음.
- [Delegated Regulation (EU) 2026/881](https://eur-lex.europa.eu/eli/reg_del/2026/881/oj/eng), OJ L 2026/881, 2026-04-20, 채택 2025-12-11: Article 16(2)의 사이버보안 관련 사유에 따른 SRP 신고 전파 지연 조건을 구체화. 이번 점검에서 후속 개정 확인 안 됨.
- CRA 원문 외 추가 신규 위임/시행규정 또는 정오표는 이번 검색에서 확정하지 못함(UNVERIFIED; exhaustive EUR-Lex legislative-procedure audit는 아님).

## 2. European Commission
- [CRA implementation factpage](https://digital-strategy.ec.europa.eu/en/factpages/cyber-resilience-act-implementation): 현재 게시된 일정상 Article 14 신고는 2026-09-11부터, CRA 주요 의무는 2027-12-11부터 적용.
- [CRA Guidance communication C(2026) 6013](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-new-guidance-support-timely-cyber-resilience-act-implementation): 기존 2026-07-27 발표 가이드의 공식 안내를 재확인. 이번 점검에서 새 개정판/새 FAQ 버전이 공식적으로 게시됐다는 증거는 확인하지 못함.
- 2026-07 배포본과 OJ 게재본의 완전한 문단별 차이, FAQ의 최신 PDF/웹 버전 번호 및 개정일은 원문 파일 간 비교가 없어 UNVERIFIED로 유지.

## 3. ENISA CRA SRP
- [SRP FAQ](https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions): 공식 페이지 표기 갱신일 2026-10-15. 이번 검색에서 이후 갱신 확인 안 됨.
- [AR User Manual v1.3](https://www.enisa.europa.eu/sites/default/files/2026-11/SRP%20-%20User%20Manual%20-%20ARs%20v1.3.pdf): Version 1.3, November 2026; 공식 안내 페이지 최종 갱신 2026-11-04.
- v1.3은 Article 14 mandatory reporting의 SRP 운영 및 AR workflow를 설명하며, Article 15 voluntary reporting은 초기 플랫폼 릴리스에서 제공되지 않고 향후 단계로 예정된다고 명시한다.
- v1.2 원문과의 완전한 revision diff는 확보되지 않아 UNVERIFIED.

## 4. STMicroelectronics STM32
- [AN5156 공식 PDF](https://www.st.com/resource/en/application_note/dm00493651.pdf): Rev 15, 2026-10-05. PDF revision history 기준으로 STM32G5 추가, 비침습 공격·debug/boot protection·SFI·Secure Manager·RDP·TrustZone·OBK 등 업데이트. 이 문서는 제품군별 보안 기능 설명이지 특정 MCU 지원 보증이 아니다.
- [STM32G5 Documentation](https://www.st.com/en/microcontrollers-microprocessors/stm32g5-series/documentation.html): RM0514 Reference Manual, Version 1.0, 2026-10-28; ES0656 및 ES0657 Errata Sheet Version 1.0, 2026-10-28 신규 확인. 실제 PDF 본문/revision history의 보안 관련 개별 erratum 내용은 이번 점검에서 미검증.
- [STM32 high-performance documentation](https://www.st.com/en/microcontrollers-microprocessors/stm32-high-performance-mcus/documentation.html): ES0565 Rev 9(2026-11-02), ES0445 Rev 7(2026-11-01), ES0392 Rev 16(2026-11-01), ES0678 Rev 1(2026-10-27) 등 공식 카탈로그 최신 목록 재확인. 실제 프로젝트 부품 적용 여부는 UNVERIFIED.
- 영향: STM32G5 계열을 실제 사용한다면 RM0514 및 ES0656/ES0657를 부트, Flash/NVM 보호, debug lifecycle, crypto, reset/recovery 검토의 기준문서 후보로 추가해야 한다. 특정 errata를 발견·적용했다고 단정하지 않음.

## 5. Texas Instruments MSPM0
- [MSPM0G3519 product documentation](https://www.ti.com/product/MSPM0G3519): datasheet SLASFA2C Rev C(2026-09-01), G-Series TRM SLAU846 Rev F(2026-11-05), G-Series Errata SLAZ758 Rev E(2026-07-06 product page 표기) 확인. 이전 자료에서 SLAZ758E 날짜가 2026-07-28로 기재된 경우 공식 제품페이지와 날짜 차이가 있어 발행일을 재대조하기 전까지 UNVERIFIED로 둔다.
- [MSPM0L2228 product documentation](https://www.ti.com/product/MSPM0L2228): L-Series datasheet SLASF94A Rev A(2024-10-01), TRM SLAU847 Rev F(2026-03-20), Errata SLAZ755 Rev D(2026-07-27) 확인.
- [Cybersecurity Enablers in MSPM0 MCUs](https://www.ti.com/lit/an/slaae29b/slaae29b.pdf): SLAAE29B Rev B, 2026-08-27로 이전에 확인한 공식 문서 상태를 유지. 이번 검색에서 후속 개정 증거 없음.
- 제품 페이지의 기능 목록은 계열/제품별 차이를 포함할 수 있으므로 특정 주문 코드의 보안 기능 증거로 전용하지 않는다. TI는 비교자료이며 프로젝트 MCU 선택은 아님.

## 6. CRA/서보 드라이브 설계 영향
| 우선순위 | 요구/자료 | HW/FW 블록 | 시험 ID | 상태 |
|---|---|---|---|---|
| 높음(조건부) | Article 13 risk assessment, Annex I Part I/II | MCU boot, Flash/NVM, debug lifecycle, crypto, firmware update | TST-MCU-ERR-02, TST-SFI-01/02, TST-NVM-01~03 | NOT_RUN |
| 높음 | Article 14, 16; Delegated Regulation 2026/881 | PSIRT, SRP AR, CSIRT routing, notification clock | TST-OPS-05 | NOT_RUN |
| 중간~높음(조건부) | STM32G5 RM0514 / ES0656 / ES0657 | G5 peripheral, reset, Flash, boot/security configuration | TST-MCU-ERR-02 후보 | 적용성 및 세부 시험항목 UNVERIFIED |
| 중간~높음(참고) | MSPM0 G/L TRM/Errata | 비교용 secure boot, crypto, key store, Flash | TST-MCU-ERR-02 후보 | TI는 프로젝트 부품 아님 |

## 7. 미확인 사항 및 제약
- 제품 SKU, 제품 경계, intended purpose, EU 공급형태, ST MCU 주문 코드, silicon revision, SFSP version, BOM/SBOM, 예상 지원기간은 미확인.
- 따라서 제품별 CRA 분류·위험도·특정 MCU 기능·errata 적용성은 UNVERIFIED.
- 시험 수행 없음. 모든 연결 시험은 NOT_RUN이며 PASS 없음.
- Commission Guidance/FAQ 및 ENISA manual의 이전판 전체 원문 비교 미완료.
- ST RM0514/ES0656/ES0657 개별 PDF 내부 변경 위치 및 TI G Errata 발행일 불일치는 추가 원문 대조 필요.

## 8. GitHub 변경 경계
문서 전용 업데이트만 허용. research_archive 원본, main.py, Gemini prompts, execution flow, production workflows, main branch 및 merge는 변경하지 않는다. 이번 실행에서 PR/merge/CI/hardware test는 수행하지 않는다.
