# Hugo Moreira

**Applied AI Engineer | Security Researcher | Software Engineer | Open-Source Contributor**

I build and evaluate AI-powered software, contribute to open-source tooling, and develop public-interest technology. I’m based in Portland, Oregon, where my experience in housing services informs how I design tools around the information people need to act.

## Current work

- **Applied AI** — I integrate cloud and local models and build evaluation workflows that preserve artifacts and make results reproducible.
- **Security research** — I conduct AI-assisted security assessments and build defensive controls for application authorization, generated artifacts, and evaluation infrastructure.
- **Public-interest software** — I build Housing Navigator and explore how automation and accessible interfaces can improve access to public services.

## Security research

I find, prove and report vulnerabilities in open-source AI tooling, MCP servers and self-hosted web applications. Each finding goes to the maintainers privately, with a working proof of concept and a fix recommendation, and stays private until they publish.

### Published security advisories

Credited as reporter on each.

| Date | Project | Severity | Advisory | Vulnerability | Fixed in |
|---|---|---|---|---|---|
| 2026-12-21 | [nginx-ui](https://github.com/0xJacky/nginx-ui) | High | [GHSA-7r99-wr7v-mw9r](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-7r99-wr7v-mw9r) | A service token with `mcp:write` or `api:write` could make `nginx -t` load a file of its choice as root | 3.0.9 |
| 2026-12-21 | [nginx-ui](https://github.com/0xJacky/nginx-ui) | Medium | [GHSA-fpv9-q72v-fgrc](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-fpv9-q72v-fgrc) | A read-only `api:read` service token received plugin probe credentials from the site health check API | 3.0.9 |
| 2026-12-21 | [nginx-ui](https://github.com/0xJacky/nginx-ui) | Medium | [GHSA-8f3g-q7q2-4w6r](https://github.com/0xJacky/nginx-ui/security/advisories/GHSA-8f3g-q7q2-4w6r) | The node relay returned a child node's backup storage credentials to service tokens | 3.0.9 |
| 2026-12-20 | [obsidian-sync-mcp](https://github.com/es617/obsidian-sync-mcp) | High | [GHSA-pvcr-c8hh-6qh3](https://github.com/es617/obsidian-sync-mcp/security/advisories/GHSA-pvcr-c8hh-6qh3) | The password lockout did not cover the static Bearer route on `/mcp`, so the access token could be guessed without limit or log | 0.15.3 |

CVE numbers have been requested by the maintainers and will be added as they are assigned.

**In coordinated disclosure:** more than ten further reports are with maintainers and vendors through GitHub private vulnerability reporting, HackerOne and the Eclipse Foundation security team. Details stay private until each one is published.

### How I work

- **Variant and incomplete-fix analysis.** I read recent advisories and patches, then look for the same mistake in the code paths the fix did not cover.
- **Proof before report.** Each finding is reproduced in an isolated Docker lab on the latest release, with negative controls, a stand-alone proof-of-concept script and captured evidence.
- **Clear reports.** Root cause, affected versions, CVSS vector, CWE, impact, and a fix recommendation the maintainer can act on.
- **Scope.** Open-source code and my own lab installs only, coordinated disclosure, and AI assistance stated in every report.

## Open-source contributions

Through December 3, 2026, my GitHub profile showed **1,540 contributions** for the year. I opened **65 upstream pull requests across 44 public repositories** in 2026, including **37 merged**, **22 open**, and **6 closed without a merge**. My all-time public upstream record is **77 pull requests**, including **49 merged**. [GitHub contribution calendar](https://github.com/users/hugosmoreira/contributions?from=2026-01-01&to=2026-12-31) · [Public pull requests](https://github.com/search?q=is%3Apr+is%3Apublic+author%3Ahugosmoreira&type=pullrequests)

### Selected merged work

- **MCP TypeScript SDK** — Preserved exact OAuth resource identifiers through authorization and token requests, with regression coverage. [#2581](https://github.com/modelcontextprotocol/typescript-sdk/pull/2581)
- **AWS Labs Stickler** — Improved structured evaluation reports so rejected list elements show indexed comparison results aligned with scoring. [#364](https://github.com/awslabs/stickler/pull/364)
- **llm-d Router** — Added structured Helm configuration for inference scheduling plugins, with regression checks for gateway and standalone deployments. [#2620](https://github.com/llm-d/llm-d-router/pull/2620)
- **Google ADK Web** — Fixed premature form submissions when users press Enter to confirm text composed with an input method editor. [#471](https://github.com/google/adk-web/pull/471)
- **OpenBench** — Made evaluation analysis commands infer report formats from output filenames, with regression tests across Linux and Windows. [#169](https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/169) · [#174](https://github.com/lakshaychhaba0001-sys/openbench-ai/pull/174)
- **Microsoft PyRIT** — Built automatic backlinks from the Python API reference to examples in guides and notebooks. [#2282](https://github.com/microsoft/PyRIT/pull/2282)
- **Grafana Pathfinder** — Preserved step text when switching block types in the editor. [#1606](https://github.com/grafana/grafana-pathfinder-app/pull/1606)

Open proposals include compact prompt-schema export in Genkit and Ollama session restoration in kubectl-ai. [Genkit #5994](https://github.com/genkit-ai/genkit/pull/5994) · [kubectl-ai #683, draft](https://github.com/gke-labs/kubectl-ai/pull/683)

## Projects

- **Housing Navigator** — Independent directory for affordable housing, assistance programs, and waitlist updates in Oregon and Washington. [Live site](https://housingnavigator.us/) · [Source](https://github.com/hugosmoreira/HousingNavigator)
- **AI Model Benchmarking** — Reproducible Qwen3.8-27B inference comparisons across RTX 4090 and RTX 4070 Ti systems. [Data and methodology](https://github.com/hugosmoreira/qwen38-27b-multi-machine-benchmark-comparison)
- **Voxian.ai** — An AI-powered reading and accessibility project focused on interacting with documents.
- [SUG World Tour](https://www.sugworldtour.com/)

## Research interests

I research autonomous and multi-agent orchestration, integration through the Model Context Protocol (MCP), and AI red teaming. I’m also exploring post-quantum cybersecurity, cryptographic agility, and accessibility in AI-assisted public services.

## Technical expertise

- **Application engineering** — TypeScript, JavaScript, React, Next.js, Vite, Node.js, PostgreSQL, and Supabase
- **AI engineering** — Python, model APIs, local inference, MCP, structured outputs, and evaluation harnesses
- **Infrastructure and reliability** — Go contributions, Kubernetes and Helm, GitHub Actions, browser testing, and security regression tests

## Professional experience

**Home Forward, 2022–present** — Frontline housing assistance, enterprise application support, and public-sector technology.

**Web Studio Labs** — I run a software studio building client web and mobile applications, SaaS products, and AI integrations.

## Contact

For open-source collaboration or client projects, reach me through the studio or on X. [Web Studio Labs](https://webstudiolabs.com/) · [@hugooo](https://x.com/hugooo)
