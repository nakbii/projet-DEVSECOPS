# 🛡️ Guide DevSecOps Complet - OWASP Juice Shop

Ce document explique **étape par étape** comment exécuter le projet **OWASP Juice Shop** avec toute sa chaîne **DevSecOps** :
1. **Exécution locale & conteneurisée** (`Dockerfile` Distroless sécurisé & SBOM CycloneDX)
2. **Supervision & Observabilité** (`Prometheus` & `Grafana` avec alertes et tableau de bord automatisé)
3. **Sécurité du code & Détection de secrets** (`Gitleaks` & `SonarCloud` SAST)
4. **Analyse des vulnérabilités SCA, IaC & Conteneur** (`Trivy`)
5. **Pipeline CI/CD Sécurisée** (`GitHub Actions`)

---

## 📋 Architecture DevSecOps du Projet

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        PIPELINE CI/CD (GitHub Actions)                       │
│                                                                              │
│  [1. Code Push] ──► [2. Gitleaks] ──► [3. SonarCloud] ──► [4. Trivy FS/IaC]  │
│                      (Secrets)          (SAST/LCOV)        (SCA/Dockerfile)  │
│                                                                   │          │
│                                                                   ▼          │
│  [7. GitHub Security Tab] ◄── [6. Trivy Image Scan] ◄── [5. Docker Build]    │
│       (Rapports SARIF)          (OS & Libs CVEs)         (Distroless + SBOM) │
└──────────────────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                     SUPERVISION & RUNTIME (Docker Compose)                   │
│                                                                              │
│  ┌─────────────────────┐      /metrics (10s)     ┌────────────────────────┐  │
│  │  OWASP Juice Shop   │ ◄────────────────────── │       Prometheus       │  │
│  │   (Port : 3000)     │                         │      (Port : 9091)     │  │
│  └─────────────────────┘                         └───────────┬────────────┘  │
│                                                              │               │
│                                                       Source │ Alert Rules   │
│                                                              ▼               │
│                                                  ┌────────────────────────┐  │
│                                                  │        Grafana         │  │
│                                                  │      (Port : 3001)     │  │
│                                                  └────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Prérequis

Avant de commencer, assurez-vous d'avoir installé les outils suivants sur votre machine :

* **Git** : pour cloner et versionner le projet.
* **Docker Desktop** (ou Docker Engine + Docker Compose v2) : indispensable pour lancer l'application conteneurisée, la stack Prometheus/Grafana et les outils de scan en conteneur.
* **Node.js (v22 à v26, v24 recommandée)** & **npm** : uniquement si vous souhaitez lancer l'application ou les tests directement hors Docker.

Vérifiez vos versions dans un terminal (PowerShell ou Bash) :
```bash
git --version
docker --version
docker compose version
```

---

## 🚀 ÉTAPE 1 : Lancer l'application et la Supervision (Prometheus & Grafana)

Cette étape lance simultanément **OWASP Juice Shop**, **Prometheus** (collecte des métriques et évaluation des alertes) et **Grafana** (visualisation via tableau de bord préconfiguré).

### 1.1. Démarrer la stack avec Docker Compose
Exécutez la commande suivante à la racine du projet :

```bash
docker compose -f docker-compose.monitoring.yml up -d --build
```

