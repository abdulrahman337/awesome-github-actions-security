# Awesome GitHub Actions Security [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, research, incident write-ups and official guidance for securing and reviewing GitHub Actions workflows.

CI/CD pipelines run untrusted code, hold powerful credentials and publish software that thousands of projects depend on, which makes them a favorite target. The March 2025 compromise of a popular action exposed secrets from more than 23,000 repositories. This list collects what defenders, maintainers and bug bounty researchers need: scanners, pinning tools, hardening controls, attack research and the incidents that explain why they matter.

Beyond links, this repository ships practical guides:

- [Tool comparison](docs/TOOL_COMPARISON.md) - What zizmor, poutine, actionlint and Scorecard each detect, where they disagree, and how to combine them.
- [Attack patterns](docs/ATTACK_PATTERNS.md) - The common workflow vulnerabilities, how to spot each one, and how to fix it.
- [Hardening checklist](docs/HARDENING_CHECKLIST.md) - Controls to apply to repositories and organizations, in priority order.
- [Incident response playbook](docs/INCIDENT_RESPONSE_PLAYBOOK.md) - What to do in the first hours when an action or workflow you use may be compromised.
- [Incident timeline](docs/INCIDENTS.md) - Major Actions supply chain incidents and what GitHub changed in response.
- [Review workflow](docs/REVIEW_WORKFLOW.md) - How to audit a project's workflows safely, including for bug bounty programs.
- [Quickstart](docs/QUICKSTART.md) - Install and first-run commands for the main tools.
- [Secure workflow example](docs/SECURE_WORKFLOW_EXAMPLE.md) - A hardened workflow template to adapt.
- [Maintenance status](docs/MAINTENANCE_STATUS.md) - Last-activity snapshot of every GitHub project in the list, so you can judge which tools are still alive.

## Contents

