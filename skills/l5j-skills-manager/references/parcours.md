# Parcours en schémas

Ces schémas décrivent les cas d'usage du skill. Ils servent de repère visuel : montre celui qui convient quand l'utilisateur demande comment une opération se déroule, ou veut une vue d'ensemble. Les règles détaillées restent celles du `SKILL.md`.

## Sommaire

1. Vue d'ensemble des cas d'usage
2. Mise en route
3. Ranger ou mettre à jour un skill
4. Consulter le catalogue et installer un skill
5. Revenir à une version antérieure
6. Obtenir un paquet à partager
7. Le circuit des fichiers
8. Ranger et installer un plug-in

## 1. Vue d'ensemble des cas d'usage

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
    U --> UC9[Ranger un plug-in]
    U --> UC10[Installer un plug-in]
    C --> UC4
    C --> UC5
    C --> UC10
```

## 2. Mise en route

```mermaid
flowchart TD
    A["L'utilisateur dit : mets en place mon dépôt"] --> B{Compte GitHub ?}
    B -- Non --> C[Créer un compte sur github.com]
    C --> D
    B -- Oui --> D{GitHub relié à Claude ?}
    D -- Non --> E[Relier GitHub à Claude et autoriser]
    E --> F
    D -- Oui --> F[Choisir le nom du dépôt]
    F --> G[Claude fournit le lien prérempli de création]
    G --> H["L'utilisateur active le README et crée le dépôt"]
    H --> I[Donner à l'application Claude l'accès à ce dépôt]
    I --> J[Claude rattache le dépôt à la conversation]
    J --> K{Dépôt privé ?}
    K -- Non --> L[Appliquer la règle Dépôt public du skill]
    K -- Oui --> M[Essai d'envoi après accord]
    L --> M
    M --> N{Essai réussi ?}
    N -- Non --> O[Diagnostic et marche à suivre]
    O --> J
    N -- Oui --> P[Claude donne l'adresse et les points à contrôler]
    P --> Q([Dépôt prêt])
```

## 3. Ranger ou mettre à jour un skill

```mermaid
flowchart TD
    A["L'utilisateur dit : range mon skill X"] --> B[Trouver le skill dans la session]
    B --> C[Mettre à jour la copie du dépôt]
    C --> D{X présent dans le dépôt ?}
    D -- Non --> E[Première mise en dépôt : version de l'en-tête, sinon 1.0.0]
    D -- Oui --> F{Contenu identique ?}
    F -- Oui --> G([Rien à ranger])
    F -- Non --> H[Résumer ce qui a changé et proposer la version suivante]
    E --> I[Contrôles : visibilité, secrets, nom du dossier]
    H --> I
    I --> J{Contrôles passés ?}
    J -- Non --> K([Arrêt, explication, rien n'est envoyé])
    J -- Oui --> L[Annoncer version, message et fichiers]
    L --> M{Accord de l'utilisateur ?}
    M -- Non --> K
    M -- Oui --> N[Envoyer vers GitHub]
    N --> O[Vérifier que GitHub a reçu la version]
    O --> P[Donner l'adresse et les points à contrôler]
    P --> Q([Skill rangé])
```

## 4. Consulter le catalogue et installer un skill

```mermaid
flowchart TD
    A["L'utilisateur dit : qu'y a-t-il dans le dépôt ?"] --> B[Mettre à jour la copie du dépôt]
    B --> C[Tableau : nom, version, description, date]
    C --> D["L'utilisateur dit : installe le skill Y"]
    D --> E{Y déjà installé chez lui ?}
    E -- Oui --> F[Prévenir : l'enregistrement remplace la version en place]
    F --> G
    E -- Non --> G[Fabriquer le paquet Y.skill]
    G --> H[Remettre le fichier dans la conversation]
    H --> I["L'utilisateur enregistre le skill depuis la carte ou l'écran d'import"]
    I --> J[Demander confirmation à l'utilisateur]
    J --> K([Skill installé à l'identique])
```

## 5. Revenir à une version antérieure

```mermaid
flowchart TD
    A["L'utilisateur dit : remets la version précédente de X"] --> B[Récupérer l'historique du skill]
    B --> C[Lister les versions : numéro, date, message]
    C --> D[L'utilisateur choisit une version]
    D --> E[Fabriquer le paquet de cette version et le remettre]
    E --> F{Rétablir aussi dans le dépôt ?}
    F -- Non --> G([Dépôt inchangé])
    F -- Oui --> H[Ranger comme une nouvelle version, après accord]
    H --> I([Dépôt rétabli, historique conservé])
```

## 6. Obtenir un paquet à partager

```mermaid
flowchart TD
    A["L'utilisateur dit : donne-moi le paquet de X"] --> B{X rangé dans le dépôt ?}
    B -- Oui --> C[Prendre la version du dépôt]
    B -- Non --> D{Le ranger d'abord ?}
    D -- Oui --> E[Ranger X, puis prendre la version du dépôt]
    D -- Non --> F[Prendre la version installée et le signaler]
    C --> G{Outil du destinataire ?}
    E --> G
    F --> G
    G -- Claude --> H[Paquet X.skill, dossier du skill à la racine]
    G -- ChatGPT --> I[Paquet X.zip, dossier du skill à la racine]
    G -- Copilot --> M[Paquet X-copilot.zip, SKILL.md à la racine]
    H --> J[Lister le contenu et rappeler ce qui est transmis]
    I --> J
    M --> J
    J --> K[Remettre le fichier avec le nom et la version]
    K --> L([L'utilisateur le transmet])
```

## 7. Le circuit des fichiers

```mermaid
flowchart LR
    A[Skill dans Claude<br/>copie locale en clair] -->|Git, tous types de fichiers| B[Dépôt GitHub<br/>un dossier par skill]
    B -->|Git, copie du dépôt| C[Paquet .skill<br/>fabriqué par Claude]
    C -->|Un geste de l'utilisateur| D[Skill installé<br/>copie exacte]
```

## 8. Ranger et installer un plug-in

```mermaid
flowchart TD
    A["L'utilisateur dit : range mon plug-in X"] --> B{Vrai plug-in, ou emballage d'un skill ?}
    B -- Emballage --> C([Le ranger comme un skill])
    B -- Vrai plug-in --> D[Lire la version dans plugin.json]
    D --> E[Contrôles : visibilité, secrets, fichiers de connexion]
    E --> F[Annoncer version, message et fichiers]
    F --> G{Accord de l'utilisateur ?}
    G -- Non --> H([Rien n'est envoyé])
    G -- Oui --> I[Envoyer dans plugins/X, puis faire contrôler]
    I --> J["Plus tard : installe le plug-in X"]
    J --> K[Fabriquer X.zip, avec le dossier X à la racine]
    K --> L["L'utilisateur téléverse le fichier : Personnaliser, Plugins, Ajouter, Téléverser un plugin"]
    L --> M{Le plug-in apporte une connexion ?}
    M -- Oui --> N[Onglet Connecteurs : Connecter]
    M -- Non --> O([Plug-in installé])
    N --> O
```
