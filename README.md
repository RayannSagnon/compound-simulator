<img alt="Simulateur d'intérêts composés : capital final, graphique et réglages" src="docs/apercu.png" />


# Simulateur d'Intérêts Composés

Simulateur financier interactif pour visualiser la croissance exponentielle du capital grâce aux intérêts composés, avec module d'indépendance financière (FIRE) basé sur la règle des 4 %.

**[Essayer en ligne →](https://rayannsagnon.github.io/compound-simulator/)**

## Fonctionnalités

- **Simulation d'intérêts composés** : capital initial, taux annuel, versements mensuels ou hebdomadaires, augmentation annuelle des versements
- **Fréquences de capitalisation** : annuelle, trimestrielle, mensuelle ou journalière
- **Visualisation** : graphique à explorer au doigt, à la souris ou au clavier, qui sépare l'argent versé, les intérêts et les intérêts sur intérêts
- **Année par année** : tableau complet, avec l'âge où les intérêts dépassent les versements
- **Indépendance financière** : calcul du numéro FIRE, revenus possibles, jalons 25 % / 50 % / 75 % / 100 % et versement nécessaire pour y arriver à temps, inflation comprise
- **Devises** : CAD et EUR
- **Réglages conservés** d'une visite à l'autre, sur votre appareil uniquement
- **Thème clair / sombre**, selon le système par défaut
- **PWA** : installable sur mobile et utilisable hors ligne
- **Export** : téléchargement d'un fichier HTML autonome qui s'ouvre avec vos réglages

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
├── icon-512.png        # Icône PWA
├── fonts/              # Police Figtree (licence OFL)
└── docs/               # Capture d'écran du README
```

## Avertissement

Les résultats affichés sont des **estimations à titre éducatif uniquement**. Consultez un conseiller financier qualifié avant toute décision d'investissement.

## Licence

MIT : voir [LICENSE](LICENSE).
