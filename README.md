<p align="center"><img src="assets/banniere.png" alt="Song Request V4 par Godas" width="900"></p>

<h1 align="center">Song Request V4</h1>

<p align="center">
  Tes viewers choisissent la musique de ton live, directement dans ton YouTube Music.<br>
  <b>Aucune clé Google à créer.</b> Pour Firebot 5, par <a href="https://twitch.tv/je_rush_en_godas">je_rush_en_godas</a>.
</p>

<p align="center"><a href="docs/01-installation.md"><b>Installer en 5 minutes</b></a> · <a href="docs/02-commandes.md">Commandes</a> · <a href="docs/03-problemes.md">Un problème ?</a> · <a href="#english">English</a></p>

## Ce que ça fait

- **`!sr titre artiste`** ou un lien YouTube : la musique s'ajoute juste après celle qui passe, puis ta playlist reprend.
- **Points de chaîne** : demande simple, demande prioritaire, passage immédiat et skip.
- **Points rendus tout seuls** quand la musique est introuvable, refusée, trop longue ou passée avant d'avoir commencé.
- **Règles réglables** : durée max, nombre de demandes par viewer, mots interdits, ouverture et fermeture des demandes.
- **Page de contrôle** : tape `!godasytm`, elle te dit ce qui marche et quoi corriger.
- **Affichage OBS** : titre, demandeur et barre de progression.
- **Ton propre visuel** : le bot écrit la musique en cours dans un fichier `nowplaying.json`, [dans le dossier de ton choix](docs/01-installation.md#5-affichage-obs-facultatif).

<p align="center"><img src="assets/page-controle.png" alt="La page de contrôle quand tout est prêt" width="640"></p>

## Nouveau dans la V4

- **Un seul fichier à installer.** Il crée les commandes, surveille la musique et gère les points de chaîne.
- Plus de clé Google, plus de quota : la recherche passe par ton YouTube Music.
- Une recherche plus juste (titre, artiste, versions officielles).
- La file survit à une coupure de Firebot ou de YouTube Music.
- La page de contrôle.

## Il te faut

- [Firebot](https://firebot.app) 5, connecté à ton compte Twitch
- [YouTube Music (application de bureau)](https://github.com/pear-devs/pear-desktop/releases) avec l'extension « Serveur API »

Les récompenses de points de chaîne demandent une chaîne Twitch Affiliée ou Partenaire. Les commandes marchent pour tout le monde.

## English

Twitch song requests played in your own YouTube Music desktop app, with no Google API key. In Firebot, open Settings > Plugins & Scripts, click Enable, then Install From File and pick `firebot/godas-song-request.js`. Turn on the "API Server" extension in YouTube Music (port 26538), then type `!godasytm` in your chat. Bot messages are in French.

---

Projet indépendant, sans lien avec YouTube, Google, Twitch ou Firebot.
