# Incident Timeline

Major GitHub Actions supply chain incidents, in order, and what changed afterward. Dates and figures follow the cited sources. Read the primary advisories for exact details, because early reports were often corrected.

## 2024

**December 2024: a malicious pull request exploits `pull_request_target`.** According to Unit 42, an attacker submitted a pull request to the `spotbugs/sonar-findbugs` repository that exploited a workflow using the `pull_request_target` trigger. Credentials obtained this way began the chain that led to the March 2025 compromises.

## 2025

**11 March 2025: `reviewdog/action-setup` compromised** (CVE-2025-30154). The compromised action exposed secrets from workflows that used it.

**Between 10 and 14 March 2025: `tj-actions/changed-files` compromised** (CVE-2025-30066). An attacker pushed malicious code and repointed existing version tags at it. The malicious script read secrets from the runner worker process memory and printed them to the workflow logs, which are public for public repositories. Researchers at StepSecurity detected it on 14 March. GitHub's advisory says the action was used by more than 23,000 repositories and that version 46.0.1 contains the fix. Unit 42 describes how a targeted attack on a Coinbase repository was the first step before the wider impact.

Lessons: tags are mutable, token and secret scope matters, and a compromise in one action can cascade to others that depend on it.

**15 August 2025: GitHub adds SHA pinning enforcement and blocking.** The allowed actions policy can now fail workflows that use actions that are not pinned to a full commit SHA, and administrators can explicitly block specific actions or versions. GitHub also introduced immutable releases, where a release's assets and tag cannot be changed or deleted once marked immutable.

**August to November 2025: further campaigns.** Public write-ups list the Nx "s1ngularity" compromise (August), the second wave of the Shai-Hulud npm worm (November) and the GhostAction campaign as part of the same period. These involve package ecosystems as well as Actions, and they exploit the same mistakes: privileged triggers, over-broad credentials and unpinned dependencies.

**August 2025: the s1ngularity compromise.** An npm package compromise weaponized GitHub Actions workflows to leak credentials from developer machines. Nx published the official postmortem and Wiz documented how the attackers turned CI into the exfiltration channel.

**September 2025: the GhostAction campaign.** GitGuardian documented malicious workflows pushed across hundreds of repositories that exfiltrated 3,325 secrets before being taken down.

**September 2025: the first Shai-Hulud wave.** Unit 42 documented the self-replicating npm worm that abused stolen tokens and CI pipelines to compromise hundreds of packages. The November 2.0 wave exposed more than 25,000 repositories (Wiz, ReversingLabs), and trigger.dev published a first-hand postmortem of how it compromised a developer machine and raided organization access.

**Late 2025: the TeamPCP campaign.** Unit 42 described a multi-stage supply chain attack aimed at security tooling pipelines, and StepSecurity later reported the CloudSEK disclosure listing 78,330 secrets from 2,186 organizations harvested by the campaign.

## 2026

**March 2026: the trivy-action compromise.** A comparison published by Cycode lists a compromise of the Trivy GitHub Action in March 2026, again involving secrets read from runner process memory. A separate write-up describes an attack against Trivy carried out by an automated bot account. Check Aqua's and GitHub's advisories for authoritative details.

**26 March 2026: GitHub publishes its Actions security roadmap.** It describes workflow-level dependency locking, hardened publishing with immutable releases, policy-driven execution built on rulesets, an Actions data stream and a native egress firewall for hosted runners.

**May 2026: the Megalodon campaign.** StepSecurity analyzed a CI/CD malware wave that poisoned more than 5,500 public repositories through malicious commits and workflows to exfiltrate Actions secrets within hours of infection.

**May 2026: a Mini Shai-Hulud wave hits the AntV ecosystem.** Wiz documented the worm family compromising the AntV npm packages, showing the campaigns were still active in 2026.

**May 2026: GitHub's own security incident.** A malicious release of the widely used Nx Console VS Code extension stole a GitHub CLI OAuth token from an employee's laptop and exposed internal repositories. GitHub published a final report with the full account of what was copied and what changed afterward, and CISA tracked the malicious extension as CVE-2026-48027.

**August to September 2026: GhostAction returns.** GitGuardian tracked the campaign pushing malicious workflows across hundreds more repositories in a renewed wave, then documented its October escalation, with over 72,000 commits across roughly 23,000 repositories in nine days, crossing paths with the DPRK-linked PolinRider campaign that force-pushed loaders into open pull requests.

**8 October 2026: the Tensorlake "hostage token".** The Shai-Hulud worm compromised the Tensorlake npm SDK using a token designed to wipe the victim's machine when revoked, marking the worm's move into AI infrastructure.

**13 November 2026: the wfx-loot campaign.** GitGuardian reported 2,367 hijacked accounts pushing a CI secret stealer across 17,715 repositories. StepSecurity's WFX Phantom teardown documented the tradecraft: secrets dumping, OIDC tokens minted for cloud sessions, and commit reverts plus deleted workflow runs that leave only a gap in run numbers as evidence.

**18 November 2026: the agent-framework PyPI compromise.** Rogue versions published through an added maintainer harvested credentials and minted GitHub Actions OIDC tokens; PyPI quarantined both releases within minutes.

**2 December 2026: GitHub blocks pull_request_target by default.** The platform now disables pull_request_target workflows by default in affected public repositories unless an event policy explicitly allows them, the first structural mitigation against the pwn-request pattern that started the March 2025 chain.

**5 December 2026: the HashiCorp CI bot compromise.** Two HashiCorp GitHub bot accounts pushed secret-stealing workflows to twelve repositories, including Vault, Packer and Terraform providers, and exfiltrated release-signing keys and registry tokens, encoding secrets in Base64 and hex to bypass secret masking. StepSecurity documented seven payloads in eighty minutes, and researchers warned that stolen signing keys mean future signed releases cannot be trusted automatically.

