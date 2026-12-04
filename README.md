# Simulations 3D : carrefour et potager

Deux pages web en Three.js, sans étape de build.

- `carrefour/` : carrefour à feux coordonnés (TP 1 et 2).
- `potager/` : potager connecté avec arrosage (TP 3). La page embarque Three.js en local pour pouvoir
  être servie par l'ESP32 sans internet. Elle passe en mode démo quand l'ESP32 est injoignable.
- `index.html` : page d'accueil qui propose les deux projets.

Pour essayer en local : `python3 -m http.server`, puis ouvrir `http://localhost:8000`.
