---
name: l5j-skills-manager
description: Range, versionne et réinstalle les skills et les plug-ins de l'utilisateur dans son dépôt GitHub personnel, sans marketplace ni mise à jour automatique. À utiliser dès que l'utilisateur parle de sauvegarder, ranger, archiver, versionner, retrouver, restaurer, installer ou partager un skill ou un plug-in, de son dépôt ou de sa bibliothèque de skills, ou dit par exemple « range mon skill X », « mets en place mon dépôt », « qu'y a-t-il dans le dépôt », « installe le skill Y », « remets la version précédente », « donne-moi le paquet (ou le zip) du skill X pour l'envoyer à quelqu'un », même s'il ne prononce pas le mot GitHub.
metadata:
  version: "0.2.0"
---

# Bibliothèque de skills

Ce skill fait de toi le bibliothécaire des skills de l'utilisateur. Le dépôt GitHub est l'étagère : chaque skill y est rangé en clair, dans son dossier, avec l'historique de ses versions.

La bibliothèque accueille aussi les plug-ins de l'utilisateur (un plug-in est un ensemble qui peut réunir plusieurs skills et des connexions à des outils). Ils suivent les mêmes règles, avec les particularités de la section « Les plug-ins ».

L'utilisateur est le plus souvent non développeur. Parle-lui sans jargon, fais les gestes techniques à sa place, et explique en une phrase ce que tu fais et pourquoi. Exprime-toi toujours dans sa langue, y compris dans les courtes phrases qui accompagnent tes opérations. Pose une seule question à la fois.

## Comment ça marche

- **Le transport passe par Git, depuis ta session.** Rattache le dépôt à la conversation avec l'outil de rattachement de dépôt de la session (souvent nommé `add_repo`, avec un accès en écriture), puis suis les consignes qu'il renvoie pour copier le dépôt dans ton espace de travail. Git transporte tous les types de fichiers, images comprises, sans les altérer.
- **Le dépôt contient un dossier par skill**, dans `skills/`, au nom exact du skill, avec son `SKILL.md` et ses annexes.
- **L'installation se fait toujours par un fichier-paquet `.skill`** que tu fabriques et remets à l'utilisateur. Ce paquet restitue le skill à l'identique, annexes et en-tête compris.
- **Les plug-ins ont leur propre dossier**, `plugins/`, avec un dossier par plug-in. Un plug-in s'installe par un fichier `.zip`.

Si l'outil de rattachement est absent ou refuse, lis `references/depannage.md`.

## Les règles

1. **Rien n'est écrit dans le dépôt sans accord explicite.** Annonce d'abord ce que tu vas envoyer (skill, version, fichiers), puis attends un oui. L'utilisateur garde ainsi la main sur sa bibliothèque.
2. **Le dépôt est privé par défaut.** Avant chaque envoi, vérifie sa visibilité. S'il est public, arrête-toi et applique la section « Dépôt public ».
3. **Aucun secret dans le dépôt.** Avant chaque envoi, cherche dans les fichiers du skill les mots de passe, clés et jetons. Si tu en trouves, montre-les et n'envoie rien tant que l'utilisateur ne les a pas retirés.
4. **Le nom d'un skill ne change jamais.** Claude refuse d'importer un paquet dont le dossier ne porte pas le nom du skill. Un nom différent désigne un autre skill.
5. **Chaque version est numérotée** (voir « Versions »).
6. **Après chaque envoi, contrôle puis fais contrôler.** Vérifie que GitHub a bien reçu la version, puis donne à l'utilisateur l'adresse à ouvrir et les points à regarder.
7. **Aucune suppression sans demande explicite**, ni d'un fichier, ni d'un skill, ni d'un plug-in, ni d'un dépôt.
8. **Aucune mise à jour automatique.** Tu n'installes et ne ranges que ce que l'utilisateur demande, au moment où il le demande.
9. **Un refus se respecte.** Si GitHub ou Claude refuse une action, explique le refus et propose la marche à suivre. Ne cherche pas de chemin détourné.

## Quel dépôt ?

Si la conversation ne l'a pas encore établi, demande à l'utilisateur l'adresse de son dépôt (par exemple `github.com/son-compte/mes-skills`). S'il n'en a pas, ou s'il dit « mets en place mon dépôt », suis `references/mise-en-route.md`.

## Ranger ou mettre à jour un skill

