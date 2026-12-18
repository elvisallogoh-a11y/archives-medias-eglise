# Archives médias de l'Église

Application web installable (PWA) pour ranger et retrouver les photos, vidéos et audios des événements de l'Église
(cultes, séminaires, communions…), classés par pays, district, assemblée et événement. Pilote : Gabon, 7 districts.

> **Maquette cliquable.** Les districts et les assemblées sont réels ; les événements, les fichiers et les chiffres sont fictifs.
> Rien n'est envoyé ni enregistré : le dépôt de fichiers, la lecture et l'administration sont simulés.
> La vraie application demandera un serveur (base de données et stockage des fichiers), que GitHub Pages ne fournit pas.

## Ce qu'on peut montrer

- **Changer de rôle** en haut de l'écran : pasteur de Diba-Diba, coordonnateur du district Estuaire, administrateur national.
- **Tableau de bord** : chiffres de la circonscription, derniers événements, espace de stockage.
- **Archives** : un tiroir par district, un dossier par assemblée, puis les événements avec leurs onglets Photos, Vidéos et Audios.
- **Déposer des fichiers** : visible seulement dans sa propre circonscription (consultation libre partout, modification limitée).
- **Administration** : réservée à l'administrateur national.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `index.html` | L'application (une seule page, sans serveur) |
| `manifest.webmanifest` | Nom, icônes et couleurs pour l'installation sur smartphone |
| `sw.js` | Service worker : fonctionnement hors ligne |
| `favicon.png` | Icône de l'onglet du navigateur |
| `icons/` | Icônes de l'application (192 et 512 px, versions adaptatives Android, iPhone) |
| `.nojekyll` | Indique à GitHub Pages de publier les fichiers tels quels |

## Publication sur GitHub Pages

1. Dans le dépôt : **Settings** › **Pages** › *Build and deployment* › *Source* : **Deploy from a branch**,
   branche **main**, dossier **/ (root)**, puis **Save**.
2. Après une ou deux minutes, l'adresse apparaît en haut de la même page, sous la forme
   `https://<compte>.github.io/archives-medias-eglise/`.

Avec un compte GitHub gratuit, le dépôt doit être **public** pour utiliser GitHub Pages : tout le monde peut voir le code et le site.

## Installation sur Android

1. Ouvrir l'adresse GitHub Pages dans **Chrome**.
2. Attendre le chargement complet, puis toucher le menu **⋮** en haut à droite.
3. Choisir **Installer l'application** (ou **Ajouter à l'écran d'accueil**), puis confirmer.
4. L'icône « Archives » apparaît sur l'écran d'accueil. L'application s'ouvre en plein écran
   et fonctionne aussi sans connexion après la première ouverture.

Sur iPhone : ouvrir l'adresse dans **Safari**, toucher **Partager**, puis **Sur l'écran d'accueil**.

## Mettre à jour l'application

1. Remplacer les fichiers modifiés dans le dépôt.
2. Dans `sw.js`, changer la ligne `const VERSION = 'v1';` (par exemple en `'v2'`).
3. Les téléphones récupèrent la nouvelle version à la prochaine ouverture avec connexion
   (parfois après une deuxième ouverture).
