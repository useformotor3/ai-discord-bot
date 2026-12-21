# CRA Official Source Watch — 2026-12-21

## Scope and method
Official publisher pages and primary-document metadata were checked for EUR-Lex CRA legislation/corrigenda, Commission CRA guidance/FAQs, ENISA SRP material, ST STM32 security collateral and TI MSPM0 collateral. Search snippets were treated only as discovery; substantive document changes are not claimed unless the primary document itself was opened.

## Confirmed observations

1. **TI SLAU846** — *MSPM0 G-Series 80-MHz Microcontrollers Technical Reference Manual*, literature number **SLAU846G**, current PDF title page states “JUNE 2023 – REVISED DECEMBER 2026”. Official PDF: https://www.ti.com/lit/ug/slau846g/slau846g.pdf . The PDF was opened; title page and revision string confirmed. Prior record was Rev F / 2026-11-05. Exact Rev F→G change list and changed security-related registers remain **UNVERIFIED**; do not infer any technical change from the revision increase. Manual describes generic G-series features and directs device-specific details to the data sheet. Potential trace: TST-MCU-ERR-02, TST-SFI-01/02, TST-NVM-01~03 — all NOT_RUN.

2. **ST ES0596** — ST official high-performance STM32 documentation listing displays *ES0596 STM32H7Rxx/7Sxx device errata*, **version 11.0**, latest update **2026-12-15**. Official catalogue: https://www.st.com/en/microcontrollers-microprocessors/stm32-high-performance-mcus/documentation.html . Errata IDs, affected silicon revisions, workarounds and security relevance have not been extracted from Rev 11 PDF: **UNVERIFIED**. Applicability to the drive is **UNVERIFIED**.

3. **ST SA0094** — ST official STM32 programmer documentation search result lists *SA0094 STM32CubeProgrammer security for STM32C5 series*, version 1.0, latest update **2026-12-07**. Official catalogue: https://www.st.com/en/development-tools/stm32-programmers/documentation.html . Full advisory PDF and affected versions/mitigation have not yet been examined. Do not infer a product vulnerability or applicability.

4. **European Commission conformity-assessment FAQ** — official Commission page confirms publication **2026-12-11** and provides a download link: https://digital-strategy.ec.europa.eu/en/library/frequently-asked-questions-implementation-conformity-assessment-regime-under-cyber-resilience-act . Download endpoint: https://ec.europa.eu/newsroom/dae/redirection/document/136393 . PDF could not be opened in this run; document version, exact Q numbers and substantive interpretation of CRA Articles 32–51 remain **UNVERIFIED**.

## Other scope checks
- EUR-Lex CRA page displays current consolidated version date 2024-11-20: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R2847 . Search surfaced corrigendum R(07), OJ L 2026/90667, 2026-08-06 (German language; does not concern English version): https://eur-lex.europa.eu/eli/reg/2024/2847/corrigendum/2026-08-06/oj . No later CRA amendment/corrigendum was confirmed in this limited search; not an exhaustive legislative-procedure audit.
- Commission general CRA guidance remains listed as published 2026-07-27: https://digital-strategy.ec.europa.eu/en/news/commission-publishes-new-guidance-support-businesses-implementation-cyber-resilience-act .
- ENISA SRP FAQ / AR User Manual: no new version confirmed in this run; ENISA site access was blocked by the retrieval layer, so no-change status is **UNVERIFIED**.
- ST ES0677 remains listed as Rev 2.0 / 2026-12-09; not reopened at PDF level in this run.
- TI MSPM0 datasheets, G/L errata, L-series TRM and SLAAE29: no primary-document delta established in this run.

## Impact assessment
- Commission FAQ may clarify conformity-assessment actors/procedures under Articles 32–51, but no substantive interpretation is asserted before PDF inspection. Planned TST-CA-01 remains NOT_RUN.
- Conditional MCU review: TI SLAU846G and ST ES0596 v11.0 may affect boot/debug/flash/peripheral/errata review only if exact device identity and silicon revision match. No project MCU match is known.
- ST SA0094 should be reviewed for STM32CubeProgrammer secure programming/SFI process impact; no affected version or mitigation is asserted.
- No tests were executed. TST-CA-01, TST-MCU-ERR-02, TST-SFI-01/02 and TST-NVM-01~03 remain NOT_RUN.

## Unverified constraints
Product SKU, exact ST MCU ordering code, silicon revision, SFSP/toolchain versions, BOM/SBOM, EU/EEA supply boundary and economic-operator roles remain unavailable. Product-level CRA classification, MCU feature availability, risk rating and errata applicability remain **UNVERIFIED**.

## GitHub scope controls
Documentation-only update on `cra-project-foundation`. Do not modify research_archive, main.py, Gemini prompts, execution flow, production workflows or main branch. No merge, PR merge, CI or hardware tests.
New sources: SRC-CRA-20261221-001~004.
New claims: CLM-CRA-20261221-001~004.
Planned test TST-CA-01 remains NOT_RUN.
