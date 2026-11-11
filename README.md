# Mini Cloud Config

Mini-cloud privé virtualisé : **K3s**, **Prometheus**, **Grafana**, **Wazuh** et **GitHub Actions** sur VMware Workstation Pro, avec provisioning **Ansible**.

> Projet réalisé dans le cadre du stage d'application *« Déploiement et supervision sécurisée d'un mini-cloud privé virtualisé »* (2ᵉ année ingénieur GSCSI, ENSA Fès, laboratoire LIASSE, juillet - août 2026).
> Réalisé par **El Mahdi Karym** et **Mohamed Traoré**, encadrés par **Pr. Marwa Boumaiz**.
> 📄 **Le rapport de stage est la documentation de référence** : [`docs/rapport-stage.pdf`](docs/rapport-stage.pdf). Ce dépôt contient les configurations versionnées décrites dans le rapport.

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Architecture](#architecture)
- [Prérequis](#prérequis)
- [Arborescence](#arborescence)
- [Composants](#composants)
- [Déploiement](#déploiement)
- [Pipeline CI/CD DevSecOps](#pipeline-cicd-devsecops)
- [Scénarios de test](#scénarios-de-test)
- [Sécurité](#sécurité)
- [Limites et évolutions](#limites-et-évolutions)

## Fonctionnalités

- Déploiement d'une application Flask (3 réplicas) dans un cluster K3s à deux nœuds ;
- exposition via Traefik, Gateway API et HTTPRoute (redirection HTTP → HTTPS) ;
- supervision des VM, des nœuds, des pods et des requêtes HTTP (Prometheus + Grafana) ;
- détection d'intrusion et audit de sécurité centralisés (Wazuh) : force brute SSH, intégrité des fichiers, audit de l'API Kubernetes, réponse active ;
- provisioning reproductible et idempotent des 4 VM avec Ansible ;
- build, scan Trivy bloquant et publication des images dans GitHub Container Registry (GHCR) ;
- validation et déploiement automatiques des configurations avec GitHub Actions (runner self-hosted).

## Architecture

![Architecture générale](docs/images/architecture-mini-cloud.png)

Quatre VM Ubuntu Server 24.04 LTS sur le réseau NAT VMware `192.168.100.0/24` (VMnet8), IP fixes via Netplan.

| VM | Adresse IP | Rôle | Ressources |
|---|---|---|---|
| VM1 | `192.168.100.10` | Control plane K3s, Helm, Traefik, kube-state-metrics, runner GitHub, poste de contrôle Ansible | 4 vCPU, 6 Go RAM, 50 Go |
| VM2 | `192.168.100.11` | Worker K3s (charges applicatives) | 2 vCPU, 4 Go RAM, 35 Go |
| VM3 | `192.168.100.12` | Prometheus et Grafana | 4 vCPU, 4 Go RAM, 40 Go |
| VM4 | `192.168.100.13` | Wazuh Manager, Indexer et Dashboard (all-in-one) | 4 vCPU, 8 Go RAM, 60 Go |

VM3 et VM4 sont volontairement **hors du cluster** afin de conserver la supervision lorsque le cluster applicatif tombe. Un *taint* `NoSchedule` sur VM1 empêche d'y planifier des pods applicatifs.

### Ports principaux

| Port | Protocole | Service |
|---:|---|---|
| `22` | TCP | SSH (administration) |
| `80` / `443` | TCP | Trafic applicatif via Traefik |
| `443` | TCP | Wazuh Dashboard (VM4, HTTPS) |
| `6443` | TCP | API Kubernetes K3s |
| `8472` | UDP | Flannel VXLAN (VM1 ↔ VM2) |
| `3000` | TCP | Grafana (VM3) |
| `9090` | TCP | Prometheus (VM3) |
| `9100` | TCP | node-exporter (VM1, VM2) |
| `30080` | TCP | NodePort de l'application Flask |
| `30081` | TCP | NodePort kube-state-metrics |
| `30090` | TCP | NodePort métriques Traefik |
| `1514` / `1515` | TCP | Logs et enregistrement des agents Wazuh |
| `55000` | TCP | API Wazuh |

### Exposition de l'application

![Exposition des applications](docs/images/architecture-applications.png)

```text
Client ──► Traefik :80 ──(redirection)──► :443 ──► Gateway API ──► HTTPRoute ──► Service ──► Pods app-test
```

L'application est servie sous le nom `app-test.minicloud.local`. Ajoutez sur le poste client (fichier `hosts`) l'IP d'un nœud K3s :

```text
192.168.100.11 app-test.minicloud.local
```

> Le certificat TLS est auto-signé : le navigateur affichera un avertissement.

## Prérequis

- poste hôte avec virtualisation (référence : 8 processeurs logiques, 32 Go de RAM, 500 Go de disque) ;
- VMware Workstation Pro ;
- 4 VM Ubuntu Server 24.04 LTS avec IP fixes et SSH actif ;
- Ansible (exécuté depuis VM1), `kubectl`, Helm ;
- un dépôt GitHub **privé** (obligatoire avec un runner self-hosted) ;
- un runner GitHub Actions self-hosted sur VM1 ;
- un token GHCR (`GHCR_PAT`) et une clé SSH de déploiement (`DEPLOY_SSH_KEY`), stockés en **secrets GitHub**.

## Arborescence

```text
.
├── app/                        # Application Flask
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── k3s/manifests/              # Manifests Kubernetes
│   ├── deployment-test.yaml
│   ├── networkpolicy-app-test.yaml
│   └── HTTPRoute/
│       └── httproute-app-test.yaml
├── prometheus/
│   ├── prometheus.yml
│   └── alert.rules.yml
├── grafana/
│   ├── dashboards/supervision-k3s.json
│   └── provisioning/
├── wazuh/
│   ├── agent.conf              # Configuration centralisée des agents
│   ├── ossec.conf              # Configuration du manager (dont réponse active)
│   └── local_rules.xml         # Règles de détection personnalisées
├── docs/
│   ├── rapport-stage.pdf
│   └── images/
└── .github/
    ├── dependabot.yml
    └── workflows/
        ├── ci.yml
        ├── validate.yaml
        └── deploy.yaml
```

Le dépôt est organisé **par type de contenu** (et non par machine) : `deploy.yaml` ne déploie que les répertoires modifiés.

## Composants

### Provisioning Ansible

Ansible (sans agent, via SSH, idempotent) transforme les VM minimales en infrastructure opérationnelle : un playbook par VM (`site-vm1.yml` à `site-vm4.yml`) et neuf rôles (`common`, `k3s_server`, `k3s_worker`, `helm`, `traefik_provision`, `prometheus_provision`, `grafana_provision`, `wazuh_manager_provision`, `wazuh_agent_provision`). Les secrets (mot de passe Traefik, élévation de privilèges) sont protégés par **Ansible Vault**. Ansible installe les composants ; le **contenu** des configurations (règles, dashboards, manifests) est ensuite géré par GitHub Actions.

### K3s

- 1 serveur (VM1) + 1 worker (VM2), Traefik installé via Helm avec Gateway API ;
- 3 réplicas de l'application, probes de disponibilité et de vivacité, limites CPU/mémoire ;
- `NetworkPolicy` dédiée à l'application.

### Application Flask

| Route | Description |
|---|---|
| `/` | Page d'accueil |
| `/health` | État de l'application (probes Kubernetes) |
| `/metrics` | Métriques Prometheus (`prometheus_client`) |
| `/error` | Génération volontaire d'une erreur HTTP 500 |

```bash
curl http://192.168.100.11:30080/health
curl http://192.168.100.11:30080/metrics
curl -i http://192.168.100.11:30080/error
```

L'image (`app/Dockerfile`) s'exécute avec un utilisateur non privilégié (uid 1000) et expose le port `5000`.

### Prometheus et Grafana

![Architecture de supervision](docs/images/architecture-supervision.png)

- Prometheus : `http://192.168.100.12:9090` ; Grafana : `http://192.168.100.12:3000`.
- **7 jobs de collecte, 10 cibles** : `prometheus`, `node-exporter` (VM1, VM2), `kube-state-metrics`, `kubernetes-cadvisor`, `kubernetes-nodes`, `traefik`, `app-test`. Les nœuds sont découverts dynamiquement via l'API K3s.
- **4 règles d'alerte** (`prometheus/alert.rules.yml`) :

| Alerte | Condition | Sévérité |
|---|---|---|
| `CPUUsageHigh` | CPU moyen sur 5 min > 80 % pendant 2 min | warning |
| `PodNotRunning` | Pod hors phase `Running`/`Succeeded` pendant 2 min | critical |
| `ServiceDown` | `up == 0` pendant 1 min | critical |
| `HighMemoryUsage` | Mémoire d'un pod > 500 Mo pendant 3 min | warning |

- **Dashboard** `grafana/dashboards/supervision-k3s.json` : 9 panneaux (CPU/RAM des VM, CPU/RAM par pod, état des pods, disponibilité des services, trafic réseau, erreurs 5xx applicatives, erreurs HTTP Traefik), avec les alertes en annotations.

### Wazuh

![Architecture Wazuh](docs/images/architecture-wazuh.png)

Manager sur VM4 (`https://192.168.100.13`), agents sur VM1 et VM2, configuration centralisée sur le manager (`agent.conf`, synchronisée vers les agents). Le groupe `k3s-server` (VM1) ingère en plus le journal d'audit de l'API Kubernetes.

| Détection | Mécanisme |
|---|---|
| Force brute SSH | Règle `100001` (échec, niveau 10) puis `100002` (≥ 6 échecs en 2 min depuis la même IP, niveau 12) |
| Intégrité des fichiers (FIM) | Règles `100020` (`/etc/ssh/sshd_config`) et `100021` (`/etc/passwd`) ; `/etc/rancher/k3s` en temps réel |
| Audit API Kubernetes | Règle générique `100101` + une trentaine de règles par ressource/action (Secrets, RBAC, pods, namespaces, `pods/exec`) |
| Conformité | Module SCA, benchmark CIS Ubuntu 24.04, toutes les 12 h |

**Réponse active** : la règle `100002` déclenche `firewall-drop` (blocage de l'IP source pendant 120 s). Une liste blanche exclut `127.0.0.1` et `192.168.100.0/24`.

> ⚠️ La liste blanche couvre le sous-réseau du projet : pour démontrer le blocage depuis ce réseau, elle doit être désactivée temporairement. À tester avec prudence afin de ne pas bloquer votre adresse d'administration.

## Déploiement

Le déploiement nominal est automatique (voir [pipeline](#pipeline-cicd-devsecops)). Procédure manuelle, depuis VM1 :

```bash
# Vérifier le cluster
kubectl get nodes
kubectl get pods -A

# Secret d'accès au registre privé GHCR
kubectl create secret docker-registry ghcr-pull-secret \
  --docker-server=ghcr.io \
  --docker-username=VOTRE_UTILISATEUR \
  --docker-password=VOTRE_GHCR_PAT \
  --dry-run=client -o yaml | kubectl apply -f -

# Application
kubectl apply -f k3s/manifests/deployment-test.yaml
kubectl apply -f k3s/manifests/networkpolicy-app-test.yaml
kubectl apply -f k3s/manifests/HTTPRoute/httproute-app-test.yaml

# Vérification
kubectl get pods -l app=app-test
kubectl get service app-test-service
kubectl rollout status deployment/app-test --timeout=180s
```

> 🔐 Ne jamais enregistrer un token dans Git. Le pipeline crée/met à jour ce secret automatiquement.

## Pipeline CI/CD DevSecOps

![Pipeline CI/CD](docs/images/architecture-pipeline.png)

| Workflow | Déclencheur | Runner | Rôle |
|---|---|---|---|
| `ci.yml` | `app/**` ou le workflow | GitHub-hosted puis self-hosted | Build, scan Trivy, publication GHCR, déploiement de l'application |
| `validate.yaml` | `k3s/**`, `prometheus/**`, `grafana/**`, `wazuh/**` ou le workflow | GitHub-hosted | Validation des manifests et configurations |
| `deploy.yaml` | `k3s/**`, `prometheus/**`, `grafana/**`, `wazuh/**` | GitHub-hosted puis self-hosted | Déploiement ciblé des configurations modifiées |

**`ci.yml`** : checkout → build → scan Trivy (**blocage** si vulnérabilité `CRITICAL` ou `HIGH`) → publication → déploiement sur K3s avec l'image identifiée par le SHA du commit → attente du `rollout`.

Tags publiés :

```text
ghcr.io/mohnetcyber/mini-cloud-config/mini-cloud-app:latest
ghcr.io/mohnetcyber/mini-cloud-config/mini-cloud-app:<sha-du-commit>
```

**`deploy.yaml`** : manifests K3s appliqués sur VM1 ; configurations Prometheus (rechargement à chaud) et Grafana (redémarrage) transférées par SSH sur VM3 ; configurations Wazuh déposées sur VM4, puis redémarrage du manager.

**Dependabot** (`.github/dependabot.yml`) vérifie chaque semaine les dépendances Python et les actions GitHub.

**Secrets GitHub requis** : `GHCR_PAT`, `DEPLOY_SSH_KEY`.

## Scénarios de test

Six scénarios imposés par le sujet et un scénario d'audit Kubernetes. Détail dans le chapitre 7 du rapport.

| Scénario | Commande / action | Détection | Délai mesuré |
|---|---|---|---|
| 1. Arrêt du service | `kubectl scale deployment/app-test --replicas=0` | `ServiceDown` | firing ≈ 101 s |
| 2. Surcharge CPU / mémoire | `stress-ng` sur VM2 ; pod `mem-stress` (600 Mo) | `CPUUsageHigh`, `HighMemoryUsage` | ≈ 313 s / ≈ 224 s |
| 3. Suppression d'un pod | `kubectl delete pod <pod>` | Wazuh `100130`, `100127` | pod `Ready` en 8 s |
| 4. Tentatives SSH répétées | 10 connexions avec un utilisateur inexistant | Wazuh `100001`, `100002` | immédiat |
| 5. Fichier créé/supprimé dans `/etc/rancher/k3s/` | `touch` puis `rm` | Alertes FIM | quasi instantané |
| 6. Coupure réseau VM1 ↔ VM2 | règles `iptables` DROP | `ServiceDown`, nœud `NotReady` | ≈ 87 à 102 s |
| 7. Audit Kubernetes | Création/modification/suppression de Secrets, RBAC, namespaces, `pods/exec` | Wazuh `1001xx` | n.m. |

La modification de `/etc/ssh/sshd_config` (FIM) est démontrée au chapitre 6 du rapport.

## Sécurité

Principe directeur : **moindre privilège**, appliqué à chaque couche.

- **Système** : services sous utilisateurs dédiés non interactifs, clés SSH distinctes (Ansible / pipeline), `sudo` sans mot de passe limité aux commandes de déploiement, secrets protégés par Ansible Vault et secrets GitHub.
- **Kubernetes** : RBAC en lecture seule pour Prometheus et kube-state-metrics, compte de service du pipeline limité aux namespaces `default` et `traefik` (le kubeconfig administrateur n'est pas utilisé), control plane isolé par *taint*.
- **Conteneur** : `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `automountServiceAccountToken: false`.
- **Réseau** : redirection HTTP → HTTPS, terminaison TLS par Traefik, dashboard Traefik authentifié.
- **Chaîne de livraison** : dépôt privé, scan Trivy bloquant, déploiement par SHA de commit, Dependabot.

## Limites et évolutions

Limites identifiées (voir chapitre 8 du rapport) :

- un seul control plane et un seul worker (point de défaillance unique) ;
- pas de notification externe des alertes, pas de sauvegarde ;
- VM3 et VM4 non supervisées en ressources ; VM3 sans agent Wazuh ;
- application collectée via NodePort : une panne partielle de réplicas reste invisible ;
- runner self-hosted partageant VM1 avec le control plane et le kubeconfig administrateur ; pas de protection de branche ;
- certificats TLS auto-signés ; liste blanche de la réponse active trop large ;
- règles d'audit Kubernetes sans liste d'acteurs autorisés (bruit de niveau 12).

Pistes prioritaires : Alertmanager, procédure de sauvegarde/restauration, isolement du runner, `NetworkPolicy` en refus par défaut, WAF (Coraza), second worker et control plane multi-serveurs, protection de la branche `main`, puis infrastructure as code (Packer, Terraform, RKE2) pour un passage à l'échelle.

## Auteurs

- **El Mahdi Karym** : configurations Wazuh et Grafana.
- **Mohamed Traoré** : déploiement de la plateforme, K3s, Prometheus, scénarios de test.

Encadrante : **Pr. Marwa Boumaiz** (ENSA Fès). Jury : Pr. Marwa Boumaiz, Pr. Safae Sossi Alaoui.
