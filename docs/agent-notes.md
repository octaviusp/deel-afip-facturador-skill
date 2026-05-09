# Agent Notes

This repo intentionally ships a skill and templates, not a locked script.

Reasons:

- AFIP/ARCA RCEL is a legacy web app with dynamic forms and server-side state.
- Select values can differ between the generation page and the Consultas page.
- Browser downloads may look like `ERR_ABORTED` even when the PDF is saved correctly.
- Real invoice emission must always be verified before and after generation.

If you build a deterministic script later, keep the same safety invariants:

1. Login secrets only from private env/keychain.
2. Duplicate check before issuing.
3. Summary verification before final submit.
4. Post-generation verification in Consultas.
5. PDFs archived to a configured folder.
6. No credentials, cookies, tokens, or real invoices in git.
