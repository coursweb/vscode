---
layout: page
title: Validation PHP
seo_title: "VS Code : « aucune installation PHP n’a été trouvée », que faire ?"
description: "VS Code affiche « Validation impossible car aucune installation PHP n’a été trouvée » ? Trois solutions sur Mac : Local, Homebrew ou désactiver la validation."
permalink: validation-php.html
---

Quand on édite un fichier PHP, VS Code peut signaler le problème suivant:

> Validation impossible car aucune installation PHP n’a été trouvée. Utilisez le paramètre « php.validate.executablePath » pour configurer l’exécutable PHP.

![Message de VS Code: validation impossible car aucune installation PHP n’a été trouvée](images/VScode-et-PHP.webp)

## Explication

Cet avertissement est sans gravité: il n'empêche ni d'éditer le fichier, ni de faire fonctionner le site.

VS Code utilise PHP pour signaler les erreurs de syntaxe (un point-virgule oublié, une parenthèse non fermée...). Or macOS ne fournit plus PHP depuis la version 12 (Monterey).

Il y a trois solutions:

1. Utiliser le PHP de l'application Local, si elle est déjà installée.
2. Installer PHP avec Homebrew.
3. Désactiver la validation.

## Solution 1: utiliser le PHP de Local

Si vous utilisez l'application [Local](https://localwp.com/), un exécutable PHP est déjà installé. Il suffit d'indiquer son chemin.

### Trouver le chemin

Dans le Terminal, coller cette commande:

```
find ~/Library/Application\ Support/Local /Applications/Local.app -path "*/lightning-services/php-*/bin/php" -type f 2>/dev/null
```

Elle affiche un ou plusieurs chemins, qui ressemblent à ceci:

```
/Users/votre-nom/Library/Application Support/Local/lightning-services/php-8.2.0+0/bin/darwin-arm64/bin/php
```

S'il y en a plusieurs, choisir la version la plus récente, ou celle utilisée par votre site. Sur un Mac avec puce Apple, prendre un chemin qui contient `darwin-arm64`, s'il existe.

### Ajouter le chemin dans les réglages

- Dans VS Code, ouvrir la palette de commandes avec **`cmd + shift + P`**.
- Choisir *Préférences : Ouvrir les paramètres utilisateur (JSON)*. En anglais: *Preferences: Open User Settings (JSON)*.
- Ajouter cette ligne entre les accolades, en remplaçant le chemin par le vôtre:

```
"php.validate.executablePath": "/Users/votre-nom/Library/Application Support/Local/lightning-services/php-8.2.0+0/bin/darwin-arm64/bin/php"
```

Quelques points à vérifier:

- Chaque ligne du fichier JSON doit se terminer par une virgule, sauf la dernière.
- Le chemin doit être complet: le raccourci `~` ne fonctionne pas ici.
- Les espaces s'écrivent normalement, sans `\`.

Ce chemin est propre à votre ordinateur. Il vaut donc mieux le mettre dans les réglages *utilisateur* que dans ceux du projet, surtout si le projet est partagé avec Git. Voir [Réglages éditeur](reglages-editeur.html).

**L'inconvénient:** le chemin contient le numéro de version. Si Local supprime un jour cette version, l'avertissement reviendra et il faudra adapter la ligne.

## Solution 2: installer PHP avec Homebrew

Si [Homebrew](https://brew.sh/fr/) est installé, lancer cette commande dans le Terminal:

```
brew install php
```

Quitter VS Code, puis le rouvrir: en général, il trouve PHP tout seul. Si l'avertissement persiste, ajouter cette ligne dans les paramètres utilisateur (JSON):

```
"php.validate.executablePath": "/opt/homebrew/bin/php"
```

Sur un Mac avec processeur Intel, le chemin est `/usr/local/bin/php`.

**L'avantage:** ce chemin ne change pas avec les mises à jour.

## Solution 3: désactiver la validation

Si la vérification ne vous intéresse pas, ajouter cette ligne dans les paramètres utilisateur (JSON):

```
"php.validate.enable": false
```

L'avertissement disparaît, mais VS Code ne signalera plus les erreurs de syntaxe PHP.

## Vérifier que ça marche

Après la solution 1 ou 2, créer un fichier `test.php` avec une erreur volontaire (il manque un point-virgule):

```
<?php
echo "Bonjour"
echo "Au revoir";
```

Enregistrer le fichier: VS Code doit souligner l'erreur en rouge. Elle apparaît aussi dans le panneau *Problèmes* (**`cmd + shift + M`**).

Par défaut, la validation se fait à l'enregistrement. Pour qu'elle se fasse pendant la frappe:

```
"php.validate.run": "onType"
```

## Référence

- [PHP in Visual Studio Code](https://code.visualstudio.com/docs/languages/php) (documentation officielle, en anglais)
