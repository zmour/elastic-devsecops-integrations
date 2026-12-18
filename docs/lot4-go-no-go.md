# Lot 4 : décision Go / No-Go (devsecops)

Candidats évalués le 18/12/2026 avec la matrice Go / No-Go : absents du catalogue Elastic (525 packages) et sans PR ouverte sur elastic/integrations (404 PR vérifiées). 9 retenu(s) (APPROVE), 3 en réserve ou en attente de preuve. Aucune intégration n'est encore construite.

| Package | Produit | Décision | Preuve de demande | Collecte envisagée | Lien de preuve |
|---|---|---|---|---|---|
| `jenkins` | Jenkins (Audit Trail) | APPROVE | Google SecOps : parser Jenkins ; tutoriels via Custom Logs faute de package | filestream : audit-trail + logs contrôleur | [lien](https://notes.kodekloud.com/docs/Advanced-Jenkins/Jenkins-Administration-and-Monitoring/Forward-Audit-Logs-to-External-Server) |
| `argocd` | Argo CD | APPROVE | Datadog argocd ; Google SecOps ARGO_CD | logs conteneurs K8s (API server, sync, accès) | [lien](https://docs.datadoghq.com/integrations/argocd/) |
| `harbor` | Harbor | APPROVE | Datadog harbor ; Google SecOps HARBOR | CEL : audit-logs API + syslog | [lien](https://docs.datadoghq.com/integrations/harbor/) |
| `hcp_terraform` | HCP Terraform / Terraform Enterprise | APPROVE | Google SecOps TERRAFORM_ENTERPRISE + HASHICORP_TERRAFORM ; HashiCorp recommande l'envoi de l'audit au SIEM | CEL : Audit Trails API (HCP) + filestream (TFE) | [lien](https://developer.hashicorp.com/validated-designs/terraform/administration-guide/audit-log-management) |
| `teamcity` | JetBrains TeamCity | APPROVE | Datadog teamcity | filestream : logs serveur + audit | [lien](https://docs.datadoghq.com/integrations/teamcity/) |
| `octopus_deploy` | Octopus Deploy | APPROVE | Datadog octopus_deploy | CEL : API events (audit des déploiements) | [lien](https://docs.datadoghq.com/integrations/octopus_deploy/) |
| `ansible_awx` | Ansible AWX / Automation Controller | APPROVE | Google SecOps : parser Ansible AWX | http_endpoint : external logging (jobs, activity stream) | [lien](https://docs.cloud.google.com/chronicle/docs/reference/default-parsers) |
| `sonatype_nexus` | Sonatype Nexus Repository | APPROVE | Google SecOps : parser Nexus Sonatype | filestream : audit.log + request.log | [lien](https://docs.cloud.google.com/chronicle/docs/reference/default-parsers) |
| `kyverno` | Kyverno | APPROVE | Datadog kyverno ; Google SecOps KYVERNO | logs conteneurs K8s + policy reports | [lien](https://docs.datadoghq.com/integrations/kyverno/) |
| `gitea` | Gitea | HOLD | Preuve de demande à trouver | filestream | — |
| `trivy` | Trivy / Trivy Operator | HOLD | Preuve de demande à trouver | filestream JSON / reports K8s | — |
| `gatekeeper` | OPA Gatekeeper | HOLD | Preuve de demande à trouver | logs conteneurs K8s | — |
