# Odoo CI/CD — projet PFA

[![CI/CD](https://github.com/ilyasZAOUIA/odoo-cicd-pfa/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/ilyasZAOUIA/odoo-cicd-pfa/actions/workflows/ci-cd.yml)

Pipeline CI/CD GitHub Actions pour des modules Odoo 17 personnalisés : lint, image Docker construite une seule fois puis signée, scan de vulnérabilités, tests Odoo, déploiement en staging avec rollback automatique et déploiement en production en blue-green sans coupure.

Projet réalisé dans le cadre de mon PFA chez BAAM Construction, sur un module de gestion du matériel de chantier.

## Pipeline

```mermaid
flowchart LR
    lint[Lint<br/>flake8 + pylint-odoo] --> build[Build image<br/>push GHCR + cosign]
    build --> scan[Trivy<br/>CRITICAL bloquant]
    build --> test[Tests Odoo<br/>PostgreSQL éphémère]
    scan --> latest[Tag :latest]
    test --> latest
    latest -- "branche staging" --> stg[Deploy staging<br/>backup → migration → smoke → charge<br/>rollback image + DB]
    latest -- "branche main" --> prod[Deploy production<br/>blue-green via nginx]
```

| Étape | Ce qu'elle fait |
|-------|-----------------|
| **Lint** | `flake8` et `pylint-odoo` (règles Odoo 17) sur le module. |
| **Build** | Image construite **une seule fois**, taguée par SHA, poussée sur GHCR, puis **signée avec cosign** par digest. Les étapes suivantes réutilisent cette image exacte. |
| **Scan** | Rapport Trivy CRITICAL + HIGH, puis contrôle qui fait échouer le pipeline sur une CVE CRITICAL corrigeable. |
| **Tests** | `odoo --test-enable` dans l'image, contre un PostgreSQL de service : tests unitaires, test d'un flux métier (réception puis sortie de stock) et test de droits d'accès (un utilisateur portail ne peut pas créer de matériel). |
| **Staging** | Backup `pg_dump`, déploiement, migration du module (`-u`), smoke test XML-RPC (authentification, création, suppression), test de charge léger. En cas d'échec : retour à l'image précédente et restauration de la base. |
| **Production** | Blue-green : la nouvelle version est déployée sur la couleur inactive, migrée et testée ; nginx ne bascule le trafic qu'après un smoke test réussi. En cas d'échec, le trafic reste sur l'ancienne couleur et la base est restaurée. |
| **Notifications** | Discord à chaque échec, et à chaque déploiement réussi. |

## Module `mon_module_demo`

Modèle `baam.materiel` : référence, quantité, prix unitaire, fournisseur, date de réception, catégorie (gros œuvre, second œuvre, finition) et valeur de stock calculée. Une contrainte interdit les quantités négatives (`ValidationError`).

Le dossier `migrations/17.0.1.1.0/` montre la stratégie de migration : un script `pre-migrate` avant le chargement du module et un `post-migrate` qui affecte une catégorie aux enregistrements existants.

## Lancer en local

```bash
cp .env.example .env                         # remplacer CHANGE_ME
cp config/odoo.conf.example config/odoo.conf # remplacer CHANGE_ME
docker compose up -d --build
```

Odoo est disponible sur `http://localhost:8069`. Pour lancer les tests du module :

```bash
docker compose run --rm odoo odoo -d test_db -i mon_module_demo \
  --test-enable --test-tags /mon_module_demo --stop-after-init
```

## Configuration GitHub

**Secrets du dépôt** : `DISCORD_WEBHOOK`, `COSIGN_PRIVATE_KEY`, `COSIGN_PASSWORD` (paire de `cosign.pub`), `GHCR_TOKEN`, `SMOKE_USER`, `SMOKE_PASSWORD`.

**Déploiements** : les jobs staging et production tournent sur un runner self-hosted qui contient `~/deployments/staging` et `~/deployments/production` (Compose, avec nginx et les services `odoo_blue` / `odoo_green` en production). Ils utilisent les environnements GitHub `staging` et `production`, ce qui permet d'exiger une validation manuelle avant la production.

Vérifier la signature d'une image :

```bash
cosign verify --key cosign.pub ghcr.io/ilyaszaouia/odoo-baam:<sha>
```

## Structure

```
.
├── .github/workflows/ci-cd.yml   # pipeline complet
├── Dockerfile                    # odoo:17.0 + modules personnalisés
├── docker-compose.yml            # environnement local
├── config/odoo.conf.example
├── custom_addons/
│   ├── mon_module_demo/          # module matériel, tests, migrations
│   └── pipeline_demo/            # module minimal pour tester le pipeline
├── scripts/
│   ├── smoke_test.py             # smoke test XML-RPC
│   └── load_test.sh              # test de charge léger
└── cosign.pub                    # clé publique de vérification des images
```
