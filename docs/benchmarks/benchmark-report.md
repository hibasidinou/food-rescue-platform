# SCRUM-34 — Rapport de benchmark backend

Date des relevés : 9 décembre 2026, 01:44:01–01:45:06 UTC. Commit audité : `d1b5e4c067ab48d6bf37abe7f48cf960dd9e8b33`.

## Méthode et environnement

Hôte Hiba : Windows 10, i7-1165G7 (4 cœurs / 8 threads), 15,8 Gio de RAM rapportés ; Docker Desktop WSL2, 8 CPU logiques et 8 220 467 200 octets de mémoire moteur (~7,66 Gio). Docker 29.4.3, Compose v5.1.4. Huit images Java locales `foodrescue/*:benchmark-d1b5e4c`, PostgreSQL 16 et RabbitMQ 3-management. Compose indépendant `foodrescue-benchmark`, six nouveaux volumes et réseau interne dédié, sans port publié. Les anciens conteneurs n'ont pas été supprimés. Pas de charge métier volontaire ; stabilisation de 60 s puis six relevés Docker stats par service espacés d'environ 13 s (10 s de pause plus collecte). Mémoire Docker affichée, non équivalente à la heap JVM. CPU 100 % = environ un CPU logique. Les valeurs CSV utilisent une virgule décimale dans les mesures ; les durées Spring utilisent un point. Les timestamps startup indiquent la lecture des logs, pas nécessairement le démarrage réel ; certains services étaient déjà actifs. Durée Spring différente du temps de disponibilité métier.

## Résultats

14/14 conteneurs actifs, cinq PostgreSQL et RabbitMQ healthy dans la sortie terminal ; sept clients Eureka UP dans le CSV. Ce statut ne prouve pas les parcours métier. 84 relevés, six par composant. RAM moyenne cumulée 3 194,36 Mio (3,12 Gio), minimum 3 191,72 Mio, maximum cumulé simultané 3 201,19 Mio (3,13 Gio). Java : 2 757,90 Mio ; PostgreSQL : 268,41 Mio ; RabbitMQ : 168,05 Mio. La mesure ponctuelle de tous les conteneurs Docker actifs (y compris hors benchmark) de 3 452 Mio est distincte de ces chiffres.

| Service | RAM moyenne (Mio) | RAM max (Mio) | CPU moyen (%) | CPU max (%) | Spring startup (s) | Request RAM | Limit RAM | Request CPU | Limit CPU |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| api-gateway | 242,93 | 243,10 | 0,32 | 0,44 | 4,302 | 384Mi | 768Mi | 100m | 1000m |
| auth-service | 384,65 | 384,90 | 0,28 | 0,39 | 9,334 | 512Mi | 1024Mi | 100m | 1000m |
| eureka-server | 419,55 | 420,40 | 0,25 | 0,34 | 5,212 | 512Mi | 768Mi | 100m | 1000m |
| notification-service | 274,65 | 276,30 | 0,37 | 0,48 | 6,514 | 384Mi | 768Mi | 100m | 1000m |
| offer-service | 373,82 | 378,90 | 0,26 | 0,33 | 9,12 | 512Mi | 1024Mi | 100m | 1000m |
| postgres-auth | 51,37 | 51,82 | 1,09 | 6,06 | — | 128Mi | 512Mi | 100m | 1000m |
| postgres-offers | 54,19 | 54,61 | 0,07 | 0,43 | — | 128Mi | 512Mi | 100m | 1000m |
| postgres-products | 55,23 | 55,60 | 2,26 | 6,86 | — | 128Mi | 512Mi | 100m | 1000m |
| postgres-reservations | 55,30 | 55,74 | 1,20 | 6,82 | — | 128Mi | 512Mi | 100m | 1000m |
| postgres-users | 52,33 | 52,65 | 1,14 | 6,45 | — | 128Mi | 512Mi | 100m | 1000m |
| product-service | 393,43 | 393,90 | 0,24 | 0,31 | 9,386 | 512Mi | 1024Mi | 100m | 1000m |
| rabbitmq | 168,05 | 169,00 | 35,93 | 213,44 | — | 256Mi | 1024Mi | 250m | 3000m |
| reservation-service | 303,32 | 303,50 | 0,33 | 0,40 | 8,167 | 384Mi | 768Mi | 100m | 1000m |
| user-service | 365,55 | 366,10 | 0,34 | 0,40 | 9,269 | 512Mi | 1024Mi | 100m | 1000m |

