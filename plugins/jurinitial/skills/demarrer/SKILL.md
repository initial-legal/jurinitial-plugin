---
name: demarrer
description: >
  Cette compétence sert quand l’utilisateur demande de « démarrer Jurinitial », « vérifier la connexion », dit que Jurinitial ne répond pas ou n’apparaît pas, ou veut savoir « quelles bases sont disponibles », sur quelle période et avec quels écarts.
metadata:
  version: "0.3.19"
---

Appelle `fonds` du serveur Jurinitial avec `base=""`, une seule fois. Si une entrée porte `etat` sans total, indique son indisponibilité et poursuis avec les autres bases.

Si l'outil est absent ou si l'appel échoue, n'essaie aucun autre connecteur. Dis que Jurinitial n'est pas joignable et rappelle ce qu'il faut contrôler : connecteur « Jurinitial » ajouté dans Claude avec l’adresse https://jurinitial.initial.legal/mcp, compte connecté (sinon, se reconnecter avec l’adresse électronique de son compte), connecteur activé dans cette conversation (bouton « + », puis « Connecteurs »). Si le message parle d'un plafond, ce n'est pas une panne : donne l'heure de reprise annoncée. Arrête-toi là.

Sinon, dis que la connexion fonctionne, ce qui ne garantit ni des bases complètes ni des bases à jour, puis rends un tableau des seules bases listées : ce qu'on y trouve en mots simples, nom, période, dernière mise à jour. Ne cite aucune base que `fonds` ne liste pas.

Ajoute trois rappels, une ligne chacun : ne saisir aucun nom de client ni fait qui permette de reconnaître un dossier ; contrôler chaque citation sur la source officielle ; une recherche vide ne prouve pas une absence.

Termine par deux exemples de demandes adaptées aux bases affichées, et dis qu'on peut demander « comment utiliser Jurinitial ». Ne lance aucune recherche. Reste sous 150 mots hors tableau.

Seulement si l'utilisateur demande les écarts, les changements ou le détail d'une base, appelle `fonds` avec cette base et rapporte les écarts de volume, `changements` (retirée, modifiée, ajoutée) et `changements_recents`. Écris « aucun » quand l'outil ne signale rien, et « non renseigné » quand le champ manque.
