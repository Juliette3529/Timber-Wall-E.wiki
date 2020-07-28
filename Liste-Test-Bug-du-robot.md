# ICI notez les bugs
- L'API renvoie "OK" à partir du moment qu'une requête PUT pointe vers le bon ID.
  Si le contenu de la requête est erroné, aucune erreur n'est levée.

# ICI remarques sécurité
- Il n'y a aucun contrôle du contenu d'une requête PUT.
- Tout le monde peut accéder au robot car il n'y a aucun système d'authentification (ni jeton, ni TLS)
