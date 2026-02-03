# PRD: Off - Le Bangard Inc.

## Cahier des charges initial

*PRD — Plateforme Gestion Traiteur v2.0*
*Vision:* Centraliser les opérations d'un traiteur (demande → livraison) avec conformité alimentaire et efficacité opérationnelle.

*MODULE 1 — Demandes & CRM*
• Capture multicanal (email, web, téléphone)
• Classification IA des courriels (soumission/commande/support)
• Extraction auto: date, convives, budget, restrictions
• SLA: réponse soumission <4h, commande urgente <1h
• Fiche client: historique, préférences, allergènes, tarifs personnalisés
*MODULE 2 — Soumissions & Événements*
• Création soumission avec calcul auto (coût recette × marge)
• Versioning, suivi ouverture, relances J+3
• Calendrier événements avec charge production
• Checklist auto: J-7 menu, J-5 commandes, J-3 personnel
*MODULE 3 — Production & Recettes* :star: _Nouveau_
• Fiches recettes: ingrédients, coûts, allergènes (14 prioritaires)
• Calcul automatique: coût portion, prix suggéré selon food cost cible
• Planification production: agrégation commandes → prep list
• Contrôles HACCP intégrés (températures, seuils, alertes)
*MODULE 4 — Inventaire & Traçabilité* :star: _Refonte_
• Gestion lots obligatoire (# lot, DLC, fournisseur)
• Méthode FEFO (First Expired First Out)
• Alertes péremption: J-7, J-3, blocage J-0
• Traçabilité bidirectionnelle (rappel → clients affectés en 30s)
• Lecture IA listes prix fournisseurs (validation humaine)
*MODULE 5 — Portail B2B*
• Accès sécurisé par invitation
• Catalogue et prix personnalisés par client
• Commande récurrente en 1 clic
• Cut-off configurable (ex: 14h pour livraison J+1)
• Historique + factures PDF
*MODULE 6 — Facturation & QuickBooks*
• Sync bidirectionnelle: clients, produits, factures, paiements
• Génération PDF brandé, envoi auto
• Réconciliation quotidienne
*MODULE 7 — Horodateurs*
• Tablette kiosque (PIN/badge)
• Affectation temps par événement → coût MO par production
• Validation superviseur avant export paie
*MODULE 8 — Analytique*
• KPIs: food cost %, taux conversion, gaspillage
• Tableaux de bord par rôle (direction/production/commercial)

---

## Design Direction

- **Style:** Charte Off - Le Bangard Inc.
- **Palette:** [#000000] accent, bg-gray-900 background
- **Fonts:** Quattrocento / Quattrocento

---

## Historique des modifications

_Aucune modification pour l'instant_

---
*Créé le 2026-02-03T20:41:26.083Z*
*Job ID: 3fa203b9-eafa-4942-be23-a8dc32c55a0b*
