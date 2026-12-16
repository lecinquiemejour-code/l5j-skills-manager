# l5j-skills-manager

**Un skill pour Claude qui range, versionne et réinstalle tes skills et tes plug-ins dans ton propre dépôt GitHub.**

Tu écris à Claude en français, il fait les gestes techniques à ta place. Aucune connaissance de GitHub n'est nécessaire.

## Pourquoi ce skill

Un skill (un savoir-faire que l'on ajoute à Claude) demande souvent des heures de mise au point. Pourtant, il n'existe qu'à un seul endroit : dans ton compte Claude.

| Problème | Ce que le skill apporte |
|---|---|
| Aucune copie de secours | Tes skills existent aussi en dehors de Claude, dans un dépôt (un espace de rangement en ligne) qui t'appartient |
| Aucun retour en arrière | Chaque version est numérotée et peut être retrouvée |
| Un partage peu pratique | Claude te prépare le fichier à envoyer |

## Ce que tu peux lui demander

| Tu écris | Tu obtiens |
|---|---|
| mets en place mon dépôt | Claude te guide pas à pas pour créer ton dépôt GitHub privé |
| range mon skill *nom* | Ton skill est rangé, avec un numéro de version |
| qu'y a-t-il dans mon dépôt ? | La liste de tes skills et de tes plug-ins rangés |
| installe le skill *nom* | Un fichier à ajouter à Claude |
| remets la version précédente de *nom* | Ton skill tel qu'il était avant |
| donne-moi le paquet de *nom* | Un fichier à envoyer à quelqu'un |
| range mon plug-in *nom* | Ton plug-in (un ensemble de skills et de connexions à des outils) est rangé avec sa version |

## Installer le skill

Le skill tient dans un seul fichier, `l5j-skills-manager.skill` (un paquet qui regroupe les instructions du skill, prêt à être importé dans Claude). Tu n'as pas besoin de l'ouvrir.

1. Télécharge le fichier [`l5j-skills-manager.skill`](https://github.com/lecinquiemejour-code/l5j-skills-manager/raw/main/l5j-skills-manager.skill). Il arrive dans ton dossier « Téléchargements ».
2. Dans Claude, ouvre « Personnaliser », puis « Plugins ».
3. Clique sur « Ajouter », puis sur « Téléverser un skill », et choisis le fichier téléchargé.
4. Ouvre « Personnaliser », puis « Skills », et vérifie que `l5j-skills-manager` apparaît dans la liste et qu'il est activé.

Les libellés peuvent varier légèrement selon la version de Claude. Les skills ne sont pas proposés sur toutes les offres : si tu ne vois pas ces menus, vérifie les réglages de ton compte ou de ton organisation.

Ouvre ensuite une nouvelle conversation et écris :

> Avec le skill l5j-skills-manager, aide-moi à créer mon dépôt GitHub pour y ranger mes skills.

Le [guide de démarrage](skills/l5j-skills-manager/references/guide-demarrage.md) décrit chaque étape, avec des schémas. Compte environ 15 minutes, une seule fois.

## Les principes

- **Tu gardes la main.** Claude annonce ce qu'il va envoyer et attend ton accord avant d'écrire dans ton dépôt.
- **Privé par défaut.** Ton dépôt n'est visible que par toi, sauf si tu décides de le rendre public.
- **Aucun secret dans le dépôt.** Avant chaque envoi, Claude cherche les mots de passe, clés et jetons, et bloque l'envoi s'il en trouve.
- **Aucune mise à jour automatique.** Rien n'est rangé ni installé sans que tu le demandes.
- **Un format ouvert.** Les skills sont rangés en clair, au format Agent Skills, lisible par d'autres assistants que Claude.

## Contenu de ce dépôt

    l5j-skills-manager.skill        (le paquet à importer dans Claude)
    skills/
    └── l5j-skills-manager/
        ├── SKILL.md                (les instructions du skill)
        └── references/
            ├── guide-demarrage.md  (le guide pour débuter)
            ├── mise-en-route.md    (la première installation, pas à pas)
            ├── depannage.md        (les pannes courantes et leur solution)
            ├── parcours.md         (les schémas des cas d'usage)
            └── modeles-fiches.md   (les textes déposés dans un nouveau dépôt)

Version actuelle : **0.2.0**. Le bouton « History » d'un fichier affiche toutes ses versions.

## Licence

Ce skill est distribué sous licence **Creative Commons Attribution, Partage dans les mêmes conditions 4.0 International** (CC BY-SA 4.0). Le texte complet se trouve dans le fichier [LICENSE](LICENSE).

Tu peux l'utiliser, l'adapter et le redistribuer, à condition de citer l'auteur et de partager tes adaptations sous la même licence.

## À propos de l'auteur

<!-- Tableau HTML : GitHub ignore le CSS dans les README, le tableau est le seul moyen de placer la photo à côté du texte. -->
<table>
  <tr>
    <td width="170" align="center" valign="top">
      <img src="https://raw.githubusercontent.com/lecinquiemejour-code/lecinquiemejour-code/main/assets/jean-noel-lefebvre-rond.png" width="130" alt="Portrait de Jean-Noël Lefebvre"><br>
      <sub>Lyon · France</sub>
    </td>
    <td valign="top">
      <h3><a href="https://cv-jean-noel.netlify.app/">Jean-Noël Lefebvre</a></h3>
      <p><strong>Développeur &amp; formateur en IA générative</strong></p>
      <p>De l'électronique embarquée aux agents IA, mon fil conducteur reste le même : comprendre un besoin, concevoir un outil utile et rendre la technologie accessible.</p>
      <p>Mon parcours associe plus de 35 ans de R&amp;D, d'innovation et de transmission. Aujourd'hui, j'exerce en freelance sous le nom <strong>Le Cinquième Jour</strong>, avec deux activités : je développe des solutions agentiques (agents, RAG…), et je forme à l'IA générative et au développement assisté par IA.</p>
      <p><code>Électronique &amp; logiciel embarqué</code> <code>Agents IA &amp; RAG</code> <code>Formation &amp; pédagogie</code></p>
      <p><a href="https://cv-jean-noel.netlify.app/"><strong>Découvrir mon CV interactif</strong></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/jnlootsidebox/">Me retrouver sur LinkedIn</a></p>
    </td>
  </tr>
</table>