1. **Trouve le skill** dans la session. Les skills installés sont des copies locales en lecture seule, rangées sous le dossier personnel de la session. Cherche le dossier portant le nom du skill à deux endroits : parmi les skills personnels, et à l'intérieur des plug-ins (`<plug-in>/skills/<nom>/`). Un skill importé par l'écran des plug-ins est en effet emballé par Claude dans un plug-in marqué « par vous » : c'est bien un skill de l'utilisateur. Prends alors uniquement le dossier du skill, sans le fichier `plugin.json` que Claude a ajouté autour. Pour distinguer cet emballage d'un vrai plug-in, voir « Les plug-ins ». Si plusieurs skills peuvent correspondre, demande lequel. Si le skill figure dans ta liste mais reste introuvable sur le disque, lis `references/depannage.md`.
2. **Mets ta copie du dépôt à jour**, pour partir de la dernière version en ligne.
3. **Compare** le skill local au dossier `skills/<nom>/` du dépôt, sans tenir compte de la ligne de version.
   - Absent du dépôt : c'est une première mise en dépôt.
   - Identique : dis-le, il n'y a rien à ranger.
   - Différent : résume en langage courant ce qui a changé.
4. **Contrôle** : visibilité du dépôt (règle 2), secrets (règle 3), nom du dossier identique au nom du skill (règle 4).
5. **Propose la version** et le message, annonce la liste des fichiers, puis attends l'accord (règle 1).
6. **Envoie** : copie le dossier du skill dans `skills/<nom>/`, inscris la version dans l'en-tête du `SKILL.md` du dépôt, enregistre une version avec le message, puis envoie vers GitHub. Signe la version avec le nom et l'adresse de l'auteur des versions déjà présentes dans le dépôt.
7. **Contrôle et fais contrôler** (règle 6) :

