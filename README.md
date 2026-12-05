# 🧾 Notes de frais

Petite appli perso pour gérer mes notes de frais de formation au **SDIS 77**, du stage jusqu'au paiement.

![Icône](icon-192.png)

## ✨ Ce qu'elle fait

- **Crée une note en 30 secondes** : date, statut SPP / SPV, objet, lieu. Les kilomètres et le montant sont calculés automatiquement (barème du formulaire officiel V4).
- **Génère les documents** : ordre de mission pré-rempli et note de frais intra-départementale déjà datée et signée, prêts à imprimer.
- **Range tout dans Drive** : un dossier par note, classé par année.
- **Prépare le mail** : brouillon Gmail avec la bonne adresse (SPP ou SPV) et toutes les pièces jointes.
- **Suit chaque note** : à faire signer, attestation manquante, envoyée, renvoyée, payée.
- **Alerte** avant la date limite de 3 mois et relance les notes impayées.
- **Tableau de bord** : total demandé, payé et en attente, par année.

## 🛠️ Comment c'est fait

| Élément | Rôle |
|---|---|
| Google Apps Script | Le moteur de l'appli : calculs, génération des PDF, Gmail |
| Google Sheets | Le tableau de suivi des notes |
| Google Drive | Les dossiers, les modèles et les documents officiels |
| GitHub Pages | Cette page : affiche l'appli en plein écran sur le téléphone |

## 🔒 Sécurité

Ce dépôt contient **uniquement** la page d'accueil et les icônes. Aucune donnée, aucun document et aucun code d'accès ne sont stockés ici.
L'appli est protégée par un code PIN vérifié côté serveur.

## 📱 Installation sur téléphone

Ouvrir la page dans Chrome, puis **⋮ > Installer l'application**.

---

*Projet perso, non officiel, sans lien avec l'administration du SDIS 77.*
