# Suivi QHSE de chantier : mise en place (lots 2, 3 et 4)

Les deux scripts Google (`Qhse.gs` pour le récepteur, `QhseAnnuaire.gs` pour l'annuaire) ne sont pas dans ce dépôt : le `.gitignore` exclut les fichiers `.gs`. Ils sont remis à part, dans le dossier du projet « suivi-qhse ».

Le Cockpit (v6.100.55) sait déjà tout faire. Il reste trois gestes côté Google, à faire une fois.

## 1. Le récepteur : les pages téléphone

1. Ouvrir le projet Apps Script du récepteur (celui dont l'URL /exec est dans ⚙ Paramètres du Cockpit).
2. Ajouter un fichier `Qhse.gs` et y coller le contenu de `Qhse.gs`.
3. Au tout début de la fonction `doGet(e)` du récepteur, ajouter cette ligne :

   ```js
   var q = qhseDoGet(e); if (q) return q;
   ```

4. Déployer → Gérer les déploiements → ✎ → Version : nouvelle version → Déployer. L'URL /exec ne change pas.
5. À la première page ouverte, Google demande l'accès à Drive (pour ranger les photos) : accepter.

Si le récepteur n'est pas rattaché au classeur où le pont écrit, mettre l'identifiant de ce classeur dans
Paramètres du projet → Propriétés du script → `QHSE_CLASSEUR_ID`.

Les onglets `QHSE ACCES`, `QHSE ETAT` (écrits par le Cockpit), `QHSE VISITES` et `QHSE PREUVES` (écrits par les pages) se créent seuls.

## 2. L'annuaire : commandes et état, sans clé

Installé le 08/12/2026 (annuaire, version 5 du déploiement). L'annuaire tourne sous le compte de JB : il écrit directement
dans le classeur du récepteur (`QHSE_CLASSEUR_ID` = classeur du récepteur). Le classeur « QHSE ÉCHANGES » n'est donc pas nécessaire.
Il ne sert que si l'annuaire passe un jour sous un autre compte (voir `qhseInstallerEchanges()` dans `Qhse.gs`).

- Pages servies par l'annuaire : `?qhse=commande&p=P017` (commander, code du prestataire) et `?qhse=etat` (suivre avec numéro AO + courriel).
- Numéros : AO-AAAA-NNN = appel d'offres de l'annuaire (l'annuaire appelle `qhseCommander_` côté serveur) ; QH-AAAA-NNN = commande directe par la page `?qhse=commande` (20 par jour au plus). Le Cockpit lit les deux.
- Reste à faire : un bouton « Faire suivre ce chantier » sur la fiche prestataire, qui ouvre `?qhse=commande&p=<code>` ; ouvrir l'annuaire au public.

## 3. Le Cockpit

- Ouvrir un chantier accepté → onglet « Pages téléphone » → « Créer les liens ». Copier chaque lien et l'envoyer à la bonne personne.
- Les saisies, les preuves et les commandes sont relevées toutes les 15 minutes quand le Cockpit du poste est ouvert, ou tout de suite avec « Relever ».

## Limites connues

- Une page déjà ouverte garde les saisies faites sans réseau et les envoie au retour du réseau. Une page qu'on ouvre sans réseau ne se charge pas (limite d'Apps Script) : ouvrir la page sur le chantier avant d'entrer dans une zone sans réseau.
- Si le navigateur refuse la position, le pointage part sans position (la photo datée reste obligatoire).
- Les photos restent privées dans le Drive du compte du récepteur : le client et l'entreprise ne les voient pas, BSM oui.
