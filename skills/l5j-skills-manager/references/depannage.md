# Dépannage

À lire dès qu'une action est refusée ou qu'un résultat surprend. Pour chaque situation : ce que tu observes, ce que cela signifie, quoi faire.

Deux principes valent partout. Explique la panne à l'utilisateur en mots simples, sans recopier le message technique brut. Et ne contourne jamais un refus : ne demande ni mot de passe, ni jeton d'accès, ni clé, et n'essaie pas un autre chemin pour obtenir ce qui vient d'être refusé.

## Sommaire

1. Accès au dépôt
2. Envoi vers le dépôt
3. Skill à ranger
4. Installation dans Claude
5. Plug-ins
6. Plan de secours manuel

## 1. Accès au dépôt

| Ce que tu observes | Ce que cela signifie | Quoi faire |
|---|---|---|
| Aucun outil de rattachement de dépôt dans la session | La session ne peut pas atteindre GitHub par Git | Dis-le clairement, puis propose le plan de secours manuel (section 6) |
| Refus du type « l'accès GitHub à ce dépôt n'est pas activé pour cette session » | Le dépôt n'est pas encore rattaché à la conversation | Rattache-le avec l'outil de rattachement, accès en écriture, puis recommence |
| Le rattachement est refusé, ou le dépôt est déclaré introuvable (« Not Found ») alors qu'il existe | L'application « Claude » n'a pas accès à ce dépôt, ou GitHub n'est pas relié à Claude | Fais vérifier les étapes 2 et 4 de `mise-en-route.md`. Un dépôt privé non autorisé apparaît comme inexistant, ce qui est trompeur : rassure l'utilisateur |
| Refus du type « les sessions sont liées à leurs dépôts configurés » | Tu as tenté une action au niveau du compte (créer un dépôt, lister les dépôts) | Cette action est réservée à l'utilisateur. Pour créer un dépôt, donne le lien prérempli de `mise-en-route.md` |
| Après une autorisation sur GitHub, une page d'erreur s'affiche du côté de Claude | Souvent sans conséquence : l'autorisation a pu aboutir malgré tout | Ne conclus pas à l'échec. Tente le rattachement : s'il réussit, tout va bien |
| La copie du dépôt échoue avec un message de trop nombreuses opérations simultanées | Limite momentanée de la session | Attends quelques secondes et réessaie une seule fois |
| L'adresse donnée ne correspond à aucun dépôt | Faute de frappe, ou mauvais compte | Fais ouvrir le dépôt dans le navigateur et demande l'adresse exacte affichée |

## 2. Envoi vers le dépôt

| Ce que tu observes | Ce que cela signifie | Quoi faire |
|---|---|---|
| L'envoi est rejeté parce que le dépôt contient des versions que tu n'as pas | Quelqu'un a modifié le dépôt entre-temps | Mets ta copie à jour, compare à nouveau le skill, montre ce qui a changé et redemande l'accord. N'écrase jamais de force |
| L'envoi est rejeté pour taille excessive | Fichiers très volumineux, ou copie de travail trop ancienne | Suis les consignes de l'outil de rattachement sur l'envoi. Si un fichier est énorme, signale-le et demande s'il doit vraiment être rangé |
| Le dépôt est totalement vide, sans README | Il n'a pas encore de branche principale | Demande à l'utilisateur d'ajouter un README depuis le site GitHub (bouton proposé sur la page du dépôt vide), puis recommence |
| Le dépôt se révèle public alors qu'il devait être privé | Erreur à la création, ou changement ultérieur | Arrête-toi avant tout envoi. Indique comment le repasser en privé (page du dépôt, « Settings », « Change visibility »), ou applique la section « Dépôt public » si c'est voulu |
| Un mot de passe, une clé ou un jeton apparaît dans les fichiers | Risque de fuite | N'envoie rien. Montre l'endroit, et attends que l'utilisateur ait retiré le secret du skill |
| L'envoi a réussi mais la vérification ne retrouve pas la version | Envoi partiel ou mauvaise branche | Ne dis pas que c'est rangé. Relis l'état du dépôt, explique l'écart, puis recommence l'envoi après accord |

## 3. Skill à ranger

| Ce que tu observes | Ce que cela signifie | Quoi faire |
|---|---|---|
| Le skill demandé est introuvable dans la session | Nom approximatif, ou skill non installé | Liste les skills personnels disponibles et demande lequel |
| Le skill figure dans ta liste de skills, mais son dossier est introuvable sur le disque | La copie locale n'est pas encore arrivée dans la session, ce qui arrive juste après une installation | Charge le skill : son dossier de base t'est alors indiqué. Si la copie reste absente, propose de reprendre dans une nouvelle conversation, ou demande à l'utilisateur de télécharger le skill depuis la page des skills et de le joindre à la conversation |
| Le skill se trouve dans un plug-in marqué « par vous » | Claude a emballé un skill de l'utilisateur dans un plug-in lors de l'import | C'est son skill : range-le normalement, en prenant le seul dossier du skill, sans le fichier `plugin.json` |
| Le skill appartient à un plug-in fourni par un tiers, ou fait partie des skills fournis par Anthropic | Ce n'est pas un skill créé par l'utilisateur | Dis-le. Ne le range que si l'utilisateur le confirme, et rappelle qu'il n'en est pas l'auteur |
| Le nom du dossier diffère du nom inscrit dans l'en-tête | Le paquet serait refusé à l'import | Signale l'écart et range sous le nom inscrit dans l'en-tête, après accord |
| L'en-tête du `SKILL.md` est absent ou illisible | Le fichier n'est pas un skill valide | N'envoie rien. Montre le problème et propose de le corriger avec l'utilisateur |