#### 💡 Explication détaillée de ce qui se passe :
1. **Construction sécurisée (`juice-shop`)** :
   * Docker lit le fichier `Dockerfile` multi-stage.
   * **Stage 1 (`installer`)** : Installe les dépendances de production (`npm ci --omit=dev`), compile le code, génère l'inventaire des composants logiciels (**SBOM CycloneDX** via `npm run sbom`) et ajuste les permissions pour l'utilisateur non-privilégié `65532`.
   * **Stage 2 (`gcr.io/distroless/nodejs24-debian13`)** : Copie uniquement les artefacts nécessaires dans une image **Distroless** (sans shell `/bin/sh`, sans gestionnaire de paquets, réduisant drastiquement la surface d'attaque) et exécute l'application sous l'utilisateur non-root `USER 65532`.
2. **Démarrage de Prometheus (`prometheus`)** :
   * Exposé sur le port hôte **`9091`** (`http://localhost:9091`, mappé vers le port interne `9090` du conteneur pour éviter tout conflit avec le port `9090` souvent réservé sur Windows).
   * Monte le fichier `monitoring/prometheus/prometheus.yml` qui configure la collecte automatique (scraping) sur `http://juice-shop:3000/metrics` toutes les **10 secondes**.
   * Charge les règles d'alerte définies dans `monitoring/prometheus/alert_rules.yml` (indisponibilité du serveur, taux élevé d'erreurs HTTP 5XX, consommation RAM > 500 Mo, erreurs multiples d'upload de fichiers).
3. **Démarrage et Provisioning de Grafana (`grafana`)** :
   * Monte `monitoring/grafana/provisioning/datasources/datasource.yml` : connecte automatiquement Prometheus comme source de données par défaut.
   * Monte `monitoring/grafana/provisioning/dashboards/dashboard.yml` et `monitoring/grafana-dashboard.json` : importe automatiquement le dashboard officiel d'OWASP Juice Shop dès le démarrage, sans aucune action manuelle.

### 1.2. Vérifier que les 3 conteneurs tournent
```bash
docker compose -f docker-compose.monitoring.yml ps
```

### 1.3. Accéder aux interfaces web

| Service | URL | Identifiants / Détails |
| :--- | :--- | :--- |
| **OWASP Juice Shop** | http://localhost:3000 | Application web cible |
| **Métriques Brutes** | http://localhost:3000/metrics | Endpoint Prometheus exposé par `routes/metrics.ts` |
| **Prometheus UI** | http://localhost:9091 | Menu **Status > Targets** (vérifier que `juice-shop` est `UP`) et **Alerts** |
| **Grafana UI** | http://localhost:3001 | Utilisateur : `admin` / Mot de passe : `juiceshop` |

#### 📊 Visualiser le Dashboard dans Grafana :
1. Ouvrez http://localhost:3001 et connectez-vous avec `admin` / `juiceshop`.
2. Dans le menu latéral gauche, cliquez sur **Dashboards**.
3. Ouvrez le dossier **OWASP Juice Shop** puis cliquez sur **OWASP Juice Shop**.
4. Vous y verrez en temps réel :
   * La progression des challenges de sécurité par difficulté et catégorie (`juiceshop_challenges_solved`).
   * Le score de triche (`juiceshop_cheat_score`).
   * Les métriques HTTP (`http_requests_count`), les uploads de fichiers (`file_uploads_count`, `file_upload_errors`) et la santé Node.js (CPU, RAM, Event Loop Lag).

---

## 🔐 ÉTAPE 2 : Détection de Secrets avec Gitleaks (Localement)

**Gitleaks** analyse le code source et l'historique Git pour détecter les clés d'API, mots de passe ou jetons accidentellement commis.

### 2.1. Exécuter Gitleaks via Docker
```bash
docker run --rm -v "${PWD}:/path" zricethezav/gitleaks:latest detect --source="/path" --config="/path/.gitleaks.toml" -v
```

#### 💡 Explication détaillée de cette étape :
* Comme **OWASP Juice Shop** est une application d'entraînement contenant volontairement de fausses clés privées et secrets pour ses exercices (`encryptionkeys/`, `data/static/`, `lib/insecurity.ts`), le fichier `.gitleaks.toml` utilise une liste blanche (`[allowlist]`) ciblée sur ces fichiers pédagogiques.
* Ainsi, si un développeur ajoute par erreur un vrai secret (token AWS, clé GitHub, mot de passe) dans un nouveau fichier ou une route applicative, Gitleaks le détecte immédiatement.

---

## 🛡️ ÉTAPE 3 : Analyse de Vulnérabilités avec Trivy (SCA, Dockerfile & Image)

**Trivy** (d'Aqua Security) est utilisé à trois niveaux complémentaires dans notre approche DevSecOps.

### 3.1. Niveau 1 : Scan SCA (Software Composition Analysis - Dépendances npm)
Analyse les fichiers `package-lock.json` à la recherche de vulnérabilités connues (CVE) dans les bibliothèques tierces :
```bash
docker run --rm -v "${PWD}:/project" aquasec/trivy:latest fs /project --severity CRITICAL,HIGH --skip-dirs /project/infrastructure,/project/data/static/codefixes
```

### 3.2. Niveau 2 : Scan IaC / Configuration (`Dockerfile` & `docker-compose`)
Vérifie que le `Dockerfile` respecte les bonnes pratiques de sécurité (utilisateur non-root, absence de secrets en dur, ports exposés, etc.) :
```bash
docker run --rm -v "${PWD}:/project" aquasec/trivy:latest config /project --severity CRITICAL,HIGH,MEDIUM --skip-dirs /project/infrastructure
```

### 3.3. Niveau 3 : Scan de l'Image Conteneur Construite
Analyse les couches du système d'exploitation Debian Distroless et les paquets embarqués dans l'image finale :
```bash
# 1. Construire l'image si ce n'est pas déjà fait
docker build -t juice-shop:devsecops .

# 2. Scanner l'image avec Trivy
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image juice-shop:devsecops --severity CRITICAL,HIGH --ignore-unfixed
```

#### 💡 Explication détaillée de cette étape :
* `--severity CRITICAL,HIGH` : Filtre les vulnérabilités critiques et hautes pour prioriser la remédiation.
* `--ignore-unfixed` : Affiche uniquement les vulnérabilités pour lesquelles un correctif (patch) existe déjà.
* `--skip-dirs .../infrastructure` : Ignore le dossier `infrastructure/` car il contient des fichiers Terraform volontairement vulnérables utilisés par des challenges Juice Shop.

---

## 🔍 ÉTAPE 4 : Configurer l'Analyse Statique (SAST) avec SonarCloud

**SonarCloud** inspecte la qualité du code TypeScript/JavaScript/Angular, détecte les failles de sécurité (SAST - *Static Application Security Testing*), les *Security Hotspots*, les bugs et agrège la couverture de tests (`LCOV`).

### 4.1. Fichier de configuration
Le fichier `sonar-project.properties` à la racine configure :
* `sonar.sources` : Les dossiers contenant le code serveur (`app.ts`, `server.ts`, `lib`, `routes`, `models`, `data`) et client Angular (`frontend/src/app`).
* `sonar.tests` : Les tests unitaires et d'intégration (`test`, `frontend/src/app`).
* `sonar.exclusions` : Exclut `node_modules`, les fichiers générés et les dossiers de challenges statiques (`data/static/codefixes/**`, `infrastructure/**`).
* `sonar.javascript.lcov.reportPaths` : Chemins vers les rapports de couverture de tests unitaires et API.

### 4.2. Lier votre projet à SonarCloud
1. Rendez-vous sur [https://sonarcloud.io](https://sonarcloud.io) et connectez-vous avec votre compte GitHub.
2. Cliquez sur **"+" > Analyze new project** et sélectionnez votre dépôt GitHub `juice-shop`.
3. Choisissez **With GitHub Actions** comme méthode d'analyse.
4. Récupérez les 3 valeurs fournies par SonarCloud :
   * `SONAR_TOKEN`
   * `SONAR_ORGANIZATION` (ex. `mon-org-github`)
   * `SONAR_PROJECT_KEY` (ex. `mon-org-github_juice-shop`)
5. *(Optionnel)* Vous pouvez aussi remplacer directement `your-sonarcloud-org` et `your-sonarcloud-project-key` dans `sonar-project.properties`.

---

## ⚙️ ÉTAPE 5 : Exécuter le Pipeline CI/CD Sécurisé sur GitHub Actions

Le pipeline DevSecOps complet est défini dans `.github/workflows/devsecops.yml`.

### 5.1. Configurer les Secrets dans GitHub
Sur votre dépôt GitHub :
1. Allez dans **Settings > Secrets and variables > Actions**.
2. Cliquez sur **New repository secret** et ajoutez :
   * `SONAR_TOKEN` : Votre token généré sur SonarCloud.
   * `SONAR_ORGANIZATION` : La clé de votre organisation SonarCloud.
   * `SONAR_PROJECT_KEY` : La clé de votre projet SonarCloud.

### 5.2. Déclencher le Pipeline
Le pipeline se lance automatiquement lors d'un `git push` ou d'une `Pull Request` sur `master`, `main` ou `develop`, ou manuellement depuis l'interface GitHub :

```bash
git add .
git commit -s -m "feat(devsecops): add Prometheus/Grafana monitoring and DevSecOps CI/CD pipeline"
git push origin master
```
*(Ou allez dans l'onglet **Actions > DevSecOps Security Pipeline > Run workflow** sur GitHub).*

### 5.3. Explication détaillée des 4 Jobs du Pipeline (`.github/workflows/devsecops.yml`)

#### Job 1 : `gitleaks-secret-scan` (Secret Detection)
* Récupère l'intégralité de l'historique Git (`fetch-depth: 0`).
* Exécute `gitleaks/gitleaks-action@v2` avec `.gitleaks.toml` pour détecter toute fuite de secret dans les commits.

#### Job 2 : `sonarcloud-sast` (SAST & Quality Gate)
* Installe l'environnement Node.js 24 et les dépendances (`npm ci`).
* Exécute les tests unitaires serveur avec génération du rapport de couverture (`npm run test:server:coverage`).
* Envoie le code source et le rapport `server-lcov.info` à **SonarCloud** via `SonarSource/sonarcloud-github-action@v4`.

#### Job 3 : `trivy-source-and-config-scan` (SCA & IaC Security)
* **Étape SCA (`scan-type: fs`)** : Scanne les dépendances du projet et génère un fichier standardisé `trivy-fs-results.sarif`.
* **Upload SARIF** : Envoie le rapport dans l'onglet **Security > Code scanning alerts** de GitHub via `github/codeql-action/upload-sarif@v3`.
* **Étape IaC (`scan-type: config`)** : Audite le `Dockerfile` et les fichiers Docker Compose pour détecter toute mauvaise configuration de sécurité.

#### Job 4 : `docker-build-and-trivy-scan` (Build & Container Security)
* S'exécute après les scans du code source (`needs: [gitleaks-secret-scan, trivy-source-and-config-scan]`).
* Construit l'image Docker de l'application à partir du `Dockerfile` avec `docker/build-push-action@v6`.
* Scanne l'image fraîchement construite (`juice-shop-devsecops:<commit-sha>`) avec **Trivy** (`vuln-type: os,library`).
* Affiche un tableau récapitulatif dans les logs GitHub Actions **et** exporte un rapport `trivy-image-results.sarif` directement dans l'onglet **Security** de GitHub.

> 💡 **Note sur le mode Audit (`continue-on-error: true` / `exit-code: "0"`)** :
> Parce qu'OWASP Juice Shop est une application *intentionnellement vulnérable* destinée à la formation en cybersécurité, les étapes de scan sont configurées en **mode Audit non-bloquant**. Cela permet au pipeline d'exécuter 100 % des contrôles et de publier tous les rapports dans SonarCloud et GitHub Security sans interrompre le build sur les vulnérabilités pédagogiques connues.
> Pour passer en **mode Bloquant (Strict)** sur un projet de production, remplacez simplement `continue-on-error: true` par `false` et `exit-code: "0"` par `exit-code: "1"` dans `.github/workflows/devsecops.yml`.

---

## 🧹 ÉTAPE 6 : Arrêter et Nettoyer l'Environnement Local

Pour arrêter les conteneurs Prometheus, Grafana et Juice Shop :
```bash
docker compose -f docker-compose.monitoring.yml down
```

Pour arrêter les conteneurs **et** supprimer les volumes de données persistants (historique Prometheus et base Grafana) :
```bash
docker compose -f docker-compose.monitoring.yml down -v
```

---

## 📂 Récapitulatif des Fichiers DevSecOps du Projet

| Fichier | Rôle |
| :--- | :--- |
| `Dockerfile` | Construction multi-stage sécurisée (SBOM CycloneDX + image Google Distroless + utilisateur non-root `65532`) |
| `docker-compose.monitoring.yml` | Déploiement orchestré de Juice Shop + Prometheus + Grafana |
| `monitoring/prometheus/prometheus.yml` | Configuration du scraping Prometheus sur `/metrics` |
| `monitoring/prometheus/alert_rules.yml` | Règles d'alertes de disponibilité, erreurs HTTP 5XX, mémoire et uploads |
| `monitoring/grafana/provisioning/datasources/datasource.yml` | Connexion automatique de Grafana à Prometheus |
| `monitoring/grafana/provisioning/dashboards/dashboard.yml` | Chargement automatique du dashboard dans Grafana |
| `monitoring/grafana-dashboard.json` | Tableau de bord complet des métriques applicatives et sécurité |
| `.gitleaks.toml` | Configuration Gitleaks pour la détection de secrets |
| `sonar-project.properties` | Configuration de l'analyse SAST et couverture de code SonarCloud |
| `.github/workflows/devsecops.yml` | Pipeline CI/CD GitHub Actions (Gitleaks + SonarCloud + Docker Build + Trivy) |
| `README_DEVSECOPS.md` | Ce guide pas-à-pas détaillé |