Les colonnes Request/Limit constituent des propositions et non des mesures. Sommes : 4 608 Mi (4,5 Gio) de requests RAM, 10 752 Mi (10,5 Gio) de limits RAM ; 1 550m de requests CPU, 16 000m de limits CPU (surallocation possible, pas de capacité garantie). Les limites CPU cumulées excèdent 12 vCPU ; contrôler contention et throttling par nœud. Ne pas fixer la heap à la limite mémoire du conteneur ; prévoir hors heap et mesurer OOM/GC.

## Série agrégée et RabbitMQ

| Relevé | RAM cumulée (Mio) | CPU cumulé (%) | CPU RabbitMQ (%) |
|---|---:|---:|---:|
| 1 | 3201,19 | 16,62 | 0,28 |
| 2 | 3191,72 | 2,50 | 0,65 |
| 3 | 3192,27 | 4,22 | 0,43 |
| 4 | 3192,26 | 215,24 | 213,44 |
| 5 | 3194,69 | 3,31 | 0,46 |
| 6 | 3194,03 | 22,58 | 0,34 |

RabbitMQ : cinq relevés entre 0,28 et 0,65 %, un à 213,44 %, moyenne 35,93 %, médiane 0,45 %. Pas de variation visible des compteurs BlockIO/NetIO arrondis au moment du pic ; la cause n'est pas établie. Prévoir un relevé plus long, métriques broker, taux de messages et files, CPU throttling et logs.

## Anomalie et correction

Premier démarrage Reservation : exit 1, OOMKilled false, connexion PostgreSQL et création de table réussies. Le contrôleur exige `MAIL_USERNAME` via `@Value`; variable oubliée dans le Compose de benchmark. Ajout d'une adresse fictive `.invalid`, sans modification du code source, puis démarrage réussi. Cette dépendance doit être documentée pour SCRUM-36 ; ne pas utiliser d'identifiants SMTP réels pour le benchmark. Le résultat ne valide pas la livraison des notifications.

## Stockage (observations antérieures communiquées dans la conversation)

Huit images Java : somme des tailles affichées 4 306 MB (4,306 GB décimaux), somme du contenu 1 300 MB ; couches partagées, donc pas une mesure de l'espace disque unique. PostgreSQL 642 MB et RabbitMQ 392 MB affichés précédemment. Six volumes existants avant benchmark : environ 238,5 MB ; pas une mesure de croissance sous charge. Docker global (autres projets inclus) : images 33,11 GB, cache build 24,17 GB ; ne pas attribuer au projet. PVC initial proposé 2 Gio chacun (12 Gio au total sur server), réviser selon croissance et sauvegardes. Aucun nettoyage global Docker requis.

## Limites et suite

Mesures au repos, sur un seul moteur Docker, sans frontend ni K3s/Cilium/WAF/Argo CD/monitoring. Pas de test métier, débit, latence, pannes ni pic de démarrage mesuré. Ces résultats suffisent comme base de dimensionnement initial proposée ; les tests sous charge, réseau distribué et récupération relèvent de la validation d'implémentation, sous réserve d'accord de l'équipe sur le périmètre SCRUM-34. Conserver les quatre CSV originaux ci-joints sans secrets. Les versions/digests exacts des images d'infrastructure et la configuration de charge devront être consignés lors des tests suivants.
