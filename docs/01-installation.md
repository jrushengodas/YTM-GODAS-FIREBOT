# Installation

## 1. YouTube Music

1. Installe l'application depuis sa [page officielle](https://github.com/pear-devs/pear-desktop/releases) et connecte ton compte.
2. Ouvre **Extensions > Serveur API** et active-le. Laisse le port **26538**.
3. Redémarre l'application et lance une musique.

## 2. Firebot

1. Télécharge [`godas-song-request.js`](https://github.com/jrushengodas/YTM-GODAS-FIREBOT/releases/latest/download/godas-song-request.js). Si ton navigateur hésite, choisis **Conserver**.
2. Dans Firebot, ouvre **Settings > Plugins & Scripts** et clique sur **Enable**.
3. Clique sur **Install From File** et choisis le fichier.
4. Les réglages s'affichent. Laisse-les comme ça pour commencer, puis clique sur **Save**.
5. Connecte Firebot à Twitch avec le bouton rouge en bas à gauche.

Les commandes sont créées toutes seules. Tu les retrouves dans **Commands > System Commands**.

**Tu as déjà la V3 ?** Désactive le minuteur « GODAS WATCHER » (menu **Time-Based**) et les anciennes commandes. Tu n'as plus besoin de clé Google.

**Mettre à jour le plugin :** retire l'ancien (menu **⋮** à droite de **Configure**), puis installe le nouveau fichier. Remets ensuite tes réglages si tu les avais changés. Les demandes en attente sont gardées.

## 3. Vérification

Tape `!godasytm` dans ton chat. Si YouTube Music affiche une fenêtre, clique sur **Autoriser**. La page de contrôle s'ouvre : un ♠ veut dire que c'est bon, un ♦ rouge t'explique quoi corriger.

## 4. Points de chaîne (facultatif)

Tape `!godasytm points` avec ton compte de streamer. Le plugin crée les 4 récompenses sur ta chaîne :

| Récompense | Prix de départ |
|---|---|
| 🎵 Demander une musique | 200 |
| ⚡ Musique prioritaire | 500 |
| 🔥 Ma musique tout de suite | 1000 |
| ⏭️ Passer la musique | 300 |

Change les prix et les noms dans Firebot, menu **Power-Ups & Rewards**. Une récompense créée sur le site de Twitch ne peut pas être remboursée par Firebot : laisse le plugin les créer.

### Réglages

**Settings > Plugins & Scripts > Configure** :

| Réglage | Départ |
|---|---|
| Durée max d'une musique (minutes) | 12 |
| Demandes en attente par viewer (0 = sans limite) | 3 |
| Noms des 4 récompenses | ceux du tableau |
| Dossier de ton visuel | vide |
| Port du Serveur API de YouTube Music | 26538 |
| Adresse de YouTube Music | 127.0.0.1 |

Les changements s'appliquent dès que tu cliques sur **Save**.

## 5. Affichage OBS (facultatif)

**Avec le visuel fourni :** ajoute une **source navigateur** dans OBS avec cette adresse, sans cocher « Fichier local » :

```
http://localhost:7472/integrations/godas-sr/overlay
```

**Avec ton propre visuel, deux façons :**

- dans **Dossier de ton visuel**, choisis le dossier de ta page : le plugin y écrit `nowplaying.json` ;
- ou lis directement `http://localhost:7472/integrations/godas-sr/nowplaying.json`.

Le fichier est mis à jour toutes les 5 secondes environ :

| Champ | Contenu |
|---|---|
| `status` | `PLAYING` ou `PAUSED` |
| `title`, `artist`, `fullTitle` | titre, artiste, titre complet |
| `isSongRequest` | `true` si un viewer l'a demandée |
| `requester` | pseudo du viewer, ou « Playlist aléatoire » |
| `thumbnail`, `url`, `videoId` | pochette, lien, identifiant YouTube |
| `elapsed`, `duration` | temps écoulé et durée, en secondes |
| `elapsedText`, `durationText` | les mêmes, au format `1:23` |
| `progress` | avancement, de 0 à 100 |
| `waiting` | nombre de demandes en attente |
| `updated` | heure de la dernière mise à jour |

Exemple à mettre dans ta page HTML, placée dans le même dossier :

```html
<div id="titre"></div>
<script>
async function maj() {
  try {
    const m = await (await fetch("nowplaying.json?t=" + Date.now())).json();
    document.getElementById("titre").textContent = m.artist + " - " + m.title;
  } catch (e) {}
}
maj();
setInterval(maj, 1000);
</script>
```
