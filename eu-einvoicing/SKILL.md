---
name: eu-einvoicing
description: Build, validate, auto-fix, and export compliant European EN 16931 electronic invoices (German XRechnung 3.0, French Factur-X 1.07 ISO 19005-3 PDF/A-3b, Belgian Peppol BIS 3.0, Polish KSeF FA(3)), verify 9-country EU VAT and Peppol EAS check digits offline, and map invoices to DATEV EXTF and French FEC accounting ledgers.
---

# European EN 16931 E-Invoicing & PDF/A-3b Compliance

Equips Claude to implement, audit, repair, and convert European structured B2B and B2G electronic invoices across national mandates (Germany's Jan 1, 2027 `§ 14 UStG` cutoff, Belgium's `Peppol 0208` mandate, France's `Factur-X` 2026/2027 reform, Poland's `KSeF FA(3)`, Italy's `FatturaPA`, and Spain's `Facturae`).

## When to Use This Skill

- Generating or debugging OASIS UBL 2.1, UN/CEFACT Cross-Industry Invoice (CII), or hybrid Factur-X / ZUGFeRD `ISO 19005-3 PDF/A-3b` files
- Fixing Schematron rejections (`BR-CO-15` cent-rounding drift, `BR-DE-21` legacy XRechnung CustomizationID, `PEPPOL-EN16931-R008` empty XML tags, or missing CII `currencyID` attributes)
- Verifying European VAT IDs, French 14-digit SIRET, Belgian 10-digit KBO/BCE (`EAS 0208`), Polish NIP, Italian Partita IVA, German `USt-IdNr.` / B2G `Leitweg-ID`, and SEPA IBAN Mod-97-10 check digits offline
- Checking hybrid PDF invoices for Business Email Compromise (BEC) IBAN discrepancies between visible PDF text and the embedded `/AF` XML payment node (`BT-84`)
- Converting batches of e-invoice XMLs into German DATEV `EXTF` v700 `Buchungsstapel` (`SKR03`/`SKR04`), French DGFiP `FEC` (18-column PCG), or Excel `.CSV` line-item tables

## What This Skill Does

1. **Enforces Exact-Cent EN 16931 Monetary Math (`BR-CO-10` to `BR-CO-16`)**:
   - Computes `BT-131` Line Net = `round2(BT-129 Quantity * BT-146 Unit Net Price / BaseQuantity + Charges - Allowances)`.
   - Groups `BG-23` VAT subtotals by `(CategoryCode, Rate)` and calculates `BT-117 = round2(BT-116 * Rate / 100)` at the category level (never by summing per-line rounded VAT).
   - Ensures UN/CEFACT CII `<ram:TaxTotalAmount currencyID="EUR">` carries `@currencyID` while sibling summation elements omit it.

2. **Applies National Statutory Rules & Peppol EAS Routing**:
   - **Germany (`XRechnung 3.0` / `ZUGFeRD 2.4`)**: Uses `urn:cen.eu:en16931:2017#compliant#urn:xeinkauf.de:kosit:xrechnung_3.0`, enforces mandatory `BT-10` BuyerReference (ISO 7064 Mod 97-10 `Leitweg-ID` for B2G `EAS 0204`), `BG-6` Seller Contact (`BT-41`, `BT-42`, `BT-43`), and `BG-16` Payment Means.
   - **Belgium (`Peppol BIS 3.0`)**: Uses `schemeID="0208"` with the 10-digit KBO/BCE number **without** `"BE"` in `<cbc:EndpointID>`, while keeping `"BE0403170701"` in `BT-31` `<cbc:CompanyID>`.
   - **France (`Factur-X 1.07`)**: Routes via `EAS 0225` (9-digit SIREN) or `EAS 0009` (14-digit SIRET Luhn, including La Poste `356000000` Mod-5 exception) and embeds `factur-x.xml` inside an `ISO 19005-3 PDF/A-3b` container (`/Catalog /AF`, `/AFRelationship /Alternative`, sRGB ICC `/OutputIntents`, embedded Unicode TrueType `FontFile2`, uncompressed `fx:` XMP RDF).
   - **Poland (`KSeF FA(3)`)**: Validates 10-digit NIP Mod-11 weights `[6,5,7,2,3,4,5,6,7]` (rejecting remainder `10`) and strips the `"PL"` prefix inside `<Podmiot1><DaneIdentyfikacyjne><NIP>`.