- [Workflow Scanners and Linters](#workflow-scanners-and-linters)
- [Pinning and Dependency Management](#pinning-and-dependency-management)
- [Runtime Hardening and Monitoring](#runtime-hardening-and-monitoring)
- [Secrets and Credentials](#secrets-and-credentials)
- [Provenance, Signing and Policy](#provenance-signing-and-policy)
- [Local Testing](#local-testing)
- [Attack Research and Training](#attack-research-and-training)
- [Frameworks, Training and Program Guidance](#frameworks-training-and-program-guidance)
- [Official Guidance and Roadmap](#official-guidance-and-roadmap)
- [Platform Protections and Changelog](#platform-protections-and-changelog)
- [Incidents and Case Studies](#incidents-and-case-studies)
- [Blogs and Researchers to Follow](#blogs-and-researchers-to-follow)
- [Talks and Conference Material](#talks-and-conference-material)

## Workflow Scanners and Linters

- [zizmor](https://github.com/zizmorcore/zizmor) - Static analysis for GitHub Actions workflows that finds injection, permission and pinning problems.
- [poutine](https://github.com/boostsecurityio/poutine) - Security scanner for build pipelines that detects misconfigurations in GitHub Actions and other pipeline formats.
- [actionlint](https://github.com/rhysd/actionlint) - Static checker for workflow files that catches syntax and type errors and flags untrusted inputs used in scripts.
- [Octoscan](https://github.com/synacktiv/octoscan) - Static vulnerability scanner for GitHub Actions workflows, from Synacktiv.
- [Raven](https://github.com/CycodeLabs/raven) - Graph-based analyzer that stores workflows in Neo4j to find vulnerabilities across many repositories; low recent activity.
- [Semgrep Rules](https://github.com/semgrep/semgrep-rules) - Community rules that include GitHub Actions checks such as shell injection.
- [CodeQL](https://github.com/github/codeql) - Semantic analysis engine whose supported languages include GitHub Actions workflows.
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) - Automated checks that include token permissions, pinned dependencies and dangerous workflow patterns.
- [zizmor-action](https://github.com/zizmorcore/zizmor-action) - Action that runs zizmor from a workflow; the maintainers say it is ready for public use but still in early development.
- [Scorecard Action](https://github.com/ossf/scorecard-action) - Official GitHub Action that runs OpenSSF Scorecard checks on a repository and can publish the results.

## Pinning and Dependency Management

- [pinact](https://github.com/suzuki-shunsuke/pinact) - Pins actions and reusable workflows to full commit SHAs and keeps version comments up to date.
- [ratchet](https://github.com/sethvargo/ratchet) - Pins and updates actions and container references across several CI systems.
- [frizbee](https://github.com/stacklok/frizbee) - Pins actions and container image references to checksums, from Stacklok.
- [pin-github-action](https://github.com/mheap/pin-github-action) - Command line tool that pins action versions to commit SHAs and works in pre-commit hooks.
- [Dependabot Core](https://github.com/dependabot/dependabot-core) - Engine behind Dependabot, which can update pinned actions when set up for the github-actions ecosystem.
- [Renovate](https://github.com/renovatebot/renovate) - Automated dependency updater that supports GitHub Actions and digest pinning.
- [Dependency Review Action](https://github.com/actions/dependency-review-action) - Fails pull requests that introduce vulnerable dependencies.
- [GuardDog](https://github.com/DataDog/guarddog) - Datadog scanner that identifies malicious PyPI, npm and other packages as well as malicious GitHub Actions, using heuristics that caught the recent worm campaigns.

## Runtime Hardening and Monitoring

- [Harden-Runner](https://github.com/step-security/harden-runner) - Runtime security agent that monitors and restricts network and file activity on runners.
- [Actions Permissions](https://github.com/GitHubSecurityLab/actions-permissions) - GitHub Security Lab tool that helps find least-privilege GITHUB_TOKEN permissions for workflows.
- [StepSecurity Secure Repo](https://github.com/step-security/secure-repo) - Applies security best practices to workflows, such as pinning and token permissions.
- [Actions Runner Controller](https://github.com/actions/actions-runner-controller) - Official Kubernetes-based autoscaling runner controller that runs ephemeral one-job runners, removing persistent runner compromise risk at fleet scale.
- [ForgeMT](https://github.com/cisco-open/forge) - Cisco open-source platform that provisions multi-tenant ephemeral EC2 runners and ARC scale sets on AWS through infrastructure as code.
- [Panther GitHub Rules](https://github.com/panther-labs/panther-analysis/tree/main/rules/github_rules) - Detection pack with audit-log rules for pull_request_target usage, cross-fork workflow runs, self-hosted runner use and workflow permission changes.
- [Sigma Emerging Threats](https://github.com/SigmaHQ/sigma/tree/master/rules-emerging-threats) - Sigma rule sets carved from 2026 supply-chain incidents, ready to import into any SIEM for worm-campaign hunting.

## Secrets and Credentials

- [TruffleHog](https://github.com/trufflesecurity/trufflehog) - Finds secrets in repositories and other sources, and can verify whether they are live; keep verification off unless you are allowed to test credentials.
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Scans repositories and history for hardcoded secrets using configurable rules.
- [ggshield](https://github.com/GitGuardian/ggshield) - GitGuardian command line tool that scans for secrets in files, commits, CI outputs and Docker images, with CI integrations.
- [vault-action](https://github.com/hashicorp/vault-action) - HashiCorp action that pulls secrets from Vault at runtime instead of storing them as GitHub repository secrets.
- [configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials) - Official AWS action that authenticates through GitHub's OIDC provider, removing long-lived cloud keys from repository secrets.
- [actions-oidc-debugger](https://github.com/github/actions-oidc-debugger) - Official action that prints the OIDC claims a workflow mints, for testing cloud trust policies; archived in September 2025 but still the reference example.

## Provenance, Signing and Policy

- [attest-build-provenance](https://github.com/actions/attest-build-provenance) - Official action for signed build provenance attestations; since version 4 it is a thin wrapper, and new workflows should use actions/attest.
- [SLSA GitHub Generator](https://github.com/slsa-framework/slsa-github-generator) - Generators that produce SLSA provenance for builds on GitHub-hosted runners; no longer actively maintained, and its maintainers suggest GitHub artifact attestations instead.
- [Cosign](https://github.com/sigstore/cosign) - Signs and verifies container images and other artifacts.
- [Allstar](https://github.com/ossf/allstar) - GitHub app that continuously enforces security policies on repositories, such as branch protection.
- [SLSA](https://slsa.dev) - Framework of supply chain security levels and requirements for build provenance.
- [attest](https://github.com/actions/attest) - Official action that generates attestations for workflow artifacts, and the base that the provenance and SBOM actions now wrap.
- [Gitsign](https://github.com/sigstore/gitsign) - Keyless Git commit signing with Sigstore, tied to your GitHub or OIDC identity.
- [Octo STS](https://github.com/octo-sts/app) - Trust policy engine that mints short-lived, narrowly scoped tokens for Actions instead of long-lived personal access tokens.
- [Minder](https://github.com/mindersec/minder) - Open source policy engine that enrolls repositories and continuously checks them against supply chain security rules, from the Stacklok team.

## Local Testing

- [act](https://github.com/nektos/act) - Runs workflows locally in containers, a safe way to experiment without touching a real repository.

## Attack Research and Training

- [Gato-X](https://github.com/AdnaneKhan/gato-x) - Enumeration and vulnerability-finding tool for GitHub Actions pipelines, for use only within authorized scope.
- [GitHub Actions Goat](https://github.com/step-security/github-actions-goat) - Intentionally vulnerable repository for learning about Actions attacks and runtime hardening.
- [Top 10 CI/CD Security Risks](https://github.com/cider-security-research/top-10-cicd-security-risks) - Write-up of the ten most critical CI/CD risks, with examples and mitigations.
- [Preventing Pwn Requests](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/) - GitHub Security Lab article on the dangerous pull_request_target pattern.
- [CI/CD Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries) - OWASP Cheat Sheet Series, which includes a CI/CD security cheat sheet among many others.
- [Unpacking Security Scanners for GitHub Actions](https://arxiv.org/abs/2601.14455) - Comparative study from Université de Montréal showing that workflow scanners cover different weaknesses and disagree on the same workflows.
- [gha-hazmat](https://github.com/woodruffw/gha-hazmat) - Collection of insecure and exploitable workflows and action definitions, each isolated, with Actions disabled so nothing runs.
- [CI/CD Goat](https://github.com/cider-security-research/cicd-goat) - Deliberately vulnerable CI/CD environment with capture-the-flag challenges, from Cider Security; low recent activity.
- [Trajan](https://github.com/praetorian-inc/trajan) - Praetorian scanner for CI/CD pipeline weaknesses on GitHub, GitLab and Azure DevOps that also automates attacks, so use it only inside authorized scope.
- [Cache Poisoning](https://adnanthekhan.com/2024/05/06/the-monsters-in-your-build-cache-github-actions-cache-poisoning/) - Detailed write-up of how a fork pull request can poison the action cache that privileged workflows later restore.
- [The GitHub Actions Worm](https://www.paloaltonetworks.com/blog/cloud-security/github-actions-worm-dependencies/) - Unit 42 research on self-propagating workflows that hijack the Actions dependency tree to spread across repositories.
- [GitHub Actions Security Cheat Sheet](https://blog.gitguardian.com/github-actions-security-cheat-sheet/) - Practical checklist covering script injection, third-party actions, token permissions and secret handling.
- [Invalid YAML Acceptance](https://yossarian.net/til/post/github-actions-accepts-invalid-yaml/) - Analysis showing the Actions runner accepts YAML that violates the spec, creating a parser differential that can hide workflow behavior from scanners.
- [OIDC Audience Constraints](https://blog.yossarian.net/2026/08/10/github-actions-needs-oidc-audience-constraints) - Argument that any job with id-token write can mint tokens for any audience, letting third-party code pivot across trust boundaries, with a proposed permissions-syntax fix.
- [OIDC to AWS Backdoor](https://haitmg.pl/blog/github-actions-oidc-aws-backdoor/) - Live audit write-up of an IAM trust policy without a subject condition that let any public repository assume the role, with the one-line fix.
- [Artifact Poisoning](https://www.legitsecurity.com/blog/artifact-poisoning-vulnerability-discovered-in-rust) - Legit Security research showing fork pull requests can poison build artifacts that privileged workflows later download and execute, demonstrated on the Rust compiler's CI.
- [Actions Typosquatting](https://orca.security/resources/blog/typosquatting-in-github-actions/) - Orca experiment with fork-backed typo'd organizations that silently resolved and executed, of which GitHub suspended only one.
- [Device Code Phishing](https://www.praetorian.com/blog/introducing-github-device-code-phishing/) - Praetorian technique that abuses GitHub's OAuth device authorization flow to phish developers and reach organizations, a credential-acquisition vector for later workflow abuse.
- [Persistent Runner Risks](https://bitrise.io/blog/post/github-actions-self-hosted-runner-security) - Analysis of how persistent self-hosted runners retain credentials between jobs, with a hardening checklist for runner takeover and persistence scenarios.
- [GitInject](https://arxiv.org/abs/2606.09935) - Open evaluation framework that tested prompt injection across live GitHub Actions runs, finding attacker-controlled configuration files load as operator-level instructions in agentic workflows.
- [Agentic Workflow Injection](https://arxiv.org/abs/2605.07135) - Paper that formalizes injection through untrusted GitHub event context flowing into agent prompts, with detection techniques for Actions-deployed AI agents.
- [Commit Hash Malleability](https://arxiv.org/abs/2607.02820) - Research demonstrating forged commits with valid signatures and a Verified badge, a reminder that pinned SHAs and badges need independent verification.
- [Gemini CLI Triage Flaw](https://www.stepsecurity.io/blog/cve-2026-85259-gemini-cli-triage-flaw-lets-issue-authors-run-code-in-github-actions) - CVE-2026-85259, a CVSS 10.0 flaw that let issue authors execute code in maintainer triage workflows, a modern pwn-request variant in an AI-assisted project.
- [Rspack Compromise](https://www.praetorian.com/blog/compromising-bytedances-rspack-github-actions-vulnerabilities/) - Praetorian case study of enumerating and exploiting workflow misconfigurations in ByteDance's Rspack using their Gato tooling, useful as an assessment playbook.

## Frameworks, Training and Program Guidance

- [OSPS Baseline](https://baseline.openssf.org/) - OpenSSF framework of versioned MUST-level security controls for open source projects, with per-version checklists and guidance.
- [OWASP DSOMM](https://dsomm.owasp.org/) - DevSecOps maturity model with a web-based self-assessment covering pipeline and CI/CD practices, suitable for structured gap analyses.
- [CIS Supply Chain Security Guide](https://www.cisecurity.org/insights/white-papers/cis-software-supply-chain-security-guide) - Free CIS white paper with numbered control recommendations for build systems, registries and source control platforms.
- [Threat Matrix for CI/CD](https://github.com/rung/threat-matrix-cicd) - ATT&CK-style matrix of tactics and techniques observed in CI/CD pipeline attacks, with mitigation mappings.
- [S2C2F](https://github.com/ossf/s2c2f) - OpenSSF framework that grades how organizations consume open source dependencies across escalating maturity levels.
- [OpenSSF Training](https://openssf.org/training/) - Catalog of free Linux Foundation and OpenSSF courses on self-assessments, SBOMs, Sigstore and supply chain security.
- [OpenSSF Newsletter](https://openssf.org/newsletter/) - Monthly digest covering provenance, dependency controls and regulation changes that shift pipeline requirements.
- [GitHub Actions Security Workshop](https://github.com/kodeverksted/intro) - Hands-on workshop with seven vulnerable-workflow challenges where participants exploit CI misconfigurations to capture a rotating secret.
- [Auditing the CI/CD Kill Chain](https://www.blackhillsinfosec.com/auditing-gitlab-the-ci-cd-kill-chain/) - Black Hills Information Security methodology post that walks a full CI/CD audit end to end on GitLab, transferable to GitHub.
- [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final) - SP 800-218, the US framework of secure software development practices that procurement rules reference, useful to justify pipeline controls.

## Official Guidance and Roadmap

- [Security Hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions) - GitHub's guide, which states that pinning to a full-length commit SHA is the only way to use an action as an immutable release.
- [Actions 2026 Security Roadmap](https://blog.github.com/news-insights/product-news/whats-coming-to-our-github-actions-2026-security-roadmap/) - GitHub plan for workflow dependency locking, immutable releases, policy controls and an egress firewall for hosted runners.
- [SHA Pinning Enforcement and Blocking](https://blog.github.com/changelog/2025-08-15-github-actions-policy-now-supports-blocking-and-sha-pinning-actions/) - Changelog describing the policy that blocks specific actions and fails workflows that are not SHA pinned.
- [Securely Using pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) - GitHub guide for deciding whether a workflow needs that privileged event and how to use it safely.
- [Secure Use Reference](https://docs.github.com/en/actions/reference/security/secure-use) - GitHub reference of good practices, including patterns that mitigate script injection.
- [Configuring OpenID Connect in Cloud Providers](https://docs.github.com/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-cloud-providers) - GitHub reference for trusting Actions tokens in the cloud, including the subject conditions that stop untrusted repositories from minting credentials.

## Platform Protections and Changelog

- [Workflow Lockfiles](https://blog.github.com/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/) - GitHub feature that pins every direct and transitive action to commit SHAs in a committed lockfile, with a require-lockfile policy and Dependabot re-locks.
- [gh-actions-lock](https://github.com/github/gh-actions-lock) - Official GitHub CLI extension that generates and updates the Actions workflow lockfile, including transitive dependencies.
- [Workflow Execution Protections](https://blog.github.com/changelog/2026-09-17-workflow-execution-protections-in-github-actions-generally-available/) - Native policy engine that restricts who and what can trigger workflows, with actor rules, event rules and a shadow evaluate mode.
- [pull_request_target Blocking](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/) - Platform enforcement, active since December 2, 2026, that disables pull_request_target workflows by default in affected public repositories unless an event policy allows them.
- [Malicious Workflow Holds](https://blog.github.com/changelog/2026-07-28-github-actions-holds-potentially-malicious-workflows-for-approval/) - Platform defense that detects potentially malicious workflow content and holds those runs for manual approval before any job executes.
- [GitHub Package Firewall](https://blog.github.com/changelog/2026-10-20-github-package-firewall-in-public-preview/) - Install-time gate that routes package downloads from CI runners and agents through policy checks, cooldown periods and malware advisories, starting with npm.
- [Cache Access Control](https://blog.github.com/changelog/2026-09-10-control-github-actions-cache-access-with-cache-mode/) - Settings that scope which workflows can read and write the Actions cache, shrinking the cross-repo cache poisoning surface.
- [Secret Scanning for Workflow Logs](https://blog.github.com/changelog/2026-11-09-secret-scanning-detects-secrets-in-github-actions-workflow-logs/) - Extension of secret scanning to workflow run output, catching tokens echoed by build tools or malicious steps.
- [Custom Push Protection Patterns](https://blog.github.com/changelog/2026-10-28-push-protection-beyond-predefined-secret-patterns/) - Push protection support for custom and extended patterns, so organizations can block their own internal credential formats before commits land.
- [Egress Firewall Explained](https://www.stepsecurity.io/blog/github-actions-native-egress-firewall-vs-harden-runner-five-differences-that-matter) - StepSecurity comparison of GitHub's native runner egress firewall preview against Harden-Runner, covering what each controls.
- [Disrupting Supply Chain Attacks](https://blog.github.com/security/supply-chain-security/disrupting-supply-chain-attacks-on-npm-and-github-actions/) - GitHub's own report on the npm and Actions campaign defenses it shipped during 2026, from 72-hour account locks to the egress firewall preview.

## Incidents and Case Studies

- [tj-actions Advisory](https://github.com/advisories/GHSA-mrrh-fwg8-r2c3) - GitHub advisory for the tj-actions/changed-files compromise, which affected more than 23,000 repositories.
- [Unit 42 Analysis](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/) - Timeline of how a targeted attack on Coinbase expanded into the tj-actions and reviewdog incidents.
- [Orca Hardening Guide](https://orca.security/resources/blog/github-actions-hardening/) - Walkthrough of the tj-actions chain in five steps, with matching hardening measures.
- [Cycode Analysis](https://cycode.com/blog/github-actions-supply-chain-attack/) - Comparison of documented Actions attacks that share the same pattern.
- [15 Security Pitfalls](https://www.stephane-robert.info/en/post/github-actions-15-security-pitfalls/) - Checklist of common mistakes mapped to real 2025 and 2026 campaigns.
- [The Case for GitHub Actions Security](https://securitylabs.datadoghq.com/articles/case-for-github-actions-security/) - Datadog Security Labs article on pwn requests, script injection and compromised credentials after recent attacks.
- [s1ngularity Postmortem](https://nx.dev/blog/s1ngularity-postmortem) - Nx maintainers explain how the August 2025 attack unfolded, how they responded and what they changed afterward.
- [s1ngularity Analysis](https://www.wiz.io/blog/s1ngularity-supply-chain-attack) - Wiz breakdown of the npm package compromise that weaponized GitHub Actions workflows to leak credentials and reconnaissance results.
- [GhostAction Campaign](https://blog.gitguardian.com/ghostaction-campaign-3-325-secrets-stolen/) - GitGuardian report on a September 2025 campaign that pushed malicious workflows across hundreds of repositories and stole 3,325 secrets.
- [Shai-Hulud Analysis](https://unit42.paloaltonetworks.com/npm-supply-chain-attack/) - Unit 42 timeline of the self-replicating npm worm that abused stolen tokens and CI pipelines to compromise hundreds of packages.
- [Shai-Hulud 2.0 Analysis](https://www.wiz.io/blog/shai-hulud-2-0-ongoing-supply-chain-attack) - Wiz report on the second worm wave that exposed more than 25,000 repositories within days.
- [Shai-Hulud Postmortem](https://trigger.dev/blog/shai-hulud-postmortem) - First-hand account of how the worm compromised a developer machine, raided organization access and what the maintainers changed in response.
- [A Wild Worm Appears](https://www.reversinglabs.com/blog/a-wild-worm-appears) - ReversingLabs analysis of the Shai-Hulud 2.0 wave and the shifting tactics across the second campaign.
- [TeamPCP Analysis](https://unit42.paloaltonetworks.com/teampcp-supply-chain-attacks/) - Unit 42 report on a multi-stage campaign that abused security tooling pipelines and exfiltrated secrets at scale.
- [TeamPCP Stolen Secrets](https://www.stepsecurity.io/blog/teampcp-supply-chain-attack-cicd-secrets-cloudsek-disclosure) - StepSecurity report on the CloudSEK disclosure listing 78,330 secrets from 2,186 organizations harvested by the campaign.
- [Mini Shai-Hulud](https://www.wiz.io/blog/mini-shai-hulud-teampcp-hits-antv-supply-chain) - Wiz report on the wave that hit the AntV ecosystem and showed the worm family still active in 2026.
- [GhostAction Returns](https://blog.gitguardian.com/ghostaction-github-actions-supply-chain-attack-returns/) - GitGuardian follow-up documenting the campaign's August and September 2026 wave across hundreds more repositories.
- [Grafana Incident Review](https://grafana.com/blog/grafana-security-update-post-incident-review-for-github-workflow-vulnerability-and-whats-next/) - Grafana Labs post-incident review of a workflow vulnerability, covering what they fixed and the hardening that followed.
- [Megalodon Campaign](https://www.stepsecurity.io/blog/megalodon-mass-github-actions-secret-exfiltration-across-5-500-public-repositories) - StepSecurity analysis of a May 2026 wave that poisoned more than 5,500 public repositories to exfiltrate Actions secrets within hours of infection.
- [Tensorlake Hostage Token](https://www.stepsecurity.io/blog/tensorlake-npm-compromised-hostage-token-worm) - StepSecurity report on a Shai-Hulud wave against AI infrastructure that used a hostage token designed to wipe machines when revoked.
- [GhostAction October Escalation](https://blog.gitguardian.com/ghostaction-x-polinrider/) - GitGuardian report on GhostAction pushing over 72,000 commits across roughly 23,000 repositories in nine days, crossing paths with the DPRK-linked PolinRider campaign.
- [PolinRider PR Poisoning](https://www.stepsecurity.io/blog/polinrider-malware-open-source-pull-requests) - StepSecurity analysis of loader commits force-pushed into open pull requests, which went on to poison downstream release workflows and installers.
- [wfx-loot Campaign](https://blog.gitguardian.com/wfx-loot-a-ci-secret-stealer-pushed-with-stolen-github-credentials/) - GitGuardian analysis of a November 2026 wave that used 2,367 hijacked accounts to push a CI secret stealer across 17,715 repositories, including a payload designed to bypass workflow holds.
- [WFX Phantom Forensics](https://www.stepsecurity.io/blog/wfx-phantom-the-github-actions-secret-stealer) - StepSecurity teardown of the same campaign's tradecraft, from secrets dumping and OIDC minting to commit reverts and deleted runs that leave only a gap in run numbers.
- [Agent Framework Compromise](https://www.stepsecurity.io/blog/microsoft-agent-framework-pypi-package-compromised) - StepSecurity report on rogue versions of Microsoft's agent-framework PyPI package that minted GitHub Actions OIDC tokens, quarantined within minutes by PyPI.
- [GitHub May 2026 Incident Report](https://blog.github.com/security/update-on-the-may-2026-github-security-incident) - GitHub's final report on the breach that began with a malicious Nx Console release stealing an employee token and exposing internal repositories.
- [HashiCorp CI Bot Compromise](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline) - StepSecurity timeline of the December 2026 attack that used two compromised bot accounts to push secret-stealing workflows to twelve repositories, including Vault and Packer.
- [Redis CI Compromise](https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline) - StepSecurity teardown of the December 2026 attack that pushed twenty-seven secret-dumping workflows in fifteen minutes through two hijacked engineer accounts, reaching a package signing key.
- [Bex Public Log Exfiltration](https://www.stepsecurity.io/blog/bex-co-bex-compromise) - StepSecurity analysis of the December 2026 compromise that used the project's own workflows to print production Kubernetes credentials into public Actions logs.

## Blogs and Researchers to Follow

- [GitHub Security Lab](https://securitylab.github.com/) - Research team publishing Actions vulnerability studies, tooling and the pwn request series.
- [StepSecurity Blog](https://www.stepsecurity.io/blog) - Defenders who monitor Actions campaigns at scale and publish rapid teardowns of each wave.
- [GitGuardian Blog](https://blog.gitguardian.com/) - Frequent coverage of secret-stealing campaigns, GhostAction research and secrets management guidance.
- [Datadog Security Labs](https://securitylabs.datadoghq.com/) - Research on CI/CD threats, pwn requests and supply chain tradecraft.
- [Wiz Blog](https://www.wiz.io/blog) - Analysis of the s1ngularity and Shai-Hulud worm waves and their aftermath.
- [Endor Labs Blog](https://www.endorlabs.com/learn?medium=Blog#results) - Supply chain research covering Actions risks, dependency threats and hardening guidance.
- [BoostSecurity Blog](https://boostsecurity.io/blog) - Pipeline security research and write-ups on Actions misconfigurations.
- [Trail of Bits Blog](https://blog.trailofbits.com/) - Engineering deep dives that include workflow security and supply chain topics.
- [Adnan Khan](https://adnanthekhan.com/) - Researcher behind the Actions cache poisoning and TOCTOU findings, publishing detailed exploit write-ups.
- [William Woodruff](https://blog.yossarian.net/) - Author and maintainer of zizmor, writing about Actions internals, OIDC trust and supply chain footguns.
- [Asi Greenholts](https://greenholts.com/blog) - Unit 42 researcher documenting Actions worm research and campaign analysis.

## Talks and Conference Material

- [The GitHub Actions Worm at DEF CON 31](https://www.youtube.com/watch?v=j8ZiIOd53JU) - Asi Greenholts presents the research behind the first documented self-spreading GitHub Actions worm.
- [Reconstructing the tj-actions Attack at DEF CON 33](https://www.youtube.com/watch?v=-CSbWpj_IZM) - Aviad Hahami walks through the real attack chain behind the 2025 tj-actions compromise.
- [tj-actions Breach Response at Black Hat 2025](https://www.youtube.com/watch?v=-BCngzJC1Rc) - StepSecurity presents how the tj-actions supply chain breach was uncovered and contained.
- [GitHub Actions at HushCon West 2025](https://yossarian.net/res/pub/hushcon-west-2025.pdf) - William Woodruff's slides on how common workflow mistakes break everyone at once.
- [Hunting Actions Bugs with zizmor](https://yossarian.net/res/pub/osiris-2025.pdf) - Slides from the NYU OSIRIS Lab colloquium on finding real workflow bugs with zizmor.
- [Beyond the Commit at NDC Security 2026](https://www.youtube.com/watch?v=19l6sLyR3zo) - Niek Palm walks through weaponizing and hardening GitHub Actions end to end, from untrusted inputs to runtime defenses.

## Related Lists

- [Static Analysis](https://github.com/analysis-tools-dev/static-analysis) - Curated list of static analysis tools, linters and code quality checkers for many languages.
- [Awesome CI/CD Security](https://github.com/myugan/awesome-cicd-security) - Curated list of CI/CD security resources, including GitHub Actions, GitLab and Jenkins material.
- [Awesome CI/CD Attacks](https://github.com/TupleType/awesome-cicd-attacks) - Practical resources for offensive CI/CD security research, curated since 2021.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.
