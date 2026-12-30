## Tasks

- [x] 1.1 Create OpenSpec change `t3-doctor-projects-read` updating the `Authenticated doctor` scenario to read projects via the projects API (`/api/projects`) and validate with `openspec validate t3-doctor-projects-read --strict`.
- [x] 2.1 Update readiness test fixtures and tests in `repos/arashi` for `GET /api/projects`, including focused regression coverage when delegated-task threads (`thread:delegated-task:command%3Amcp%3A...`) exist on the server.
- [x] 2.2 Switch checkout project discovery in `repos/arashi/src/lib/t3-readiness.ts` from `GET /api/orchestration/shell` to `GET /api/projects` with strict envelope and project validation.
- [x] 2.3 Run full `arashi` validation (`format:check`, `lint`, `typecheck`, `test`, `contract:check`, `completion:check`, `build`) and verify checkout-scoped `aw doctor --t3 --t3-authenticated --path <checkout>` live on local T3 `v0.1.18` (registered and disposable unregistered checkouts) with zero leaked sessions.
- [x] 3.1 Update Compatibility and Validation matrix in `repos/arashi-docs/docs/workflows/t3-code.md` with live `v0.1.18` and Windows CI evidence and run `pnpm validate`.
- [x] 4.1 Run `arashi-arashi` validation (`openspec validate --all --strict`, `format:check`, `typecheck`, `test`, `contracts:check`), self-review all diffs, and obtain an independent review.