3. **Maps E-Invoices to Accounting Ledgers & Payment QR Codes**:
   - Generates EPC069-12 SEPA Credit Transfer QR (*GiroCode*) 12-line payloads (`BCD\n002\n1\nSCT\n...`).
   - Maps VAT buckets to DATEV `EXTF` v700 (`SKR03` `3400`/`8400` 19%, `3300`/`8300` 7%, `BU-Schlüssel` `9`/`8`/`19`) and balanced 18-column French DGFiP `FEC` (`401`/`411`, `606`/`706`, `44566`/`44571`).

## How to Use

### Basic Usage

```
Generate a KoSIT-compliant German XRechnung 3.0 UBL 2.1 XML invoice for 32 consulting hours at €120/h (19% VAT) with BuyerReference 04011000-1234512345-06 and verify every EN 16931 math rule.
```

### Advanced Usage

```
Audit all hybrid Factur-X / ZUGFeRD PDFs in ./invoices/:
1. Compare visible PDF IBAN and payable total against embedded /AF XML (BT-84 and BT-115)
2. Verify seller EU VAT and Peppol EndpointID check digits offline
3. Export a balanced DATEV EXTF v700 SKR03 Buchungsstapel CSV for inbound accounts payable
```

## Example

**User**: "Why is Belgian Peppol Access Point rejecting `<cbc:EndpointID schemeID=\"0208\">BE0403170701</cbc:EndpointID>`?"

**Output**:
```xml
<!-- FIXED: Peppol EAS 0208 requires the 10-digit KBO/BCE number WITHOUT "BE" (Mod-97 check: 97 - (04031707 mod 97) = 01). Keep "BE" only in PartyTaxScheme CompanyID: -->
<cac:AccountingCustomerParty>
  <cac:Party>
    <cbc:EndpointID schemeID="0208">0403170701</cbc:EndpointID>
    <cac:PartyTaxScheme>
      <cbc:CompanyID>BE0403170701</cbc:CompanyID>
      <cac:TaxScheme><cbc:ID>VAT</cbc:ID></cac:TaxScheme>
    </cac:PartyTaxScheme>
  </cac:Party>
</cac:AccountingCustomerParty>
```

**Inspired by:** CEN/TC 434 `EN 16931-1` specification, KoSIT XRechnung 3.0, FNFE-MPE Factur-X 1.07, OpenPeppol BIS Billing 3.0, and the open-source [eu-einvoice-skill](https://github.com/francis-lhj1994/eu-einvoice-skill) / [LevelPDF.com](https://levelpdf.com) zero-upload compliance suite.

## Tips

- Never emit empty tags like `<cbc:Note/>` or `<cbc:BuyerReference/>` in Peppol UBL — omit optional elements completely to satisfy `PEPPOL-EN16931-R008`.
- Support `BT-3` `InvoiceTypeCode` `380` (Commercial Invoice), `381` (Credit Note — reverse `S`/`H` in DATEV and Debit/Credit in FEC), `389` (Self-Billing / *Gutschrift*), and `326` (Partial Milestone Invoice / *Abschlagsrechnung*).
- For deterministic CLI or MCP validation without API keys, you can optionally run `npx -y github:francis-lhj1994/en16931-cli validate invoice.xml --fix` or connect `https://levelpdf.com/mcp`.

## Common Use Cases

- SaaS & ERP engineers adding German `01.01.2027` B2B e-invoice (`§ 14 UStG`), Belgian Peppol, French Factur-X, or Polish KSeF export pipelines
- Accounting & AP automation teams auditing inbound hybrid PDFs for IBAN manipulation and converting XML batches into DATEV `EXTF` or French `FEC`
- CI/CD pipelines validating invoice XML fixtures against EN 16931 Schematron rules before deployment
