# Elastic integrations : DevSecOps, CI/CD and API gateways

5 intégrations Elastic Agent / Fleet pour le CI/CD, la sécurité du code, les dépôts d'artefacts et les passerelles d'API, prêtes à installer sur une stack Elastic.
Ce dépôt fait partie d'un ensemble de 8 dépôts par famille (liste en bas de page).

> ⚠️ Statut : version 0.1.0, contribution personnelle réalisée avec l'aide de l'IA. Chaque intégration est proposée à Elastic dans une PR sur [elastic/integrations](https://github.com/elastic/integrations) ; aucune n'est encore acceptée. Les tests `elastic-package` sur une stack réelle n'ont tourné que pour `webex`.

## Installer

Les paquets construits (`<nom>.zip` + `all-integrations.zip`) sont publiés dans la [release *latest*](../../releases/latest), reconstruite par GitHub Actions à chaque push sur `main`.

**Une seule intégration (interface Kibana)** : *Integrations → Upload integration*, puis choisir `<nom>.zip`.

**Toutes, ou une sélection (API Fleet)** :

```bash
export KIBANA_URL=https://mon-kibana:5601
export KIBANA_API_KEY=<clé API avec droits Fleet / Integrations>
./install.sh all
./install.sh azure_devops circleci
```

**Développeurs** : `cd packages/<nom> && elastic-package build`, puis `elastic-package install` sur une stack locale.
Le workflow *test-package* (Actions → Run workflow) lance les tests `elastic-package` d'un package sur une stack Elastic éphémère.

## Intégrations

| Package | Titre | Description | Kibana | PR Elastic |
|---|---|---|---|---|
| `azure_devops` | Azure DevOps | Collect the organization audit log from Azure DevOps Services with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23165](https://github.com/elastic/integrations/pull/23165) |
| `circleci` | CircleCI | Collect CircleCI organization audit logs streamed to Amazon S3 with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23182](https://github.com/elastic/integrations/pull/23182) |
| `checkmarx_one` | Checkmarx One | Collect the Checkmarx One audit log (logins, API keys, result triage, configuration) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23181](https://github.com/elastic/integrations/pull/23181) |
| `gitguardian` | GitGuardian | Collect audit logs and secret incidents from GitGuardian with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23184](https://github.com/elastic/integrations/pull/23184) |
| `jfrog_artifactory` | JFrog Artifactory | Collect request and router access logs from JFrog Artifactory with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23159](https://github.com/elastic/integrations/pull/23159) |
| `kong_konnect` | Kong Konnect | Collect Kong Konnect organization audit logs (authentication, authorization and API access) with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23345](https://github.com/elastic/integrations/pull/23345) |
| `buildkite` | Buildkite | Collect the Buildkite organization audit log with Elastic Agent. | `^8.19.0 \|\| ^9.1.0` | [#23346](https://github.com/elastic/integrations/pull/23346) |

## À venir

Intégrations retenues pour cette famille dans le [lot 3 (décision Go / No-Go)](https://github.com/zmour/elastic-integrations/blob/main/docs/lot3-go-no-go.md), pas encore construites :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `sonarqube` | SonarQube | APPROVE (réserve) | Datadog (sonarqube) |
| `pulumi` | Pulumi Cloud | APPROVE (réserve) | Sentinel (PulumiCloudAuditLogs) |

Lot 4 ([décision Go / No-Go détaillée](docs/lot4-go-no-go.md)) :

| Package | Produit | Décision | Preuve de demande |
|---|---|---|---|
| `jenkins` | Jenkins (Audit Trail) | APPROVE | Google SecOps : parser Jenkins ; tutoriels via Custom Logs faute de package |
| `argocd` | Argo CD | APPROVE | Datadog argocd ; Google SecOps ARGO_CD |
| `harbor` | Harbor | APPROVE | Datadog harbor ; Google SecOps HARBOR |
| `hcp_terraform` | HCP Terraform / Terraform Enterprise | APPROVE | Google SecOps TERRAFORM_ENTERPRISE + HASHICORP_TERRAFORM ; HashiCorp recommande l'envoi de l'audit au SIEM |
| `teamcity` | JetBrains TeamCity | APPROVE | Datadog teamcity |
| `octopus_deploy` | Octopus Deploy | APPROVE | Datadog octopus_deploy |
| `ansible_awx` | Ansible AWX / Automation Controller | APPROVE | Google SecOps : parser Ansible AWX |
| `sonatype_nexus` | Sonatype Nexus Repository | APPROVE | Google SecOps : parser Nexus Sonatype |
| `kyverno` | Kyverno | APPROVE | Datadog kyverno ; Google SecOps KYVERNO |
| `gitea` | Gitea | HOLD | Preuve de demande à trouver |
| `trivy` | Trivy / Trivy Operator | HOLD | Preuve de demande à trouver |
| `gatekeeper` | OPA Gatekeeper | HOLD | Preuve de demande à trouver |

## Autres familles

- [elastic-identity-integrations](https://github.com/zmour/elastic-identity-integrations) : les sources d'identité, d'IAM et de PAM
- [elastic-threat-intel-integrations](https://github.com/zmour/elastic-threat-intel-integrations) : la threat intelligence, la déception et la surface d'attaque
- [elastic-cloud-saas-integrations](https://github.com/zmour/elastic-cloud-saas-integrations) : les plateformes cloud, le CNAPP et l'audit des applications SaaS
- [elastic-infrastructure-integrations](https://github.com/zmour/elastic-infrastructure-integrations) : la virtualisation, les équipements réseau, les bases de données et les serveurs d'applications
- [elastic-data-protection-integrations](https://github.com/zmour/elastic-data-protection-integrations) : la sauvegarde et le stockage
- [elastic-endpoint-email-integrations](https://github.com/zmour/elastic-endpoint-email-integrations) : les postes, les mobiles, la messagerie et la sensibilisation
- [elastic-network-security-integrations](https://github.com/zmour/elastic-network-security-integrations) : les pare-feu, proxys, NDR, VPN et la micro-segmentation

## Licence

Elastic License 2.0 (`source.license` de chaque manifest).