## 4. Installation dans Claude

| Ce que tu observes | Ce que cela signifie | Quoi faire |
|---|---|---|
| L'utilisateur ne voit aucun bouton d'enregistrement sur la carte du fichier | Son organisation ou son application ne le propose pas | Il télécharge le fichier, puis le glisse dans l'écran d'import des skills de Claude |
| L'import est refusé | Causes fréquentes : le dossier dans le paquet ne porte pas le nom du skill, le `SKILL.md` manque, le dossier n'est pas à la racine de l'archive, ou le fichier est trop gros | Ouvre le paquet, vérifie sa structure, refabrique-le et remets-le |
| L'enregistrement est refusé parce que le skill a changé | La version installée a évolué depuis la fabrication du paquet | Remets le même fichier une seconde fois, puis suis ce qu'indique l'outil d'envoi |
| Le skill est enregistré mais Claude ne s'en sert pas | Il est peut-être désactivé, ou sa description ne correspond pas à la demande | Fais vérifier qu'il est activé dans la liste des skills, puis fais formuler la demande en nommant le skill |
| Aucun outil d'envoi de fichiers dans la session | Tu ne peux pas remettre de paquet | Dis-le clairement et indique la section 6 |

## 5. Plug-ins

| Ce que tu observes | Ce que cela signifie | Quoi faire |
|---|---|---|
| Tu hésites entre un skill et un plug-in | Claude emballe aussi les skills importés dans un petit plug-in | Applique le tableau « Skill ou plug-in ? » du `SKILL.md`. Si le doute persiste, demande à l'utilisateur comment il a importé l'élément |
| Le dossier du plug-in ne contient pas de `.claude-plugin/plugin.json` | Ce dossier n'est pas un plug-in valide | N'envoie rien. Montre le problème à l'utilisateur |
| Le contenu du plug-in a changé, mais son numéro de version est resté le même | L'auteur n'a pas changé le numéro | Signale-le avant l'envoi. L'utilisateur change le numéro dans son plug-in, ou confirme l'envoi sous le même numéro. Ne modifie pas `plugin.json` toi-même |
| Le téléversement du `.zip` est refusé pour « caractères invalides » dans un chemin | L'archive a été fabriquée avec des barres obliques inversées, ce qui arrive avec l'outil de compression de Windows PowerShell | Refabrique l'archive depuis ta session et remets-la |
| Le téléversement du `.zip` est refusé pour une autre raison | Causes fréquentes : le fichier `plugin.json` ne se trouve pas dans `.claude-plugin/`, à la racine de l'archive ou de son unique dossier ; l'archive contient d'autres fichiers à côté du dossier du plug-in ; le plug-in contient un dossier `bin/` à sa racine ; le paquet dépasse 200 Mo ou 5 000 fichiers | Ouvre le paquet et vérifie sa structure. Si elle est en cause, refabrique le paquet et remets-le. Un dossier `bin/` ou un paquet trop gros ne se corrige pas de ton côté : explique-le à l'utilisateur |
| Claude refuse le téléversement parce que le plug-in est déjà présent | Une version est déjà installée | L'utilisateur retire d'abord l'ancienne version (« Personnaliser », « Plugins », ouvrir le plug-in, puis le retirer depuis son menu), puis téléverse de nouveau |
| Après l'installation, Claude dit qu'un connecteur n'est pas disponible | La connexion du plug-in n'a pas encore été activée | L'utilisateur ouvre le plug-in installé, onglet « Connecteurs », ajoute le connecteur s'il est indiqué comme non ajouté, puis clique sur « Connecter » |
| Après une mise à jour, Claude ne voit pas les nouveaux outils du plug-in | Claude n'a pas relu la liste des outils | L'utilisateur désactive puis réactive le connecteur |

## 6. Plan de secours manuel

Quand la session ne peut pas atteindre GitHub, l'utilisateur peut tout de même ranger et récupérer ses skills à la main. Guide-le pas à pas.

**Pour ranger un skill :**

1. Remets-lui le paquet du skill s'il t'est possible de le fabriquer. Sinon, il le télécharge depuis la page des skills de Claude.
2. Il décompresse le paquet sur son ordinateur (double-clic, après avoir renommé l'extension en `.zip` si nécessaire).
3. Sur GitHub, il ouvre le dossier `skills` de son dépôt, clique sur « Add file » puis « Upload files », et glisse le dossier du skill dans la page.
4. Il saisit le message de version au format habituel, puis clique sur « Commit changes ».

**Pour récupérer un skill :**

1. Sur la page du dépôt, il clique sur « Code », puis « Download ZIP ».
2. Il décompresse l'archive, ouvre le dossier `skills`, et compresse le dossier du skill voulu.
3. Il glisse cette archive dans l'écran d'import des skills de Claude.

Pour un plug-in, les gestes sont les mêmes avec le dossier `plugins`, et le téléversement se fait dans l'écran des plug-ins de Claude.

Ce plan de secours est plus long. Propose-le seulement quand le chemin normal est fermé, et dis-le ainsi.
