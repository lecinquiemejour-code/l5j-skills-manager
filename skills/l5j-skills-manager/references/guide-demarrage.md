# Guide de démarrage : ranger tes skills en lieu sûr

Ce guide accompagne le fichier `l5j-skills-manager.skill` (un paquet à ajouter à Claude), que tu as téléchargé ou reçu par mail.

## Pourquoi ce guide

Un skill (un savoir-faire que l'on ajoute à Claude) te fait gagner du temps chaque jour. Tu l'as souvent mis au point pendant des heures. Pourtant, il n'existe qu'à un seul endroit : dans ton compte Claude.

Cela pose trois problèmes :

| Problème | Exemple |
|---|---|
| Aucune copie de secours | Si un skill est supprimé ou abîmé, il est perdu |
| Aucun retour en arrière | Tu modifies un skill, le résultat est moins bon, et l'ancienne version a disparu |
| Un partage peu pratique | Tu veux transmettre un skill à un collègue, et tu ne sais pas quel fichier lui envoyer |

## La solution

Ranger chaque skill dans un dépôt (un espace de rangement en ligne, appelé « repository » en anglais) sur GitHub (un site gratuit qui conserve des fichiers et garde chacune de leurs versions).

| Ce que tu y gagnes | Concrètement |
|---|---|
| Une copie de secours | Tes skills existent aussi en dehors de Claude |
| Un historique | Chaque version (un état du skill à une date donnée) est conservée et peut être retrouvée |
| Un partage simple | Claude te prépare le fichier à envoyer |
| Ta propriété | Le dépôt est à toi, privé (visible par toi seul), et lisible par d'autres assistants que Claude |

## Ce que tu pourras faire

Voici tout ce que le skill te permet, une fois ton dépôt en place.

```mermaid
flowchart LR
    U([Toi])
    C([Collaborateur invité])
    U --> UC1[Mettre en route ton dépôt]
    U --> UC2[Ranger un skill]
    U --> UC3[Mettre à jour un skill]
    U --> UC6[Revenir à une version antérieure]
    U --> UC7[Obtenir un paquet à partager]
    U --> UC8[Inviter un collaborateur]
    U --> UC9[Ranger ou installer un plug-in]
    U --> UC4[Consulter le catalogue]
    U --> UC5[Installer un skill]
    C --> UC4
    C --> UC5
```

Un collaborateur invité (une personne à qui tu ouvres l'accès à ton dépôt) peut consulter le catalogue (la liste des skills et des plug-ins rangés) et installer un skill chez lui.

## Pourquoi passer par un skill

GitHub a été conçu pour les développeurs (les personnes qui écrivent des programmes). Son vocabulaire et ses écrans sont techniques.

Le skill `l5j-skills-manager` fait ces gestes techniques à ta place. Tu écris à Claude en français, il s'occupe du reste.

```mermaid
flowchart LR
    A[Tes skills dans Claude] -->|Tu demandes à Claude de ranger| B[Ton espace sur GitHub]
    B -->|Tu demandes à Claude de réinstaller| A
```

Tu gardes la main : Claude te demande ton accord avant de ranger quoi que ce soit, et rien ne se fait automatiquement.

## Ce qu'il te faut

Une adresse électronique et environ 15 minutes, une seule fois. Aucune connaissance technique.

## Étape 1 : ajouter le skill à Claude

1. Récupère le fichier `l5j-skills-manager.skill` : télécharge-le depuis la page GitHub du skill, ou enregistre la pièce jointe du mail. Tu n'as pas besoin de l'ouvrir.
2. Dans Claude, ouvre « Personnaliser », puis « Plugins ».
3. Clique sur « Ajouter », puis sur « Téléverser un skill », et choisis le fichier.
4. Ouvre « Personnaliser », puis « Skills », et vérifie que `l5j-skills-manager` apparaît dans la liste et qu'il est activé.

Les libellés peuvent varier légèrement selon la version de Claude.

## Étape 2 : demander à Claude de tout préparer

Ouvre une nouvelle conversation et écris :

> « Avec le skill l5j-skills-manager, aide-moi à créer mon dépôt GitHub pour y ranger mes skills. »

Claude va t'aider à créer ton dépôt (ton espace de rangement sur GitHub).

## Étape 3 : suivre Claude sur GitHub

**Tu n'as rien à retenir de cette partie : Claude te guide en direct, dans la conversation, un geste à la fois.**

Il te donne chaque lien, te dit sur quel bouton cliquer et attend ta réponse avant de continuer.
Les quatre gestes sont décrits ci-dessous pour que tu saches à l'avance ce qui t'attend, et pour t'y retrouver en cas de doute.

Le site de GitHub est en anglais : les boutons sont traduits entre parenthèses.

### Geste 1 : créer ton compte GitHub

1. Ouvre le lien d'inscription que Claude te donne.
2. Saisis ton adresse électronique, puis choisis un mot de passe.
3. Choisis un « Username » (ton nom de compte, sans espace ni accent).
4. GitHub peut te demander de résoudre un petit puzzle (un test pour vérifier que tu es une personne).
5. GitHub t'envoie un code par mail : recopie-le dans la page.
6. Reviens dans Claude et donne-lui ton nom de compte.

Ton mot de passe reste entre toi et GitHub. Ne le donne jamais à Claude.

### Geste 2 : relier GitHub à Claude

1. Dans Claude, ouvre la page des connecteurs (les liaisons entre Claude et d'autres services).
2. Cherche « github ».
3. Choisis la ligne « GitHub, Intégration native, par Anthropic ». D'autres lignes s'appellent aussi « github » : ignore-les.
4. Clique sur « Connecter ».
5. Une page de GitHub s'ouvre : clique sur le bouton vert « Authorize » (autoriser).

### Geste 3 : créer ton dépôt

1. Claude te demande le nom que tu veux lui donner, par exemple `mes-skills`.
2. Ouvre le lien que Claude te donne : le formulaire arrive déjà rempli.
3. Vérifie que « Private » (privé : visible par toi seul) est bien sélectionné.
4. Active « Add README » (ajouter une page d'accueil).
5. Clique sur le bouton vert « Create repository » (créer le dépôt).

### Geste 4 : donner à Claude l'accès à ton dépôt

1. Ouvre le lien que Claude te donne vers la page « Applications » de ton compte GitHub.
2. Sur la ligne « Claude », clique sur « Configure » (configurer). Si cette ligne n'existe pas, Claude te donne un autre lien : clique alors sur « Install » (installer).
3. Choisis « Only select repositories » (seulement les dépôts que je choisis).
4. Sélectionne ton dépôt dans la liste.
5. Clique sur « Save » (enregistrer) ou sur « Install » (installer).

Claude n'aura ainsi accès qu'à ce dépôt, et à rien d'autre sur ton compte.
Si une page d'erreur s'affiche juste après, ce n'est pas grave : retourne dans Claude et dis-lui de continuer.

### Pour finir, Claude fait un essai

Claude te demande ton accord, puis dépose dans ton dépôt une page d'accueil et quelques fichiers d'explication. Cet essai prouve que tout fonctionne.

## Étape 4 : vérifier

Claude te donne un lien vers ton dépôt. Regarde surtout une chose :

**Le mot « Private » (privé : visible par toi seul) doit apparaître à côté du nom.**

S'il n'y est pas, dis-le à Claude avant de continuer.

## Ensuite, au quotidien

Tu n'as plus besoin de retourner sur GitHub. Tu écris à Claude :

| Tu écris | Tu obtiens |
|---|---|
| range mon skill *nom* | Ton skill est rangé, avec un numéro de version (un repère pour retrouver cet état plus tard) |
| qu'y a-t-il dans mon dépôt ? | La liste de tes skills et de tes plug-ins rangés |
| installe le skill *nom* | Un fichier à ajouter à Claude d'un clic |
| remets la version précédente de *nom* | Ton skill tel qu'il était avant |
| donne-moi le paquet de *nom* | Un fichier à envoyer à quelqu'un |

Claude te demande toujours ton accord avant de ranger quoi que ce soit.

## Et les plug-ins ?

Un plug-in (un ensemble plus complet qu'un skill, qui peut réunir plusieurs skills et des connecteurs) se range dans le même dépôt, dans un dossier à part.

| Tu écris | Tu obtiens |
|---|---|
| range mon plug-in *nom* | Ton plug-in est rangé, avec le numéro de version que son auteur lui a donné |
| installe le plug-in *nom* | Un fichier `.zip` (une archive : plusieurs fichiers réunis en un seul) à téléverser dans Claude |

Pour l'installer, ouvre dans Claude « Personnaliser », puis « Plugins », puis « Ajouter », puis « Téléverser un plugin », et choisis le fichier.
Si le plug-in apporte un connecteur (une liaison entre Claude et un autre service), ouvre ensuite son onglet « Connecteurs » et clique sur « Connecter ».

Tu hésites entre un skill et un plug-in ? Demande à Claude : il regarde et te le dit.

## Un souci ?

| Ce qui arrive | Quoi faire |
|---|---|
| Tu ne vois pas ce que Claude décrit | Envoie-lui une capture d'écran (une photo de ton écran) |
| Un message d'erreur s'affiche | Retourne dans Claude et dis-le-lui : il vérifie et te guide |
| On te demande un mot de passe dans Claude | Ne le donne pas. Claude n'en a jamais besoin |
