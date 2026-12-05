# 8Bit Planet

![Langage](https://img.shields.io/badge/Langage-JavaScript-1d50de)
![Librairie](https://img.shields.io/badge/Librairie-jQuery-fa8925)
![Taille](https://img.shields.io/badge/Taille-2,6Mo-f12222)
![Open Source](https://badges.frapsoft.com/os/v2/open-source.svg?v=103)

Génère en pixel art une vraie exoplanète tirée au hasard dans un catalogue d'exoplanètes
confirmées, avec le nom de son système, et permet de télécharger l'image.

Le projet est accessible en ligne sur **[planet.mathi3u.com](https://planet.mathi3u.com/)**.

<p align="center">
	<img src="resources/misc/thumbnail.png" width="750">
</p>

## 📋 Sommaire

* **[📋 Sommaire](#-sommaire)**
* **[🛠️ Installation](#%EF%B8%8F-installation)**
	* [📦 Dépendances](#-dépendances)
	* [🚀 Lancement](#-lancement)
* **[🙏 Crédits](#-crédits)**

## 🛠️ Installation

### 📦 Dépendances

Aucune : site statique en HTML, CSS et JavaScript, dont les bibliothèques (jQuery, particles.js,
html2canvas, FileSaver, Font Awesome) sont chargées depuis un CDN. Il suffit de Python 3 ou de Node.

### 🚀 Lancement

Servir le dossier avec un serveur HTTP local

```console
$ python3 -m http.server 8000
```

Le site est alors accessible sur **[http://localhost:8000](http://localhost:8000)**.

Variante avec Node

```console
$ npx serve -l 8000
```

## 🙏 Crédits

* [**Mathieu Marcelino**](https://github.com/mathieumarcelino) — créateur du projet.
