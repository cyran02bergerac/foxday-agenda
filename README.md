# 🦊 Foxday — Agenda & Notes

Application web autonome en un seul fichier HTML (`index.html`) combinant calendrier mensuel, prise de notes, suivi des demandes, semainier horaire, chronomètre, compilation par mission et statistiques de temps.

## 🌐 Démo en ligne

👉 **Accéder au site déployé :** https://cyran02bergerac.github.io/foxday-agenda/

## ✨ Fonctionnalités principales

- **Explorateur `📁 Files` (façon Explorateur Windows)** : organisation en dossiers et sous-dossiers (`#d:pro/clientA`, dossier `temp` automatique), glisser-déposer de notes et de fichiers légers (`.html`, Excel `.xlsx`/`.csv`, `.pdf`, `.txt`, images… jusqu'à 2 Mo), navigation clavier complète (`↑↓←→`, `Entrée`, `Retour arrière`, `Alt + F`), recherche globale et filtres `#tag` / `§personne`.
- **Documents riches `.foxdoc` (`📘 + Foxdoc`)** : éditeur façon Word (police, taille, couleurs, surligneur, tableaux 2 colonnes, captures d'écran compressées `Ctrl+V`), **signets** dans le sommaire (`🔖 + Signet` / `Alt + B`), recherche par mots-clés (`Alt + F`), **schémas/graphes** intégrés (`▭ Carré`, `T Text box`, `➜ Flèche`, `╱ Bâton`, `⤴ Arc` + export `.svg` Visio) et bouton **`📤 Partager (.html)`**.
- **Tableur `.foxsheet` (`📗 + Tableau`)** : tableur multi-onglets façon Excel 100 % clavier (`Alt + A` nouvel onglet, `Alt + R` renommer, `Alt + PgUp/PgDn` changer d'onglet), formules (`=SUM`/`=SOMME`, `=MOYENNE`/`=AVG`, `=MIN`, `=MAX`, `=NB`, calculs simples), palette de couleurs Hex mémorisée (`Alt + K`, `Alt + 1–9`, `Alt + X`), copier-coller Excel et export `.csv`.
- **Suivi des demandes** : tableau triable et filtrable par statut, personne, tag, date, attente et relance.
- **Semainier (`#time`)** : planification de créneaux horaires par glisser-déposer, redimensionnement par le **haut et le bas**, multi-sélection et copier-coller de créneaux ou de journées entières (`Alt + C` / `Alt + V` ou boutons `📋`/`📥`, annulable via `Ctrl + Z`).
- **Chronomètre intégré** : suivi du temps en direct associé aux tags et aux créneaux `#time`.
- **Compil par mission** : lecture continue et chronologique de toutes les notes d'un même `#tag` avec export.
- **Statistiques** : répartition du temps par tag (jour, semaine, mois, année, période sélectionnée ou total).
- **Sauvegarde & export** : export `.txt`, `.json`, sauvegarde complète (notes + fichiers + images) et restauration locale.
- **Synchronisation multi-appareils (`☁ Login`)** : 3 options au choix — **Propre cloud** (GitHub Gist privé), **Firebase** (chiffré de bout en bout en AES-256-GCM + règles SHA-256 + case *Mémoriser le mot de passe* + barre d'espace utilisé) ou **Auto-hébergement** (WebDAV / REST). Sans connexion, tout reste 100 % local.
- **Confort d'utilisation** : thèmes clair et sombre, raccourcis clavier (`Alt + H` pour l'aide, `Alt + O` changer de vue, `Alt + D` calendrier), terminal IA intégré (`Alt + I`).

## 🚀 Utilisation locale

Aucune installation ni serveur requis : il suffit d'ouvrir `index.html` directement dans votre navigateur. Toutes les données sont stockées localement dans votre navigateur.

## 📄 Licence

Ce projet est distribué sous licence **Apache 2.0**. Voir le fichier [LICENSE](LICENSE) pour plus de détails.
