# Mise en route

À lire quand l'utilisateur n'a pas encore de dépôt relié, quand il dit « mets en place mon dépôt », ou quand il veut inviter quelqu'un ou travailler sur le dépôt d'une autre personne.

## Sommaire

1. Avant de commencer
2. Les étapes de la mise en route
3. Inviter une personne sur son dépôt
4. Travailler sur le dépôt de quelqu'un d'autre

## 1. Avant de commencer

Commence par montrer à l'utilisateur ce que son dépôt va lui permettre, avec ce schéma. Il voit ainsi le but avant de faire le moindre geste.

```mermaid
flowchart LR
    U([Utilisateur])
    C([Collaborateur invité])
    U --> UC1[Mettre en route son dépôt]
    U --> UC2[Ranger un skill]
    U --> UC3[Mettre à jour un skill]
    U --> UC4[Consulter le catalogue]
    U --> UC5[Installer un skill]
    U --> UC6[Revenir à une version antérieure]
    U --> UC7[Obtenir un paquet à partager]
    U --> UC8[Inviter un collaborateur]
    C --> UC4
    C --> UC5
```

Annonce le déroulé en une phrase : il y a quelques gestes à faire une seule fois, sur GitHub et dans Claude, pour une dizaine de minutes. Avance ensuite une étape à la fois et attends que l'utilisateur confirme avant de passer à la suivante.

Les interfaces de GitHub et de Claude évoluent, et GitHub est en anglais. Nomme chaque bouton par son libellé exact et donne sa traduction entre parenthèses, comme dans ce document. Si un écran ne ressemble pas à ce qui est décrit ici, demande une capture d'écran plutôt que de faire deviner l'utilisateur.

L'utilisateur a peut-être sous les yeux le guide de démarrage (`guide-demarrage.md`), qui décrit ces mêmes gestes. Reste cohérent avec lui.

Commence par vérifier ce qui est déjà en place, pour ne faire faire que le nécessaire : demande à l'utilisateur s'il a déjà un compte GitHub et un dépôt pour ses skills. S'il donne l'adresse d'un dépôt, tente directement l'étape 5. Si le rattachement réussit, passe à l'étape 6.

## 2. Les étapes de la mise en route

### Étape 1 : un compte GitHub

Si l'utilisateur n'en a pas, il en crée un, gratuit, sur `github.com/signup`. Annonce-lui ce qu'il va rencontrer, pour qu'il ne soit pas surpris :

1. Il saisit son adresse électronique, puis choisit un mot de passe.
2. Il choisit un « Username » (son nom de compte, sans espace ni accent).
3. GitHub peut lui demander de résoudre un petit puzzle (un test pour vérifier qu'il est une personne).
4. GitHub lui envoie un code par mail, à recopier dans la page.

Dis-lui clairement que son mot de passe reste entre lui et GitHub : tu n'en as jamais besoin, et il ne doit pas te le donner. Demande-lui ensuite son nom de compte : il sert à construire les adresses des étapes suivantes.

### Étape 2 : relier GitHub à Claude

Dans Claude, l'utilisateur ouvre la page des connecteurs (ou des plug-ins), cherche « github » et choisit l'entrée présentée comme l'**intégration native de GitHub, par Anthropic**. Il clique sur « Connecter ». Une page de GitHub s'ouvre : il s'identifie si on le lui demande, puis clique sur le bouton vert « Authorize » (autoriser).

La recherche peut afficher une autre entrée nommée « github », présentée comme un connecteur. Elle n'est pas nécessaire ici.

### Étape 3 : créer le dépôt

Claude ne peut pas créer de dépôt : cette action est réservée au propriétaire du compte. Rends-la la plus légère possible.

1. Demande le nom souhaité pour le dépôt. Propose `mes-skills`. Le nom s'écrit en minuscules, avec des chiffres et des tirets, sans espace ni accent.
2. Fournis ce lien, qui ouvre le formulaire de création déjà rempli :

   `https://github.com/new?name=<nom>&visibility=private&description=Biblioth%C3%A8que%20priv%C3%A9e%20de%20skills`

3. Dis à l'utilisateur ce qu'il doit voir et faire :
   - le nom est rempli, et « Private » (privé : visible par lui seul) est sélectionné ;
   - il active l'option « Add README » (ajouter une page d'accueil) ;
   - il clique sur le bouton vert « Create repository » (créer le dépôt).

Le lien règle la visibilité sur « Private » pour que la protection soit acquise sans que l'utilisateur ait à y penser. Ne propose un dépôt public que s'il le demande, et applique alors la section « Dépôt public » du skill.

