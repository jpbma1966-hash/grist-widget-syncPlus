# Synchroniser des tables entre deux documents Grist : guide complet

Ce fichier réunit, en un seul document :
1. le **comparatif** entre Sync+, le widget « Exploitation » de ton collègue et Sync léger ;
2. les **schémas** (Mermaid) du fonctionnement du widget de ton collègue, avec leurs explications, étape par étape : installation, préparation, utilisation ;
3. le **tutoriel** de Sync léger, avec les annexes (webhook par Swagger ou PowerShell, variable `ALLOWED_WEBHOOK_DOMAINS`, pièges rencontrés pendant les essais).

> Les schémas sont au format Mermaid : ils s'affichent dans GitLab, GitHub, VS Code (extension Markdown Mermaid), Typora ou Obsidian. Dans un éditeur de texte simple, tu verras le code des schémas.
>
> L'analyse du widget « Exploitation » repose sur la lecture de son code et de l'export de son document, sans l'avoir exécuté.

## Sommaire

1. [En bref](#1-en-bref)
2. [Comparatif des trois approches](#2-comparatif-des-trois-approches)
3. [Le widget « Exploitation » en schémas](#3-le-widget--exploitation--en-schémas)
4. [Sync léger : fonctionnement](#4-sync-léger--fonctionnement)
5. [Tutoriel Sync léger](#5-tutoriel-sync-léger)
6. [Annexe A : créer le webhook avec Swagger](#6-annexe-a--créer-le-webhook-avec-swagger-pas-à-pas)
7. [Annexe B : créer le webhook avec PowerShell ou curl](#7-annexe-b--créer-le-webhook-avec-powershell-ou-curl)
8. [Annexe C : `ALLOWED_WEBHOOK_DOMAINS`](#8-annexe-c--allowed_webhook_domains)
9. [Annexe D : les pièges rencontrés](#9-annexe-d--les-pièges-rencontrés)

---

## 1. En bref

Les trois widgets utilisent le **même transport** : un **webhook** du document source envoie les données, de serveur à serveur, au **formulaire publié** du document destinataire. Ils diffèrent par ce que fait le navigateur autour de ce transport.

- **Sync+** pilote Grist depuis le navigateur par l'API REST (création automatique des webhooks, interrogations SQL, pièces jointes). Il peut être bloqué par un proxy ou par le « mixed content ».
- **Le widget « Exploitation »** est une application métier dont la synchronisation passe uniquement par `grist.docApi`. L'envoi est **automatique** (formule Grist recalculée à chaque saisie, puis webhook), et la recopie aussi (minuterie de 60 secondes).
- **Sync léger** reprend ce principe pour n'importe quel document : il crée lui-même les colonnes, les tables et les formules, avec en plus une **liste blanche des tables**, un **état** et un **historique**.

---

## 2. Comparatif des trois approches

| Critère | Sync+ (0.30.4 « Constructeur ») | Widget « Exploitation » | Sync léger |
|---|---|---|---|
| Nature | Outil générique de synchronisation entre documents (onglets Envoyer et Recevoir) | Application métier dont la synchronisation est un module | Outil générique, deux onglets (Envoyer, Recevoir) |
| Origine et taille | Adaptation de grist-factory (GPL v3), environ 828 Ko de JS | Développement interne, environ 296 Ko de JS et 19 Ko de HTML | Environ 800 lignes de JS, relisibles |
| Transport | Webhook puis formulaire publié | Identique | Identique |
| Création du webhook | Automatique, par un appel REST du navigateur | Manuelle (interface de Grist ou API) | Manuelle (annexes A, B et C) |
| Création du formulaire | Par actions Grist | Par actions Grist (« Préparer la réception »), puis lien copié par Partager | Par actions, avec **contrôle et réparation** des champs et du bouton d'envoi |
| Appels du navigateur vers l'API REST | Nombreux (jeton dans l'URL) | Aucun | Aucun |
| Envoi automatique | Non étudié en détail | **Oui** : formule `Sync_maj` et `Contenu`, puis webhook | **Oui**, même principe |
| Recopie automatique | Non étudiée en détail | **Oui** : minuterie de 60 s, widget ouvert | **Oui** : minuterie de 60 s, widget ouvert (case décochable) |
| Création des tables du destinataire | Selon les options | Tables déjà prévues par le modèle de document | **Automatique**, avec les types de colonnes de la source |
| Périmètre | Toute table, choisie dans l'interface | Tables du modèle (T01 à T23, etc.), décrites dans le code | Toute table cochée dans l'interface |
| Droits requis | Propriétaire pour les webhooks | Propriétaire pour poser le webhook, ensuite droits habituels | Propriétaire pour poser le webhook, ensuite droit de modifier pour la recopie |
| Mise à jour du code | On recolle HTML et JS | Le widget est un chargeur : le code est lu dans `Table_Widget` | On recolle HTML et JS |
| Sécurité de la réception | Signature des lignes (d'après le code) | Aucune liste blanche observée | **Liste blanche des tables**, contrôle des noms, colonnes et types |
| État et historique | Statut de synchronisation | Panneau d'état (flux envoyés, en attente, dernière recopie) | État par table et historique (`Sync_Historique`) |

### Sync+

**Avantages**
- Outil générique : toute table de tout document.
- Webhook et formulaire créés par le widget.
- Fonctions avancées : pièces jointes, schéma et mise en forme, détection des changements.
- Interface bilingue, projet existant avec une version identifiée.

**Inconvénients**
- Dépend d'appels REST depuis le navigateur, avec un jeton dans l'URL : exposé au mixed content et au proxy.
- Droits de propriétaire exigés pour gérer les webhooks.
- Gros volume de code tiers (environ 12 500 lignes), licence GPL v3.
- Réglage `GRIST_ORIGINS` à adapter, code de compatibilité http.

### Widget « Exploitation »

**Avantages**
- Aucun appel réseau depuis le navigateur : pas de blocage par le proxy.
- Mise à jour sans toucher au widget (code stocké dans `Table_Widget`).
- Application intégrée : charte, onglets, indicateurs, aide, visite guidée, alertes si le webhook est absent.
- Aucun droit d'API à fournir au navigateur.

**Inconvénients**
- Spécifique au modèle de données : difficile à réutiliser pour d'autres documents.
- Webhook et règle d'accès « créer » à poser à la main.
- Formule `Contenu` recalculée à chaque saisie : charge sur de gros volumes.
- Le code exécuté est lu dans une table : **réserver l'écriture de `Table_Widget` aux administrateurs**.

### Sync léger

**Avantages**
- Aucun appel REST du navigateur, comme le widget « Exploitation ».
- Générique : crée les colonnes, tables, formules, formulaire et tables du destinataire.
- Liste blanche, état et historique, contrôles à la réception.

**Inconvénients**
- Sens unique, tables du destinataire traitées comme des copies (mêmes numéros de ligne).
- Webhook à créer à la main.
- Écrit pour ce besoin : moins de fonctions que Sync+ (pas de pièces jointes, pas de copie de mise en forme).

### Quelle solution est la plus sûre ?

Celle qui n'utilise que `grist.docApi` (Exploitation et Sync léger) :
- **aucun jeton** dans le navigateur, ni dans les URL des journaux du proxy ;
- **aucun droit de propriétaire** exposé au navigateur ;
- **moins de code à vérifier** ;
- **pas d'exécution de code venant des données** dans Sync léger (le widget d'Exploitation exécute le JS lu dans `Table_Widget`).

Un point commun aux trois : le formulaire du destinataire accepte des **écritures sans compte**. Ne partage pas son lien, garde la liste des tables autorisées au plus juste (Sync léger) et, au niveau du reverse proxy, limite `/api/s/…` aux adresses utiles.

---

## 3. Le widget « Exploitation » en schémas

### 3.1 Vue d'ensemble

```mermaid
flowchart TB
  subgraph SRC["Document source"]
    A["Tables métier<br/>saisies des utilisateurs"] --> B["Colonne Sync_maj<br/>date de chaque changement"]
    B --> C["Sync_Vers_CODE<br/>formule Contenu en JSON"]
    D["Widget : Tout envoyer<br/>renvoie toutes les lignes"] --> C
  end
  C -->|"webhook : un POST par ligne modifiée"| F
  subgraph DST["Document destinataire"]
    F["Formulaire publié<br/>reçoit le webhook"] --> G["Sync_Depuis_CODE<br/>journal des envois reçus"]
    G --> H["Widget : recopie<br/>minuterie de 60 secondes"]
    H --> I["Tables copiées<br/>mêmes numéros de ligne"]
  end
```

Le document source calcule lui-même ce qu'il faut envoyer, grâce à des formules. Un webhook du serveur Grist transmet le résultat au formulaire du destinataire, qui l'écrit dans un journal. Le widget du destinataire recopie ensuite ce journal dans les vraies tables.

Les composants :

| Composant | Où | Rôle |
|---|---|---|
| Colonne `Sync_maj` | Source, dans chaque table envoyée | Date la dernière modification de la ligne |
| Table `Sync_Vers_CODE` | Source | Fabrique le contenu à envoyer (deux lignes par table : `lot` et `ids`) |
| Webhook | Serveur Grist de la source | Envoie chaque ligne modifiée de `Sync_Vers_CODE` au formulaire du destinataire |
| Formulaire publié | Destinataire | Reçoit les envois sans compte et les écrit dans le journal |
| Table `Sync_Depuis_CODE` | Destinataire | Journal : une ligne par envoi reçu |
| Widget | Destinataire | Lit le journal toutes les 60 secondes et met à jour les tables |
| Tables copiées | Destinataire | Copies des tables de la source, avec les mêmes numéros de ligne |

### 3.2 Installation

```mermaid
flowchart TB
  A["Widget personnalisé Constructeur<br/>accès complet au document"] --> B["Chargeur minuscule<br/>HTML et JS de quelques lignes"]
  B --> C[("Table_Widget<br/>Page, Actif, Html, JS, Version")]
  C --> D["Page injectée dans le widget<br/>Html puis JS de la ligne active"]
  D --> E["Bibliothèque commune et module SYNC<br/>dans le JS de la page"]
```

Le widget installé dans Grist est volontairement minuscule : un **chargeur**. À l'ouverture, il lit dans la table `Table_Widget` la ligne dont `Page` correspond à la page demandée et dont `Actif` est vrai, injecte son HTML, puis exécute son JS. Ce JS contient une bibliothèque commune (en-tête, onglets, tableaux, messages, droits, lecture et écriture de fichiers Excel) et le module de synchronisation.

**Pourquoi ce choix.** Pour mettre à jour une page, on modifie une ligne de `Table_Widget` (avec un numéro de version) : on ne touche pas au widget lui-même. Le seul chargement externe est le script du plugin Grist, pris sur le même serveur que Grist.

**Attention.** Le code exécuté est lu dans une table : celui qui peut écrire dans `Table_Widget` peut faire exécuter du code. Réserve cette table aux administrateurs.

### 3.3 Préparation

```mermaid
sequenceDiagram
  actor U as Utilisateur
  participant D as Document destinataire
  participant S as Document source
  U->>D: 1. Préparer la réception
  D-->>U: Journal Sync_Depuis et formulaire créés
  U->>D: 2. Règle d'accès : créer autorisé à tous
  U->>D: 3. Partager, puis Copier le lien
  U->>S: 4. Coller le lien dans le widget
  S-->>U: Adresse du webhook affichée
  U->>S: 5. Créer le webhook sur Sync_Vers
  Note over S: Colonnes Sync_maj et tables Sync_Vers déjà dans le document de départ
```

1. **Préparer la réception** (destinataire) crée la table journal `Sync_Depuis_…` et la page de réception avec son formulaire.
2. **Règle d'accès** : le webhook écrit dans le formulaire sans compte, il faut donc autoriser « créer » à tous sur le journal.
3. **Partager, Copier le lien** : le lien public du formulaire contient la clé reconnue par le serveur.
4. **Coller le lien dans le widget de la source** : le widget en tire l'adresse d'écriture, de la forme `…/api/s/<clé>/tables/Sync_Depuis_…/records?flat=1`.
5. **Créer le webhook** sur la table `Sync_Vers_…` de la source, avec cette adresse, pour les événements `add` et `update`.

Dans le document du collègue, les colonnes `Sync_maj` et les tables `Sync_Vers_…` figurent déjà dans le document de départ (on le voit dans l'export de son document). Le widget ne les crée donc pas à l'usage.

### 3.4 Utilisation : le parcours d'une modification

```mermaid
sequenceDiagram
  actor U as Utilisateur
  participant T as Table métier (source)
  participant V as Sync_Vers (source)
  participant W as Webhook (serveur Grist)
  participant J as Sync_Depuis (destinataire)
  participant M as Widget (destinataire)
  participant C as Tables copiées
  U->>T: 1. Saisit une ligne
  T->>T: 2. Sync_maj prend la valeur NOW()
  T->>V: 3. Contenu recalculé (lot et ids)
  V->>W: 4. Ligne modifiée
  W->>J: 5. POST via le formulaire
  loop Toutes les 60 secondes
    M->>J: 6. Lit les lignes non traitées
  end
  M->>C: 7. Ajoute, modifie, supprime
  M->>J: 8. Marque la ligne comme traitée
```

Les étapes 1 à 5 se font **sans qu'aucun widget soit ouvert** : tout est fait par les formules et par le serveur Grist. Les étapes 6 à 8 se font quand un utilisateur ayant le droit de modifier le document a le widget ouvert et visible.

À la réception, le widget écrit chaque ligne dans la table copiée **avec le même numéro de ligne qu'à la source**. Les colonnes de références restent ainsi justes. La liste des numéros présents (ligne `ids`) sert à supprimer les lignes qui ont disparu de la source.

### 3.5 Les formules et leur raison d'être

```mermaid
flowchart LR
  A["Sync_maj<br/>NOW() à chaque changement"] -->|"force le recalcul"| B["Contenu, ligne lot<br/>lignes modifiées sous 5 s"]
  A --> C["Contenu, ligne ids<br/>numéros des lignes présentes"]
  B -->|"n'envoie que le changé"| W["Webhook"]
  C -->|"détecte les suppressions"| W
  R["Renvoi_page<br/>0 récent, 1 à n pages"] -->|"Tout envoyer"| B
  K["Couvert<br/>date déjà envoyée"] -->|"rattrape les gros imports"| B
```

- **`Sync_maj`.** Une formule Grist ne se recalcule que si une valeur dont elle dépend change. Cette formule « regarde » chaque colonne de la ligne, puis renvoie `NOW()` : toute modification de la ligne change sa date, ce qui déclenche tout le reste.
- **`Contenu`, ligne `lot`.** Elle garde les lignes dont `Sync_maj` est à moins de 5 secondes de la plus récente. Une modification isolée n'envoie donc qu'une ligne, et un import de beaucoup de lignes en envoie un lot. La fenêtre de 5 secondes regroupe les lignes enregistrées ensemble.
- **`Contenu`, ligne `ids`.** Le webhook ne transmet que ce qui est ajouté ou modifié, jamais ce qui disparaît. La liste compacte des numéros présents (par exemple `1-200,205`) permet au destinataire de supprimer les lignes absentes. Il vérifie que le nombre d'ids correspond à `n` avant de supprimer, pour ne rien effacer sur une liste incomplète.
- **`Renvoi_page`.** À 0, on envoie les lignes récentes. Entre 1 et n, on envoie la page k de toute la table (pages d'environ 450 000 caractères). C'est ce que fait « Tout envoyer » : le widget change cette valeur page par page, et chaque changement recalcule `Contenu`, ce qui déclenche un envoi.
- **`Couvert`.** Quand un import massif est tronqué à la première page, `Couvert` retient jusqu'où l'envoi est allé, pour que le widget rattrape les pages manquantes sans tout renvoyer.

### 3.6 « Tout envoyer » et les gros imports

```mermaid
flowchart TB
  A["Clic sur Tout envoyer"] --> B["Renvoi_page = 1<br/>Contenu recalculé : page 1"]
  B --> C["Pause de 2,5 secondes"]
  C --> D{"Autre page ?"}
  D -->|"oui : Renvoi_page = k"| C
  D -->|"non"| E["Renvoi_page = 0<br/>Couvert = date atteinte"]
  E --> F["Ligne ids : liste des lignes envoyée"]
```

Chaque page est un changement de `Renvoi_page`, donc un nouveau recalcul de `Contenu` et un envoi par le webhook. La pause de 2,5 secondes évite de saturer le destinataire. Quand beaucoup de lignes sont modifiées d'un coup, seule la première page part toute seule, et le widget (s'il est ouvert) envoie les suivantes.

---

## 4. Sync léger : fonctionnement

Sync léger reprend le principe du widget « Exploitation », mais crée lui-même ce qui, chez le collègue, est dans le document de départ.

**Ce que « Préparer l'envoi » crée (source)**
- une colonne `Sync_maj` (formule) dans chaque table cochée ;
- la table `Sync_Vers_CODE` : deux lignes par table (`lot` et `ids`), la formule `Contenu` et la **structure** des colonnes (noms et types), pour que le destinataire puisse recréer les tables ;
- les tables qui en référencent d'autres sont envoyées **après** celles qu'elles référencent.

**Ce que « Préparer la réception » crée (destinataire)**
- la table journal `Sync_Depuis_CODE` ;
- le formulaire publié, **avec tous ses champs et son bouton d'envoi** : le widget contrôle et répare un formulaire existant à chaque clic.

**Ce que la recopie crée ou tient à jour (destinataire)**
- les tables copiées, avec les mêmes numéros de ligne qu'à la source ;
- `Sync_Autorisees` (tables autorisées), `Sync_Historique` (historique des recopies).

### Ce que fait le destinataire quand il lit le journal

```mermaid
flowchart TB
  A["Lire les lignes du journal non traitées"] --> B{"Table autorisée ?"}
  B -->|"non"| R["Refusée : notée dans l'historique"]
  B -->|"oui"| C{"Nom, colonnes et types valides ?"}
  C -->|"non"| R
  C -->|"oui"| D["Créer la table ou ajouter les colonnes manquantes"]
  D --> E{"Type de ligne"}
  E -->|"lot"| F["Ajouter ou modifier par numéro de ligne"]
  E -->|"ids"| G["Supprimer les lignes absentes si le total est complet"]
  F --> H["Marquer Traite et purger les anciennes lignes du journal"]
  G --> H
```

- **Liste blanche.** Une table non cochée dans « Tables autorisées » est refusée. Les lignes du journal sont soldées, et il faudra relancer « Tout envoyer » après l'autorisation.
- **Contrôles.** Nom de table valide (pas de préfixe `Sync_` ni `_grist`), noms de colonnes valides, types admis (Texte, Numérique, Entier, Booléen, Date, Date et heure, Choix, Liste de choix, Référence, Liste de références, Tout) et options en JSON valide.
- **Copie.** Une ligne déjà identique n'est pas réécrite : seules les valeurs qui ont changé sont écrites, ce qui limite le bruit dans l'historique.

---

## 5. Tutoriel Sync léger

> Dans le tutoriel, `§ n` renvoie aux sections numérotées 0 à 8 ci-dessous. Les annexes A à D se trouvent après.

Sync léger copie des tables d'un document **source** vers un document **destinataire**, dans un seul sens, **automatiquement** et sans aucun appel réseau depuis le navigateur. Il fonctionne comme le widget « Exploitation » :

1. **Source.** Chaque table envoyée reçoit une colonne `Sync_maj` (formule) qui se met à jour à chaque modification. Une table `Sync_Vers_<code>` contient, pour chaque table, une formule `Contenu` que Grist recalcule à chaque saisie. Un **webhook** envoie alors la ligne changée, de serveur à serveur, au formulaire publié du destinataire. **L'envoi est automatique.**
2. **Destinataire.** Le formulaire range chaque envoi dans le journal `Sync_Depuis_<code>`. Le widget le recopie dans les tables locales, avec **les mêmes numéros de ligne que la source** (les références restent justes). **La recopie est automatique**, toutes les minutes, tant que le widget est ouvert.

Dans ce tutoriel, `<code>` est un code court de ton choix : par exemple `PI` côté source pour désigner le destinataire, et `SC` côté destinataire pour désigner la source.

> Les tests automatiques ont été faits sur une simulation de Grist, avec la vraie formule Python. Les essais sur un vrai Grist (environnement de développement, grist.numerique.gouv.fr) ont confirmé : formulaire, webhook, copie des lignes, modification d'une ligne.

---

### 0. Installation (une fois par document)

Dans **chaque** document (source et destinataire) :

1. Ajouter un widget **Personnalisé** et choisir le widget « Constructeur » (custom widget builder).
2. Onglet **HTML** : coller le contenu de `syncleger-builder.html`.
3. Onglet **JavaScript** : coller le contenu de `syncleger-builder.js`.
4. Niveau d'accès : **Accès complet au document**.
5. Placer le widget sur une page, de préférence une page que les utilisateurs ouvrent souvent : **la recopie automatique ne se fait que lorsque le widget est ouvert** (voir § 5). Il n'a pas besoin d'être lié à une table.

Le widget a deux onglets : **Envoyer** (source) et **Recevoir** (destinataire). On commence par le destinataire.

---

### 1. Côté destinataire : préparer la réception

Onglet **Recevoir** du widget :

1. Saisir le **code de la source** (ex. `SC`).
2. Cliquer sur **Préparer la réception**. Le widget :
   - crée la table `Sync_Depuis_SC` (colonnes `Cle`, `Table_source`, `Type`, `Renvoi_page`, `Couvert`, `Structure`, `Contenu`, `Traite`, `Recu_le`) ;
   - crée et **publie** un formulaire sur cette table, avec **tous les champs nécessaires et le bouton d'envoi** ;
   - **contrôle et répare** un formulaire déjà existant (champs manquants, bouton absent) : le journal indique « Formulaire : N champ(s), bouton d'envoi présent » et, si besoin, « formulaire complété automatiquement » ;
   - te demande ensuite le **lien du formulaire** (étape suivante).
3. **Copier le lien de partage du formulaire** : ouvre la page du formulaire, clique sur **Partager** en bas à droite, puis sur **Copier le lien**. Colle ce lien dans le champ prévu du widget (onglet Recevoir, partie 1) : l'adresse à donner au webhook s'affiche. **Utilise toujours ce lien copié par Grist** : sa clé est celle que le serveur reconnaît pour l'adresse d'écriture. Une clé calculée autrement donne l'erreur « Share not known ».
4. Si le document a des **règles d'accès** : sur la table `Sync_Depuis_SC`, ajouter une règle de table **au-dessus des autres** qui autorise **créer** à tous. Le webhook écrit dans le formulaire sans compte.

> **Formulaire vide ou sans bouton d'envoi ?** Colle la dernière version du widget, puis clique de nouveau sur **Préparer la réception** : le formulaire existant est réparé sur place. Son lien et l'adresse du webhook ne changent pas, donc le webhook déjà créé reste valable. Contrôle ensuite le formulaire dans une fenêtre de navigation privée : tu dois voir les champs et le bouton **Submit** (ou **Envoyer**). Remplis `Cle` avec `test`, envoie, et vérifie qu'une ligne apparaît dans `Sync_Depuis_<code>` (tu peux la supprimer ensuite).

> Tu peux aussi coller ce même lien dans l'onglet **Envoyer** de la source (partie 2) : l'adresse du webhook s'y affiche aussi.

---

### 2. Côté destinataire : autoriser les tables (obligatoire)

**Par défaut, le destinataire n'accepte aucune table.** C'est une protection : le formulaire accepte des écritures sans compte, et la recopie est automatique, donc le widget ne recopie que ce que tu as explicitement autorisé.

Onglet **Recevoir › 2. Tables autorisées** :

1. Les tables déjà reçues ou annoncées par la source apparaissent en cases à cocher. Pour une table pas encore reçue, saisis son nom exact et clique sur **Ajouter**.
2. Coche les tables que cette source a le droit de **créer ou de modifier** ici, puis clique sur **Enregistrer les autorisations**.

Les autorisations sont stockées dans la table `Sync_Autorisees` (colonnes `Source`, `Table_dest`). **Réserve l'écriture de cette table aux administrateurs** par une règle d'accès.

Contrôles faits à chaque réception, même pour une table autorisée : nom de table valide (pas de préfixe `Sync_` ni `_grist`), noms de colonnes valides, types limités à Texte, Numérique, Entier, Booléen, Date, Date et heure, Choix, Liste de choix, Référence, Liste de références et Tout, et options de colonne en JSON valide. Sinon, la table est **refusée**.

Un envoi refusé est noté dans l'historique et ses lignes du journal sont soldées : après avoir autorisé la table, relance **Tout envoyer** côté source.

**Important : les tables reçues sont des copies.** Les lignes y portent les mêmes numéros que dans la source. Ne les modifie pas à la main : une modification locale est écrasée à la prochaine mise à jour de la ligne, et une ligne absente de la source est supprimée (case « Supprimer ici les lignes supprimées à la source », cochée par défaut).

**Copier aussi les formules (facultatif).** Côté source, la liste « Colonnes à formule » propose trois choix : *ne pas copier*, *copier les valeurs* ou *copier les formules*. Avec « copier les formules », la source transmet le texte de chaque formule, mais **le destinataire ne la crée que s'il l'a acceptée** : dans l'onglet Recevoir, partie 2, coche **« Accepter aussi les formules de cette source »**, puis **Enregistrer les autorisations**. Sans cette acceptation, le destinataire ne garde que les **valeurs**, dans une colonne de données.

À savoir avant d'activer cette option :
- **Une formule s'exécute dans le document destinataire.** Elle peut lire toutes ses données. À n'activer que pour une source de confiance, avec le lien du formulaire non partagé et la liste des tables autorisées au plus juste.
- **Ce qui est contrôlé :** la formule est un texte de 4 000 caractères au plus, la table doit être autorisée, et chaque création ou mise à jour de formule est notée dans l'historique (`Sync_Historique`, résultat « formule »). Le contenu de la formule n'est pas analysé : seule la confiance dans la source protège.
- **Les formules doivent pouvoir s'évaluer chez le destinataire.** Elles s'appuient sur les colonnes et tables de ce document : cochez aussi les tables dont elles dépendent. Une formule qui référence un élément absent affiche une erreur dans Grist.
- **Création et mises à jour.** La formule est créée avec la colonne. Si elle change à la source, relancez **Préparer l'envoi** : elle est mise à jour chez le destinataire à la prochaine recopie. Une colonne déjà créée en colonne de données n'est pas convertie en formule : supprimez la table copiée et renvoyez-la.
- **Les colonnes à déclenchement** (formule à la création) sont copiées comme colonnes de données, jamais comme formules.

---

### 3. Côté source : préparer l'envoi et poser le webhook

Onglet **Envoyer** du widget :

1. Saisir le **code du destinataire** (ex. `PI`) et **cocher les tables à envoyer**.
2. (Facultatif) choisir dans la liste **« Colonnes à formule »** : ne pas copier, copier les valeurs ou copier les formules (voir § 2). Cliquer sur **Préparer l'envoi**. Le widget :
   - ajoute à chaque table cochée une colonne **`Sync_maj`** (formule : elle prend la date et l'heure à chaque modification de la ligne) ;
   - crée la table `Sync_Vers_PI` avec la colonne `Contenu` (formule) et **deux lignes par table** : une ligne « lot » (les lignes modifiées depuis 5 secondes, ou une page complète de la table) et une ligne « ids » (la liste des lignes présentes, qui sert aux suppressions) ;
   - enregistre la **structure** des colonnes (noms et types), pour que le destinataire puisse créer les tables.

   Les tables qui en référencent d'autres (colonnes Référence) sont envoyées **après** celles qu'elles référencent, pour que les références restent des références chez le destinataire.
3. Coller dans « Adresse du webhook » le **lien du formulaire** copié côté destinataire par **Partager › Copier le lien** (§ 1, étape 3). L'adresse à donner au webhook s'affiche : clique sur **Copier**.
4. Créer le webhook, **une seule fois**, avec l'adresse copiée. Dans ton cas, il se crée par **Swagger** : suis l'**annexe A** (pas à pas). Paramètres à fournir :
   - table : `Sync_Vers_PI` ;
   - URL : l'adresse du webhook copiée ;
   - événements : **ajout** (`add`) et **mise à jour** (`update`) ;
   - activé : oui.

Le widget affiche dans « 4. État des envois » si le webhook est **posé** ou **absent**.

> Si tu ajoutes plus tard une colonne à une table envoyée, clique à nouveau sur **Préparer l'envoi** : cela met à jour la surveillance (`Sync_maj`) et la structure transmise.

---

### 4. Premier envoi complet

Une fois le webhook créé : onglet **Envoyer**, bouton **Tout envoyer**.

Le widget refait partir toutes les lignes, page par page (une page = au plus 450 000 caractères), avec une pause de 2,5 secondes entre deux pages, puis la liste des lignes de chaque table. **Ne ferme pas le widget pendant l'envoi.** Il note chaque table dans la table `Sync_Envois`.

Côté destinataire, la recopie se fait toute seule dans la minute qui suit (ou clique sur **Appliquer maintenant**) : les tables sont créées si besoin, puis remplies.

---

### 5. Ensuite : tout est automatique

**Envoi (source).** Dès qu'une ligne d'une table cochée est ajoutée, modifiée ou supprimée, `Sync_maj` change, Grist recalcule `Contenu` et le webhook envoie la ligne changée. Le widget n'a pas besoin d'être ouvert. Lors d'une modification de beaucoup de lignes d'un coup (un import, par exemple), la première page part toute seule ; le widget, **quand il est ouvert**, envoie les pages suivantes (case « Compléter automatiquement les gros envois »).

**Réception (destinataire).** Comme chez ton collègue, le widget recopie le journal :
- à l'ouverture du widget ;
- puis **toutes les minutes**, tant qu'il est ouvert et visible dans le navigateur, et que la case « Recopie automatique » est cochée.

La recopie demande un compte qui peut **modifier** le document : un utilisateur en lecture seule ne déclenche rien. Tant qu'**aucune** personne n'a le widget ouvert, le journal s'accumule dans `Sync_Depuis_<code>` ; la recopie a lieu à la prochaine ouverture. Pour une recopie plus régulière, place le widget sur la page d'accueil du document.

---

### 6. Suivre ce qui a été copié, modifié, supprimé

**Côté destinataire (onglet Recevoir, parties 4 et 5)**

- **État** : une ligne par table avec le nombre de lignes **ici**, le nombre **à la source** (annoncé par la dernière liste de lignes reçue), la date de la dernière recopie, les lignes ajoutées / modifiées / supprimées, et un **statut** :

  | Statut | Signification |
  |---|---|
  | À jour | Le nombre de lignes ici correspond à celui de la source. |
  | En attente de recopie | Des envois sont arrivés et n'ont pas encore été appliqués. |
  | Écart avec la source | Le nombre de lignes ici diffère de celui de la source : des pages sont peut-être encore en route, ou des lignes ont été ajoutées ou supprimées ici à la main. |
  | Non autorisée / Refusée | La table n'est pas dans les tables autorisées, ou sa structure a été refusée. |
  | Erreur | La recopie a échoué : le détail est dans l'historique. |
  | Jamais reçue | Table autorisée, rien reçu pour l'instant. |

- **Historique** : les 15 dernières recopies, avec la date, la table, le résultat, les nombres ajoutées / modifiées / supprimées et le **détail** (numéros des lignes concernées, 30 au plus). Il est stocké dans la table `Sync_Historique`.

**Côté source (onglet Envoyer, partie 4)** : pour chaque table, le nombre de lignes, la date de la dernière modification, l'état de l'envoi (Automatique, En cours, Pages à compléter) et le dernier « Tout envoyer ». La source ne sait pas si le destinataire a appliqué l'envoi : cela se lit dans l'état du destinataire.

---

### 7. Contrôles et dépannage

| Constat | Vérification |
|---|---|
| Rien n'arrive dans `Sync_Depuis_…` | Onglet Envoyer, partie 4 : le webhook est-il posé ? Puis annexe A, étapes 6 et 7 : `GET /docs/{docId}/webhooks`, champs `usage`, `lastErrorMessage` et `lastHttpStatus`. Vider la file d'attente (annexe A, étape 9) débloque un envoi en échec ; relancer ensuite **Tout envoyer**. |
| Rien n'arrive alors que le webhook est posé et sain | Modifier une ligne d'une table cochée : si `Sync_Vers_<code>` ne change pas, relancer **Préparer l'envoi** (la colonne `Sync_maj` est peut-être absente ou ne surveille pas la nouvelle colonne). |
| Erreur 403 ou « url is forbidden » | Le serveur Grist de la source n'a pas le droit d'appeler cette adresse. Demander à l'administrateur d'autoriser l'hôte du destinataire (`ALLOWED_WEBHOOK_DOMAINS`, proxy sortant du serveur). |
| `Share not known` (404) sur l'adresse du webhook | La clé de l'adresse n'est pas celle du lien de partage : recoller le lien copié par **Partager › Copier le lien** (§ 1, étape 3), puis modifier l'URL du webhook (annexe A, étape 8) et vider la file d'attente (étape 9). |
| Erreur 404 à l'écriture sur l'adresse du webhook | Le formulaire est vide, sans bouton d'envoi ou non publié : cliquer sur **Préparer la réception** (réparation automatique, § 1), puis tester le formulaire en navigation privée. |
| Erreur 401 ou 403 à l'écriture | Règle d'accès manquante sur `Sync_Depuis_…` : autoriser « créer » à tous (§ 1, étape 4), et vérifier que le formulaire est bien publié. |
| Statut « Refusée » | Cocher la table dans « Tables autorisées », ou vérifier son nom, ses colonnes et leurs types (voir le détail dans l'historique), puis relancer **Tout envoyer** depuis la source. |
| Statut « Erreur : structure de la table non reçue » | La table n'existe pas encore ici et seule sa liste de lignes est arrivée : relancer **Préparer l'envoi** puis **Tout envoyer** côté source. |
| Statut « Écart avec la source » | Attendre une minute (pages en route). Sinon, des lignes ont été modifiées ici à la main, ou une page manque : relancer **Tout envoyer** côté source. |
| Une colonne Référence est devenue un entier | La table référencée n'était pas cochée côté source, ou pas autorisée côté destinataire. Cocher et autoriser cette table, puis relancer **Préparer l'envoi** et **Tout envoyer** : la colonne est reconvertie en référence à la prochaine recopie. Si elle reste un entier, supprimer la table copiée et la renvoyer. |
| L'adresse du webhook change | Elle dépend du formulaire : si on le supprime et qu'on le recrée, modifier l'URL du webhook (annexe A, étape 8, `PATCH`). |

---

### 8. Points d'attention

- **Le webhook est indispensable** et se crée une seule fois par flux (annexe A). Sans lui, rien ne part.
- **Formules recalculées.** La colonne `Sync_maj` utilise `NOW()` : Grist la recalcule aussi quand le document est rechargé sur le serveur. Après un rechargement, de nombreuses lignes peuvent donc repartir (pages complétées par le widget). Côté destinataire, seules les lignes dont une valeur a vraiment changé sont écrites. C'est le comportement du widget « Exploitation ».
- **Charge.** Les formules `Contenu` parcourent les tables à chaque modification : sur de très grosses tables, l'envoi par formule peut ralentir le document.
- **Ce n'est pas un échange dans les deux sens.** Pour l'autre sens, refaire la procédure en inversant les rôles, sur d'autres tables.
- **Ne sont pas copiés :** les droits d'accès, les pages et la mise en forme de la source.
- **Types de colonnes copiés :**

  | Type de colonne | Copié ? | Comment |
  |---|---|---|
  | Texte, Numérique, Entier, Booléen | oui | Valeurs et type |
  | Date, Date et heure | oui | Le type et le fuseau horaire sont gardés |
  | Choix, Liste de choix | oui | Avec les options (choix, couleurs) |
  | Référence | oui | Même numéro de ligne. **Cocher aussi la table référencée** : elle est alors créée en premier, et la colonne garde son type Référence. Sinon la colonne devient un entier ; elle est **reconvertie automatiquement en référence** dès que la table cible arrive. « Préparer l'envoi » signale les références vers une table non cochée |
  | Liste de références | oui | Même principe ; sinon du texte du genre « 1, 2, 3 » |
  | Tout (Any) | oui | Valeurs simples ; les erreurs et valeurs spéciales deviennent vides |
  | Colonne à déclenchement (formule à la création) | oui | Comme colonne de données (la valeur seulement) |
  | **Colonne à formule** | **non par défaut** | Liste « Colonnes à formule » de l'onglet Envoyer : **copier les valeurs** (colonnes de données), ou **copier les formules** (le destinataire doit les avoir acceptées, § 2) |
  | **Pièces jointes** | **non** | Les fichiers ne peuvent pas passer par ce widget (il n'utilise aucun appel REST) ; le journal de « Préparer l'envoi » indique combien de colonnes sont ignorées |
  | Type inconnu | oui | Copié comme « Tout » |

  Les **noms accentués** de tables et de colonnes (« Marchés », « Intitulé ») sont acceptés.
- **Les numéros de ligne sont identiques des deux côtés.** Une table du destinataire déjà remplie à la main, avec les mêmes numéros de ligne, serait écrasée : utilise des tables vides ou dédiées.
- **Écritures sans compte.** Le formulaire du destinataire accepte des écritures sans compte : ne partage pas son lien, et garde la liste des tables autorisées au plus juste.

---

## 6. Annexe A : créer le webhook avec Swagger, pas à pas

**Objectif :** dire au document **source** « à chaque ligne ajoutée ou modifiée dans `Sync_Vers_<code>`, envoie-la à l'adresse du formulaire du destinataire ». Cela se fait avec **un seul appel** à l'API REST : `POST /docs/{docId}/webhooks`.

**Avant de commencer**, il faut avoir terminé :
- côté destinataire, **Préparer la réception** (le formulaire est publié et l'adresse du webhook s'affiche) ;
- côté source, **Préparer l'envoi** (la table `Sync_Vers_<code>` existe).

Tu dois être **propriétaire** du document source.

---

### Étape 0. Remplir la fiche des 4 valeurs

Ouvre un bloc-notes (pas un document Grist) et recopie ces quatre valeurs. Elles serviront à l'étape 5.

| Valeur | Exemple | Comment l'obtenir |
|---|---|---|
| **A. Clé d'API** | `3f9c0a…` (une longue suite de caractères) | Étape 1 ci-dessous |
| **B. ID du document source** | `aBcD1234XyZ9876` | Étape 2 ci-dessous |
| **C. Nom de la table d'envoi** | `Sync_Vers_PI` | Onglet **Envoyer** du widget : `Sync_Vers_` suivi du code du destinataire que tu as saisi |
| **D. Adresse du webhook** | `https://grist.exemple.fr/o/org/api/s/7a1f9c2b3d4e/tables/Sync_Depuis_SC/records?flat=1` | Étape 3 ci-dessous |

---

### Étape 1. Récupérer ta clé d'API (valeur A)

1. Dans Grist (n'importe quel document ou la page d'accueil), clique sur ton **icône de profil** en haut à droite.
2. Clique sur **Paramètres du compte** (ou *Profile Settings*).
3. Descends jusqu'à la section **Clé d'API** (*API*).
4. Si aucune clé n'existe, clique sur **Créer**. Sinon, clique sur **Afficher** ou sur l'icône de copie.
5. **Copie la clé** et colle-la dans ta fiche. Ne l'écris dans aucun document Grist, ni dans un message, un mail ou un fichier partagé : elle donne tous tes droits.

> Si la clé a été exposée par erreur, clique sur **Supprimer**, puis sur **Créer** : l'ancienne clé ne fonctionne plus.

### Étape 2. Récupérer l'ID du document source (valeur B)

Méthode 1, la plus sûre :
1. Ouvre le **document source** dans Grist.
2. En bas à gauche, clique sur l'icône de **réglages** (*Paramètres du document*).
3. Dans la page qui s'ouvre, repère la ligne **ID du document** (*Document ID*), avec une icône de copie à côté.
4. Copie cet identifiant dans ta fiche (valeur B).

Méthode 2, depuis l'adresse du navigateur : dans `https://grist.exemple.fr/o/org/aBcD1234XyZ9876/Nom-du-doc/p/1`, l'ID est le bloc **entre `/o/org/` et le nom du document**, ici `aBcD1234XyZ9876`. Si le document a un nom court dans l'adresse (« slug »), utilise la méthode 1, qui donne toujours le vrai identifiant.

### Étape 3. Récupérer l'adresse du webhook (valeur D)

Choisis l'une des deux façons :

- **Dans le document destinataire** : widget, onglet **Recevoir**, après **Préparer la réception**. Colle le lien copié par **Partager › Copier le lien** dans le champ du haut : l'adresse du webhook s'affiche, clique sur **Copier**.
- **Dans le document source** : widget, onglet **Envoyer**, partie **2. Adresse du webhook** : colle le lien copié par **Partager › Copier le lien** côté destinataire, puis clique sur **Copier**.

Colle l'adresse dans ta fiche et **contrôle-la** :
- elle commence par `http://` ou `https://` ;
- elle contient `/api/s/` suivi d'une clé de 12 caractères ;
- elle contient `/tables/Sync_Depuis_` suivi du code de la source ;
- elle **se termine par `/records?flat=1`**, sans espace ni retour à la ligne.

---

### Étape 4. Ouvrir Swagger et s'authentifier

> **Ta page Swagger n'a pas de bouton Authorize, ni de Try it out ?** Elle est alors en lecture seule : passe à l'**annexe B** (PowerShell ou curl), qui fait exactement le même appel.

1. Ouvre la page **Swagger** de ton Grist (adresse donnée par l'administrateur). Elle affiche une liste de groupes de routes (*orgs*, *workspaces*, *docs*, *webhooks*…), chacune avec une étiquette colorée `GET`, `POST`, `PATCH`, `DELETE`.
2. **Choix du serveur.** Si un menu **Servers** (« Serveurs ») est présent en haut, choisis celui de **ton environnement** (le même hôte que ton document source). Si c'est un champ à compléter, saisis `https://grist.exemple.fr/api` (adapte l'hôte). Les routes `/docs/...` fonctionnent avec ou sans l'organisation dans l'adresse.
3. Clique sur le bouton **Authorize** (cadenas, en haut à droite de la page).
4. Une fenêtre s'ouvre avec un champ **Value**. Colle ta **clé d'API** (valeur A), **seule**, sans guillemets ni espace.
5. Clique sur **Authorize** dans la fenêtre, puis sur **Close**. Le cadenas apparaît **fermé**.
   - Si plus tard une route répond **401**, reviens ici et colle `Bearer ` suivi de la clé (avec l'espace) : certaines installations de Swagger attendent ce préfixe.

### Étape 4 bis. Vérifier que l'accès fonctionne (à ne pas sauter)

1. Cherche le groupe **docs** et la route **`GET /docs/{docId}/tables`** (« List tables »). Clique sur sa ligne pour la déplier.
2. Clique sur **Try it out**.
3. Dans le champ **docId**, colle la valeur B (ID du document source).
4. Clique sur le bouton bleu **Execute**.
5. Descends un peu : sous **Responses**, la partie **Server response** montre un **Code**.
   - **200** : parfait. Dans **Response body**, cherche ta table : vers le haut du JSON, tu dois voir `"id": "Sync_Vers_PI"` (avec ton code). Si elle n'y est pas, retourne dans le widget et fais **Préparer l'envoi**.
   - **401** ou **403** : clé erronée ou compte non autorisé. Reprends l'étape 4 (Authorize) et l'étape 1.
   - **404** : ID de document erroné (étape 2) ou mauvais serveur (étape 4.2).

---

### Étape 5. Créer le webhook

1. Cherche le groupe **webhooks** (ou, selon la page, le groupe **docs**) et la route **`POST /docs/{docId}/webhooks`** (« Create webhooks »). Clique sur sa ligne pour la déplier.
2. Clique sur **Try it out**.
3. Dans le champ **docId**, colle la valeur B.
4. Dans la zone **Request body** (grande zone de texte), vérifie que le type est **`application/json`** (menu déroulant au-dessus de la zone), puis **efface tout son contenu** et colle ce texte :

```json
{
  "webhooks": [
    {
      "fields": {
        "name": "Vers PI",
        "memo": "Sync léger : envoi vers le document PI",
        "url": "COLLE ICI LA VALEUR D",
        "tableId": "Sync_Vers_PI",
        "eventTypes": ["add", "update"],
        "enabled": true,
        "isReadyColumn": null
      }
    }
  ]
}
```

5. **Remplace dans ce texte** :
   - `Vers PI` : le nom que tu veux (visible dans les paramètres du document) ;
   - `COLLE ICI LA VALEUR D` : l'adresse de ta fiche (valeur D), **en gardant les guillemets** autour ;
   - `Sync_Vers_PI` : la valeur C ;
   - le reste ne change pas.
6. Contrôle la syntaxe, ligne par ligne :
   - tous les guillemets sont **droits** (`"`), pas courbes (`“ ”`) : le texte copié depuis Word ou un mail les remplace parfois ;
   - chaque ligne se termine par une **virgule**, sauf la dernière de chaque bloc ;
   - `null` et `true` sont écrits **sans guillemets**.
7. Clique sur **Execute**.

**Réponse attendue** : sous **Server response**, **Code 200**, et dans **Response body** :

```json
{
  "webhooks": [
    { "id": "5b0d7c7e-1c3a-4d0c-9f5a-3e2f7a1b9c44" }
  ]
}
```

8. **Copie cet `id` dans ta fiche** (valeur E) : il sert pour modifier, suspendre ou supprimer le webhook.

**Si le code n'est pas 200**, regarde le message dans **Response body** :

| Message ou code | Cause | Que faire |
|---|---|---|
| **400** « url is forbidden » (ou « domain not allowed ») | Le serveur Grist source n'a pas le droit d'appeler cet hôte. | Voir l'**annexe C** : la variable `ALLOWED_WEBHOOK_DOMAINS` doit contenir l'hôte exact, sans guillemets ni joker. Vérifier aussi le proxy sortant du serveur. |
| **400** sur `tableId` | La table n'existe pas ou le nom est faux (majuscules, faute). | Revenir à l'étape 4 bis et recopier l'identifiant exact vu dans la liste des tables. |
| **400** « invalid JSON » ou « unexpected token » | Erreur de syntaxe dans le corps. | Reprendre le contrôle du point 6 (guillemets courbes, virgule manquante). |
| **401** ou **403** | Clé d'API absente, erronée ou compte non propriétaire. | Étape 4 (Authorize). |
| **404** | `docId` erroné ou mauvais serveur. | Étapes 2 et 4.2. |

---

### Étape 6. Vérifier que le webhook existe et fonctionne

1. Route **`GET /docs/{docId}/webhooks`** (« List webhooks »). **Try it out**, colle la valeur B dans **docId**, **Execute**.
2. Dans **Response body**, trouve ton webhook (repère-le avec son `name`, ou son `id` de la valeur E). Il ressemble à ceci :

```json
{
  "webhooks": [
    {
      "id": "5b0d7c7e-1c3a-4d0c-9f5a-3e2f7a1b9c44",
      "fields": {
        "name": "Vers PI",
        "url": "https://grist.exemple.fr/o/org/api/s/7a1f9c2b3d4e/tables/Sync_Depuis_SC/records?flat=1",
        "tableId": "Sync_Vers_PI",
        "eventTypes": ["add", "update"],
        "enabled": true,
        "isReadyColumn": null
      },
      "usage": {
        "numWaiting": 0,
        "status": "idle"
      }
    }
  ]
}
```

3. Contrôle ces lignes :

| Champ | Valeur attendue |
|---|---|
| `fields.enabled` | `true` |
| `fields.tableId` | `Sync_Vers_<code>` |
| `fields.eventTypes` | contient `add` **et** `update` |
| `fields.url` | exactement l'adresse de la valeur D |
| `usage.status` | `idle` (au repos) ou `sending` (envoi en cours). **Pas** `error`. |
| `usage.numWaiting` | `0` quand tout est parti |

4. Tu peux aussi vérifier dans Grist : document source › **Paramètres** › **Points d'ancrage Web (Webhooks)** : le webhook doit apparaître. Ne le modifie pas depuis cet écran si l'interface te le refuse, utilise l'étape 8.

---

### Étape 7. Faire un premier envoi et suivre le résultat

1. Dans le widget **de la source**, onglet **Envoyer**, clique sur **Tout envoyer**. (Plus tard, une simple modification d'une ligne d'une table cochée suffit : l'envoi est automatique.)
2. Attends une dizaine de secondes, puis refais l'étape 6 (**Execute** sur `GET /docs/{docId}/webhooks`).
3. Lis `usage` :
   - **`numWaiting: 0` et `status: idle`** : tout est parti.
   - **`status: error`** : lis `lastErrorMessage` et `lastHttpStatus` (voir le tableau ci-dessous).
4. Dans le document **destinataire**, ouvre la table `Sync_Depuis_<code>` : de nouvelles lignes doivent être apparues.
5. Dans le widget du destinataire, onglet **Recevoir** : coche la table dans **Tables autorisées** (§ 2), enregistre. La recopie se fait toute seule dans la minute (ou clique sur **Appliquer maintenant**).

| `lastHttpStatus` | Signification | Correction |
|---|---|---|
| **401** ou **403** | Le formulaire du destinataire refuse l'écriture. | Vérifier que le formulaire est **publié** et que la règle d'accès « créer » pour tous existe sur `Sync_Depuis_<code>` (§ 1, étape 4). |
| **404** | La clé du formulaire dans l'adresse n'existe plus (formulaire recréé). | Reprendre la nouvelle adresse (étape 3) et l'appliquer par l'étape 8. |
| **5xx** ou « timeout » | Le destinataire est injoignable depuis le serveur source. | Vérifier l'adresse, le pare-feu et le proxy entre les deux serveurs. |
| aucun statut, `status: error` | Erreur réseau avant l'envoi. | Même vérification que ci-dessus, puis vider la file (étape 9). |

---

### Étape 8. Modifier ou suspendre le webhook

Route **`PATCH /docs/{docId}/webhooks/{webhookId}`**. **Try it out**, puis :
- **docId** : valeur B ; **webhookId** : valeur E ;
- **Request body**, selon ce que tu veux faire (un seul champ suffit) :

Changer l'adresse :
```json
{ "url": "https://grist.exemple.fr/o/org/api/s/NOUVELLE_CLE/tables/Sync_Depuis_SC/records?flat=1" }
```
Suspendre l'envoi :
```json
{ "enabled": false }
```
Reprendre l'envoi :
```json
{ "enabled": true }
```

Clique sur **Execute** : code **200** attendu. Refais l'étape 6 pour contrôler.

### Étape 9. Vider la file d'attente (envois bloqués)

Si `numWaiting` ne descend pas ou que `status` reste en erreur :
1. Corrige d'abord la cause (tableau de l'étape 7).
2. Route **`DELETE /docs/{docId}/webhooks/queue`**. **Try it out**, valeur B dans **docId**, **Execute**. Code **200** attendu.
3. Les envois en attente sont **perdus** : refais **Tout envoyer** côté source.

### Étape 10. Supprimer le webhook

Route **`DELETE /docs/{docId}/webhooks/{webhookId}`**, **docId** = B, **webhookId** = E, **Execute** : code **200** attendu.

---

### Récapitulatif

| N° | Action | Résultat attendu |
|---|---|---|
| 0 | Fiche A, B, C, D | 4 valeurs notées |
| 1 | Clé d'API | valeur A |
| 2 | ID du document | valeur B |
| 3 | Adresse du webhook | valeur D (finit par `/records?flat=1`) |
| 4 | Swagger › Authorize | cadenas fermé |
| 4 bis | `GET /docs/{docId}/tables` | 200, la table `Sync_Vers_…` est dans la liste |
| 5 | `POST /docs/{docId}/webhooks` | 200 et un `id` (valeur E) |
| 6 | `GET /docs/{docId}/webhooks` | `enabled: true`, `status: idle` |
| 7 | Tout envoyer, puis contrôle | `numWaiting: 0`, lignes dans `Sync_Depuis_…` |

> Les noms de routes et de champs sont ceux de l'API REST de Grist. Si ton Swagger affiche des libellés légèrement différents, repère la route par son chemin (`/docs/{docId}/webhooks`) et sa méthode (`POST`, `GET`, `PATCH`, `DELETE`). Seuls `url`, `tableId`, `eventTypes` et `enabled` sont indispensables dans le corps de l'étape 5.

---

## 7. Annexe B : créer le webhook avec PowerShell ou curl

À utiliser si ta page Swagger **n'a ni bouton Authorize ni Try it out** (documentation en lecture seule). L'appel est le même que dans l'annexe A.

**À remplacer dans les commandes :** `HOTE` (par exemple `grist.numerique.gouv.fr`), `ORG` (l'organisation, après `/o/`, si ton adresse en contient une), `ID_DOC` (ID du document **source**), `CLE_API` (ta clé d'API) et `ADRESSE` (l'adresse du webhook).

### B.1 PowerShell (Windows)

```powershell
$h = @{ Authorization = "Bearer CLE_API" }
$base = "https://HOTE/o/ORG/api/docs/ID_DOC"

# 1. Tester la clé : doit afficher la liste des tables
Invoke-RestMethod -Uri "$base/tables" -Headers $h

# 2. Créer le webhook (adapter Vers SC et Sync_Vers_SC à ton code)
$b = '{"webhooks":[{"fields":{"name":"Vers SC","url":"ADRESSE","tableId":"Sync_Vers_SC","eventTypes":["add","update"],"enabled":true,"isReadyColumn":null}}]}'
Invoke-RestMethod -Method Post -Uri "$base/webhooks" -Headers $h -ContentType "application/json" -Body $b

# 3. Lire l'état des webhooks (champs usage, lastHttpStatus, lastErrorMessage)
Invoke-RestMethod -Uri "$base/webhooks" -Headers $h | ConvertTo-Json -Depth 6

# 4. Modifier l'adresse d'un webhook (ID_WEBHOOK vient de l'étape 2 ou 3)
$b = '{"url":"NOUVELLE_ADRESSE"}'
Invoke-RestMethod -Method Patch -Uri "$base/webhooks/ID_WEBHOOK" -Headers $h -ContentType "application/json" -Body $b

# 5. Vider la file d'attente (envois bloqués)
Invoke-RestMethod -Method Delete -Uri "$base/webhooks/queue" -Headers $h
```

### B.2 curl (Linux, macOS, Git Bash)

```bash
BASE="https://HOTE/o/ORG/api/docs/ID_DOC"
KEY="CLE_API"

curl -s -H "Authorization: Bearer $KEY" "$BASE/tables"

curl -s -X POST "$BASE/webhooks" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"webhooks":[{"fields":{"name":"Vers SC","url":"ADRESSE","tableId":"Sync_Vers_SC","eventTypes":["add","update"],"enabled":true,"isReadyColumn":null}}]}'

curl -s -H "Authorization: Bearer $KEY" "$BASE/webhooks"

curl -s -X PATCH "$BASE/webhooks/ID_WEBHOOK" \
  -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"url":"NOUVELLE_ADRESSE"}'

curl -s -X DELETE "$BASE/webhooks/queue" -H "Authorization: Bearer $KEY"
```

**Sécurité de la clé d'API.** Elle donne tous tes droits : ne la laisse ni dans un script partagé, ni dans un document, ni sur une photo ou une capture d'écran. Si elle a été exposée, supprime-la puis recrée-la dans ton profil (Paramètres du compte, section Clé d'API).

---

## 8. Annexe C : `ALLOWED_WEBHOOK_DOMAINS`

Si la création du webhook répond **« url is forbidden »**, le serveur Grist de la source refuse l'adresse de destination. Cette variable d'environnement, lue par le serveur Grist de la source, liste les hôtes vers lesquels les webhooks ont le droit d'envoyer.

**Écrire la valeur ainsi** (hôtes exacts, séparés par des virgules, sans espace) :

```
ALLOWED_WEBHOOK_DOMAINS=optimis-developpement.minint.fr
```

Trois erreurs à éviter, qui peuvent rendre la valeur inopérante :

1. **Les jokers** (`*.minint.fr`, `*.gouv.fr`) : d'après ce que je connais de Grist, l'hôte de l'adresse est comparé à chaque élément de la liste tel quel, et le seul joker accepté est `*` seul (tous les domaines). Les entrées avec joker ne servent donc probablement à rien. À vérifier selon ta version.
2. **Les guillemets** : dans un fichier d'environnement Docker, `ALLOWED_WEBHOOK_DOMAINS="a,b"` peut garder les guillemets dans la valeur. Le premier hôte devient alors `"a`, qui ne correspond plus à rien.
3. **Le protocole et le chemin** : mets uniquement le nom d'hôte (et son port s'il y en a un), sans `http://` ni `/`.

**Vérifier la valeur réellement lue** par le service, par exemple avec Docker :

```bash
docker exec CONTENEUR_GRIST printenv ALLOWED_WEBHOOK_DOMAINS
```

Elle doit s'afficher sans guillemets. Après un changement, **recrée ou redémarre** le service (avec Docker Compose, `restart` ne relit pas le fichier : utilise `docker compose up -d`).

**Test rapide en développement seulement :** `ALLOWED_WEBHOOK_DOMAINS=*` autorise tous les domaines. Remets ensuite la liste précise.

**Même hôte que la source ?** Si le destinataire est sur le même serveur Grist, l'hôte doit tout de même figurer dans la liste. Et si le serveur sort par un proxy, celui-ci doit pouvoir joindre l'hôte du destinataire.

---

## 9. Annexe D : les pièges rencontrés

Récapitulatif des blocages rencontrés pendant les essais, avec la solution.

| Symptôme | Cause | Solution |
|---|---|---|
| La liste « Tables autorisées » est vide | Aucune table n'a encore été reçue | Saisir le **nom exact** de la table dans « Autre table à autoriser », cliquer sur **Ajouter**, puis sur **Enregistrer les autorisations** |
| Historique : « Table non autorisée pour la source … » | Le nom autorisé ne correspond pas exactement (majuscule, par exemple `organisation` et `Organisation`) | Cocher la table **telle que la source l'envoie** (identifiant de la table, pas son titre affiché) et enregistrer |
| La table du destinataire a une majuscule, pas celle affichée à la source | L'identifiant d'une table Grist commence par une majuscule, son titre affiché peut différer | Rien à corriger : la copie reprend l'identifiant de la source |
| Deux pages « Sync_Depuis_… » | Une page de données et une page de formulaire pour la même table | Normal : ne rien supprimer |
| Formulaire sans champs ni bouton d'envoi | Formulaire créé vide | Cliquer de nouveau sur **Préparer la réception** : le widget le répare sur place |
| Swagger sans bouton Authorize ni Try it out | Documentation en lecture seule | Annexe B (PowerShell ou curl) |
| Création du webhook : « url is forbidden » | `ALLOWED_WEBHOOK_DOMAINS` mal écrite ou non appliquée | Annexe C : hôte exact, sans guillemets ni joker, service recréé |
| Webhook en « retrying », `lastHttpStatus` 404, « Share not known » | L'adresse du webhook contient une clé qui n'est pas celle du lien de partage de Grist | Coller le lien copié par **Partager, Copier le lien** dans le widget, puis mettre à jour l'URL du webhook (annexe A, étape 8) et vider la file d'attente (étape 9) |
| Même erreur en ouvrant l'adresse d'écriture (sans `?flat=1`) dans un navigateur | La clé n'est pas reconnue par le serveur | Même solution : utiliser le lien copié par Partager |
| `numWaiting` à 4 ou plus après correction | Envois anciens en échec | `DELETE /docs/{docId}/webhooks/queue`, puis **Tout envoyer** |
| Rien dans `Sync_Depuis_…` alors que le formulaire marche à la main | L'adresse du webhook n'est pas la bonne | Comparer `fields.url` du webhook avec l'adresse obtenue à partir du lien de partage |
| Clé d'API visible sur une photo ou une capture | Fuite de secret | Supprimer puis recréer la clé (profil, Paramètres du compte) |

**Ordre conseillé pour un nouveau flux :** installer le widget des deux côtés (§ 0), préparer la réception (§ 1), autoriser les tables (§ 2), préparer l'envoi (§ 3), copier le lien par Partager, coller le lien côté source, créer le webhook (annexes A, B et C), faire **Tout envoyer** (§ 4), puis vérifier l'état dans l'onglet Recevoir (§ 6).
