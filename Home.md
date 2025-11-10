# Wiki Détaillé du Projet : ProjetAPI - Gestion de Projets Étudiants

## 1. Introduction et Contexte Pédagogique

Le ProjetAPI est une application RESTful développée dans le cadre du module "Versionning avec Git et GitHub" (B3 Jour/Soir). L'objectif de ce projet est de mettre en pratique l'ensemble du cycle de vie d'un projet logiciel en équipe, en insistant sur les bonnes pratiques de collaboration et d'automatisation.

L'API simule un système de gestion des soumissions de projets étudiants. Pour des raisons pédagogiques, notamment pour provoquer des conflits de merge et illustrer la gestion de la concurrence, le stockage des données n'utilise pas de base de données traditionnelle, mais un simple fichier JSON (`db.json`).

### 1.1. Stack Technique Détaillée

Le projet est basé sur l'Option B (Python) :
## Démarrage du serveur

Après avoir cloné le dépôt :

```bash
# 1. Installer les dépendances du projet
pip install -r requirements.txt

# 2. Installer et activer les Git hooks (pre-commit)
pip install pre-commit
pre-commit install

# 3. Lancer le serveur FastAPI en mode développement
uvicorn main:app --reload
```

## 2. Architecture de l'API et Gestion des Données

L'application est centralisée autour du fichier `main.py` et utilise un mécanisme simple de lecture/écriture pour persister les données dans `db.json`.

### 2.1. Gestion de la "Base de Données" (`db.json`)

Le fichier `db.json` est la source unique de vérité pour les données du projet. Il est structuré comme un dictionnaire contenant une liste de projets.

**Mécanisme de persistance** (`main.py`, lignes 39-51) [2] :

**Conséquence Pédagogique** : Ce mécanisme de lecture/écriture complète du fichier à chaque modification (POST, PUT, DELETE) est intentionnel pour maximiser les risques de conflits de merge lorsque plusieurs développeurs travaillent simultanément sur des fonctionnalités qui modifient la base de données.

### 2.2. Modèles de Données Pydantic

Les modèles Pydantic garantissent que les données échangées avec l'API sont structurées et valides.

```python
# Modèle de base pour un projet stocké
class Project(BaseModel):
    id: str
    studentName: str
    course: str
    githubUrl: str
    grade: Optional[int] = None

# Modèle pour la création (données requises)
class ProjectCreate(BaseModel):
    studentName: str
    course: str
    githubUrl: str

# Modèle pour la notation
class GradeUpdate(BaseModel):
    grade: int
```

## 3. Endpoints de l'API et Exemples d'Utilisation

Voici le détail de chaque endpoint avec des exemples de requêtes (simulées via `curl` ou un outil comme Postman/Insomnia).

### 3.1. Création d'un Projet (POST)

**Exemple de Requête** :

```bash
curl -X POST "http://127.0.0.1:8000/projects" \
-H "Content-Type: application/json" \
-d '{
    "studentName": "Alice Dupont",
    "course": "Versionning et Gestion de Projet",
    "githubUrl": "https://github.com/alice/mon-projet"
}'
```

**Exemple de Réponse** (Succès - 200 OK) :

```json
{
    "id": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
    "studentName": "Alice Dupont",
    "course": "Versionning et Gestion de Projet",
    "githubUrl": "https://github.com/alice/mon-projet",
    "grade": null
}
```

### 3.2. Lecture et Filtrage (GET)

**Exemple de Requête** (Filtrage) :

```bash
curl -X GET "http://127.0.0.1:8000/projects/course/versionning%20et%20gestion%20de%20projet"
```

### 3.3. Notation d'un Projet (PUT)

**Exemple de Requête** :

```bash
# Supposons que l'ID du projet est 'a1b2c3d4-...'
curl -X PUT "http://127.0.0.1:8000/projects/a1b2c3d4-e5f6-7890-1234-567890abcdef/grade" \
-H "Content-Type: application/json" \
-d '{"grade": 18}'
```

### 3.4. Suppression d'un Projet (DELETE)

**Exemple de Requête** :

```bash
curl -X DELETE "http://127.0.0.1:8000/projects/a1b2c3d4-e5f6-7890-1234-567890abcdef"
```

**Réponse** : 204 No Content (Succès) ou 404 Not Found.

### 3.5. Modification d'un Projet (UPDATE)

**Exemple de Requête** :

```bash
curl -X POST "http://127.0.0.1:8000/projects/a1b2c3d4-e5f6-7890-1234-567890abcdef" \
-H "Content-Type: application/json" \
-d '{
    "studentName": "Alice Dupont",
    "course": "Versionning et Gestion de Projet",
    "githubUrl": "https://github.com/alice/mon-projet"
}'
```

**Exemple de Réponse** (Succès - 200 OK) :

```json
{
    "studentName": "Alice Dupont",
    "course": "Versionning et Gestion de Projet",
    "githubUrl": "https://github.com/alice/mon-projet",
    "grade": null
}
```

## 4. Qualité de Code : Git Hooks avec pre-commit

