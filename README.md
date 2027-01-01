<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img alt="AirPress" src="assets/logo-light.svg" width="260">
</picture>

<h1>Le CMS à installer chez vous</h1>

<p>Des pages composées par blocs, des thèmes et des plugins sans redémarrage,<br>et votre assistant IA qui fait évoluer le site en conversation.</p>

<p><img alt="version 2.3.4" src="https://img.shields.io/badge/version-2.3.4-4d7c0f?style=flat-square&labelColor=111111"> <img alt="Node.js 22.18+" src="https://img.shields.io/badge/Node.js-22.18%2B-4d7c0f?style=flat-square&labelColor=111111"> <img alt="licence gratuite, propriétaire" src="https://img.shields.io/badge/licence-gratuite%2C%20propri%C3%A9taire-4d7c0f?style=flat-square&labelColor=111111"> <img alt="signature Ed25519" src="https://img.shields.io/badge/signature-Ed25519-4d7c0f?style=flat-square&labelColor=111111"></p>

<p><a href="https://airpress.io/fr/"><b>Site</b></a> &nbsp;·&nbsp; <a href="https://github.com/airpress-io/extensions"><b>Plugins et thèmes</b></a> &nbsp;·&nbsp; <a href="https://www.npmjs.com/package/airpress"><b>npm</b></a> &nbsp;·&nbsp; <a href="https://airpress.io/fr/contact"><b>Contact</b></a></p>

</div>

![L'éditeur visuel d'AirPress et un site en mode sombre](assets/banniere.webp)

## Installation

```bash
npx airpress mon-site
```

Le site est créé, démarré, et un assistant s'ouvre dans le navigateur : base de données (locale, MySQL/MariaDB ou PostgreSQL), nom du site, compte administrateur. Il faut [Node.js](https://nodejs.org) 22.18 ou plus récent, rien d'autre.

## Mise à jour

Depuis le tableau de bord de votre site, ou avec `npm run update`. Il n'y a rien à télécharger ici.

## Aperçu

| Des thèmes à votre image | Des plugins sans redémarrage | Votre assistant IA aux commandes |
|---|---|---|
| ![Le choix d'un thème et ses réglages](assets/themes.webp) | ![La liste des plugins](assets/plugins.webp) | ![La connexion d'un assistant IA](assets/agents.webp) |
| Une couleur suffit pour créer toute la palette, en clair et en sombre. | Newsletter, rendez-vous, redirections… activés en un clic. | Claude, ChatGPT, Gemini, Cursor… avec les droits que vous leur donnez. |

## Versions

**Version actuelle : 2.3.4**, du 1 janvier 2027. [Nouveautés](versions/2.3.4/README.md) · [Télécharger](latest/airpress.tgz) (3,7 Mo)

| Version | Date | Taille | Paquet | Fiche signée |
|---|---|---|---|---|
| [2.3.4](versions/2.3.4/README.md) | 1 janvier 2027 | 3,7 Mo | [airpress-2.3.4.tgz](versions/2.3.4/airpress-2.3.4.tgz) | [json](versions/2.3.4/airpress-2.3.4.json) |

## Ce dépôt

Il distribue les versions construites d'AirPress. Le code source n'y est pas.

```text
latest/               la version actuelle, toujours à la même adresse
versions/<version>/   chaque version : paquet, fiche signée, nouveautés
index.json            la liste des versions, lue par airpress.io
```

Chaque fichier est accompagné d'une fiche `.json` signée (Ed25519) qui contient sa taille et son empreinte SHA-512. Votre site les vérifie avant toute mise à jour : un fichier modifié est refusé.

---

<div align="center">
  <sub>AirPress est édité par D2R Solutions · <a href="https://airpress.io/fr/">airpress.io</a> · <a href="https://airpress.io/fr/contact">Contact</a> · <a href="https://airpress.io/fr/mentions-legales">Mentions légales</a></sub>
</div>
