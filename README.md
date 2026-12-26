# Les smart belettes

Application de culture générale : un défi de 10 questions par jour et un mode libre où les erreurs reviennent.

- `index.html` : toute l'application.
- `defis.json` : les questions. `defis` contient un défi par jour depuis le 26/12/2026, `libre` les questions du mode libre. Ne jamais changer un `id` ni l'ordre des défis : la progression des joueurs en dépend.
- `config.json` : identifiants publics de la base des scores (ce ne sont pas des secrets).
- `firestore.rules` : copie des règles de sécurité à coller dans la console Firebase.

Le classement s'active avec un lien de groupe qui se termine par `#g-…`. Ce code ne doit jamais être écrit dans ce dépôt.
