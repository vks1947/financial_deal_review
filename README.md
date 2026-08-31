# Financial Deal Review Pipeline

Static GitHub Pages documentation for a Lyzr SuperFlow prototype that reviews synthetic financial deal documents.

## What the site documents

- Conservative intake classification: `loan`, `insurance`, `investment`, or `unknown`.
- Dedicated term-extraction, compliance, and risk agents for each deal type.
- Separate RAG knowledge bases for the three synthetic compliance rulesets.
- Human review for unknown, critical, high-risk, and conditionally routed cases.
- A coordinator that routes cases only. It does not make a transaction, underwriting, insurance-binding, or investment decision.

## Publish to GitHub Pages

1. Create a new GitHub repository, for example `financial-deal-review-pipeline`.
2. Upload the contents of this folder to the repository root, including `.github/workflows/deploy-pages.yml`.
3. Push to the `main` branch.
4. In GitHub, open **Settings → Pages** and confirm that the source is **GitHub Actions**.
5. The included workflow deploys the static site. The Pages URL appears in the workflow run and in the Pages settings once deployment finishes.

No build step or secrets are required.

## Companion files

The Lyzr rulesets and synthetic test PDFs remain in the parent project workspace:

- `loan_ruleset_kb.txt`
- `insurance_ruleset_kb.txt`
- `investment_ruleset_kb.txt`
- `financial_deal_review_test_pdfs/`

## Safety note

This is a training demonstration. The documents, rules, and outcomes are synthetic and must not be used as legal, regulatory, financial, underwriting, or investment advice.
