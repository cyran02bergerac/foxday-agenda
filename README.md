# 🦊 Foxday — Agenda & Notes

Application web autonome en un seul fichier HTML (`index.html`) combinant calendrier mensuel, prise de notes, suivi des demandes, semainier horaire, chronomètre, compilation par mission et statistiques de temps.

## 🌐 Démo en ligne

👉 **Accéder au site déployé :** https://cyran02bergerac.github.io/foxday-agenda/

## ✨ Fonctionnalités principales

- **Calendrier mensuel & Notes** : sélection d'un jour, de plusieurs jours (`Ctrl`+clic) ou d'une plage (`Maj`+clic), recherche plein texte, filtrage par `#tag` et par personne (`§nom`).
- **Suivi des demandes** : tableau triable et filtrable par statut, personne, tag, date, attente et relance.
- **Semainier (`#time`)** : planification de créneaux horaires par glisser-déposer et redimensionnement, avec récapitulatif par tag.
- **Chronomètre intégré** : suivi du temps en direct associé aux tags et aux créneaux `#time`.
- **Compil par mission** : lecture continue et chronologique de toutes les notes d'un même `#tag` avec export.
- **Statistiques** : répartition du temps par tag (jour, semaine, mois, année, période sélectionnée ou total).
- **Sauvegarde & export** : export `.txt`, `.json`, sauvegarde complète (notes + images) et restauration locale.
- **Synchronisation multi-appareils (`☁ Login`)** : 3 options au choix selon tes besoins — **Propre cloud** (GitHub Gist privé), **Firebase** (Realtime Database) ou **Auto-hébergement** (WebDAV / REST). Sans connexion, tout reste 100 % local.
- **Confort d'utilisation** : thèmes clair et sombre, raccourcis clavier (`Alt + H` pour afficher l'aide), terminal IA intégré (`Alt + I`).

## 🚀 Utilisation locale

Aucune installation ni serveur requis : il suffit d'ouvrir `index.html` directement dans votre navigateur. Toutes les données sont stockées localement dans votre navigateur.

## 📄 Licence

Ce projet est distribué sous licence **Apache 2.0**. Voir le fichier [LICENSE](LICENSE) pour plus de détails.
