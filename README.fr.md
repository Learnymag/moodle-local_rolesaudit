# Audit des rôles — `local_rolesaudit`

🇬🇧 English version: [README.md](README.md)

**Audit des rôles** (`local_rolesaudit`) est un plugin Moodle de type *local* qui
permet de **comparer, modifier, exporter et importer** les droits associés aux
capacités des rôles, au **contexte système** (c.-à-d. les *définitions* de rôles).

Il remplace avantageusement l'outil du cœur de Moodle
*Administration du site → Utilisateurs → Permissions → Vérification des capacités*
(`/admin/tool/capability/index.php`), jugé peu lisible : ici, l'affichage est un
tableau clair et coloré, l'édition se fait en un clic, et les valeurs sont
transférables d'une instance à l'autre.

Il est commun aux plateformes Septeo Academy, YPareo LMS et YPareo NEO LMS.

## Fonctionnalités

- **Comparer** : tableau *rôles (colonnes) × capacités (lignes)* avec un code
  couleur par valeur (Non défini / Autoriser / Empêcher / Interdire).
- **Repérer les modifications** : les capacités dont la valeur diffère de leur
  **configuration initiale** (défaut de l'archétype du rôle) sont signalées par
  une **étoile `*`**.
- **Filtrage dynamique** : toutes les données sont chargées à l'ouverture, puis
  filtrées **côté client, sans rechargement**, via un **bloc de filtres
  rétractable** : lignes de tags cliquables (rôles, types de plugin, plugins,
  capacités, valeurs) en **cascade descendante**, une recherche de capacité et
  une case « seulement les modifiées ». Par défaut, seuls les 5 rôles standard
  (shortnames `manager`, `coursecreator`, `editingteacher`, `teacher`,
  `student` — liste modifiable dans les **Réglages** du plugin), le type
  `moodle` et la case « modifiées » sont actifs. Les bandes défilent au
  **clic-glisser** (curseur main) et chaque ligne dispose de deux boutons ronds
  pour **tout sélectionner / tout désélectionner** ce qu'elle affiche. Le
  libellé de chaque ligne est suivi d'un **compteur `(sélectionnés/total)`** :
  il porte sur toute la ligne, y compris les tags hors champ, et une recherche
  dans la ligne ne le change pas. Les tags
  plugins sont libellés `type/plugin` et les tags capacités `plugin:action`, tous
  triés alphabétiquement. La ligne « Rôles » place **d'abord les rôles sélectionnés
  par défaut dans les Réglages**, puis tous les autres, chaque groupe trié
  alphabétiquement ; ce regroupement dépend du réglage et non de la sélection en
  cours, les tags ne se déplacent donc pas quand on les coche ou décoche.
- **Rechercher dans une ligne** : un bouton loupe déploie, sur chaque ligne sauf
  « Valeurs », une zone de recherche avec **autocomplétion** (navigation aux
  flèches, `Entrée` pour cibler une entrée) qui **restreint les tags affichés** par
  cette ligne — et donc aussi la portée de ses deux boutons de (dé)sélection.
  Refermer la zone (loupe ou `Échap`) efface la recherche.
- **Réutiliser un jeu de filtres** : deux boutons **enregistrent** et
  **rechargent** l'ensemble des filtres courants (stockage local du navigateur).
- **Exporter le tableau en CSV** : un bouton télécharge le tableau tel qu'il est
  filtré, en CSV délimité par `;` (nom de la capacité, description, puis le droit
  et l'indicateur « modifié » pour chaque rôle affiché).
- **Confort de lecture** : en-tête et première colonne **figés** pour naviguer
  dans un grand tableau sans perdre le contexte, largeur de colonnes fixe, et
  **couleurs reprises du thème** (variables Bootstrap, sinon valeurs par défaut).
- **Modifier à la volée** : un clic sur une cellule ouvre un menu des 4 valeurs ;
  la modification est enregistrée immédiatement en AJAX, sans rechargement.
- **Exporter** : génère un fichier JSON (toutes les définitions, ou uniquement
  les capacités modifiées) applicable sur une autre instance Moodle.
- **Importer** : téléverse un tel fichier, affiche un **aperçu des changements**
  (actuel → nouveau) avant application, puis applique après confirmation.

### Utilisation

L'outil est accessible dans
*Administration du site → Utilisateurs → Permissions → Audit des rôles*,
sous forme de trois onglets :

1. **Comparer et modifier** — à l'ouverture, le tableau n'affiche que les
   capacités `moodle` **modifiées** pour les 5 rôles standard (la case
   « seulement les modifiées » est cochée par défaut). Affinez avec les tags
   (types, plugins, capacités, valeurs) ou la recherche, puis cliquez sur une
   cellule pour changer sa valeur (enregistrement AJAX immédiat). Le bloc de
   filtres peut être replié pour gagner de la place.
2. **Exporter** — choisissez les rôles et le contenu (toutes les définitions ou
   seulement les capacités modifiées), puis téléchargez le fichier JSON.
3. **Importer** — téléversez un fichier, vérifiez l'aperçu des changements, puis
   confirmez pour appliquer.

### Format du fichier d'export / import

Fichier **JSON** structuré ainsi :

```json
{
  "meta": {
    "format": "local_rolesaudit",
    "formatversion": 2,
    "sourcesite": "https://moodle.exemple.org",
    "sitename": "Moodle Exemple",
    "moodleversion": "2024100700.00",
    "moodlerelease": "4.5",
    "pluginversion": 2026072100,
    "timestamp": 1753080000,
    "exportedby": "Prénom Nom",
    "onlymodified": false,
    "context": "system"
  },
  "plugins": {
    "core": { "version": 2024100700, "name": "core" },
    "mod_quiz": { "version": 2024100700, "name": "Test" }
  },
  "roles": {
    "editingteacher": {
      "archetype": "editingteacher",
      "name": "Enseignant",
      "capabilities": {
        "moodle/course:manageactivities": 1,
        "mod/quiz:grade": -1
      }
    }
  }
}
```

Les valeurs de permission sont les constantes du cœur de Moodle :
`0` = Non défini, `1` = Autoriser, `-1` = Empêcher, `-1000` = Interdire.

À l'import, les **rôles sont appariés par leur nom abrégé** (`shortname`) et les
**capacités par leur nom**. Les rôles ou capacités inconnus sur le site cible
sont **ignorés et listés** (aucun rôle n'est créé automatiquement).

Le bloc `plugins` (format v2) recense le composant propriétaire et sa version
pour chaque capacité exportée. À l'import, il permet de classer les capacités
ignorées selon la cause : **plugin non installé**, **plugin installé mais dans
une version antérieure** (capacité pas encore déployée) ou **capacité inconnue**
(renommée/supprimée). Les fichiers v1 (sans bloc `plugins`) restent importables.

### Points importants

- **Garde anti-verrouillage** : une modification qui vous retirerait l'accès à la
  gestion des rôles (sur un rôle que vous détenez) est bloquée. Les
  administrateurs du site ne sont jamais concernés (ils contournent les
  capacités).
- **Garde anti-escalade** : on ne peut accorder (« Autoriser », ou sortir de
  « Interdire ») qu'une capacité que l'on détient soi-même au contexte système.
  Les capacités critiques (configuration du site, connexion en tant que, gestion
  des comptes, des rôles et des web services) ne peuvent être accordées que par
  un administrateur du site. La règle vaut pour l'édition en ligne comme pour
  l'import, où les lignes refusées sont signalées dès l'aperçu.
- **Import** : exige, en plus de `local/rolesaudit:manage`, la capacité cœur
  `moodle/role:manage`.
- **Traçabilité** : chaque écriture est consignée dans les **journaux du site**
  (*Administration du site → Rapports → Journaux*), par des événements propres au
  plugin — modification d'un droit en ligne, export et import — en plus des
  événements `capability_assigned` / `capability_unassigned` du cœur.
- **Interdire (`Prohibit`)** est une valeur terminale *à l'évaluation des
  permissions* : elle ne peut pas être surchargée dans un contexte inférieur
  (catégorie, cours). La *définition* du rôle, elle, reste modifiable ici : vous
  pouvez toujours faire repasser une capacité de « Interdire » à « Autoriser »,
  « Empêcher » ou « Non défini ».

## Configuration

La même catégorie contient une page **Réglages** avec une seule option,
*Rôles sélectionnés par défaut* : la liste (multi-sélection des rôles du site,
mémorisée par shortname) des rôles cochés à l'ouverture des onglets *Comparer et
modifier* et *Exporter*. Ne rien sélectionner ouvre le tableau vide.

### Accès

L'outil est **réservé aux administrateurs du site** : ses pages ne sont
enregistrées que pour `moodle/site:config`. La capacité
`local/rolesaudit:manage` n'est accordée à aucun archétype ; depuis la 1.3.10,
la mise à jour la retire aux rôles d'archétype *Gestionnaire* qui l'avaient
reçue à l'installation.

## Prérequis

- **Moodle 4.5** minimum (`requires = 2024100700`), testé jusqu'à Moodle 5.2
  (`supported = [405, 502]`).

## Installation

### Installation via un fichier ZIP téléversé

1. Se connecter au site Moodle en tant qu'administrateur et aller dans _Administration du site >
   Plugins > Installer des plugins_.
2. Téléverser le fichier ZIP du plugin.
3. Vérifier le rapport de validation du plugin et terminer l'installation.

### Installation manuelle

Placer le contenu de ce dossier dans

    {votre/moodle/dirroot}/local/rolesaudit

ou, à partir de Moodle 5.1 :

    {votre/moodle/dirroot}/public/local/rolesaudit

Puis se connecter en tant qu'administrateur et aller dans _Administration du site >
Notifications_, ou lancer

    $ php admin/cli/upgrade.php

## Données personnelles

Le plugin ne stocke **aucune donnée personnelle** ; il agit sur la table
cœur `role_capabilities` via les API officielles `assign_capability()` /
`unassign_capability()` — celles qu'utilise la page « Définir un rôle » du cœur.

## Limites connues

- **Contexte système uniquement** : l'outil compare/modifie les *définitions* de
  rôles, pas les surcharges par cours/catégorie (c'est ce qui est portable entre
  instances).

## Support

- Signaler un problème : https://github.com/Learnymag/moodle-local_rolesaudit/issues
- Documentation : https://github.com/Learnymag/moodle-local_rolesaudit#readme

## Développement

Le module JavaScript est fourni pré-compilé dans
`amd/build/`. Après toute modification de `amd/src/compare.js`, régénérez-le
avec `npx grunt amd --files=local/rolesaudit/amd/src/compare.js` depuis la
racine de Moodle (`--files=public/local/rolesaudit/amd/src/compare.js` sur
Moodle 5.1+). Évitez `--root=…` : si le chemin résolu sort de l'arbre Moodle,
grunt reconstruit tout le cœur. Les sources doivent se trouver physiquement
dans l'arbre Moodle (pas de jonction ni de lien symbolique). Ne modifiez
**jamais** `amd/build/compare.min.js` à la main.

La compilation produit **deux** fichiers, et les deux doivent être versionnés :
`amd/build/compare.min.js` et `amd/build/compare.min.js.map`. Sans la source
map, Moodle sert la source ES6 telle quelle lorsque le cache JavaScript est
désactivé (`$CFG->cachejs = false`, mode développeur), ce qui provoque
`Uncaught SyntaxError: Cannot use import statement outside a module` puis
`No define call for local_rolesaudit/compare` et casse les pages
*Comparer et modifier* et *Exporter*.

## Licence

2026 Septeo learn-ymag@septeo.com

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with
this program.  If not, see <https://www.gnu.org/licenses/>.
