Wiki Détaillé du Projet :ProjetAPI - Gestion de Projets Étudiants
1. Introduction et Contexte Pédagogique
LeProjetAPI est une applicationRESTful développée dans le cadre du module "Versionning avec Git etGitHub" (B3 Jour/Soir). L'objectif de ce projet est de mettre en pratique l'ensemble du cycle de vie d'un projet logiciel en équipe, en insistant sur les bonnes pratiques de collaboration et d'automatisation.
L'API simule un système de gestion des soumissions de projets étudiants. Pour des raisons pédagogiques, notamment pour provoquer des conflits demerge et illustrer la gestion de la concurrence, le stockage des données n'utilise pas de base de données traditionnelle, mais un simple fichier JSON (db.json).
1.1.Stack Technique Détaillée
Le projet est basé sur l'Option B (Python) :
2. Architecture de l'API et Gestion des Données
L'application est centralisée autour du fichiermain.py et utilise un mécanisme simple de lecture/écriture pour persister les données dansdb.json.
2.1. Gestion de la "Base de Données" (db.json)
Le fichierdb.json est la source unique de vérité pour les données du projet. Il est structuré comme un dictionnaire contenant une liste de projets.
Mécanisme de persistance (main.py, lignes 39-51) [2] :
Conséquence Pédagogique : Ce mécanisme de lecture/écriture complète du fichier à chaque modification (POST, PUT, DELETE) est intentionnel pour maximiser les risques deconflits demerge lorsque plusieurs développeurs travaillent simultanément sur des fonctionnalités qui modifient la base de données.
2.2. Modèles de DonnéesPydantic
Les modèlesPydantic garantissent que les données échangées avec l'API sont structurées et valides.
# Modèle de base pour un projet stocké
classProject(BaseModel):
id:str
studentName:str
course:str
githubUrl:str
    grade:Optional[int]=None
# Modèle pour la création (données requises)
classProjectCreate(BaseModel):
studentName:str
course:str
githubUrl:str
# Modèle pour la notation
classGradeUpdate(BaseModel):
grade:int
3.Endpoints de l'API et Exemples d'Utilisation
Voici le détail de chaqueendpoint avec des exemples de requêtes (simulées viacurl ou un outil commePostman/Insomnia).
3.1. Création d'un Projet (POST)
Exemple de Requête :
curl-XPOST"http://127.0.0.1:8000/projects"\
-H"Content-Type: application/json"\
-d'{
           "studentName": "Alice Dupont",
           "course": "Versionning et Gestion de Projet",
           "githubUrl": "https://github.com/alice/mon-projet"
         }'
Exemple de Réponse (Succès - 200 OK) :
{
"id":"a1b2c3d4-e5f6-7890-1234-567890abcdef",
"studentName":"Alice Dupont",
"course":"Versionning et Gestion de Projet",
"githubUrl":"https://github.com/alice/mon-projet",
"grade":null
}
3.2. Lecture et Filtrage (GET)
Exemple de Requête (Filtrage) :
curl-XGET"http://127.0.0.1:8000/projects/course/versionning%20et%20gestion%20de%20projet"
3.3. Notation d'un Projet (PUT)
Exemple de Requête :
# Supposons que l'ID du projet est 'a1b2c3d4-...'
curl-XPUT"http://127.0.0.1:8000/projects/a1b2c3d4-e5f6-7890-1234-567890abcdef/grade"\
-H"Content-Type: application/json"\
-d'{"grade": 18}'
3.4. Suppression d'un Projet (DELETE)
Exemple de Requête :
curl-XDELETE"http://127.0.0.1:8000/projects/a1b2c3d4-e5f6-7890-1234-567890abcdef"
Réponse : 204 No Content (Succès) ou 404 NotFound.
3.5.Modification d'un Projet (UPDATE)
Exemple de Requête :
curl-XPOST"http://127.0.0.1:8000/projects/a1b2c3d4-e5f6-7890-1234-567890abcdef"
-H"Content-Type: application/json"\
-d'{
           "studentName": "Alice Dupont",
           "course": "Versionning et Gestion de Projet",
           "githubUrl": "https://github.com/alice/mon-projet"
         }'
Exemple de Réponse (Succès - 200 OK) :
{
"studentName":"Alice Dupont",
"course":"Versionning et Gestion de Projet",
"githubUrl":"https://github.com/alice/mon-projet",
"grade":null
}
4. Qualité de Code : GitHooks avecpre-commit
L'utilisation depre-commit est un point central du TP pour garantir que seul du code formaté et sans erreur de style entre dans le dépôt [1].
4.1. Configuration Détaillée (.pre-commit-config.yaml)
Le fichier de configuration spécifie les outils à exécuter avant chaquegit commit [3] :
repos:
-repo:https://github.com/pre-commit/pre-commit-hooks
rev:v4.6.0
hooks:
    -id:trailing-whitespace# Supprime les espaces inutiles en fin de ligne
    -id:end-of-file-fixer# Assure que les fichiers se terminent par une ligne vide
    -id:check-yaml# Vérifie la syntaxe des fichiers YAML
    -id:check-added-large-files# Empêche l'ajout de fichiers trop volumineux
