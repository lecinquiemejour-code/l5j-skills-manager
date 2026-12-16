# Modèles des fichiers d'accueil du dépôt

À utiliser pendant la mise en route (étape 6 de `mise-en-route.md`) : ces textes sont déposés tels quels dans un nouveau dépôt, après avoir remplacé les éléments entre chevrons. Ils s'adressent aux personnes qui ouvrent le dépôt dans leur navigateur, y compris celles qui n'utilisent pas Claude.

Ne dépose pas ce fichier lui-même dans le dépôt : crée un fichier par modèle, avec le nom indiqué dans chaque titre.

Les fiches ChatGPT et Copilot sont marquées « work in progress » : leurs procédures ont été relevées dans la documentation de ces outils en décembre 2026, sans essai réel. Garde cette mention tant que l'utilisateur n'a pas confirmé que la procédure fonctionne chez lui. S'il signale un écart, corrige la fiche concernée dans son dépôt, après accord.

## Sommaire

1. `README.md`
2. `skills/LISEZMOI.md`
3. `INSTALLER-CLAUDE.md`
4. `INSTALLER-CHATGPT.md`
5. `INSTALLER-COPILOT.md`
6. `plugins/LISEZMOI.md`

## 1. Fichier `README.md`

```markdown
# <depot>

Bibliothèque de skills de <nom ou compte>.

## À quoi sert ce dépôt

Ce dépôt conserve des skills au format ouvert Agent Skills.
Il sert à les ranger, à garder l'historique de leurs versions et à les réinstaller.

Les skills sont rangés en clair : chaque fichier peut être lu directement sur cette page.

## Installer un skill

Ouvre la fiche qui correspond à ton outil :

- [Claude](INSTALLER-CLAUDE.md)
- [ChatGPT](INSTALLER-CHATGPT.md) (work in progress)
- [Microsoft 365 Copilot](INSTALLER-COPILOT.md) (work in progress)

## Organisation

    skills/
    ├── nom-du-skill/
    │   ├── SKILL.md        (obligatoire : les instructions du skill)
    │   ├── references/     (facultatif : documents de référence)
    │   └── scripts/        (facultatif : scripts)
    └── autre-skill/
        └── SKILL.md

    plugins/                (présent seulement si des plug-ins sont rangés)
    └── nom-du-plug-in/
        ├── .claude-plugin/plugin.json   (le nom et la version du plug-in)
        └── skills/                      (les skills du plug-in)

## Règles de rangement

- Un dossier par skill, dans `skills/`.
- Un dossier par plug-in, dans `plugins/`.
- Le nom du dossier est le nom du skill ou du plug-in. Il ne change jamais.
- Le fichier principal s'appelle toujours `SKILL.md`.
- Aucun mot de passe ni clé d'accès dans les fichiers.

## Versions

Chaque modification est enregistrée avec un message qui indique le skill, son numéro de version et ce qui a changé.
Exemple : `mon-skill v1.2.0 : ajout de la relance`.

Sur la page d'un fichier, le bouton « History » affiche toutes ses versions.
```

## 2. Fichier `skills/LISEZMOI.md`

```markdown
# Dossier des skills

Chaque skill est rangé ici dans son propre dossier, au nom du skill.
Le fichier principal de chaque skill s'appelle `SKILL.md`.
```

## 3. Fichier `INSTALLER-CLAUDE.md`

```markdown
# Installer un skill dans Claude

## Avec le skill l5j-skills-manager (le plus simple)

Si le skill `l5j-skills-manager` est installé dans ton Claude et que ton compte GitHub a accès à ce dépôt, écris simplement dans Claude :

> installe le skill nom-du-skill depuis le dépôt <compte>/<depot>

Claude te remet un fichier. Enregistre-le comme skill depuis sa carte, ou glisse-le dans l'écran d'import des skills.

## Sans ce skill

**Si le skill tient en un seul fichier `SKILL.md` :**

1. Ouvre le dossier du skill dans `skills/`, puis clique sur `SKILL.md`.
2. Clique sur le bouton de téléchargement (« Download raw file »), en haut à droite du fichier.
3. Dans Claude, ouvre la page des skills, choisis d'importer un skill et glisse le fichier téléchargé.

**Si le skill contient d'autres fichiers ou dossiers :**

1. Sur la page d'accueil du dépôt, clique sur « Code », puis « Download ZIP ».
2. Décompresse l'archive et ouvre le dossier `skills`.
3. Compresse le dossier du skill voulu (clic droit, « Compresser »).
4. Dans Claude, ouvre la page des skills, choisis d'importer un skill et glisse cette archive.

L'archive doit contenir le dossier du skill, et ce dossier doit porter le nom du skill.

## Installer un plug-in

Un plug-in est un ensemble qui peut réunir plusieurs skills et des connexions à des outils. Les plug-ins sont rangés dans le dossier `plugins/`.

Avec le skill `l5j-skills-manager`, écris dans Claude :

> installe le plug-in nom-du-plug-in depuis le dépôt <compte>/<depot>

Claude te remet un fichier `.zip`. Dans Claude, ouvre « Personnaliser », puis « Plugins », puis « Ajouter », puis « Téléverser un plugin », et choisis ce fichier.
Si le plug-in apporte une connexion, ouvre ensuite son onglet « Connecteurs » et clique sur « Connecter ».

## Avant d'installer

Lis le fichier `SKILL.md` du skill : il décrit ce que le skill fait. N'installe que des skills et des plug-ins dont tu connais l'auteur.
```

