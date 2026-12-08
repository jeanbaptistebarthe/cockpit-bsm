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

L'annuaire appartient au compte de l'associé. Pour ne pas lui partager tout le classeur du récepteur :

1. Créer un classeur Google « QHSE ÉCHANGES » et le partager en modification avec le compte de l'annuaire.
2. Dans le projet du récepteur : Propriétés du script → `QHSE_ECHANGES_ID` = identifiant de ce classeur, puis exécuter une fois
   `qhseInstallerEchanges()`. Toutes les 10 minutes, les commandes passent dans le classeur du récepteur et l'état revient dans « QHSE ÉCHANGES ».
3. Dans le projet de l'annuaire : ajouter `QhseAnnuaire.gs`, et Propriétés du script → `QHSE_CLASSEUR_ID` = identifiant de « QHSE ÉCHANGES ».
4. Brancher la page de l'annuaire : à la commande, `google.script.run.qhseCommander({...})` ; pour l'état, `google.script.run.qhseEtatPourClient(ao, courriel)`.
   Le formulaire et l'affichage de la page de l'annuaire restent à faire dans l'annuaire lui-même (son code n'est pas dans ce dépôt).

## 3. Le Cockpit

- Ouvrir un chantier accepté → onglet « Pages téléphone » → « Créer les liens ». Copier chaque lien et l'envoyer à la bonne personne.
- Les saisies, les preuves et les commandes sont relevées toutes les 15 minutes quand le Cockpit du poste est ouvert, ou tout de suite avec « Relever ».

## Limites connues

- Une page déjà ouverte garde les saisies faites sans réseau et les envoie au retour du réseau. Une page qu'on ouvre sans réseau ne se charge pas (limite d'Apps Script) : ouvrir la page sur le chantier avant d'entrer dans une zone sans réseau.
- Si le navigateur refuse la position, le pointage part sans position (la photo datée reste obligatoire).
- Les photos restent privées dans le Drive du compte du récepteur : le client et l'entreprise ne les voient pas, BSM oui.
