# CRA Official Source Watch — 2026-12-14

**검토 기준시각:** 2026-12-14 09:05 KST  
**Branch baseline:** cra-project-foundation @ ae505cc33ff2d936ddbef4a879c26add079797a5  
**Scope:** EUR-Lex CRA/legal acts; Commission CRA guidance/FAQ; ENISA SRP; ST STM32; TI MSPM0.  
**Evidence rule:** official publisher pages/PDF only; index metadata is not treated as proof of PDF contents. No product-specific inference.

## Executive findings

1. **Commission new supporting FAQ:** “Frequently asked questions on the implementation of the conformity assessment regime under the Cyber Resilience Act”, published 2026-12-11. The Commission page confirms the publication and intended audience (Member State authorities, manufacturers and conformity-assessment-body industry). The download endpoint returned inaccessible in this review; FAQ contents, document identifier/revision and substantive interpretations remain **UNVERIFIED** pending original PDF acquisition. Official page: https://digital-strategy.ec.europa.eu/en/library/frequently-asked-questions-implementation-conformity-assessment-regime-under-cyber-resilience-act
2. **TI MSPM0G3519 TRM revision advanced:** TI official product page now lists “MSPM0 G-Series 80-MHz Microcontrollers Technical Reference Manual (Rev. G)” and dates it 2026-12-09. Prior record listed Rev. F dated 2026-11-05. This is a confirmed catalogue revision change; Rev G PDF body/revision-history delta has not yet been inspected, so affected register/errata changes are **UNVERIFIED**. Official page: https://www.ti.com/product/MSPM0G3519 ; official TRM endpoint: https://www.ti.com/lit/pdf/SLAU846
3. **ST catalogue update outside STM32G5:** official STM32 mainstream MCU catalogue search listing shows ES0677 “STM32C5A3xG, STM32C593xx, and STM32C591xx device errata”, Rev 2.0, latest update 2026-12-09. This is not evidence of relevance to the unidentified drive MCU. The exact ES0677 PDF errata rows and security implications were not inspected. Official family catalogue: https://www.st.com/en/microcontrollers-microprocessors/stm32-mainstream-mcus/documentation.html
4. STM32G5 RM0514 v1.0, ES0656 v1.0 and ES0657 v1.0 remain listed at 2026-10-28; no newer revision appeared on the inspected G5 catalogue. https://www.st.com/en/microcontrollers-microprocessors/stm32g5-series/documentation.html
5. ENISA SRP FAQ remains dated 2026-10-15; AR User Manual v1.3 remains the latest located official manual (November 2026; page updated 2026-11-04). The manual says Article 14 manufacturer mandatory reporting is supported from 2026-09-11; Article 15 voluntary reporting is not in the initial platform release. https://www.enisa.europa.eu/topics/product-security/vulnerability-services/eu-incident-response-and-cyber-crisis-management/single-reporting-platform-srp/frequently-asked-questions ; https://www.enisa.europa.eu/sites/default/files/2026-11/SRP%20-%20User%20Manual%20-%20ARs%20v1.3.pdf
6. EUR-Lex CRA record still presents the legal act with consolidated/current version date 2024-11-20. The CRA’s Article 14 application date is 2026-09-11 and general application date is 2027-12-11. This limited search did not confirm a new CRA amendment/corrigendum after the previously tracked 2026-10-09 Slovenian corrigendum. This is not an exhaustive procedure-file audit. https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847
7. Commission’s general CRA guidance press-release page remains dated 2026-07-27. Separately, the Commission conformity-assessment FAQ publication on 2026-12-11 is a new official supporting document, not a revision of the general guidance. https://digital-strategy.ec.europa.eu/en/news/commission-publishes-new-guidance-support-businesses-implementation-cyber-resilience-act

## Version/date delta