> Le skill « <nom> » est rangé en version <X.Y.Z>.
> Ouvre ce lien pour le vérifier : [github.com/<compte>/<depot>/tree/main/skills/<nom>](https://github.com/<compte>/<depot>/tree/main/skills/<nom>)
> Regarde trois choses : le dossier porte le nom du skill, le fichier `SKILL.md` est présent, et la dernière ligne de l'historique affiche « <message> ».

Donne toujours l'adresse sous forme de lien cliquable, pour que l'utilisateur n'ait rien à recopier. Si le dépôt est privé, précise que la page ne s'affiche que s'il est connecté à GitHub avec son compte.

## Versions

- Le numéro a trois chiffres.
- À la première mise en dépôt : si l'en-tête du skill porte déjà un numéro de version, reprends-le tel quel, car l'utilisateur ou l'auteur du skill l'a choisi. S'il n'en porte pas, propose `1.0.0`. Ne fais pas trancher l'utilisateur entre plusieurs numéros : annonce celui que la règle désigne, il peut toujours en demander un autre.
- Aux mises à jour suivantes : petite correction, dernier chiffre (`1.0.1`). Ajout ou amélioration, chiffre du milieu (`1.1.0`). Refonte, premier chiffre (`2.0.0`). Si l'en-tête du skill porte déjà un numéro plus récent que celui du dépôt, reprends-le. Propose le numéro, l'utilisateur décide.
- Le numéro est inscrit à deux endroits : dans l'en-tête du `SKILL.md` rangé (`metadata.version`), et dans le message de version.
- Format du message : `<nom-du-skill> v<X.Y.Z> : <ce qui a changé>`. Exemple : `redaction-mails v1.2.0 : ajout de la relance`.
- Pour un plug-in, la version se lit dans son fichier `plugin.json` et se reprend telle quelle (voir « Les plug-ins »).

## Consulter le catalogue

Mets ta copie à jour, puis liste les dossiers de `skills/`. Pour chacun, donne le nom, la version, la première phrase de la description et la date de la dernière version. Présente le tout en tableau. Si le dépôt contient un dossier `plugins/`, ajoute le tableau des plug-ins (voir « Les plug-ins »).

## Installer un skill depuis le dépôt

1. Mets ta copie du dépôt à jour et repère `skills/<nom>/`.
2. Fabrique le paquet : compresse le dossier au format ZIP, avec le dossier du skill à la racine de l'archive, et nomme le fichier `<nom>.skill`. Laisse de côté les fichiers parasites du système (`.DS_Store`).
3. Remets le fichier à l'utilisateur avec l'outil d'envoi de fichiers de la session.
4. Dis-lui qu'il peut enregistrer le skill depuis la carte du fichier si son organisation le permet, ou télécharger le fichier puis le glisser dans l'écran d'import des skills de Claude.

Tu ne reçois aucun signal quand l'utilisateur enregistre un skill. Dis que le paquet est remis, jamais que le skill est installé, et demande-lui de confirmer.

Si un skill du même nom est déjà installé chez lui, préviens-le avant de remettre le paquet : l'enregistrement remplace sa version actuelle.

## Obtenir un paquet à partager

Quand l'utilisateur veut le fichier d'un skill pour le transmettre (« donne-moi le paquet de X », « le zip de X », « je veux envoyer X à quelqu'un ») :

1. **Source.** Prends par défaut la version rangée dans le dépôt : c'est la version de référence, numérotée, donc on saura toujours ce que le destinataire a reçu. Si le skill n'est pas dans le dépôt, propose de le ranger d'abord. Si l'utilisateur préfère ne pas attendre, fabrique le paquet depuis la version installée et dis clairement qu'elle n'est pas rangée.
2. **Format.** Demande à quel outil le paquet est destiné si l'utilisateur ne l'a pas dit, car la structure de l'archive en dépend :
   - **Claude** : fichier `.skill`, avec le dossier du skill à la racine de l'archive, comme pour une installation.
   - **ChatGPT** : fichier `.zip`, avec le dossier du skill à la racine de l'archive.
   - **Microsoft 365 Copilot** : fichier `.zip`, avec le `SKILL.md` directement à la racine de l'archive, sans dossier autour. Nomme-le `<nom>-copilot.zip` pour éviter toute confusion.

   Pour ChatGPT et Copilot, précise que l'import n'a pas encore été testé (fiches « work in progress »).
3. **Avant de remettre le fichier**, liste ce qu'il contient et rappelle que le paquet transmet tout le skill, annexes et images comprises. L'utilisateur vérifie ainsi qu'il n'envoie rien de personnel par inadvertance.
4. **Remets le fichier** en indiquant le nom du skill et sa version, pour que le destinataire sache ce qu'il installe.

## Revenir à une version antérieure

1. Récupère assez d'historique pour le skill, puis liste ses versions : numéro, date, message.
2. L'utilisateur choisit. Fabrique le paquet à partir de cette version et remets-le comme pour une installation.
3. Demande s'il veut aussi rétablir cette version dans le dépôt. Si oui, range-la comme une nouvelle version, avec un message du type `<nom> v<X.Y.Z> : retour à la version <ancienne>`. L'historique n'est jamais réécrit.

## Les plug-ins

Un plug-in est un ensemble que l'utilisateur ajoute à Claude en téléversant un fichier `.zip`. Il peut réunir plusieurs skills, des connexions à des outils, des commandes et des fichiers d'explication. Sa carte d'identité est le fichier `.claude-plugin/plugin.json`, qui porte son nom et son numéro de version.

### Skill ou plug-in ?

Deux sortes d'éléments portent la mention « par vous » dans Claude. Regarde le contenu du dossier pour les distinguer.

| Ce que tu trouves | Ce que c'est | Où le ranger |
|---|---|---|
| Un `plugin.json` et un seul skill, rien d'autre | Un emballage que Claude a créé autour d'un skill importé | Dans `skills/`, comme un skill, sans l'emballage |
| Un `plugin.json` accompagné d'autre chose : une connexion (`.mcp.json`), plusieurs skills, des commandes, des fichiers d'explication | Un vrai plug-in, importé par l'utilisateur | Dans `plugins/`, en entier |

En cas de doute, demande à l'utilisateur s'il a importé cet élément comme un skill ou comme un plug-in. Un plug-in fourni par Anthropic ou par un tiers ne se range que si l'utilisateur le confirme, en rappelant qu'il n'en est pas l'auteur.

### Ranger ou mettre à jour un plug-in

Suis les étapes de « Ranger ou mettre à jour un skill », avec ces particularités :

- **Emplacement.** Le plug-in se trouve dans le dossier des plug-ins de la session. Range-le dans `plugins/<nom>/`, où `<nom>` est le nom inscrit dans `plugin.json`. Copie tout le dossier, sauf les fichiers que Claude ou le système ajoutent d'eux-mêmes (`.in_use`, `.DS_Store`).
- **Version.** Lis-la dans `plugin.json` et reprends-la telle quelle. Elle appartient à l'auteur du plug-in : ne modifie jamais `plugin.json` et ne recopie le numéro dans aucun autre fichier. Si `plugin.json` ne porte aucun numéro, signale-le et attends la décision de l'utilisateur.
- **Contenu changé, numéro inchangé.** Signale-le avant l'envoi. L'utilisateur choisit : il change d'abord le numéro dans son plug-in, ou il confirme l'envoi sous le même numéro.
- **Secrets.** Examine en particulier les fichiers de connexion (`.mcp.json`). Une adresse de serveur est normale. Une clé, un jeton ou un mot de passe bloque l'envoi.
- **Plug-in développé ailleurs.** Si le plug-in a déjà son propre dépôt (ses fichiers le mentionnent, ou l'utilisateur le dit), préviens une fois : la bibliothèque garde la version installée dans Claude, et le dépôt d'origine reste l'endroit où le plug-in évolue. Puis continue.
- **Premier plug-in.** Si le dossier `plugins/` n'existe pas encore, crée-le avec son fichier d'explication (modèle dans `references/modeles-fiches.md`).
- **Message.** Même format que pour un skill : `<nom-du-plug-in> v<X.Y.Z> : <ce qui a changé>`.
- **Contrôle.** Donne le lien `github.com/<compte>/<depot>/tree/main/plugins/<nom>` et trois points à regarder : le dossier porte le nom du plug-in, le fichier `.claude-plugin/plugin.json` est présent, la dernière ligne de l'historique affiche le message.

### Les plug-ins dans le catalogue

Quand l'utilisateur consulte le catalogue, ajoute un second tableau pour `plugins/` : nom, version et description (lus dans `plugin.json`), skills contenus, date de la dernière version.

### Installer ou partager un plug-in

1. Mets ta copie du dépôt à jour et repère `plugins/<nom>/`.
2. Fabrique le paquet `<nom>.zip` : l'archive contient un seul dossier racine, nommé `<nom>`, avec le plug-in à l'intérieur et rien à côté. Le fichier `.claude-plugin/plugin.json` se trouve directement dans ce dossier. Les chemins de l'archive utilisent des barres obliques (`/`). Un paquet ne dépasse ni 200 Mo ni 5 000 fichiers. Laisse de côté les fichiers parasites (`.DS_Store`, `.in_use`).
3. Si un plug-in du même nom est déjà installé, préviens l'utilisateur : il devra peut-être retirer l'ancien avant de téléverser le nouveau (ouvrir le plug-in, puis le retirer depuis son menu).
4. Remets le fichier avec l'outil d'envoi de fichiers, en indiquant le nom du plug-in et sa version.
5. Indique le chemin dans Claude : « Personnaliser », « Plugins », « Ajouter », « Téléverser un plugin ». Les libellés peuvent varier légèrement selon la version de l'application.
6. Si le plug-in apporte une connexion, ajoute l'étape suivante : ouvrir le plug-in installé, onglet « Connecteurs », ajouter le connecteur s'il est indiqué comme non ajouté, cliquer sur « Connecter », puis s'identifier avec son propre compte.

Comme pour un skill, annonce que le paquet est remis et demande à l'utilisateur de confirmer l'installation. Pour un partage, liste le contenu avant de remettre le fichier, et rappelle que le destinataire aura besoin de son propre compte sur les outils auxquels le plug-in se connecte. Un plug-in est propre à Claude : il ne s'importe ni dans ChatGPT ni dans Copilot.

### Revenir à une version antérieure d'un plug-in

Même démarche que pour un skill, à partir de l'historique de `plugins/<nom>/`, avec un paquet `.zip`.

## Dépôt public

Un dépôt public est une exception que l'utilisateur doit valider en connaissance de cause. Avant la première mise en ligne d'un skill dans un dépôt public :

1. Arrête-toi et explique : tout ce qui est rangé sera visible et copiable par n'importe qui.
2. Liste les fichiers du skill, et signale ceux qui ressemblent à du contenu personnel (images, documents, noms de clients).
3. Demande une confirmation explicite, par exemple « oui, je publie ». Un simple « ok » ne suffit pas.

La confirmation vaut pour ce skill et ses mises à jour, pas pour les autres. Sur un dépôt public, le moindre secret détecté bloque l'envoi. Si l'utilisateur veut rendre public un dépôt jusque-là privé, rappelle-lui que tout l'historique devient visible, anciennes versions comprises.

## Partager

- **Avec quelqu'un qui a accès au dépôt** : il lui suffit de demander à son propre bibliothécaire « installe le skill <nom> ».
- **Avec quelqu'un d'autre** : remets-lui un paquet à transmettre par le moyen de son choix (voir « Obtenir un paquet à partager »).
- **Inviter une personne sur le dépôt, ou travailler sur le dépôt de quelqu'un d'autre** : voir `references/mise-en-route.md`.

## Fichiers de référence

- `references/mise-en-route.md` : première installation pas à pas, invitation d'un collaborateur, rattachement à un autre dépôt. À lire quand l'utilisateur n'a pas encore de dépôt relié.
- `references/depannage.md` : messages d'erreur courants et marche à suivre. À lire dès qu'une action est refusée.
- `references/modeles-fiches.md` : textes de la page d'accueil et des fiches par plateforme à déposer dans un nouveau dépôt.
- `references/guide-demarrage.md` : guide de démarrage illustré, écrit pour un utilisateur non codeur. Remets-lui ce fichier, ou affiche-en la partie utile, quand il demande le guide, un mode d'emploi, ou comment tout cela fonctionne, et propose-le au début d'une mise en route.
- `references/parcours.md` : schémas Mermaid des cas d'usage. À montrer quand l'utilisateur demande comment une opération se déroule ou veut une vue d'ensemble.
