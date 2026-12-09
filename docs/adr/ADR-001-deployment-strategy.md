# ADR-001 — Stratégie de déploiement de Food Rescue Platform

- Ticket : [SCRUM-34](https://mouradelouatik04.atlassian.net/browse/SCRUM-34)
- Responsable : Hiba Sidinou
- Date : 9 décembre 2026
- Statut : **Accepté par l’équipe — benchmark au repos réalisé, intégration GitHub en cours**. Validation collective confirmée par Hiba le 9 décembre 2026. K3s et exigence WAF validés par le professeur ; les tests d’implémentation et la sélection définitive du WAF restent à réaliser dans les tickets concernés.
- Référence du code : [`d1b5e4c067ab48d6bf37abe7f48cf960dd9e8b33`](https://github.com/hibasidinou/food-rescue-platform/commit/d1b5e4c067ab48d6bf37abe7f48cf960dd9e8b33).

## 1. Contexte et contraintes

Food Rescue Platform est une application distribuée Spring Boot / React, PostgreSQL et RabbitMQ. Le développement local utilise Docker Compose. L'équipe OPS comprend trois membres disposant de machines personnelles, de 15,8 à 32 Gio de RAM selon les caractéristiques communiquées. La solution doit rester auto-hébergée, reproductible, sans dépendance à une offre cloud payante, et démontrer GitOps, isolation réseau, sécurité HTTP, persistance et observabilité. Elle vise un environnement académique de test/démonstration et non une production à SLA garanti.

## 2. Options étudiées

| Option | Coûts / ressources | Exploitation et disponibilité | Décision |
|---|---|---|---|
| Compose sur un PC local | Pas de location ; RAM et CPU d'un seul PC | Très simple ; SPOF ; orchestration et convergence GitOps à ajouter | Conservé pour le développement |
| VPS + Compose | Location récurrente et capacité à dimensionner | Accès distant plus stable ; un VPS reste un SPOF | Non retenu, solution de repli si budget validé |
| Cloud / Kubernetes managé | Facturation calcul, stockage, réseau et éventuellement contrôle | Services managés, complexité IAM et quotas ; HA selon offre | Non retenu (contrainte budgétaire) |
| Kubernetes standard auto-hébergé | Pas de location ; coûts matériels/énergie | Orchestration complète, davantage d'administration | Non retenu pour le périmètre académique |
| K3s single-node | Une VM ; faible complexité | Bon bootstrap, concurrence de tous les workloads sur un seul hôte | Étape de bootstrap uniquement |
| K3s, 1 server + 2 agents sur trois PC | Ressources réparties ; pas de location sous réserve des conditions Tailscale | GitOps, scheduling, isolation ; dépendance au WAN et au server unique | Retenu, sous réserve des tests réseau et ressources |

Les catégories hébergement (local/VPS/cloud) et orchestration (Compose/Kubernetes) sont orthogonales. Aucun tarif fournisseur n'a été chiffré ; le coût d'abonnement à l'infrastructure retenue est visé à zéro, hors matériel, énergie et Internet existants. Vérifier les conditions d'usage Tailscale pour les trois membres.

## 3. Inventaire et dépendances (code réel)

Le Compose actuel contient 14 composants (8 applications Java dont Eureka, 5 instances PostgreSQL, 1 broker). Le frontend React/Vite est hors Compose. Les composants d'exploitation supplémentaires ne sont pas des microservices métier.

| Service Compose | Port interne | Dépendances établies par Compose/configurations/clients |
|---|---:|---|
| eureka-server (module discovery-service) | 8761 | Aucune dépendance métier |
| api-gateway | 8080 | Eureka ; auth, offer, reservation, user, product ; route Partner à vérifier |
| offer-service | 8081 | Eureka ; postgres-offers ; product ; PartnerClient en localhost:8086 à vérifier |
| reservation-service | 8082 | Eureka ; postgres-reservations ; offer, user ; RabbitMQ |
| auth-service | 8083 | Eureka ; postgres-auth ; user (création de profil) |
| user-service | 8084 | Eureka ; postgres-users |
| notification-service | 8085 | Eureka ; RabbitMQ ; SMTP Gmail TCP 587 STARTTLS |
| product-service | 8087 | Eureka ; postgres-products |
| postgres-offers | 5432 | Volume postgres-offers-data |
| postgres-reservations | 5432 | Volume postgres-reservations-data |
| postgres-auth | 5432 | Volume postgres-auth-data |
| postgres-users | 5432 | Volume postgres-users-data |
| postgres-products | 5432 | Volume postgres-products-data |
| rabbitmq | 5672, 15672 (admin) | Volume rabbitmq-data ; notification.exchange / notification.queue durable |
| frontend (hors Compose) | À définir : serveur statique HTTP | API Gateway via entrée HTTPS, cookies withCredentials |

Sources : [Compose](https://github.com/hibasidinou/food-rescue-platform/blob/d1b5e4c067ab48d6bf37abe7f48cf960dd9e8b33/docker-compose.yml), configurations `*/src/main/resources/application.yaml`, clients Feign `*/src/main/java/**/client/`, configurations RabbitMQ, `food-rescue-frontend/src/api/axiosClient.ts` et huit `pom.xml` au commit ci-dessus. Matrice statique, à valider par exécution. Le dépôt ne contient pas de partner-service ; confirmer si le client/route sont utilisés, obsolètes ou si le service manque. Ne pas inventer un quinzième composant Compose.

## 4. Architecture cible

```mermaid
flowchart TD
  U[Utilisateur autorisé] -->|HTTPS| W[WAF ModSecurity + OWASP CRS]
  W --> I[Ingress interne / Traefik ClusterIP]
  I -->|/| F[Frontend React]
  I -->|/api| G[API Gateway]
  subgraph K[Cluster K3s / Cilium]
    subgraph S[k3s-1 — Mounir — Server]
      CP[Control plane + SQLite]
      DB[5 PostgreSQL + PVC locaux]
      MQ[RabbitMQ + PVC local]
    end
    subgraph A[k3s-2 Malak et k3s-3 Hiba — Agents]
      W
      I
      F
      G
      M[Services métier Spring Boot]
      E[Eureka initial]
      AR[Argo CD / observabilité — placement à mesurer]
    end
    G --> M
    G --> E
    M --> E
    M --> DB
    M --> MQ
  end
  Git[GitHub — manifests] --> AR
  Reg[Docker Hub — images immuables] --> K
```

Les nœuds partagent un réseau privé Tailscale (WireGuard, sous réserve de connectivité). Le placement des applications est assuré par le scheduler, non par l'appartenance à un développeur. Malak : k3s-2 ; Hiba : k3s-3 (VM Hiba prévue). PostgreSQL et RabbitMQ seront fixés sur `k3s-1` (label `foodrescue.io/role=infra`), les applications sur les agents (`foodrescue.io/role=app`). Placement WAF proposé sur un agent désigné ; pas de bascule automatique de l'entrée dans la version initiale. Les services d'observabilité et Argo CD sont répartis après mesure, sans placement rigide sauf volumes locaux. Nœud server non tainté globalement si les composants d'infrastructure en ont besoin ; sélecteurs explicites pour les applications.

### Réseau et CNI

- Tailscale installé **dans chaque VM Linux** ; trois identités de nœud distinctes ; IP Tailscale comme adresse de nœud K3s et certificat API compatible (`tls-san`). Pas d'exposition publique de TCP 6443. Accès inter-nœuds et administration limités par ACL et pare-feu.
- K3s démarré sans Flannel, sans contrôleur NetworkPolicy intégré et sans kube-proxy (SCRUM-73) ; Cilium avec remplacement kube-proxy, endpoint API explicite accessible sur le réseau privé. Désactiver Traefik et ServiceLB intégrés si l'on installe les composants ingress dédiés ci-dessous. Bootstrap K3s/Cilium/Argo CD documenté et effectué hors dépendance circulaire ; config Helm versionnée.
- Vérifier compatibilité kernel, versions K3s/Cilium/Helm, CIDR non chevauchants (LAN/VPN/pods/services), interface de tunnel Cilium, mode VXLAN proposé (UDP 8472 entre IP privées uniquement), MTU tenant compte de l'encapsulation Tailscale (MTU 1280 selon documentation) ; les valeurs exactes sont à établir au test. Ne pas supposer que le mode auto-détecté sélectionne la bonne interface.
- Tester `tailscale status`, `tailscale ping`, connexion API TCP 6443, latence, pertes, débit, direct vs DERP, pods inter-nœuds, DNS et transfert de messages/taille de réponse. Prévoir une session prolongée et une coupure/reconnexion contrôlée. Si instable, repli réseau local commun ou host-only (sur machine suffisamment dimensionnée) à valider ; ne pas mélanger les topologies sans revoir l'ADR.
- Cilium + Hubble Relay/UI et métriques Prometheus ; UI réservée à OPS. Policies default-deny ingress/egress dans namespaces applicatifs et infra, DNS et flux métiers explicites. Les règles L7 sur HTTP clair interne complètent, sans remplacer, l'autorisation applicative. Prévoir les flux de monitoring, Git/registry, API, probes et SMTP selon besoins et portée des règles. Déployer progressivement puis tester flux autorisés/interdits.

### Entrée HTTP(S) / WAF (choix proposé)

Comparer ModSecurity + OWASP CRS (images officielles reverse proxy Nginx/Apache, règles éprouvées) et Coraza + CRS (moteur Go, connecteurs Caddy/Envoy, intégration à tester). Retenir pour le prototype **ModSecurity + CRS, variante Nginx** sous réserve du POC Malak. Le WAF reverse proxy transmet à un contrôleur Traefik interne dédié (Service ClusterIP, chart versionné), qui route `/api` vers api-gateway et `/` vers frontend. Le WAF est le seul service d'entrée ; proposition d'exposition via hostPort 443 sur un agent désigné, filtré sur l'interface Tailscale, ou mécanisme équivalent validé. Ne pas exposer directement Traefik, Gateway, frontend ou les autres services. TLS terminé au WAF ; trafic HTTP interne contrôlé par Cilium (TLS interne à envisager). Pour les tests initiaux : domaine privé et certificat approuvé par les postes de test. L'accès Internet public n'est pas acquis : si exigé, valider un domaine et un mécanisme d'entrée public ne contournant jamais le WAF, ainsi que les autorisations. Tailscale ne fournit pas automatiquement une URL publique.

WAF en détection pendant les tests contrôlés, puis blocage avant exposition finale. Tester login/MFA, JSON, requêtes métier normales, refus de requêtes représentatives malveillantes et absence de contournement. Règles CRS, exceptions minimales, journaux sans cookies/tokens et rollback versionnés. WAF ne remplace ni IAM ni CSRF.

### Namespaces et contrats proposés

`foodrescue-app` (applications et Eureka), `foodrescue-data` (PostgreSQL/RabbitMQ), `foodrescue-edge` (WAF et Traefik), `argocd`, `monitoring`, `kube-system` (Cilium, DNS). Services internes ClusterIP ; conserver les noms Compose pour réduire les changements. FQDN inter-namespace : `postgres-auth.foodrescue-data.svc.cluster.local:5432`, `rabbitmq.foodrescue-data.svc.cluster.local:5672`. Dans app, `eureka-server:8761`, `api-gateway:8080`, etc. Exemples, domaine cluster à confirmer. Aucune console interne publique ; accès OPS via kubeconfig RBAC ou port-forward local.

### Découverte : conserver Eureka puis migrer conditionnellement

Phase 1 : conserver Eureka ; configurer `EUREKA_CLIENT_SERVICEURL_DEFAULTZONE` et, si nécessaire, `EUREKA_URL` ; vérifier `prefer-ip-address`/adresses annoncées pour les pods. Phase 2 : dans un environnement de test, remplacer les URI gateway `lb://` par les DNS Services Kubernetes, désactiver le discovery locator, configurer les URLs des clients Feign (propriétés externes, sans `localhost`), vérifier les appels et droits, désactiver les clients Eureka et supprimer le serveur uniquement si tests fonctionnels/charge/rollback validés. Corriger PartnerClient et sa route avec les développeurs. La route de blocage de stock et le locator dynamique doivent faire l'objet de tests de non-contournement. Le DNS seul ne remplace pas automatiquement les mécanismes Spring Cloud.

### Sécurité des configurations

- ConfigMaps : endpoints, ports, profils Spring, origines autorisées, paramètres non sensibles ; Secret par service avec droits minimaux : JWT_SECRET, identifiants DB propres à chaque application, RabbitMQ utilisateur/vhost dédié (pas guest), MAIL_USERNAME (obligatoire pour Reservation et utilisé par Notification), MAIL_PASSWORD pour Notification et certificats si nécessaires. Aucun secret réel dans Git, images ou logs. Pour la démonstration : création hors Git par Malak (procédure et noms documentés), chiffrement des secrets K3s au repos, RBAC et rotation ; une solution GitOps chiffrée type SOPS/Sealed Secrets reste une évolution à décider. Les secrets GitHub Docker Hub restent séparés.
- Vérifier `JWT_SECRET` dans les configs Java et valeurs par défaut ; rotation de toute valeur réelle éventuellement versionnée. `.env.example` au commit audité ne contient que JWT_SECRET ; compléter sans valeurs sensibles. Le benchmark a confirmé que l’absence de MAIL_USERNAME empêche Reservation de démarrer (exit 1, corrigé par une valeur fictive en test). Vérifier `.gitignore` et historique (sans publier de secrets).
- API Gateway actuel autorise toutes les requêtes au niveau gateway et désactive CSRF ; services métier doivent assurer leurs contrôles. AuthController met `secure(false)` sur cookies JWT login et MFA. Prévoir HTTPS, Secure/HttpOnly/SameSite cohérents, protection CSRF adaptée à l'authentification cookie et tests d'autorisation ; CORS du gateway actuellement limité aux origines localhost dans YAML et Java. Ne pas exposer avant SCRUM-63. Frontend `axiosClient.ts` utilise `VITE_API_URL` ou localhost, avecCredentials. Préférer une URL relative de même origine (attention au fallback JavaScript si variable vide) et valider routes API ; Dockerfile frontend, `npm ci` et build/lint à tester (package.json inspecté ne déclare pas toutes les dépendances importées, notamment axios). Aucun secret dans VITE_*.

### Persistance et sauvegardes

Conserver initialement cinq PostgreSQL distincts et RabbitMQ, chacun avec PVC local sur k3s-1 (6 volumes). StatefulSet ou opérateur approprié, service stable, volume binding/affinité vérifiés. Stockage `local-path` ou PV local explicite ; absence de réplication entre PC. Politique Retain ou protection équivalente vérifiée avant opérations destructives (prune GitOps non automatique pour ressources critiques). Backups pg_dump et restauration testée sur bases de test, procédures RabbitMQ adaptées (définitions et données/messages selon besoin, durabilité et récupération testées), backup cohérent du datastore SQLite K3s et de son token hors Git, copie chiffrée hors machine. RPO/RTO à fixer après essais ; pas de promesse SLA. `ddl-auto: update` présent : prévoir migrations contrôlées et compatibilité avant rollback applicatif.

### CI/CD et GitOps

GitHub Actions : tests backend, build et lint frontend, tests d'intégration ; construire puis scanner image (Trivy avec seuil bloquant et exceptions justifiées), publier seulement après succès et depuis événement autorisé (PR sans publication). Images Docker Hub versionnées par SHA/tag immuable ou digest ; pas de latest en cible. PR séparée mettant à jour manifests. Argo CD tire l'état désiré depuis Git, synchronisation d'abord manuelle puis auto-sync/self-heal après validation ; prune sélectif, protection PVC et données. Rollback par revert du commit de release puis synchronisation (rollback Argo direct incompatible avec auto-sync actif) ; tester avec image précédente et DB compatible. Aucun accès cluster nécessaire à la CI de build. Bootstrap versions exactes à figer, sans secret dans Git. SCRUM-60 : configuration Argo CD.

### Observabilité

Prometheus + Grafana (métriques CPU/RAM/pods, erreurs, latence, redémarrages, broker, WAF, Cilium/Hubble) ; Loki single-binary pour le lab et Grafana Alloy pour collecter logs (Promtail EOL en mars 2026). Rétention initiale proposée 3–7 jours, à ajuster sur mesures. Alertes disponibilité, OOM, disque, erreurs et files RabbitMQ. Aucun endpoint d'admin public. Les 8 pom.xml audités ne déclarent pas directement Actuator ; les logs Eureka montrent néanmoins un endpoint sous /actuator. Vérifier les endpoints disponibles par application, puis ajouter Actuator/Micrometer Prometheus si nécessaire, endpoints internes et probes startup/readiness/liveness ; ne pas confondre processus vivant et disponibilité métier. Metrics Server pour `kubectl top` (vérifier installation). SCRUM-38 et SCRUM-75.

## 5. Dimensionnement — inventaire et benchmark

### 5.1 Inventaire matériel communiqué par OPS

| Nœud / membre | Hôte | CPU physique | RAM hôte | Stockage libre hôte | VMware | OS invité |
|---|---|---|---:|---:|---|---|
| k3s-1 / Mounir | Windows 11 Home | i7-13700H (14 cœurs / 20 threads) | 16 Go | 91,31 Go | 26H1u1 | Ubuntu Server 24.04 LTS |
| k3s-2 / Malak | Windows 10 | i7-8650U (4 cœurs / 8 threads) | 32 Go | ~142 Go C+D, 28 Go C | 25H2u1 | Ubuntu Server 24.04 LTS |
| k3s-3 / Hiba | Windows 10 | i7-1165G7 (4 cœurs / 8 threads) | 15,8 Go | 380,39 Go | 25.0.1 build 25219725 | Ubuntu Server 24.04 LTS prévu |

| VM | Rôle | vCPU | RAM | Disque virtuel |
|---|---|---:|---:|---:|
| k3s-1 | Server, données | 4 | 8 Go | 50 Go |
| k3s-2 | Agent, edge/observabilité proposée | 4 | 8 Go | 50 Go |
| k3s-3 | Agent, applications/GitOps proposé | 4 | 8 Go | 60 Go |
| Total brut | 3 VM distinctes | 12 | 24 Go | 160 Go |

Unités Go telles que communiquées ; vérifier capacité réelle en Gio, allocatable Kubernetes et espace libre de chaque VM. NAT VMware + Tailscale dans chaque VM. Malak : placer la VM sur D: si espace suffisant. Hiba : éviter Docker Desktop complet en parallèle avec la VM 8 Go. Windows 10 : vérifier couverture de mises à jour de sécurité. La configuration Hiba reste prévue, pas une VM testée.

### 5.2 Mesures et propositions de ressources

Voir [rapport détaillé et CSV originaux](../benchmarks/benchmark-report.md). Les 14 composants ont démarré, les sept clients Eureka sont UP. Mesures le 9 décembre 2026 (84 relevés, six par composant, environ 65 s). RAM moyenne cumulée 3 194,36 Mio ; maximum simultané 3 201,19 Mio. Les valeurs ci-dessous sont initiales, à ajuster sous charge et sur K3s.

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

Total backend : requests RAM 4,5 Gio, limits RAM 10,5 Gio ; requests CPU 1,55 vCPU, limits CPU 16 vCPU (surallocation, risque de contention). Les limits ne constituent pas un budget garanti. Prévoir JVM heap/hors heap, vérifier GC et throttling ; une seule réplique initiale. PostgreSQL et RabbitMQ : 6 PVC de 2 Gio proposés sur le server, avec croissance surveillée ; les sauvegardes hors VM ne sont pas comprises.

### 5.3 Budget initial par nœud (hypothèse, non mesuré)

Les groupes ci-dessous servent à vérifier un placement possible, pas à imposer tous les microservices à un agent. Les valeurs sont en Gio de budget de planification ; 8 Gio par VM supposés pour cette simulation, à vérifier.

| Nœud | Backend requests | OS/K3s/Cilium | Autres composants estimés | Total planifié | Marge brute |
|---|---:|---:|---|---:|---:|
| k3s-1 | 0,875 (5 PG + RabbitMQ) | 1,5 | — | 2,375 | 5,625 |
| k3s-2 | 0,5 (Auth) | 1,5 | Monitoring 3 + WAF/Ingress/Frontend 1,5 | 6,5 | 1,5 |
| k3s-3 | 3,125 (Eureka, User, Offer, Product, Reservation, Notification, Gateway) | 1,5 | Argo CD 1,5 | 6,125 | 1,875 |
| Total | 4,5 | 4,5 | 6 | 15 | 9 |

La marge brute des agents reste modeste dans ce scénario ; contrôler allocatable avant placement, déplacer des applications ou l'observabilité, ou augmenter sa RAM à 12 Gio si nécessaire (hôte Malak 32 Go), après accord. Les requests et limites des composants OPS ne sont pas encore mesurées. Ne pas promettre que tous les composants peuvent atteindre simultanément leur limit. Les disques locaux ne sont pas mutualisés.

### 5.4 Validation à poursuivre

Le benchmark au repos est suffisant pour proposer un dimensionnement initial, sous réserve d'acceptation par OPS. Mesures sous charge et POC K3s à effectuer dans les tickets d'implémentation : endpoints métier, taux de requêtes, latence, erreurs, ressources par nœud, RabbitMQ (pic isolé à 213,44 %), stockage, pertes réseau et restauration. Frontend, WAF et outils OPS absents du benchmark ; leurs budgets restent estimés. Aucune garantie de performance/HA. Mesurer avant de fixer la configuration finale des workloads.

## 6. Limites et risques

| Risque | Conséquence | Mesure proposée |
|---|---|---|
| Server unique hors ligne | Plus d'API/scheduling/convergence ; BDD et broker indisponibles | Sauvegardes hors machine ; restauration testée ; pas de revendication HA |
| Agent hors ligne | Pods affectés ; réallocation des stateless possible si control plane, capacité et tolérances OK | Répartir replicas compatibles ; tester perte de nœud ; pas de garantie zéro interruption |
| PC en veille, VPN/DERP/WAN instable, MTU | Latence, services injoignables | Tests prolongés, désactiver veille pendant lab, repli réseau local |
| PVC local sur server | Pas de bascule automatique des données | Backups et restauration, évolution vers stockage répliqué si moyens |
| WAF/entrée unique | Service inaccessible si nœud edge perdu | Procédure de redémarrage/réaffectation ; future redondance |
| Partner absent / URL locale | Fonctionnalités potentiellement cassées | Arbitrage avec développeurs et tests |
| Secrets ou contrôle d'accès insuffisants | Fuite ou accès non autorisé | SCRUM-36/63, rotation, tests IAM/CSRF, pas d'exposition prématurée |
| latest / scan non bloquant | Release non reproductible ou vulnérable | CI bloquante, digests, PR GitOps |
| Ressources insuffisantes | OOM, contention, logs saturés | Mesurer, requests/limits, rétention courte, déploiement progressif |

Trois machines ne constituent pas un control plane HA : K3s avec SQLite sur un server reste un SPOF. Une évolution HA requerrait au moins trois servers etcd avec réseau privé fiable et faible latence, point API stable, stockage et entrée redondants. Tailscale sécurise le transport mais ne garantit pas la latence ni la disponibilité. Le self-healing des pods n'est pas la haute disponibilité des données.

## 7. Contrat d'implémentation et validation

Structure documentaire du livrable et structure d’implémentation proposée :

- `docs/adr/ADR-001-deployment-strategy.md` : présent ADR.
- `docs/benchmarks/benchmark-report.md` et quatre CSV : mesures et hypothèses ; résultats sans secrets.
- `docs/architecture/` : trois diagrammes Mermaid de référence.
- `deploy/k8s/bootstrap/` : configuration K3s/Cilium et procédure Argo CD (Mounir/Hiba).
- `deploy/k8s/namespaces/`, `deploy/k8s/data/` : namespaces, PostgreSQL/RabbitMQ, PVC (Mounir).
- `deploy/k8s/apps/`, `deploy/k8s/argocd/` : manifests, applications, images (Hiba).
- `deploy/k8s/security/network-policies/`, `deploy/k8s/edge/` : WAF, ingress, policies (Malak avec Hiba).
- `deploy/k8s/monitoring/` : monitoring (Mounir).
- `.github/workflows/ci.yml`, Dockerfile frontend : coordination développeurs et OPS.

Dépendances Jira : SCRUM-34 bloque 35 (Mounir), 36 (Malak), 37 (Hiba). 72 et 73 (Mounir) couvrent réseau/Cilium ; 58 (Malak) WAF ; 60 (Hiba) Argo CD ; 63 (Malak) IAM ; 38/75 (Mounir) observabilité. Le single-node de SCRUM-35 correspond uniquement au bootstrap. Confirmer cette lecture avec l'équipe, sans modification Jira automatique.

Critères d'acceptation SCRUM-34 :
- [x] Comparaison documentée.
- [x] Architecture proposée et argumentée.
- [x] Prérequis et risques identifiés.
- [x] Inventaire matériel et benchmark au repos annexés ; dimensionnement initial proposé.
- [ ] Valider les choix et critères réseau Cilium/Tailscale, WAF et accès HTTPS privé ; tests de mise en œuvre suivis dans 58/72/73.
- [ ] Valider la conservation initiale d’Eureka et accepter le risque Partner à clarifier avec les développeurs avant validation fonctionnelle.
- [x] Validation collective de l'ADR confirmée par Hiba le 9 décembre 2026 ; intégration GitHub et clôture Jira encore à effectuer. Aucune validation supplémentaire du professeur n'est présumée.

Preuves d'implémentation ultérieures : trois nœuds Ready, tests DNS/pod inter-nœuds et policies/Hubble, PVC et restauration, login/MFA et fonctions métier via WAF, refus et absence de bypass, GitOps sync/revert, monitoring et alertes. Ne pas fermer SCRUM-34 avant validation documentée de la stratégie et revue/merge du livrable selon le workflow de l’équipe. Aucun ticket n’a été modifié.

## 8. Références

- [K3s réseau](https://docs.k3s.io/networking/basic-network-options), [cluster distribué](https://docs.k3s.io/networking/distributed-multicloud), [HA etcd](https://docs.k3s.io/datastore/ha-embedded), [backup](https://docs.k3s.io/datastore/backup-restore)
- [Cilium sur K3s](https://docs.cilium.io/en/stable/installation/requirements-k3s/), [kube-proxy replacement](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/), [Hubble](https://docs.cilium.io/en/stable/gettingstarted/hubble_setup/)
- [Tailscale types de connexion](https://tailscale.com/docs/reference/connection-types), [MTU / diagnostic](https://tailscale.com/docs/reference/troubleshooting/network-configuration/tcp-connection-two-devices)
- [ModSecurity CRS images](https://github.com/coreruleset/modsecurity-crs-docker), [Coraza connecteurs](https://www.coraza.io/connectors/)
- [Argo CD auto-sync](https://argo-cd.readthedocs.io/en/latest/user-guide/auto_sync/), [Grafana Alloy](https://grafana.com/docs/alloy/latest/collect/logs-in-kubernetes/)
