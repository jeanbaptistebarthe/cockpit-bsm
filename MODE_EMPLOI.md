# BSM Cockpit — Mode d'emploi

Outil interne de pilotage de BSM Advisory & Consulting.
**Application locale** : rien à installer, aucune connexion, aucun compte.

---

## 1. Ouvrir l'outil
Double-cliquez sur **`BSM_Cockpit.html`** → il s'ouvre dans votre navigateur (Chrome, Edge…).
Créez un raccourci de ce fichier sur le bureau pour y accéder en un clic.

## 2. Vos données
- Elles sont **enregistrées automatiquement sur ce PC** (dans le navigateur), à chaque modification.
- **Important** : elles sont liées à *ce navigateur sur cet ordinateur*. Si vous changez de PC ou de navigateur, elles ne suivent pas automatiquement.
- **Faites régulièrement une sauvegarde** : bouton **⬇ Sauvegarde** en haut à droite → un fichier `.json` est téléchargé. Rangez-le (clé USB, cloud…).
- Pour récupérer une sauvegarde : bouton **⬆ Restaurer**.

## 3. Les onglets (regroupés)

**PILOTAGE**
| Onglet | À quoi ça sert |
|---|---|
| **Tableau de bord** | Vue d'ensemble : CA, solde, indicateurs R5, alertes, prochains événements. |
| **Clients** | Ajouter / suivre / archiver / supprimer. **Cliquer un client ouvre sa fiche 360°** : scores R5, contrat (date de signature, type, NDA), résumés de mission & suivi, **documents (devis/NDA/contrats/rapports d'audit à importer)**, missions, risques, recommandations, CA, rendez-vous. Le tableau de bord est **cliquable** (chaque indicateur mène à son détail). |
| **Agenda** | Dater audits, prospections, rendez-vous. Calendrier + liste. |
| **Budget** | Entrées, dépenses, prévisions, par mode de paiement (CB, Chèque, Mvola, Orange Money, Espèces, Virement). |
| **Chiffre d'affaires** | CA provisoire (à encaisser) vs effectif (encaissé), par mois et par client. |

**MÉTHODE R5®**
| Onglet | À quoi ça sert |
|---|---|
| **Missions** | Contrats et missions : phase R5, montant HT, acompte, solde, livrables (NDA/Contrat/Rapport). |
| **Matrice des risques** | Saisie des risques : Probabilité × Impact → score et niveau (CRITIQUE ≥15, HAUTE, MOYENNE, FAIBLE) calculés automatiquement. |
| **Cartographie** | Heatmap 5×5 automatique des risques + répartition par niveau et par famille. Cliquer un point ouvre le risque. |
| **Recommandations** | Plan d'action R5 : horizon, priorité, responsable, indicateur, avancement % (suivi intégré). |

**COMMERCIAL**
| Onglet | À quoi ça sert |
|---|---|
| **Simulateur** | Le simulateur tarifaire BSM intégré directement dans le cockpit (tarifs & clé IA dans son propre panneau). Bouton pour l'ouvrir en plein écran. |

**CABINET**
| Onglet | À quoi ça sert |
|---|---|
| **RH & équipe** | 4 sous-onglets : Personnel (poste, pôle, permission, contrat), Recrutement, Congés & absences, Activités. Tout modifiable/supprimable. |
| **Audit terrain** | Le formulaire d'audit Google intégré + bouton pour l'ouvrir. Les réponses arrivent dans ton Sheet R5, puis s'importent ici. |
| **Fiches réflexes** | Procédures d'urgence par type de crise (cyberattaque, incendie, fraude, cyclone, rupture fournisseur, réputation). 6 fiches fournies, **toutes modifiables/supprimables**, + création de nouvelles fiches. |
| **Analyses & Conseils** | Alertes automatiques (retards, trésorerie, relances, **risques critiques, recommandations en retard, risques récurrents par secteur**) + conseils manuels + **Assistant IA (Mistral)** : génération de conseils sur mesure et questions en langage naturel sur ton portefeuille. |

### 3sexies. Assistant IA (Mistral)
- Configure ta **clé API Mistral** dans ⚙ Paramètres (champ « Assistant IA — Clé API Mistral ») + choisis le modèle (Small éco / Medium / Large recommandé).
- **Onglet Analyses & Conseils** : bouton **« Générer des conseils IA »** (analyse tes données et propose des conseils, que tu peux **ajouter et modifier**), et une **barre de question** (« Quels sont mes 3 clients les plus à risque ? »).
- **Fiche client** : bouton **« 🤖 Conseil IA »** → synthèse + conseils pour ce client, enregistrables dans son résumé de suivi.
- ℹ️ Les données envoyées à Mistral servent uniquement à générer les réponses. La clé reste **locale**, jamais dans le code. Facturation Mistral **à l'usage**.

## 3bis. Importer depuis le Sheet R5 (bouton « ⇊ Importer R5 »)
Deux modes :
- **📋 Import complet (recommandé)** : exporte l'onglet **REPONSES FORMS** en CSV et importe-le. Le Cockpit crée et **répartit automatiquement** tout dans Clients + Missions + Matrice des risques + Recommandations. Ré-importer met à jour sans créer de doublon.
- **🎯 Import ciblé** : pour un onglet déjà mis en forme (CLIENTS, MATRICE DES RISQUES, MISSIONS ou RECOMMANDATIONS).

Export CSV : dans Google Sheets → **Fichier → Télécharger → CSV** (un onglet à la fois).
**Live** (optionnel) : si tu « Publies sur le web » ton Sheet, colle son URL + le nom de l'onglet (nécessite internet).

⚠️ L'écriture **en retour** dans le Google Sheet n'est pas possible depuis l'app — le Cockpit est ta référence de travail. Détails dans `ARCHITECTURE_SYSTEME_BSM.md`.

## 3ter. Portail d'accès (connexion)
Au lancement, un **portail** s'affiche. 
- Sans code défini : clique simplement **Accéder au cockpit**.
- Pour verrouiller : ⚙ **Paramètres** → saisis un **code d'accès**. Il sera demandé à l'ouverture.
- Bouton **🔒** (en haut) = verrouiller / se déconnecter.
- « Rester connecté sur cet appareil » évite de ressaisir le code à chaque ouverture.

> ℹ️ C'est une **première couche** de sécurité (locale à l'appareil). L'authentification complète multi-utilisateur (chacun ses accès, données protégées) arrivera avec la **version cloud** (Supabase).

