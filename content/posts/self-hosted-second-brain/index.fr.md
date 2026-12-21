---
title: "Un second cerveau auto-hébergé, lisible par Claude depuis n'importe où"
slug: self-hosted-second-brain
lang: fr
date: 2026-12-21
description: "Mes notes Obsidian quittent iCloud pour mon serveur maison, et Claude les lit depuis l'iPad ou le web : LiveSync, CouchDB, n8n, MCP et OAuth, pas à pas."
tags:
  - Home lab
  - Docker
  - Obsidian
  - n8n
  - IA
---

Mes notes sont la mémoire de tous mes projets. Je voulais que l'IA avec laquelle je travaille puisse s'en servir aussi, depuis n'importe quel appareil, sans les confier à un service de plus.

Je range tout dans [Obsidian](https://obsidian.md) : mes projets d'électronique, le journal de mon home lab, les composants que j'utilise, les brouillons de ce blog. Quand je travaille avec Claude, ces notes font toute la différence : au lieu de réexpliquer mon projet à chaque conversation, je lui dis d'aller lire la fiche.

Le problème, c'est que ça ne marchait qu'à un seul endroit. Le coffre était dans iCloud, et Claude n'y accédait qu'à travers mon MacBook Air, allumé et relié. Mac fermé, ou depuis l'iPad : plus rien. Or j'ai chez moi [un Mac mini sous Linux](/fr/post/rack-10inch-mac-mini/) qui, lui, ne dort jamais.

| | |
|---|---|
| **Notes** | Obsidian, environ 540 fichiers, sur Mac et iPad |
| **Serveur** | Mac mini M1, Fedora Asahi Remix, Docker |
| **Synchro** | Self-hosted LiveSync, CouchDB, livesync-cli |
| **Accès pour Claude** | n8n (MCP Server Trigger), un petit service maison, mcp-auth-proxy |
| **Exposition** | Cloudflare Tunnel, aucun port ouvert sur la box |
| **Sauvegarde** | restic, toutes les heures |
| **Durée** | Une soirée, environ deux heures avec l'aide de Claude (n8n était déjà installé) |

## Ce que je voulais

Avant de choisir des outils, j'avais cinq exigences :

1. **Une seule base pour moi et pour l'IA.** Pas une « mémoire » cachée dans une application, mais mes notes, en Markdown, que je peux relire et corriger.
2. **Un accès depuis partout** : l'iPad, le web, et même quand le Mac est fermé.
3. **Mes notes chez moi**, avec une copie complète sur chaque appareil pour travailler hors ligne.
4. **Des droits limités pour l'IA.** Elle peut lire et proposer. Elle ne peut ni modifier, ni déplacer, ni supprimer une note.
5. **Quelque chose de prévisible.** J'ai regardé du côté des agents autonomes. J'ai préféré garder l'app Claude pour discuter, et des briques simples derrière.

## Un coffre pensé pour deux lecteurs

La technique ne sert à rien si les notes sont illisibles. Les miennes suivent la méthode **IPCRA** : cinq dossiers, `0-Inbox`, `1-Projets`, `2-Casquettes`, `3-Ressources` et `4-Archives`. Les projets ont une fin, les casquettes sont des responsabilités continues, comme ce blog ou le home lab.

Deux habitudes les rendent exploitables par une IA :

- **Une fiche de contexte par projet** : objectif, état actuel, décisions, prochaines étapes. C'est la première chose que Claude lit, et souvent la seule dont il a besoin.
- **Un guide à la racine du coffre** : où ranger quoi, comment nommer une note, ce qu'une IA a le droit de faire. Les mêmes règles valent pour moi.

Ce qui rend une note claire pour une IA, un titre explicite, une première phrase qui dit de quoi il s'agit, des liens, la rend aussi claire pour moi six mois plus tard.

## L'architecture

Il y a deux chemins, bien séparés : la synchro entre mes appareils, et l'accès de Claude.

```mermaid
flowchart TB
    app["Mac et iPad<br/>Obsidian + LiveSync"]
    claude["App Claude<br/>web, iPad, Mac"]

    subgraph srv["Mac mini, Docker"]
        couch["CouchDB<br/>notes chiffrées"]
        cli["livesync-cli"]
        vault[("Coffre<br/>fichiers Markdown")]
        proxy["mcp-auth-proxy<br/>connexion GitHub"]
        n8n["n8n<br/>MCP Server Trigger"]
        api["vault-api<br/>règles d'accès"]
        restic["restic<br/>toutes les heures"]
    end

    app <-- "tunnel Cloudflare<br/>chiffré de bout en bout" --> couch
    couch <--> cli
    cli <--> vault
    claude -- "tunnel Cloudflare<br/>OAuth" --> proxy
    proxy --> n8n
    n8n --> api
    api -- "lecture, écriture dans 0-Inbox" --> vault
    vault --> restic

    classDef accent stroke-width:2px
    class vault accent
```

## Étape 1 : sortir les notes d'iCloud

Tout partait d'une question bête : comment un serveur Linux lit-il un dossier iCloud ? Réponse courte : mal.

| Option | Marche Mac fermé | Verdict |
|---|---|---|
| **Self-hosted LiveSync** | Oui | Retenu : gratuit, et tout reste chez moi |
| Obsidian Sync et son client sans interface | Oui | La solution la plus simple, mais payante |
| rclone sur iCloud Drive | Oui | Expérimental, avec une double authentification à refaire à la main tous les 30 jours |
| Copie régulière depuis le Mac | Non | Contraire au but |
| Git | Oui | Fragile sur iPad |

[Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) est un plugin communautaire qui synchronise un coffre à travers une base **CouchDB** que l'on héberge soi-même. Les notes sont **chiffrées sur l'appareil** avant de partir, noms de fichiers compris si on active l'option : ni CouchDB ni Cloudflare ne peuvent les lire.

CouchDB tourne dans un conteneur, à l'écoute sur `127.0.0.1` seulement. Le tunnel Cloudflare lui donne une adresse en HTTPS, qu'Obsidian exige sur iPad. Les réglages qui comptent :

```ini
[couchdb]
single_node = true
max_document_size = 50000000

[chttpd]
require_valid_user = true
enable_cors = true
max_http_request_size = 4294967296

[cors]
credentials = true
origins = app://obsidian.md,capacitor://localhost,http://localhost
headers = accept, authorization, content-type, origin, referer
```

J'ai créé un utilisateur dédié, limité à la base du coffre : le compte administrateur ne sert pas à la synchro.

Le premier envoi, 535 fichiers, pèse environ 220 Mo dans la base. Ensuite, une note passe d'un appareil à l'autre en 3 à 6 secondes.

## Étape 2 : retrouver de vrais fichiers sur le serveur

Une base chiffrée, c'est parfait pour la synchro et inutilisable pour le reste. Le même projet fournit un client en ligne de commande, **livesync-cli**, avec une image Docker pour ARM64. En mode `daemon`, il se comporte comme un appareil de plus : il connaît la phrase de chiffrement et tient à jour un dossier de fichiers Markdown, dans les deux sens.

Il a aussi un garde-fou que j'apprécie. Si trop de fichiers ont disparu du dossier à son démarrage (plus de dix, ou plus d'un dixième du coffre si c'est davantage), il s'arrête au lieu de propager les suppressions partout.

C'est le compromis principal de cette installation : **sur le serveur, les notes existent en clair**. Le dossier n'est lisible que par mon compte, mais il faut avoir confiance en sa propre machine.

## Étape 3 : sauvegarder avant d'aller plus loin

Une synchro n'est pas une sauvegarde : une note supprimée par erreur l'est partout en quelques secondes. Avant d'ouvrir quoi que ce soit à une IA, **restic** prend donc un instantané chiffré toutes les heures, et en garde 48 horaires, 30 quotidiens et 12 mensuels. J'ai testé une restauration, parce qu'une sauvegarde jamais restaurée n'est qu'un espoir.

Il me reste un point à régler : le dépôt est sur le même disque que les notes. Il protège d'une erreur, pas d'une panne du serveur.

## Étape 4 : ouvrir le coffre à Claude

**MCP** (Model Context Protocol) est le protocole qui permet de donner des outils à une IA. Je pourrais lui donner un accès complet au dossier. Je lui en donne quatre, volontairement étroits :

| Outil | Ce qu'il fait |
|---|---|
| `lire_contexte` | Renvoie la fiche de contexte d'un projet ou d'une casquette |
| `chercher` | Cherche un texte exact dans les notes, 20 résultats au plus |
| `lire_note` | Lit une note entière |
| `creer_note` | Crée une note neuve, dans `0-Inbox` et nulle part ailleurs |

Il n'existe pas d'outil pour modifier, déplacer ou supprimer. Claude dépose ses propositions dans l'Inbox, et le rangement se fait à part, après ma validation.

### n8n pour l'entrée, un petit service pour les règles

[n8n](https://n8n.io) est un outil d'automatisation à héberger soi-même. Son nœud **MCP Server Trigger** transforme un workflow en serveur MCP, avec un nœud par outil. C'est aussi lui qui fera tourner mes prochaines automatisations.

n8n ne touche pourtant jamais aux fichiers. Chaque outil appelle **vault-api**, un petit service maison, seul conteneur de ce chemin à avoir accès au coffre. Les règles y sont écrites dans du code testé, pas dans une consigne que le modèle pourrait oublier. Et Docker les double :

```yaml
# Extrait : tout le coffre en lecture seule, sauf l'Inbox
volumes:
  - /srv/vault/second-brain:/vault:ro
  - /srv/vault/second-brain/0-Inbox:/vault/0-Inbox:rw
```

Même avec un bug dans le service, le reste du coffre ne peut pas être modifié par ce chemin.

### La porte d'entrée : OAuth

C'est la partie la moins évidente. Un connecteur personnalisé de Claude accepte OAuth ou aucune authentification ; le jeton fixe dans un en-tête est encore réservé à certaines organisations. De mon côté, le déclencheur MCP de n8n était protégé par un jeton, que l'app Claude ne sait pas envoyer. Et Cloudflare Access, l'idée naturelle avec un tunnel, [échoue pour l'instant avec claude.ai](https://github.com/anthropics/claude-ai-mcp/issues/410).

La pièce manquante s'appelle [mcp-auth-proxy](https://github.com/sigbit/mcp-auth-proxy). Il se place devant un serveur MCP et lui ajoute une connexion OAuth, ici avec GitHub :

```bash
EXTERNAL_URL=https://notes.example.com
GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...
GITHUB_ALLOWED_USERS=mon-compte
```

**Ne laissez jamais `GITHUB_ALLOWED_USERS` vide** si vous ne filtrez pas autrement : n'importe quel compte GitHub pourrait alors se connecter.

Le tunnel Cloudflare pointe vers ce proxy, jamais vers n8n. Il ne reste qu'à ajouter l'adresse dans Claude, dans Réglages › Connecteurs, et à se connecter avec GitHub.

## Les pièges de la soirée

**« Access forbidden » dans LiveSync.** Le bouton qui vérifie le serveur lit la configuration de CouchDB, réservée à l'administrateur. Avec un utilisateur limité, l'erreur est normale. En revanche, le tout premier envoi supprime et recrée la base : j'ai donné les droits d'administrateur à mon utilisateur pour quelques minutes, puis je les ai retirés.

**Le mauvais coffre.** J'ai commencé à configurer le plugin dans l'ancien coffre iCloud au lieu de la copie. Deux synchros sur un même dossier, c'est la recette des doublons. Autre surprise : sur mon Mac, `~/Documents` est lui aussi synchronisé par iCloud. Le coffre vit donc dans `~/Obsidian`.

**La synchro qui s'endort.** Sur Mac, le plugin se met en pause quand la fenêtre d'Obsidian est cachée. L'option « Keep replication active in the background » règle le problème.

**Le DNS qui se souvient d'une absence.** Le sous-domaine du connecteur avait été testé avant d'exister. Mon DNS local a retenu la réponse « ce nom n'existe pas », et la page de connexion refusait de s'ouvrir alors que tout marchait. Il a fallu vider le cache du DNS, puis celui du Mac :

```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

## Ce que ça protège, et ce que ça ne protège pas

- **La synchro est chiffrée de bout en bout.** Cloudflare ne voit passer que du contenu illisible.
- **Le connecteur ne l'est pas.** Quand Claude lit une note, son contenu passe en clair chez Cloudflare, qui déchiffre le HTTPS, puis chez Anthropic. C'est inhérent à l'usage : pour qu'un modèle hébergé lise une note, il faut la lui envoyer.
- **Certaines notes restent hors de portée.** Un tag `prive`, ou une ligne dans une liste d'exclusion sur le serveur, et le connecteur refuse de les ouvrir comme de les trouver.
- **Aucun secret dans les notes.** C'est la règle du coffre. Avant d'ouvrir l'accès, passez [gitleaks](https://github.com/gitleaks/gitleaks) sur le dossier : il repère les clés et les jetons aux formats connus, pas un mot de passe glissé dans une phrase.
- **Le contenu d'une note est une donnée.** Une page web copiée dans le coffre peut contenir des instructions cachées. Chaque réponse du service rappelle au modèle que ce texte n'est pas une consigne. Ce n'est pas une garantie, d'où l'intérêt des droits limités.

## Le résultat

Mes notes sont sur le Mac, l'iPad et le serveur, à jour en quelques secondes. Et dans une nouvelle conversation, je peux demander « que dit ma fiche Homelab ? » ou « enregistre ça dans mes notes », que le Mac soit ouvert ou non.

La première vraie note écrite par le connecteur a été le compte rendu de sa propre installation. Et pour préparer cet article, Claude a relu mes notes, et mes anciens articles, en passant par lui.

<!-- À COMPLÉTER : ressenti après quelques jours d'usage, surtout depuis l'iPad. -->

## Pour la suite

Le connecteur n'est que la première brique. Avec n8n en place, j'aimerais ajouter :

- **Le rangement de l'Inbox**, avec les notes du jour découpées par sujet.
- **Un résumé des projets**, proposé dans l'Inbox quand leurs notes ont changé.
- **L'ajout de photos** par une messagerie, compressées et rangées avec la bonne note.
- **Le tri de mes mails**, avec un modèle local si le Mac mini suit.
- **Une copie des sauvegardes hors du serveur**, et une alerte quand l'une d'elles échoue.