-repo:https://github.com/psf/black
rev:24.4.2
hooks:
    -id:black# Formateur de code Python
-repo:https://github.com/pycqa/flake8
rev:7.1.0
hooks:
    -id:flake8# Linter Python
4.2. Impact sur le Flux de Travail
Formatage (black) : Siblack modifie un fichier, il le reformate automatiquement. Le développeur doit alors refaire ungitadd et ungit commit pour inclure ces modifications.
Linting (flake8) : Siflake8 trouve une erreur (ex: variable non utilisée, indentation incorrecte), ilbloque le commit. Le développeur doit corriger l'erreur manuellement avant de pouvoir continuer.
Installation :
pipinstallpre-commit
pre-commitinstall
5. Flux de Travail Collaboratif : Git Flow
Le projet adhère au modèleGit Flow pour une gestion structuréedes branches et des versions.
5.1. Branches Principales et Rôles
5.2. Étapes du Développement d'une Fonctionnalité
Préparation :
gitswitchdevelop
gitpullorigindevelop
gitswitch-cfeature/nom-de-la-feature
Développement et Commit : Coder la fonctionnalité. Lepre-commithook s'exécute ici.
gitcommit-m"Feat: Ajout de l'endpoint POST /projects (fixes #1)"
Push et PullRequest (PR) :
gitpushoriginfeature/nom-de-la-feature
# Ouvrir la PR surGitHub :feature/nom-de-la-feature ->develop
Revue de Code : La PR doit être approuvée par au moinsdeux membres de l'équipe. La CI doit passer au vert.
Gestion des Conflits : Si la PR est bloquée par un conflit, l'auteur doit :
gitswitchfeature/nom-de-la-feature
gitmergedevelop# Résoudre les conflits localement
gitpush# Pousser la résolution
Merge : Le Lead (ou l'auteur)merge la PR en utilisant l'optionSquash andMerge pour conserver un historiquedevelop propre et linéaire.
6. Automatisation Avancée :GitHub Actions (DevOps)
Le TP exige la mise en place de deuxworkflowsGitHub Actions pour l'Intégration Continue (CI) etla revue de code assistée par IA.
6.1. Protection de Branche
Le Lead doit configurer les règles de protection de branche surGitHub pourdevelop :
Exiger le passage des "statuschecks" (leworkflow CI).
Exiger au moins2 approbations derevue avant de pouvoirmerger.
6.2.Workflow CI de Base (ci.yml)
Ceworkflow est déclenché sur l'ouverture ou la mise à jour d'une PullRequest ciblantdevelop.
Objectif : Exécuter le linter (flake8) pour s'assurer que le code respecte les standards avant lemerge.
Structure (Simulée) :
name:CI - Qualité de Code
on:
pull_request:
branches:[develop ]
jobs:
lint:
runs-on:ubuntu-latest
steps:
    -uses:actions/checkout@v4
    -name:Set up Python
uses:actions/setup-python@v5
with:
python-version:'3.x'
    -name:Installdependencies
run:pipinstall flake8
    -name:Run Flake8 Linter
run:flake8 . --max-line-length=120 --strict
6.3.Workflow de Revue LLM et Notification (llm-review.yml)
Ceworkflow est déclenché sur l'ouverture ou la mise à jour d'une PR versdevelop. Il utilise des secretsGitHub pour interagir avec une API externe et envoyer des notifications.
SecretsGitHub Requis :
GEMINI_API_KEY : Clé d'API pour le modèle de langage.
MAIL_USERNAME : Nom d'utilisateur (email) pour l'envoi de notifications.
MAIL_PASSWORD : Mot de passe d'application généré pour l'envoi d'emails.
TEAM_EMAIL_LIST : Liste des emails des membresde l'équipe (séparés par des virgules).
Étapes Clés du Jobreview_and_notify (Simulées) :
GetDiff : Utilisation d'une action pour extraire les changements de code de la PR.
Call LLM : Envoi dudiff à l'API LLM avec un prompt spécifique :
"Tu es un relecteur de code expert. Analyse cediff. Si le code est bon,fournis des pistes d'amélioration. Si le code contient des bugs, liste-les. Réponds en français."
Comment on PR : Utilisation deactions/github-script pour poster la réponse du LLM encommentaire sur la PR, mentionnant l'auteur (@${{github.actor }}).
Send Email : Utilisation d'une action d'envoi d'email (ex:dawidd6/action-send-mail) pour notifier l'équipe de la revue.