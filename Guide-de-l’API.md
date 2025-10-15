Utilisation de l’API NKTgLaw

## Endpoint
POST /compute

### Requête

{
  "x": 2.0,
  "v": 3.0,
  "m": 5.0,
  "dm_dt": 0.1
}


Réponse

{
  "p": 15.0,
  "NKTg1": 30.0,
  "NKTg2": 1.5,
  "tendency": "positive"
}


Utilisez Swagger UI à l’adresse http://localhost:8080/
 pour des tests interactifs.

🧪 Tests

Test de NKTgLaw
Tests par langage
Chaque client possède son propre fichier de test sous clients/<lang>/tests/.

Test unifié
Exécutez :

python tests/test_clients.py


pour vérifier que tous les clients produisent des résultats cohérents.

Cas limites
Voir :

tests/test_edge.cpp


pour les scénarios de valeurs nulles, négatives et grandes.

Si tu veux, je peux aussi créer une version Markdown prête à copier-coller avec tous les accents et mise en forme GitHub.