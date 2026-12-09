# Cycloid

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Cycloid is a unified Internal Developer Portal & Platform combining self-service Service Catalogs (Stacks and StackForms), Infrastructure as Code orchestration, multi-cloud asset inventory (Asset Inventory and InfraView), CI/CD pipeline centralization, FinOps and GreenOps cost / carbon dashboards, RBAC governance, and an MCP server for natural-language interaction. Cycloid exposes a public HTTP REST API at http-api.cycloid.io for programmatic management of organizations, projects, environments, stacks, pipelines, credentials, config repositories, and cloud cost dashboards. Authentication is via API key or OAuth2 with token refresh; the canonical Swagger / Redoc reference is published at docs.cycloid.io.

**Areas:** Asset Inventory · CI/CD · Cloud Cost Management · Cloud Management · Developer Experience · Developer Tools · DevOps · FinOps · GitOps · Green Ops · Infrastructure as Code · Internal Developer Platform

## Cycloid on APIs.io

Everything profiled for Cycloid is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/cycloid/](https://apis.io/providers/cycloid/)** — or go straight to one of the APIs or properties below.

### APIs (60)

- [Cycloid Organizations API](https://apis.io/apis/cycloid/cycloid-organizations-api/) — Manage organizations, members, teams, and events.
- [Cycloid Admin API](https://apis.io/apis/cycloid/cycloid-admin-api/) — Instance administration, available on the root organization to its admins only.
- [Cycloid Appearance API](https://apis.io/apis/cycloid/cycloid-appearance-api/) — The Appearance API from Cycloid — 2 operation(s) for appearance.
- [Cycloid Authentications API](https://apis.io/apis/cycloid/cycloid-authentications-api/) — The Authentications API from Cycloid — 2 operation(s) for authentications.
- [Cycloid Cloud providers API](https://apis.io/apis/cycloid/cycloid-cloud-providers-api/) — The Cloud providers API from Cycloid — 1 operation(s) for cloud providers.
- [Cycloid Code Generation API](https://apis.io/apis/cycloid/cycloid-code-generation-api/) — The Code Generation API from Cycloid — 8 operation(s) for code generation.
- [Cycloid Component Pipeline Resources API](https://apis.io/apis/cycloid/cycloid-component-pipeline-resources-api/) — Operations on the resources of a pipeline in a component
- [Cycloid Component Pipeline Resources Versions API](https://apis.io/apis/cycloid/cycloid-component-pipeline-resources-versions-api/) — Operations on the versions of a resource in a pipeline
- [Cycloid Component pipelines API](https://apis.io/apis/cycloid/cycloid-component-pipelines-api/) — Operations on the pipelines of a component
- [Cycloid Component Pipelines Jobs API](https://apis.io/apis/cycloid/cycloid-component-pipelines-jobs-api/) — Operations on the jobs of a pipeline in a component
- [Cycloid Component Pipelines Jobs Builds API](https://apis.io/apis/cycloid/cycloid-component-pipelines-jobs-builds-api/) — Operations on the builds of a job in a pipeline
- [Cycloid Cost Estimation API](https://apis.io/apis/cycloid/cycloid-cost-estimation-api/) — Operations related to estimating cost of infrastructure.
- [Cycloid Cycloid API](https://apis.io/apis/cycloid/cycloid-cycloid-api/) — Operation related to Cycloid's application.
- [Cycloid Environment pipelines API](https://apis.io/apis/cycloid/cycloid-environment-pipelines-api/) — The Environment pipelines API from Cycloid — 1 operation(s) for environment pipelines.
- [Cycloid Organization API keys API](https://apis.io/apis/cycloid/cycloid-organization-api-keys-api/) — The Organization API keys API from Cycloid — 2 operation(s) for organization api keys.
- [Cycloid Organization Appearances API](https://apis.io/apis/cycloid/cycloid-organization-appearances-api/) — The Organization Appearances API from Cycloid — 2 operation(s) for organization appearances.
- [Cycloid Organization Authentications API](https://apis.io/apis/cycloid/cycloid-organization-authentications-api/) — The Organization Authentications API from Cycloid — 2 operation(s) for organization authentications.
- [Cycloid Organization Children API](https://apis.io/apis/cycloid/cycloid-organization-children-api/) — Operations on the children of an organization
- [Cycloid Organization Cloud Accounts API](https://apis.io/apis/cycloid/cycloid-organization-cloud-accounts-api/) — The Organization Cloud Accounts API from Cycloid — 7 operation(s) for organization cloud accounts.
- [Cycloid Organization Cloud Cost Management Accounts API](https://apis.io/apis/cycloid/cycloid-organization-cloud-cost-management-accounts-api/) — The Organization Cloud Cost Management Accounts API from Cycloid — 2 operation(s) for organization cloud cost management accounts.
- [Cycloid Organization Cloud Cost Management API](https://apis.io/apis/cycloid/cycloid-organization-cloud-cost-management-api/) — The Organization Cloud Cost Management API from Cycloid — 1 operation(s) for organization cloud cost management.
- [Cycloid Organization Cloud Cost Management Dashboard API](https://apis.io/apis/cycloid/cycloid-organization-cloud-cost-management-dashboard-api/) — The Organization Cloud Cost Management Dashboard API from Cycloid — 1 operation(s) for organization cloud cost management dashboard.
- [Cycloid Organization Cloud Cost Management filter vaules API](https://apis.io/apis/cycloid/cycloid-organization-cloud-cost-management-filter-vaules-api/) — The Organization Cloud Cost Management filter vaules API from Cycloid — 1 operation(s) for organization cloud cost management filter vaules.
- [Cycloid Organization Cloud Cost Management Projects Dashboard API](https://apis.io/apis/cycloid/cycloid-organization-cloud-cost-management-projects-dashboard-api/) — The Organization Cloud Cost Management Projects Dashboard API from Cycloid — 1 operation(s) for organization cloud cost management projects dashboard.
- [Cycloid Organization Cloud Cost Management Provider Details API](https://apis.io/apis/cycloid/cycloid-organization-cloud-cost-management-provider-details-api/) — The Organization Cloud Cost Management Provider Details API from Cycloid — 1 operation(s) for organization cloud cost management provider details.
- [Cycloid Organization Cloud Cost Management Provider Histograms API](https://apis.io/apis/cycloid/cycloid-organization-cloud-cost-management-provider-histograms-api/) — The Organization Cloud Cost Management Provider Histograms API from Cycloid — 2 operation(s) for organization cloud cost management provider histograms.
- [Cycloid Organization Cloud Cost Management Tag Mappings API](https://apis.io/apis/cycloid/cycloid-organization-cloud-cost-management-tag-mappings-api/) — The Organization Cloud Cost Management Tag Mappings API from Cycloid — 1 operation(s) for organization cloud cost management tag mappings.
- [Cycloid Organization components API](https://apis.io/apis/cycloid/cycloid-organization-components-api/) — Operations on the components of an organization
- [Cycloid Organization Config Repositories API](https://apis.io/apis/cycloid/cycloid-organization-config-repositories-api/) — The Organization Config Repositories API from Cycloid — 3 operation(s) for organization config repositories.
- [Cycloid Organization Credentials API](https://apis.io/apis/cycloid/cycloid-organization-credentials-api/) — The Organization Credentials API from Cycloid — 4 operation(s) for organization credentials.
- [Cycloid Organization Environment Types API](https://apis.io/apis/cycloid/cycloid-organization-environment-types-api/) — The Organization Environment Types API from Cycloid — 3 operation(s) for organization environment types.
- [Cycloid Organization Environments API](https://apis.io/apis/cycloid/cycloid-organization-environments-api/) — Operations to perform on an environment associated to a project of an organization.
- [Cycloid Organization External Backends API](https://apis.io/apis/cycloid/cycloid-organization-external-backends-api/) — The Organization External Backends API from Cycloid — 3 operation(s) for organization external backends.
- [Cycloid Organization Forms API](https://apis.io/apis/cycloid/cycloid-organization-forms-api/) — The Organization Forms API from Cycloid — 3 operation(s) for organization forms.
- [Cycloid Organization Infrastructure API](https://apis.io/apis/cycloid/cycloid-organization-infrastructure-api/) — Operations on the infrastructure of an organization
- [Cycloid Organization Infrastructure Policies API](https://apis.io/apis/cycloid/cycloid-organization-infrastructure-policies-api/) — Operations on the infrastructure policies of an organization
- [Cycloid Organization Inventory API](https://apis.io/apis/cycloid/cycloid-organization-inventory-api/) — The Organization Inventory API from Cycloid — 10 operation(s) for organization inventory.
- [Cycloid Organization Inventory Plan API](https://apis.io/apis/cycloid/cycloid-organization-inventory-plan-api/) — The Organization Inventory Plan API from Cycloid — 1 operation(s) for organization inventory plan.
- [Cycloid Organization KPIs API](https://apis.io/apis/cycloid/cycloid-organization-kpis-api/) — Operations on KPIs of an organization
- [Cycloid Organization licence API](https://apis.io/apis/cycloid/cycloid-organization-licence-api/) — The Organization licence API from Cycloid — 1 operation(s) for organization licence.
- [Cycloid Organization Logs API](https://apis.io/apis/cycloid/cycloid-organization-logs-api/) — Operations on the logs of a project
- [Cycloid Organization members API](https://apis.io/apis/cycloid/cycloid-organization-members-api/) — Operations for members of an organization.
- [Cycloid Organization naming rules API](https://apis.io/apis/cycloid/cycloid-organization-naming-rules-api/) — The Organization naming rules API from Cycloid — 1 operation(s) for organization naming rules.
- [Cycloid Organization OIDC Group Mappings API](https://apis.io/apis/cycloid/cycloid-organization-oidc-group-mappings-api/) — Operations for OIDC group mappings of an organization.
- [Cycloid Organization pipelines API](https://apis.io/apis/cycloid/cycloid-organization-pipelines-api/) — The Organization pipelines API from Cycloid — 1 operation(s) for organization pipelines.
- [Cycloid Organization Plugin Managers API](https://apis.io/apis/cycloid/cycloid-organization-plugin-managers-api/) — The Organization Plugin Managers API from Cycloid — 2 operation(s) for organization plugin managers.
- [Cycloid Organization Plugins API](https://apis.io/apis/cycloid/cycloid-organization-plugins-api/) — The Organization Plugins API from Cycloid — 21 operation(s) for organization plugins.
- [Cycloid Organization projects API](https://apis.io/apis/cycloid/cycloid-organization-projects-api/) — Operations for projects which belong to an organization.
- [Cycloid Organization Roles API](https://apis.io/apis/cycloid/cycloid-organization-roles-api/) — The Organization Roles API from Cycloid — 2 operation(s) for organization roles.
- [Cycloid Organization Service Catalog Sources API](https://apis.io/apis/cycloid/cycloid-organization-service-catalog-sources-api/) — The Organization Service Catalog Sources API from Cycloid — 6 operation(s) for organization service catalog sources.
- [Cycloid Organization Subscriptions API](https://apis.io/apis/cycloid/cycloid-organization-subscriptions-api/) — Operations on the subscriptions
- [Cycloid Organization team members API](https://apis.io/apis/cycloid/cycloid-organization-team-members-api/) — The Organization team members API from Cycloid — 2 operation(s) for organization team members.
- [Cycloid Organization teams API](https://apis.io/apis/cycloid/cycloid-organization-teams-api/) — Operations for teams which belong to an organization.
- [Cycloid Organization workers API](https://apis.io/apis/cycloid/cycloid-organization-workers-api/) — The Organization workers API from Cycloid — 1 operation(s) for organization workers.
- [Cycloid Policies API](https://apis.io/apis/cycloid/cycloid-policies-api/) — The Policies API from Cycloid — 1 operation(s) for policies.
- [Cycloid Project KPIs API](https://apis.io/apis/cycloid/cycloid-project-kpis-api/) — Operations on KPIs of an organization
- [Cycloid Project pipelines API](https://apis.io/apis/cycloid/cycloid-project-pipelines-api/) — The Project pipelines API from Cycloid — 1 operation(s) for project pipelines.
- [Cycloid SAML2 API](https://apis.io/apis/cycloid/cycloid-saml2-api/) — The SAML2 API from Cycloid — 2 operation(s) for saml2.
- [Cycloid Service catalogs API](https://apis.io/apis/cycloid/cycloid-service-catalogs-api/) — The Service catalogs API from Cycloid — 10 operation(s) for service catalogs.
- [Cycloid User API](https://apis.io/apis/cycloid/cycloid-user-api/) — Operations for the authenticated user.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [MCP Server](https://apis.io/servers/cycloid/mcp-server/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Cycloid Agentic Access](https://apis.io/agentic-access/cycloid/cycloid-agentic-access/)

#### JSON Schema (158)

The data models the API reads and writes.

- [User of the instance](https://apis.io/schemas/cycloid/cycloid-admin-user/)
- [API key](https://apis.io/schemas/cycloid/cycloid-apikey/)
- [AppConfiguration](https://apis.io/schemas/cycloid/cycloid-app-configuration/)
- [AppVersion](https://apis.io/schemas/cycloid/cycloid-app-version/)
- [Appearance](https://apis.io/schemas/cycloid/cycloid-appearance/)
- [AuthenticationWrapper](https://apis.io/schemas/cycloid/cycloid-authentication/)
- [AWS Infrastructure Instance Resource](https://apis.io/schemas/cycloid/cycloid-awsinfrastructure-resource-instance/)
- [AWS Infrastructure security group Resource](https://apis.io/schemas/cycloid/cycloid-awsinfrastructure-resource-security-group/)
- [AWS Infrastructure snapshot Resource](https://apis.io/schemas/cycloid/cycloid-awsinfrastructure-resource-snapshot/)
- [AWS Infrastructure subnet Resource](https://apis.io/schemas/cycloid/cycloid-awsinfrastructure-resource-subnet/)
- [AWS Infrastructure volume Resource](https://apis.io/schemas/cycloid/cycloid-awsinfrastructure-resource-volume/)
- [AWS Infrastructure Resources Aggregation](https://apis.io/schemas/cycloid/cycloid-awsinfrastructure-resources-aggregation/)
- [Bare Credential](https://apis.io/schemas/cycloid/cycloid-bare-credential/)
- [Build](https://apis.io/schemas/cycloid/cycloid-build/)
- [BuildInputsOutputs](https://apis.io/schemas/cycloid/cycloid-build-inputs-outputs/)
- [CheckReport](https://apis.io/schemas/cycloid/cycloid-check-report/)
- [CIVersion](https://apis.io/schemas/cycloid/cycloid-civersion/)
- [ClearTaskCache](https://apis.io/schemas/cycloid/cycloid-clear-task-cache/)
- [CliVersion](https://apis.io/schemas/cycloid/cycloid-cli-version/)
- [Cloud Account](https://apis.io/schemas/cycloid/cycloid-cloud-account/)
- [Cloud Account Detail](https://apis.io/schemas/cycloid/cycloid-cloud-account-detail/)
- [CloudCostManagementDashboard](https://apis.io/schemas/cycloid/cycloid-cloud-cost-management-dashboard/)
- [CloudCostManagementFilterValues](https://apis.io/schemas/cycloid/cycloid-cloud-cost-management-filter-values/)
- [CloudCostManagementHistogram](https://apis.io/schemas/cycloid/cycloid-cloud-cost-management-histogram/)
- [CloudCostManagementLinkedAccount](https://apis.io/schemas/cycloid/cycloid-cloud-cost-management-linked-account/)
- …and 133 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Cycloid Context](https://apis.io/jsonld/cycloid/cycloid-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Cycloid Vocabulary](https://apis.io/vocabularies/cycloid/cycloid-vocabulary/)

#### Collections (17)

Postman and Open Collection request collections.

- [Cycloid HTTP API](https://apis.io/collections/cycloid/open-cycloid-api/)
- [Cycloid HTTP CloudCost API](https://apis.io/collections/cycloid/open-cycloid-cloudcost-api/)
- [Cycloid HTTP CloudCost ConfigRepositories API](https://apis.io/collections/cycloid/open-cycloid-configrepositories-api/)
- [Cycloid HTTP CloudCost Credentials API](https://apis.io/collections/cycloid/open-cycloid-credentials-api/)
- [Cycloid HTTP CloudCost Inventory API](https://apis.io/collections/cycloid/open-cycloid-inventory-api/)
- [Cycloid HTTP CloudCost Organizations API](https://apis.io/collections/cycloid/open-cycloid-organizations-api/)
- [Cycloid HTTP CloudCost Pipelines API](https://apis.io/collections/cycloid/open-cycloid-pipelines-api/)
- [Cycloid HTTP CloudCost Projects API](https://apis.io/collections/cycloid/open-cycloid-projects-api/)
- [Cycloid HTTP CloudCost ServiceCatalogs API](https://apis.io/collections/cycloid/open-cycloid-servicecatalogs-api/)
- [Cycloid HTTP CloudCost API](https://apis.io/collections/cycloid/postman-cycloid-cloudcost-api/)
- [Cycloid HTTP CloudCost ConfigRepositories API](https://apis.io/collections/cycloid/postman-cycloid-configrepositories-api/)
- [Cycloid HTTP CloudCost Credentials API](https://apis.io/collections/cycloid/postman-cycloid-credentials-api/)
- [Cycloid HTTP CloudCost Inventory API](https://apis.io/collections/cycloid/postman-cycloid-inventory-api/)
- [Cycloid HTTP CloudCost Organizations API](https://apis.io/collections/cycloid/postman-cycloid-organizations-api/)
- [Cycloid HTTP CloudCost Pipelines API](https://apis.io/collections/cycloid/postman-cycloid-pipelines-api/)
- [Cycloid HTTP CloudCost Projects API](https://apis.io/collections/cycloid/postman-cycloid-projects-api/)
- [Cycloid HTTP CloudCost ServiceCatalogs API](https://apis.io/collections/cycloid/postman-cycloid-servicecatalogs-api/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Cycloid User Api Certification Overlay](https://apis.io/overlays/cycloid/cycloid-user-api-certification-overlay/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [Cycloid — api rules](https://apis.io/rules/cycloid/cycloid-api-rules/)
- [Cycloid — jsonschema rules](https://apis.io/rules/cycloid/cycloid-jsonschema-spectral-rules/)
- [Cycloid API Rules](https://apis.io/rules/cycloid/cycloid-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Cycloid Authentication](https://apis.io/security/cycloid/cycloid-authentication/)
- [Cycloid Domain Security](https://apis.io/security/cycloid/cycloid-domain-security/)
- [Cycloid Trust Center](https://apis.io/security/cycloid/cycloid-trust-center/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Cycloid Scopes](https://apis.io/scopes/cycloid/cycloid-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Cycloid Plans Pricing](https://apis.io/plans/cycloid/cycloid-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Cycloid Rate Limits](https://apis.io/rate-limits/cycloid/cycloid-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Cycloid Finops](https://apis.io/finops/cycloid/cycloid-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.cycloid.io)
- [Documentation](https://docs.cycloid.io)
- [Getting started](https://docs.cycloid.io/reference/credentials/quickstart)
- [API reference](https://docs.cycloid.io/reference)
- [Pricing](https://www.cycloid.io/pricing)
- [Compliance](https://app.drata.com/trust/20399cf5-666d-4f4f-ac08-2ed667c26bde)
- [Terms of service](https://www.cycloid.io/legal-notice/)
- [GitHub](https://github.com/cycloidio)
- [Status](https://status.cycloid.io)

## API Evangelist rating

**Kin Score 44.0** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 67.7 |
| Contract governance | 27.3 |
| Operational transparency | 26.2 |
| Developer ergonomics | 13.1 |
| Access clarity | 31.9 |

**Agent readiness 37.2** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 25.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/cycloid/](https://apis.io/providers/cycloid/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Cycloid: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/cycloid/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