| Publisher/document | Previous project record | Current official listing | Delta status |
|---|---|---|---|
| Commission conformity assessment FAQ | Not recorded | Published 2026-12-11 | New publication; PDF inaccessible, content UNVERIFIED |
| TI MSPM0G G-Series TRM SLAU846 | Rev F, 2026-11-05 | Rev G, 2026-12-09 | Catalogue revision confirmed; detailed content diff UNVERIFIED |
| ST ES0677 (STM32C5 family) | Not recorded | Rev 2.0, 2026-12-09 | Newer catalogue entry; PDF contents UNVERIFIED |
| ST RM0514 / ES0656 / ES0657 (STM32G5) | v1.0, 2026-10-28 | Same v1.0, 2026-10-28 | No catalogue revision change observed |
| ENISA SRP FAQ | 2026-10-15 | 2026-10-15 | No new update observed |
| ENISA AR Manual | v1.3, Nov 2026 | v1.3, Nov 2026; page updated 2026-11-04 | No new revision observed |
| Commission general CRA guidance | 2026-07-27 | 2026-07-27 | No new general-guidance revision observed |
| Regulation (EU) 2024/2847 | Current version date 2024-11-20 | Same displayed current version | No new CRA amendment confirmed in limited search |

## CRA / servo-drive impact assessment

| Finding | CRA reference | Servo-drive HW/FW block | Suggested verification ID | Impact |
|---|---|---|---|---|
| New conformity-assessment FAQ publication | CRA Chapter IV, Articles 32–51; exact FAQ interpretation pending PDF | Conformity route, technical file, production control, evidence package | TST-CA-01 (planned; NOT_RUN) | Potentially high process impact; substantive requirement UNVERIFIED |
| TI G-Series TRM Rev G | CRA Annex I Part I/II only if selected device/function is relevant | MCU peripheral configuration, boot/update, memory/crypto/debug | TST-MCU-ERR-02 (NOT_RUN) | Medium investigation priority; Rev G content delta UNVERIFIED |
| ST ES0677 Rev 2 | CRA Annex I Part I/II only if exact MCU belongs to listed C5 family | Silicon errata review, secure boot/flash/debug/peripheral blocks | TST-MCU-ERR-02 (NOT_RUN) | Conditional; not applicable absent exact part identity |
| No newer G5 catalogue version | No change established | G5 reference-only evidence set | TST-MCU-ERR-02 (NOT_RUN) | No new delta demonstrated |

Do not translate a document catalogue revision into a claim that a security defect was added/fixed. No test was executed. All test statuses remain NOT_RUN.

## Unverified / blocked

- Commission conformity-assessment FAQ original PDF was not accessible through the official download endpoint during this review; exact title page metadata, revision, question numbering and substantive content remain UNVERIFIED.
- TI SLAU846 Rev G PDF was not retrievable through the browser fetch path; full Rev F-to-G text diff and changed register sections remain UNVERIFIED.
- ST ES0677 Rev 2 PDF contents, errata identifiers, affected silicon revisions and workarounds remain UNVERIFIED.
- Exact STM32 order code, silicon revision, SFSP version, drive SKU, BOM/SBOM, firmware architecture and product expected-use period remain unavailable.
- Therefore product applicability, product risk, MCU feature availability, CRA classification and selected errata relevance remain UNVERIFIED.
- TST-CA-01 is planned only; TST-MCU-ERR-02 and all existing tests remain NOT_RUN. No PASS is claimed.

## GitHub and scope controls

- Target branch: `cra-project-foundation`; baseline head: `ae505cc33ff2d936ddbef4a879c26add079797a5`.
- Documentation/evidence-only update. research_archive is not modified.
- main.py, Gemini prompts, execution flow, production workflows and main branch are not modified. No merge, PR merge, CI run or hardware test is performed.
- New source IDs: SRC-CRA-20261214-001~004.
- New claim IDs: CLM-CRA-20261214-001~004. Claims about uninspected PDF content are explicitly UNVERIFIED.
- New planned test: TST-CA-01 (NOT_RUN); existing TST-MCU-ERR-02 remains NOT_RUN.


## Weekly official source watch — 2026-12-21
See [CRA Official Source Watch 2026-12-21](CRA_OFFICIAL_SOURCE_WATCH_2026-12-21.md). New observations: TI SLAU846G official PDF title page states revised December 2026; ST ES0596 v11.0 dated 2026-12-15 and SA0094 v1.0 dated 2026-12-07 appear in ST official catalogues; Commission conformity-assessment FAQ published 2026-12-11 but PDF contents remain UNVERIFIED. ENISA retrieval was blocked; no-change status UNVERIFIED. Product applicability UNVERIFIED; tests NOT_RUN.