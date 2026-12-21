+++
draft = false
date = '2026-12-20T15:01:00-05:00'
title = 'Mon premier VPS : OVH, sécurité et Docker'
tags = [
    "Hébergement",
    "Docker",
    "PostgreSQL",
    "documentation",
]
summary = "Un VPS chez OVH, sécurisé et prêt avec Docker et PostgreSQL."
thumbnail = "images/hebergement.png"
+++

Au premier jalon, je disais que j'hésitais à partir avec _[Digital Ocean](https://www.digitalocean.com)_ : je trouvais ça cher et j'avais peur pour le ping. Finalement, le ping est excellent si on choisit Toronto. Le prix, par contre, me faisait encore tiquer.

Et j'ai bien fait d'attendre! Pendant le Black Friday, un collègue m'a dit, je ne sais plus trop pourquoi, qu'il venait de s'acheter un VPS chez _[OVH](https://www.ovhcloud.com/fr-ca/)_ à un prix ridicule. Je l'ai remercié et je suis allé m'en acheter un dans la foulée.

---

Aujourd'hui (20 décembre 2026), j'ai sécurisé le serveur et installé _Docker_ et _PostgreSQL_ dessus. Je n'avais jamais touché à une machine Linux, alors j'ai demandé à _Claude_ de m'accompagner. On y est allés étape par étape :

1. **Accès SSH par clé** : je crée une clé SSH dédiée, je l'installe sur le serveur, et je me connecte sans mot de passe.
2. **Mises à jour** : j'installe les dernières mises à jour d'Ubuntu et j'active les mises à jour de sécurité automatiques.
3. **Sécuriser SSH** : connexion par clé seulement. Pas de mot de passe, pas de root en direct.
4. **Pare-feu (ufw)** : je bloque tout le trafic entrant, sauf SSH (22), HTTP (80) et HTTPS (443).
5. **fail2ban** : il bannit automatiquement les IP qui essaient de se connecter en boucle.
6. **Docker** : j'installe _Docker_ et _Docker Compose_ pour faire rouler les services dans des conteneurs.
7. **PostgreSQL dans Docker** : la base de données roule dans un conteneur, avec des données persistantes et un port accessible seulement depuis le serveur.

![Exemple des instructions reçues](images/config-vps.png)

Au départ, je ne comptais même pas utiliser _Docker_. C'est _Claude_ qui me l'a suggéré, et ses arguments tenaient la route :

- **Même environnement partout** : je développe sous Windows, le serveur est sous Ubuntu. Avec _Docker_, c'est la même image `postgres:17` des deux côtés.
- **La config est dans Git** : un `docker-compose.yml` au lieu d'une liste de commandes à retaper à la main.
- **Déploiement plus simple** : l'API, React et _Caddy_ vont s'ajouter au même fichier.

  > Celui-là, je vais devoir l'apprivoiser : _Caddy_, je ne sais pas encore c'est quoi. De ce que je comprends, c'est un serveur web qui reçoit le trafic, l'envoie au bon service et s'occupe tout seul des certificats HTTPS.

- **C'est ce que tout le monde fait pour ce genre de projet.** Celui-là, je le trouve un peu bancal : que tout le monde le fasse, ça ne veut pas dire que c'est nécessaire.

J'ai déjà suivi une formation sur _Docker_ il n'y a pas si longtemps, mais je vais clairement devoir me rafraîchir la mémoire.

---

**fail2ban**, c'est aussi une suggestion de _Claude_, et ça fait vraiment du sens : un serveur ouvert sur Internet reçoit des tentatives de connexion SSH en continu de la part de bots, alors autant bloquer automatiquement ceux qui insistent.
