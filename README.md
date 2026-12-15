<p align="center">
  <img src="assets/banniere.svg" alt="Melo Nails — un site vitrine hébergé à la maison" width="100%">
</p>

# 💅 Melo Nails — un site vitrine, hébergé à la maison

Melo Nails, c'est l'activité d'une prothésiste ongulaire indépendante. Il lui fallait un endroit pour montrer son travail : ses créations, ses prestations, et un moyen simple de la contacter.

Ce dépôt, c'est **tout ce qu'il y a derrière** : le serveur, les conteneurs, la base de données, les données à protéger. Le site tourne en production sur un **Raspberry Pi 5**, et il est pensé pour qu'elle gère son contenu elle-même, sans jamais toucher à une ligne de commande.

## 🧩 Comment c'est construit

```
 Internet
    │
 ┌──▼───────────┐
 │    Nginx     │  la porte d'entrée (reverse proxy, ports 80/443)
 └──┬───────────┘
 ┌──▼───────────┐
 │  WordPress   │  le site, administré par la cliente
 └──┬───────────┘
 ┌──▼───────────┐
 │   MariaDB    │  la base de données
 └──────────────┘
   3 conteneurs Docker, un réseau privé entre eux
```

| Choix | Pourquoi |
|---|---|
| **WordPress** plutôt qu'un site codé sur mesure | Elle doit pouvoir changer ses photos et ses tarifs seule. J'ai d'abord prototypé une version Next.js, puis j'ai tranché pour ce qui servait le mieux l'utilisatrice ([la décision, écrite](docs/DECISION_ARCHITECTURE.md)) |
| **Docker Compose** | Toute l'installation tient dans un fichier : on peut la reconstruire à l'identique sur une autre machine |
| **Nginx devant** | Un seul point d'entrée, prêt pour le HTTPS, avec ses propres journaux |
| **Volumes séparés** | Base de données, fichiers du site, photos, certificats et journaux vivent à part : une mise à jour ne casse pas les données |
| **Secrets hors du dépôt** | Les mots de passe sont dans un `.env` qui n'est jamais publié ; le modèle `.env.example` explique comment en générer de solides |
| **Durcissement léger** | Édition de fichiers désactivée dans l'admin, révisions et corbeille limitées, mises à jour de sécurité automatiques |

## 🚀 Le remonter de zéro

```bash
cp .env.example .env          # puis remplacer chaque mot de passe (32 caractères ou plus)
docker compose up -d          # démarre Nginx, WordPress et MariaDB
docker compose ps             # vérifie que les 3 conteneurs sont « running »
```

Puis ouvrir `http://IP_DU_SERVEUR` et suivre l'installation de WordPress.

La procédure complète sur Raspberry Pi (système, Docker, premier démarrage, vérifications) est dans [docs/INSTALLATION_RASPBERRY_PI.md](docs/INSTALLATION_RASPBERRY_PI.md).

## 💾 Ce qu'il ne faut pas perdre

| Volume | Contenu |
|---|---|
| `db_data` | la base de données (pages, réglages, comptes) |
| `wp_core` | les fichiers de WordPress, thèmes et extensions |
| `wp_uploads` | les photos des créations |
| `nginx_certs` | les certificats HTTPS |
| `nginx_logs` | les journaux d'accès et d'erreurs |

## 📝 Ce que ce projet m'a appris

- Qu'un « petit site » en production, c'est surtout de l'**exploitation** : redémarrage automatique, données qui survivent, mots de passe tenus à l'écart.
- Qu'il faut parfois **abandonner une solution qu'on aime** (le code sur mesure) pour celle dont l'utilisateur a vraiment besoin.
- Qu'une décision **écrite** fait gagner du temps à la personne qui reprendra le projet.

Suivi du projet : [feuille de route](docs/ROADMAP.md) · [tâches](docs/SUIVI_TACHES.md)

---

<sub>L'ancienne version Next.js reste disponible en archive : `docker compose --profile next-archive up -d --build`.</sub>
