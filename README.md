<img width="2846" height="1438" alt="image" src="https://github.com/user-attachments/assets/f78604d5-6c95-4047-b1dd-3c079b4bb748" />


# Simulateur d'Intérêts Composés

Simulateur financier interactif pour visualiser la croissance exponentielle du capital grâce aux intérêts composés, avec module d'indépendance financière (FIRE) basé sur la règle des 4 %.

**[Essayer en ligne →](https://rayannsagnon.github.io/compound-simulator/)**

## Fonctionnalités

- **Simulation d'intérêts composés** : capital initial, taux annuel, versements mensuels ou hebdomadaires, augmentation annuelle des versements
- **Fréquences de capitalisation** : annuelle, trimestrielle, mensuelle ou journalière
- **Visualisation** : graphique comparatif (composés vs simples vs investi) et tableau de progression annuel
- **Indépendance financière** : calcul du numéro FIRE, revenus possibles, jalons 25 % / 50 % / 75 % / 100 %
- **Devises** : CAD et EUR
- **Thème clair / sombre**
- **PWA** : installable sur mobile et utilisable hors ligne
- **Export** : téléchargement de la simulation en fichier HTML autonome

## Utilisation

### En ligne

Ouvrez [rayannsagnon.github.io/compound-simulator](https://rayannsagnon.github.io/compound-simulator/) dans votre navigateur. Aucune installation requise.

### En local

Ce projet est une application statique (HTML, CSS, JavaScript). Aucune dépendance ni build nécessaire.

```bash
git clone https://github.com/RayannSagnon/compound-simulator.git
cd compound-simulator
```

Puis ouvrez `index.html` dans un navigateur, ou servez le dossier avec un serveur local :

```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```

Accédez à `http://localhost:8080`.

> **Note :** le service worker (mode hors ligne) nécessite un contexte sécurisé (`https://` ou `localhost`).

## Structure du projet

```
compound-simulator/
├── index.html          # Application complète (UI + logique)
├── manifest.json       # Manifeste PWA
├── service-worker.js   # Cache hors ligne
├── icon-192.png        # Icône PWA
└── icon-512.png        # Icône PWA
```

## Avertissement

Les résultats affichés sont des **estimations à titre éducatif uniquement**. Consultez un conseiller financier qualifié avant toute décision d'investissement.

## Licence

MIT : voir [LICENSE](LICENSE).
