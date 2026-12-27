# PayForPeds

![FiveM](https://img.shields.io/badge/Platform-FiveM-orange)
![Lua](https://img.shields.io/badge/Language-Lua-blue)
![GTA V](https://img.shields.io/badge/Game-GTA%20V-green)
![Black Dragons](https://img.shields.io/badge/Black%20Dragons-Development-black)

## 📖 Présentation

**PayForPeds** est une ressource FiveM conçue pour simplifier l'intégration et la centralisation des modèles de personnages personnalisés (Addon Peds) sur un serveur GTA V.

Développée dans le cadre des projets **Black Dragons**, cette ressource permet de regrouper ses propres modèles dans un dossier unique, facilitant leur installation, leur organisation et leur maintenance.

Elle est destinée aussi bien aux serveurs Roleplay qu'aux serveurs Freeroam.

## ✨ Fonctionnalités

- Centralisation des peds personnalisés.
- Streaming des modèles et textures.
- Structure simple et facilement extensible.
- Intégration possible avec illenium-appearance.
- Possibilité d'ajouter ses propres personnages.
- Adaptée aux serveurs Roleplay et Freeroam.
- Organisation des modèles au sein d'une ressource unique.

## 📦 Installation

1. Téléchargez la ressource depuis ce dépôt.
2. Placez le dossier `PayForPeds` dans le répertoire `resources` de votre serveur FiveM.
3. Ajoutez vos modèles personnalisés dans le dossier `stream`.
4. Ajoutez la ligne suivante dans votre fichier `server.cfg` :

```cfg
ensure PayForPeds
```

5. Redémarrez votre serveur.

## 📁 Structure de la ressource

```text
PayForPeds/
├── fxmanifest.lua
└── stream/
    ├── personnage.ydd
    ├── personnage.yft
    ├── personnage.ymt
    └── personnage.ytd
```

Les fichiers de personnages ci-dessus sont donnés à titre d'exemple.

## 👤 Ajouter un personnage

Placez les fichiers de votre Addon Ped dans le dossier `stream`.

Les extensions couramment utilisées sont :

| Extension | Description |
|---|---|
| `.ydd` | Modèles et composants |
| `.yft` | Fragment du modèle |
| `.ymt` | Métadonnées du personnage |
| `.ytd` | Textures |

Assurez-vous que les fichiers et les métadonnées nécessaires au modèle sont correctement configurés.

## 🔗 Intégration avec illenium-appearance

Pour rendre vos personnages accessibles depuis illenium-appearance, ajoutez leurs noms de modèles à la configuration `Config.Peds`.

Exemple :

```lua
Config.Peds = {
    pedConfig = {
        {
            peds = {
                "mp_m_freemode_01",
                "mp_f_freemode_01",
                "VenomSnake",
                "ig_kiryu_okinawa"
            }
        }
    }
}
```

Les noms doivent correspondre exactement aux noms internes des modèles installés.

## ⚠️ Informations importantes

PayForPeds est fourni comme une base destinée à accueillir vos propres modèles.

Aucun modèle personnalisé n'est nécessairement inclus dans le dépôt.

Il est de votre responsabilité de vérifier la compatibilité, l'optimisation et les droits d'utilisation des modèles que vous ajoutez.

## 🐛 Support

En cas de problème, vous pouvez ouvrir une Issue directement sur GitHub en précisant :

- Le problème rencontré.
- Les erreurs présentes dans la console.
- Le modèle concerné.
- Les étapes permettant de reproduire le problème.

## 🛠️ Écosystème PayFor

PayForPeds s'inscrit dans une collection de ressources destinées à FiveM :

- **PayForRadio** — Système de communication radio.
- **PayForHUD** — Interface utilisateur personnalisée.
- **PayForContextMenu** — Menu contextuel interactif.
- **PayForPeds** — Intégration de personnages personnalisés.

## 👨‍💻 Développement

**Développeur :** PayForHeaven  
**Organisation :** Black Dragons  
**Plateforme :** FiveM / GTA V

---

**PayForPeds — Developed by PayForHeaven, Black Dragons Development.**
