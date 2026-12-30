# Smart City — prototype historique

Ce dépôt est conservé comme trace du premier prototype. La version d'application plus récente est [Smart-City-Application](https://github.com/Sanaenajimi/Smart-City-Application). Ce dépôt historique ne contient pas les sources React nécessaires à la reconstruction de son ancienne interface. Il n'est pas présenté comme une application de production.

## Ce qui fonctionne dans le code

- scripts de collecte AQICN / OpenWeather avec SQLite ;
- capteurs IoT simulés et alertes de démonstration ;
- API Flask pour consultation et rapports ;
- génération de scénarios horaires heuristiques (pas de prédiction ML évaluée).

Le fichier `prediction_model.pkl` conservé ne prouve pas une performance mesurée : aucun pipeline d'entraînement et d'évaluation reproductible n'est raccordé à l'exécution actuelle. Les scénarios ne constituent ni un bulletin de qualité de l'air ni une recommandation de santé. Les valeurs d'API et les capteurs simulés doivent être tenus distincts.

## Exécution locale (backend)

Python 3.11, puis :

```bash
python -m venv .venv
# Activer .venv selon votre système
pip install -r requirements.txt
# Copier .env.example en .env, renseigner des valeurs personnelles et
# un mot de passe de démonstration choisi localement.
python api_backend.py
```

La base SQLite est créée localement. Pour une ancienne base locale contenant des comptes à hachage obsolète, utiliser une nouvelle base de démonstration. Le compte de démo est créé uniquement si SMARTCITY_DEMO_PASSWORD est configuré. Le serveur historique reste local (127.0.0.1).

Dans des terminaux distincts, si vous avez vos propres jetons d'API :

```bash
python Collecte_donnees.py
python ml_predictions.py
```

Le fichier `predictions_24h.json` est un exemple ancien et synthétique, à régénérer; aucun intervalle de confiance calibré n'est disponible.

**Sécurité.** Les secrets et les fichiers de base de données ne doivent jamais être versionnés. Les anciens jetons exposés doivent être révoqués et remplacés. Les anciens commits sont distincts du contenu actuel et peuvent nécessiter un nettoyage de l'historique.
