## Summary
<!-- What changed and why. -->

Closes #

## How it was tested
<!-- Commands you actually ran and their real results. -->
- [ ] `npm run lint`
- [ ] `npm run typecheck`
- [ ] `npm test`
- [ ] `npm run test:e2e`
- [ ] `npm run build`

## Contract
- [ ] No API change
- [ ] `openapi.json` regenerated (`npm run openapi:export`) and web follow-up linked

## Security and privacy checklist
- [ ] Agency data is scoped by the session agency (no ids from the request); cross-agency access returns 404 (tested)
- [ ] Role checks are correct; members only see their own records
- [ ] No sensitive data in logs, errors, audit metadata, URLs, prompts' cached parts or schemas
- [ ] Reads/writes of credential data are audited
- [ ] No real customer documents, identifiers or secrets in code, fixtures or this PR

## Notes, limitations, follow-ups