L'utilisation de `pre-commit` est un point central du TP pour garantir que seul du code formaté et sans erreur de style entre dans le dépôt [1].

### 4.1. Configuration Détaillée (`.pre-commit-config.yaml`)

Le fichier de configuration spécifie les outils à exécuter avant chaque `git commit` [3] :

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: trailing-whitespace  # Supprime les espaces inutiles en fin de ligne
      - id: end-of-file-fixer    # Assure que les fichiers se terminent par une ligne vide
      - id: check-yaml           # Vérifie la syntaxe des fichiers YAML
      - id: check-added-large-files  # Empêche l'ajout de fichiers trop volumineux
  - repo: https://github.com/psf/black
    rev: 24.4.2
    hooks:
      - id: black  # Formateur de code Python
  - repo: https://github.com/pycqa/flake8
    rev: 7.1.0
    hooks:
      - id: flake8  # Linter Python
```

### 4.2. Impact sur le Flux de Travail

**Formatage (black)** : Si `black` modifie un fichier, il le reformate automatiquement. Le développeur doit alors refaire un `git add` et un `git commit` pour inclure ces modifications.

**Linting (flake8)** : Si `flake8` trouve une erreur (ex: variable non utilisée, indentation incorrecte), il bloque le commit. Le développeur doit corriger l'erreur manuellement avant de pouvoir continuer.

**Installation** :

```bash
pip install pre-commit
pre-commit install
```

## 5. Flux de Travail Collaboratif : Git Flow

Le projet adhère au modèle Git Flow pour une gestion structurée des branches et des versions.

### 5.1. Branches Principales et Rôles

### 5.2. Étapes du Développement d'une Fonctionnalité

**Préparation** :

```bash
git switch develop
git pull origin develop
git switch -c feature/nom-de-la-feature
```

**Développement et Commit** : Coder la fonctionnalité. Le pre-commit hook s'exécute ici.

```bash
git commit -m "Feat: Ajout de l'endpoint POST /projects (fixes #1)"
```

**Push et Pull Request (PR)** :

```bash
git push origin feature/nom-de-la-feature
# Ouvrir la PR sur GitHub : feature/nom-de-la-feature -> develop
```

**Revue de Code** : La PR doit être approuvée par au moins deux membres de l'équipe. La CI doit passer au vert.

**Gestion des Conflits** : Si la PR est bloquée par un conflit, l'auteur doit :

```bash
git switch feature/nom-de-la-feature
git merge develop  # Résoudre les conflits localement
git push  # Pousser la résolution
```

**Merge** : Le Lead (ou l'auteur) merge la PR en utilisant l'option Squash and Merge pour conserver un historique `develop` propre et linéaire.

## 6. Automatisation Avancée : GitHub Actions (DevOps)

Le TP exige la mise en place de deux workflows GitHub Actions pour l'Intégration Continue (CI) et la revue de code assistée par IA.

### 6.1. Protection de Branche

Le Lead doit configurer les règles de protection de branche sur GitHub pour `develop` :

- Exiger le passage des "status checks" (le workflow CI).
- Exiger au moins 2 approbations de revue avant de pouvoir merger.

### 6.2. Workflow CI de Base (`ci.yml`)

Ce workflow est déclenché sur l'ouverture ou la mise à jour d'une Pull Request ciblant `develop`.

**Objectif** : Exécuter le linter (flake8) pour s'assurer que le code respecte les standards avant le merge.

**Structure (Simulée)** :

```yaml
name: CI - Qualité de Code
on:
  pull_request:
    branches: [develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.x'
      - name: Install dependencies
        run: pip install flake8
      - name: Run Flake8 Linter
        run: flake8 . --max-line-length=120 --strict
```

### 6.3. Workflow de Revue LLM et Notification (`llm-review.yml`)

Ce workflow est déclenché sur l'ouverture ou la mise à jour d'une PR vers `develop`. Il utilise des secrets GitHub pour interagir avec une API externe et envoyer des notifications.

**Secrets GitHub Requis** :

- `GEMINI_API_KEY` : Clé d'API pour le modèle de langage.
- `MAIL_USERNAME` : Nom d'utilisateur (email) pour l'envoi de notifications.
- `MAIL_PASSWORD` : Mot de passe d'application généré pour l'envoi d'emails.
- `TEAM_EMAIL_LIST` : Liste des emails des membres de l'équipe (séparés par des virgules).

**Étapes Clés du Job `review_and_notify` (Simulées)** :

- **Get Diff** : Utilisation d'une action pour extraire les changements de code de la PR.
- **Call LLM** : Envoi du diff à l'API LLM avec un prompt spécifique :

  ```
  Tu es un relecteur de code expert. Analyse ce diff. Si le code est bon, fournis des pistes d'amélioration. Si le code contient des bugs, liste-les. Réponds en français.
  ```

- **Comment on PR** : Utilisation de `actions/github-script` pour poster la réponse du LLM en commentaire sur la PR, mentionnant l'auteur (@${{github.actor }}).
- **Send Email** : Utilisation d'une action d'envoi d'email (ex: `dawidd6/action-send-mail`) pour notifier l'équipe de la revue.