## 4. Fichier `INSTALLER-CHATGPT.md`

```markdown
# Installer un skill dans ChatGPT

> **Work in progress.** Cette fiche est en cours de mise au point. La procédure ci-dessous est provisoire : elle est tirée de la documentation de ChatGPT et n'a pas encore été testée avec les skills de ce dépôt.

Les skills de ce dépôt suivent le format ouvert Agent Skills, que ChatGPT sait lire.
Les skills de ChatGPT sont proposés sur certaines offres seulement (Business, Enterprise, Edu au moment de la rédaction), selon les réglages de ton espace de travail.

## Préparer le fichier

1. Sur la page d'accueil du dépôt, clique sur « Code », puis « Download ZIP ».
2. Décompresse l'archive et ouvre le dossier `skills`.
3. Compresse le dossier du skill voulu (clic droit, « Compresser »).

L'archive doit contenir un seul dossier, celui du skill.
Tu peux aussi demander au propriétaire du dépôt de t'envoyer directement ce fichier.

## Importer dans ChatGPT

1. Dans ChatGPT, ouvre « Skills ».
2. Choisis « Create », puis « Upload from your computer ».
3. Sélectionne l'archive préparée.

ChatGPT analyse le skill avant de le rendre disponible.
Les skills personnels s'ajoutent séparément dans l'application de bureau et sur le web.

## À savoir

Certains skills de ce dépôt ont été écrits pour Claude et s'appuient sur ses outils (messagerie, agenda, navigateur).
Ils s'importent dans ChatGPT, mais les étapes qui dépendent de ces outils n'y fonctionneront pas.
Lis le `SKILL.md` avant d'installer.
```

## 5. Fichier `INSTALLER-COPILOT.md`

```markdown
# Installer un skill dans Microsoft 365 Copilot

> **Work in progress.** Cette fiche est en cours de mise au point. La procédure ci-dessous est provisoire : elle est tirée de la documentation de Microsoft et n'a pas encore été testée avec les skills de ce dépôt.

Les skills de ce dépôt suivent le format ouvert Agent Skills, que Copilot Chat sait lire.
Les skills de Copilot Chat demandent une licence Microsoft Copilot (Premium).

## Préparer le fichier

**Si le skill tient en un seul fichier `SKILL.md` :**

1. Ouvre le dossier du skill dans `skills/`, puis clique sur `SKILL.md`.
2. Clique sur le bouton de téléchargement (« Download raw file »), en haut à droite du fichier.

**Si le skill contient d'autres fichiers ou dossiers :**

1. Sur la page d'accueil du dépôt, clique sur « Code », puis « Download ZIP ».
2. Décompresse l'archive et ouvre le dossier du skill voulu, dans `skills`.
3. Sélectionne tout le contenu de ce dossier (le fichier `SKILL.md` et ce qui l'accompagne), puis compresse cette sélection.

Attention : pour Copilot, le fichier `SKILL.md` doit se trouver directement à la racine de l'archive, sans dossier autour.
Tu peux aussi demander au propriétaire du dépôt de t'envoyer ce fichier, en précisant qu'il est destiné à Copilot.

## Importer dans Copilot

1. Ouvre Copilot Chat : `copilot.cloud.microsoft/chat`.
2. Choisis « Agents », puis « More agents ».
3. Ouvre le menu à côté de « Add », puis choisis « Upload skill ».
4. Ajoute le fichier `SKILL.md` ou l'archive, puis clique sur « Upload ».

## À savoir

Copilot n'accepte que certains types de fichiers d'accompagnement. Un skill contenant d'autres types peut être refusé.
Certains skills de ce dépôt ont été écrits pour Claude et s'appuient sur ses outils. Les étapes qui en dépendent ne fonctionneront pas dans Copilot.
Lis le `SKILL.md` avant d'installer.
```

## 6. Fichier `plugins/LISEZMOI.md`

Ce fichier se dépose au moment où le premier plug-in est rangé, avec le dossier `plugins/`.

```markdown
# Dossier des plug-ins

Chaque plug-in est rangé ici dans son propre dossier, au nom du plug-in.
Un plug-in est un ensemble qui peut réunir plusieurs skills et des connexions à des outils.
Son nom et son numéro de version sont inscrits dans le fichier `.claude-plugin/plugin.json`.
```
