# Financial Deal Review Pipeline

https://vks1947.github.io/financial_deal_review/

Static GitHub Pages documentation for a Lyzr SuperFlow prototype that reviews synthetic financial deal documents.

## What the site documents
Refer to index.html
- Conservative intake classification: `loan`, `insurance`, `investment`, or `unknown`.
- Dedicated term-extraction, compliance, and risk agents for each deal type.
- Separate RAG knowledge bases for the three synthetic compliance rulesets.
- Human review for unknown, critical, high-risk, and conditionally routed cases.
- A coordinator that routes cases only. It does not make a transaction, underwriting, insurance-binding, or investment decision.

## Companion files

The Lyzr rulesets and synthetic test PDFs remain in the parent project workspace:

- `loan_ruleset_kb.txt`
- `insurance_ruleset_kb.txt`
- `investment_ruleset_kb.txt`
- `financial_deal_review_test_pdfs/`

## Safety note

This is a training demonstration. The documents, rules, and outcomes are synthetic and must not be used as legal, regulatory, financial, underwriting, or investment advice.