## 3quater. Rapports, recherche, thème & branding
- **🖨 Rapport** : bouton sur la **fiche client** (rapport client complet : scores, missions, risques, recommandations) et sur le **tableau de bord** (rapport de portefeuille). Ouvre la fenêtre d'impression → choisis **« Enregistrer au format PDF »**.
- **Recherche globale** : la barre en haut cherche dans clients, missions, risques, recommandations et RH. Clique un résultat pour y aller.
- **🌙 / ☀️ Thème** : bascule clair / sombre (bouton en haut).
- **Branding** : ⚙ Paramètres → **nom du cabinet** + **logo** (affichés dans l'en-tête, le portail et les rapports).

## 3quinquies. Place des documents (compacteur)

Chaque pièce importée (documents de la fiche client, factures, documents et fiches techniques du parc) est compactée avant d'être rangée :

- **Photos** : 1600 px au plus sur le grand côté, JPEG 78 %. Une photo de téléphone de 4 à 6 Mo passe à 200-400 Ko.
- **PDF** : les images qu'ils contiennent (scans, photos) sont ramenées à ~150 dpi. Le texte et la mise en page ne bougent pas. Il faut internet au moment de l'import (bibliothèque PDF) ; hors connexion, le PDF est rangé tel quel.
- **Word, Excel, CSV** : déjà compressés, gardés tels quels. Un PNG transparent, un PDF protégé aussi.
- **Doublons** : le même fichier importé deux fois n'est rangé qu'une fois (🔗 dans la liste). Dans la même fiche client, le second import est refusé.
- On ne garde que la version compactée, et seulement si elle fait gagner au moins 10 %.

Écran **Santé** → carte « 🗜️ Place des documents » : ce qui a été gagné, et le bouton **Compacter les pièces déjà rangées** pour passer l'existant au compacteur (à lancer depuis le Cockpit du poste serveur).

## 4. Principes clés
- **Tout est modifiable** : bouton ✎ pour éditer, 🗑 pour supprimer (avec confirmation).
- **Prévu vs Réalisé** : un mouvement « Prévu » alimente le CA *provisoire* ; « Réalisé » alimente le CA *effectif*. Le bouton ✓ passe un prévu en réalisé.
- **Multi-devise** : saisissez en Ariary ou en Euro ; les totaux sont convertis dans la devise principale. Réglez la devise et le taux (1 € = ? Ar) via ⚙ **Paramètres**.
- **Conseils éditables** : chaque alerte automatique peut être reformulée (✎) ou masquée (✕). Vous pouvez aussi ajouter vos propres conseils.

## 5. Les exemples fictifs
L'outil démarre avec 3 clients et quelques mouvements d'exemple (Groupe Meridian, Leader Price, BMOI). **Supprimez-les** quand vous saisissez vos vraies données, ou utilisez ⚙ → « Réinitialiser » pour repartir propre.

---

## Prochaines étapes prévues (à ta demande)
- **IA générative** : rédaction automatique de conseils et questions en langage naturel (dès qu'une clé API est fournie). L'emplacement est déjà prêt dans l'onglet Analyses.
- **Version web** : migration vers Supabase pour un accès multi-appareils / multi-utilisateurs quand l'équipe grandit. La structure des données est déjà alignée sur le schéma Risk Hub pour faciliter cette bascule.

Contact : BSM Advisory & Consulting — usage interne.