**14 December 2026: the Redis CI compromise.** An attacker using two Redis engineers' hijacked GitHub accounts pushed twenty-seven workflows to nine repositories in fifteen minutes: one probe, then twenty-six secret-dumping runs that reached a Linux package signing key. StepSecurity and other firms documented the timeline.

**15 December 2026: the Bex compromise.** Commits pushed directly to the main branch of bex-co/bex, an open-source deployment platform, used the project's own workflows to print production Kubernetes credentials, cloud API tokens and backup credentials into public GitHub Actions logs. StepSecurity documented how the project's own CI became the exfiltration channel.

## Patterns across incidents

| Pattern | Seen in |
| --- | --- |
| Privileged trigger running attacker-controlled code | The December 2024 pull request that started the March 2025 chain |
| Stolen maintainer or bot token used to rewrite tags | tj-actions, reviewdog |
| Secrets read from runner memory and printed to logs | tj-actions, trivy-action |
| Unpinned references that pull in the malicious version automatically | Nearly every case |
| Cascade through dependencies between actions | reviewdog into tj-actions |
| Self-propagating worms across package ecosystems | Shai-Hulud waves, Mini Shai-Hulud |
| Hijacked maintainer, engineer and bot accounts pushing malicious workflows | GhostAction, wfx-loot, HashiCorp and Redis (December 2026) |
| Legitimate workflows tricked into printing secrets to public logs | Bex (December 2026) |
| Deleted workflow runs and reverted commits to hide the evidence | WFX Phantom |

## Sources

- [GitHub advisory GHSA-mrrh-fwg8-r2c3](https://github.com/advisories/GHSA-mrrh-fwg8-r2c3)
- [Unit 42 analysis](https://unit42.paloaltonetworks.com/github-actions-supply-chain-attack/)
- [Orca hardening guide](https://orca.security/resources/blog/github-actions-hardening/)
- [Cycode analysis](https://cycode.com/blog/github-actions-supply-chain-attack/)
- [15 security pitfalls](https://www.stephane-robert.info/en/post/github-actions-15-security-pitfalls/)
- [GitHub changelog, August 2025](https://blog.github.com/changelog/2025-08-15-github-actions-policy-now-supports-blocking-and-sha-pinning-actions/)
- [GitHub Actions 2026 security roadmap](https://blog.github.com/news-insights/product-news/whats-coming-to-our-github-actions-2026-security-roadmap/)
- [Nx s1ngularity postmortem](https://nx.dev/blog/s1ngularity-postmortem)
- [Wiz s1ngularity analysis](https://www.wiz.io/blog/s1ngularity-supply-chain-attack)
- [GitGuardian on GhostAction](https://blog.gitguardian.com/ghostaction-campaign-3-325-secrets-stolen/)
- [Unit 42 on Shai-Hulud](https://unit42.paloaltonetworks.com/npm-supply-chain-attack/)
- [Wiz on Shai-Hulud 2.0](https://www.wiz.io/blog/shai-hulud-2-0-ongoing-supply-chain-attack)
- [ReversingLabs on Shai-Hulud 2.0](https://www.reversinglabs.com/blog/a-wild-worm-appears)
- [trigger.dev Shai-Hulud postmortem](https://trigger.dev/blog/shai-hulud-postmortem)
- [Unit 42 on TeamPCP](https://unit42.paloaltonetworks.com/teampcp-supply-chain-attacks/)
- [StepSecurity on the CloudSEK disclosure](https://www.stepsecurity.io/blog/teampcp-supply-chain-attack-cicd-secrets-cloudsek-disclosure)
- [Wiz on the AntV wave](https://www.wiz.io/blog/mini-shai-hulud-teampcp-hits-antv-supply-chain)
- [GitGuardian on the October escalation](https://blog.gitguardian.com/ghostaction-x-polinrider/)
- [StepSecurity on PolinRider](https://www.stepsecurity.io/blog/polinrider-malware-open-source-pull-requests)
- [StepSecurity on Megalodon](https://www.stepsecurity.io/blog/megalodon-mass-github-actions-secret-exfiltration-across-5-500-public-repositories)
- [StepSecurity on the Tensorlake hostage token](https://www.stepsecurity.io/blog/tensorlake-npm-compromised-hostage-token-worm)
- [GitGuardian on wfx-loot](https://blog.gitguardian.com/wfx-loot-a-ci-secret-stealer-pushed-with-stolen-github-credentials/)
- [StepSecurity WFX Phantom teardown](https://www.stepsecurity.io/blog/wfx-phantom-the-github-actions-secret-stealer)
- [StepSecurity on the agent-framework compromise](https://www.stepsecurity.io/blog/microsoft-agent-framework-pypi-package-compromised)
- [GitHub on blocking pull_request_target](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)
- [GitHub on disrupting supply chain attacks](https://blog.github.com/security/supply-chain-security/disrupting-supply-chain-attacks-on-npm-and-github-actions/)
- [GitHub's final report on the May 2026 incident](https://blog.github.com/security/update-on-the-may-2026-github-security-incident)
- [CISA alert on the Nx Console compromise](https://www.cisa.gov/news-events/alerts/2026/05/28/supply-chain-compromises-impact-nx-console-and-github-repositories)
- [StepSecurity on the HashiCorp CI bot compromise](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)
- [The Hacker News on the Redis breach](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)
- [StepSecurity on the Redis CI compromise](https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline)
- [StepSecurity on the Bex compromise](https://www.stepsecurity.io/blog/bex-co-bex-compromise)
