# TP IaC Local - Infrastructure as Code avec Terraform et Docker

## Description
Travaux pratiques d'Infrastructure as Code (IaC) utilisant Terraform pour orchestrer des conteneurs Docker et automatiser le déploiement via GitHub Actions.

## Architecture

L'infrastructure comprend :
- **Base de données PostgreSQL** (port 5433)
- **Application web Nginx** (port 8080)

## Structure du Projet

```
tp-iac-local/
├── main.tf              # Ressources Terraform (provider Docker, containers)
├── variables.tf         # Variables configurables (ports, credentials)
├── outputs.tf           # Informations de sortie après déploiement
├── Dockerfile_app       # Image de l'application web Nginx
├── .gitignore          # Exclusions Git
└── .github/
    └── workflows/
        └── main.yml     # Pipeline CI/CD GitHub Actions
```

## Déploiement Local

### Prérequis
- Docker Desktop ou Docker Engine
- Terraform CLI (version ≥ 1.0)
- Git

### Étapes du Cycle de Vie du Déploiement (DLC)

1. **Initialisation**
   ```bash
   terraform init
   ```

2. **Planification**
   ```bash
   terraform plan
   ```

3. **Application**
   ```bash
   terraform apply -auto-approve
   ```

4. **Validation**
   - Application web : http://localhost:8080
   - Base de données : localhost:5433

5. **Destruction**
   ```bash
   terraform destroy -auto-approve
   ```

## Pipeline CI/CD

Le pipeline GitHub Actions s'exécute automatiquement à chaque push sur la branche `main` :

1. **Setup Terraform** - Installation de Terraform
2. **Init** - Initialisation du state
3. **Plan** - Validation et détection des changements
4. **Apply** - Déploiement continu (si Plan réussit)

## Variables Configurables

Dans `variables.tf` :
- `db_name` : Nom de la base de données (défaut: `devops_db`)
- `db_user` : Utilisateur PostgreSQL (défaut: `devops_user`)
- `db_password` : Mot de passe (défaut: `strongpassword123`)
- `db_port_external` : Port externe PostgreSQL (défaut: `5433`)
- `app_port_external` : Port externe application (défaut: `8080`)

## Test de l'Automatisation CI/CD

1. Modifiez une variable dans `variables.tf`
2. Commitez et poussez :
   ```bash
   git add variables.tf
   git commit -m "Update database password"
   git push
   ```
3. Observez l'exécution du pipeline dans l'onglet **Actions** de GitHub

## Notes

- Le port PostgreSQL a été changé de 5432 à 5433 pour éviter les conflits avec d'autres instances locales
- Le pipeline CI/CD est configuré pour s'exécuter sur GitHub Actions runners (Ubuntu)
- Les credentials de la base de données sont à des fins de démonstration uniquement

## Auteur
Lab TP IaC - DevOps Engineering