### Étape 4 : donner à Claude l'accès à ce dépôt

Sur GitHub, une application n'entre que dans les dépôts qu'on lui a ouverts. L'utilisateur ouvre `github.com/settings/installations` et cherche l'application « Claude ».

- **Elle est dans la liste** : il clique sur « Configure » (configurer). Dans « Repository access » (accès aux dépôts), soit « All repositories » (tous les dépôts) est déjà choisi et il n'y a rien à faire, soit il choisit « Only select repositories » (seulement les dépôts choisis), ajoute son dépôt de skills et clique sur « Save » (enregistrer).
- **Elle n'y est pas** : il ouvre `github.com/apps/claude`, clique sur « Install » (installer), choisit « Only select repositories », sélectionne son dépôt de skills et valide.

Préviens-le qu'une page d'erreur peut s'afficher juste après, du côté de Claude : elle est le plus souvent sans conséquence. Vérifie simplement à l'étape suivante que le rattachement fonctionne.

Recommande « Only select repositories » : Claude n'a alors accès qu'au dépôt des skills, pas aux autres dépôts du compte.

### Étape 5 : rattacher le dépôt à la conversation

Rattache le dépôt avec l'outil de rattachement de la session, en demandant l'accès en écriture, puis copie-le dans ton espace de travail en suivant les consignes de l'outil. En cas de refus, lis `depannage.md`.

Vérifie ensuite la visibilité du dépôt. S'il est public alors que l'utilisateur le voulait privé, arrête-toi et dis-lui comment le corriger sur GitHub (page du dépôt, « Settings », tout en bas, « Change visibility »).

### Étape 6 : essai d'envoi

Explique que tu vas déposer les fichiers d'accueil du dépôt, ce qui sert aussi d'essai. Après accord :

1. Prépare le dossier `skills/` avec son fichier d'explication, la page d'accueil et les fiches par plateforme, à partir de `modeles-fiches.md`.
2. Enregistre une version avec le message `Mise en place du dépôt` et envoie-la. Signe-la avec le nom et l'adresse de l'auteur de la première version du dépôt, celle que GitHub a créée avec le README.
3. Vérifie que GitHub a bien reçu la version.

### Étape 7 : faire contrôler par l'utilisateur

Termine par ce message, en remplaçant les éléments entre chevrons :

> Ton dépôt est prêt. Ouvre ce lien pour le vérifier : [github.com/<compte>/<depot>](https://github.com/<compte>/<depot>)
>
> La page ne s'affiche que si tu es connecté à GitHub avec ton compte.
>
> Contrôle ces cinq points :
> 1. Le nom du dépôt est celui que tu as choisi.
> 2. La mention « Private » apparaît à côté du nom.
> 3. Le dossier `skills` et le fichier `README.md` sont visibles.
> 4. La dernière ligne de l'historique affiche « Mise en place du dépôt », avec ton nom.
> 5. En haut à droite, c'est bien ton compte qui est connecté.
>
> Si un point ne correspond pas, dis-le-moi avant d'aller plus loin.

Propose ensuite de ranger un premier skill.

## 3. Inviter une personne sur son dépôt

L'invitation se fait sur GitHub, par le propriétaire du dépôt.

1. Il ouvre la page du dépôt, puis « Settings », puis « Collaborators ».
2. Il clique sur « Add people » et saisit le nom de compte GitHub ou l'adresse électronique de la personne.
3. La personne reçoit un courriel et accepte l'invitation.

Préviens l'utilisateur avant qu'il invite : sur un dépôt de compte personnel, une personne invitée peut lire et aussi modifier le contenu. Il n'invite donc que des personnes de confiance.

La personne invitée a besoin de son propre compte GitHub, de sa propre liaison entre GitHub et Claude (étape 2), et de ce skill. Elle indique ensuite à Claude l'adresse du dépôt.

## 4. Travailler sur le dépôt de quelqu'un d'autre

Quand l'utilisateur donne l'adresse d'un dépôt qui ne lui appartient pas, rattache-le comme à l'étape 5. Si le rattachement est refusé, il manque une invitation ou une autorisation : le propriétaire doit l'avoir invité (section 3) et avoir ouvert le dépôt à l'application « Claude » (étape 4).

Toutes les règles du skill s'appliquent de la même façon. Avant un envoi, rappelle que la modification sera visible par les autres personnes qui utilisent ce dépôt, et signale si le skill a changé dans le dépôt depuis la dernière fois.
