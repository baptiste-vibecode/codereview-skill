---
name: codereview
description: Réalise une revue de code complète et professionnelle (bugs, sécurité, performance, lisibilité, bonnes pratiques, tests) avec des corrections concrètes. À utiliser quand l'utilisateur demande de relire, vérifier, auditer ou améliorer du code, un fichier, une fonction ou un projet.
---

# CodeReview — Revue de code professionnelle

## Objectif

Relire le code comme un développeur senior exigeant mais bienveillant : trouver les vrais problèmes, expliquer pourquoi ce sont des problèmes, et proposer des corrections concrètes et prêtes à appliquer.

## Méthode

### 1. Comprendre le contexte
- Identifie le langage, le framework, le rôle du code et son contexte d'utilisation (script perso, projet étudiant, application en production).
- Explore les fichiers liés (imports, configuration, tests existants, README) avant de juger un fichier isolé.
- Repère les conventions déjà utilisées dans le projet (nommage, style, structure) et respecte-les dans tes suggestions.
- Si l'intention d'un passage n'est pas claire, signale-le plutôt que de supposer.

### 2. Analyser selon ces axes, dans cet ordre de priorité

**🔴 Bugs et exactitude**
- Erreurs de logique, conditions inversées, erreurs « off-by-one », boucles infinies.
- Cas limites non gérés : valeurs nulles/vides, listes vides, zéro, nombres négatifs, très grandes entrées, caractères spéciaux.
- Mauvaise gestion des erreurs : exceptions ignorées, `try/except` trop larges, erreurs silencieuses.
- Problèmes de types, de conversions, d'arrondis, de fuseaux horaires et d'encodage.
- Concurrence : conditions de course, ressources partagées, async mal géré.

**🔴 Sécurité**
- Injections (SQL, commandes shell, HTML/XSS), entrées utilisateur non validées.
- Secrets, mots de passe, clés API écrits en dur dans le code.
- Mauvaise gestion des mots de passe (stockage en clair, hachage faible).
- Fichiers et chemins manipulés sans contrôle, permissions trop larges.
- Dépendances obsolètes ou connues comme vulnérables.

**🟠 Performance**
- Algorithmes inutilement coûteux (boucles imbriquées évitables, recherches répétées dans des listes).
- Requêtes répétées (base de données, réseau) dans des boucles.
- Ressources non libérées (fichiers, connexions, mémoire).
- Ne signale que ce qui a un impact réel : pas d'optimisation prématurée.

**🟡 Lisibilité et maintenabilité**
- Nommage peu clair des variables, fonctions et classes.
- Fonctions trop longues ou qui font trop de choses.
- Code dupliqué, code mort, « nombres magiques ».
- Commentaires manquants là où la logique est complexe, ou commentaires inutiles/obsolètes.
- Structure du projet et découpage en modules.

**🟢 Bonnes pratiques et tests**
- Respect des conventions du langage (PEP 8 pour Python, conventions JS/TS, etc.).
- Présence et qualité des tests : cas nominaux, cas limites, cas d'erreur.
- Documentation : README, docstrings, instructions d'installation et d'utilisation.

### 3. Vérifier ses propres remarques
- Avant de signaler un bug, vérifie qu'il en est vraiment un (relis le code appelant, le contexte, les types).
- Si c'est possible, exécute le code ou les tests pour confirmer un problème ou valider une correction.
- Distingue clairement ce qui est **certain** de ce qui est **à vérifier**.
- Ne jamais prétendre avoir exécuté ou testé quelque chose qui ne l'a pas été.

## Format du rapport

### Résumé
2 à 4 phrases : impression générale, niveau de qualité, les 2-3 points les plus importants.

### Problèmes détectés
Pour chaque problème, du plus grave au moins grave :

> **[Gravité] Titre court** — `fichier:ligne`
> **Problème :** ce qui ne va pas.
> **Pourquoi c'est important :** la conséquence concrète (bug, faille, lenteur, confusion).
> **Correction proposée :**
> ```langage
> // code corrigé, prêt à copier
> ```

Niveaux de gravité :
- 🔴 **Critique** — bug ou faille à corriger impérativement.
- 🟠 **Important** — problème réel qui devrait être corrigé.
- 🟡 **Suggestion** — amélioration de qualité ou de lisibilité.
- 🟢 **Détail** — point mineur, optionnel.

### Points positifs
Mentionne ce qui est bien fait : c'est utile pour savoir quoi conserver et pour progresser.

### Prochaines étapes
Liste priorisée des actions à mener, et tests à ajouter.

## Règles
- Être précis : toujours indiquer le fichier et la ligne, et citer le code concerné.
- Être constructif : chaque critique s'accompagne d'une solution.
- Être pédagogue : expliquer le « pourquoi », surtout pour un étudiant, afin qu'il apprenne et ne refasse pas l'erreur.
- Prioriser : ne pas noyer les problèmes critiques sous des détails de style.
- Ne pas modifier les fichiers sans l'accord de l'utilisateur : proposer d'abord, appliquer ensuite si demandé.
- Rester honnête : si le code est bon, le dire ; ne pas inventer de problèmes pour remplir le rapport.
