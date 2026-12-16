# 7 Switches to Control Heater

## Description du projet

Ce projet porte sur la commande logique d’un chauffage à l’aide de sept boutons-poussoirs. Des combinaisons définies de boutons permettent de demander la mise en marche ou l’arrêt ; la sortie `Heater` conserve son état après le relâchement des boutons. Le programme est destiné à être développé dans Siemens TIA Portal V17 et sa logique pourra être visualisée dans Factory I/O, où un voyant représentera l’état de la sortie. Cette maquette sert à étudier les entrées/sorties booléennes, la détection des commandes et la mémorisation d’un état. Elle ne modélise pas le fonctionnement thermique d’un chauffage réel.

> **État du projet :** le dossier contient le projet TIA Portal V17. La scène Factory I/O et sa liaison avec le PLC restent à configurer.

## Cahier des charges

### Objectif

Commander la mise en marche et l’arrêt d’un chauffage à l’aide de combinaisons de boutons-poussoirs. L’état du chauffage doit rester mémorisé après le relâchement des boutons.

### Commandes

- **Mise en marche :**
  - Switch 1 et Switch 2, ou
  - Switch 3 et Switch 4.
- **Arrêt :**
  - Switch 4 et Switch 5, ou
  - Switch 6 et Switch 7.
- Chaque commande est déclenchée après l’appui puis le relâchement de la paire concernée.
- Un bouton seul ne doit pas commander le chauffage.

### Signaux

| Signal | Type | Rôle |
|---|---|---|
| Switch 1 à Switch 7 | Entrées booléennes | Boutons-poussoirs de commande |
| Heater | Sortie booléenne | État commandé du chauffage |

Les adresses physiques des E/S et les noms exacts des tags PLC sont à confirmer dans la configuration matérielle TIA Portal.

## Logique fonctionnelle

```text
Commande_Marche = (Switch 1 ET Switch 2) OU (Switch 3 ET Switch 4)
Commande_Arret  = (Switch 4 ET Switch 5) OU (Switch 6 ET Switch 7)
```

`Heater` est une sortie mémorisée : elle passe à 1 sur une commande de marche valide et à 0 sur une commande d’arrêt valide. Les boutons doivent avoir été appuyés puis relâchés pour que leur commande soit prise en compte.

## Simulation Factory I/O

La simulation visuelle prévue comprend :

1. Sept boutons-poussoirs correspondant aux entrées `Switch 1` à `Switch 7`.
2. Un voyant associé à la sortie `Heater`, utilisé comme témoin visuel de chauffage actif. Ce voyant représente l’état de la sortie ; il ne simule pas la température ni un appareil de chauffage réel.
3. Une liaison entre Factory I/O et le PLC/PLCSIM, avec les sept entrées et la sortie affectées aux tags correspondants.

La scène observée est encore vide : ces éléments et le driver Siemens restent à installer/configurer.

## Vérifications d’acceptation

| Essai | Action | Résultat attendu |
|---|---|---|
| 1 | Appuyer puis relâcher Switch 1 et Switch 2 | `Heater` passe à 1 |
| 2 | Appuyer puis relâcher Switch 3 et Switch 4 | `Heater` passe à 1 |
| 3 | Appuyer puis relâcher Switch 4 et Switch 5 | `Heater` passe à 0 |
| 4 | Appuyer puis relâcher Switch 6 et Switch 7 | `Heater` passe à 0 |
| 5 | Appuyer sur un seul bouton, puis le relâcher | Aucun changement d’état |
| 6 | Relâcher une paire de marche ou d’arrêt non prévue | Aucun changement d’état |
| 7 | Relâcher les boutons après une commande valide | `Heater` conserve son dernier état |

## Points à confirmer

- Les deux boutons d’une paire doivent-ils être appuyés exactement en même temps, ou une tolérance de temps est-elle acceptée ?
- Quelle priorité appliquer si une commande de marche et une commande d’arrêt sont reconnues durant le même cycle PLC ?
- Quelles sont les adresses des E/S et la méthode de connexion Factory I/O–PLCSIM utilisées par le projet ?

## Fichier du projet

- Projet Siemens TIA Portal : [`7 Switches to Control Heater.ap17`](./7%20Switches%20to%20Control%20Heater.ap17)

### Auteur 
**AYOUB NOUAYTI**

## Licence

Les créations originales de ce dépôt que le titulaire est autorisé à distribuer, notamment le programme et la documentation, sont publiées sous licence MIT (voir [`LICENSE`](./LICENSE)).

Cette licence ne couvre pas les logiciels Siemens TIA Portal et Factory I/O, ni les bibliothèques, modèles ou autres éléments tiers. Ils restent soumis aux licences de leurs éditeurs. Vérifier les droits de redistribution avant de publier le projet TIA ou une scène Factory I/O.
