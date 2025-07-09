# Quiz Docker - QCM Complet

## 🎯 Instructions
Ce quiz contient 30 questions QCM sur Docker, organisées par niveau de difficulté. Choisissez la meilleure réponse pour chaque question.

---

## 🔰 **NIVEAU DÉBUTANT** (Questions 1-10)

### Question 1
**Que signifie Docker ?**

A) Digital Operations Container Kernel Extension Runtime  
B) Distributed Object Container Kernel Extension Runtime  
C) C'est juste un nom de marque, pas un acronyme  
D) Dynamic Object Container Knowledge Engine Runtime

<details>
<summary>Réponse</summary>
**C) C'est juste un nom de marque, pas un acronyme**

Docker tire son nom du terme anglais "dock worker" (docker en français), qui désigne les ouvriers portuaires qui chargent et déchargent les conteneurs de marchandises.
</details>

### Question 2
**Quelle commande permet de télécharger une image Docker ?**

A) `docker download nginx`  
B) `docker get nginx`  
C) `docker pull nginx`  
D) `docker fetch nginx`

<details>
<summary>Réponse</summary>
**C) `docker pull nginx`**

La commande `docker pull` télécharge une image depuis un registry (Docker Hub par défaut).
</details>

### Question 3
**Comment lister toutes les images Docker locales ?**

A) `docker list images`  
B) `docker images`  
C) `docker show images`  
D) `docker ps images`

<details>
<summary>Réponse</summary>
**B) `docker images`**

`docker images` ou `docker image ls` affiche toutes les images stockées localement.
</details>

### Question 4
**Quelle option permet de démarrer un conteneur en arrière-plan ?**

A) `-b` ou `--background`  
B) `-d` ou `--detach`  
C) `-bg` ou `--daemon`  
D) `-r` ou `--run-background`

<details>
<summary>Réponse</summary>
**B) `-d` ou `--detach`**

L'option `-d` ou `--detach` démarre le conteneur en mode détaché (arrière-plan).
</details>

### Question 5
**Comment arrêter un conteneur en cours d'exécution ?**

A) `docker halt <container>`  
B) `docker stop <container>`  
C) `docker kill <container>`  
D) `docker pause <container>`

<details>
<summary>Réponse</summary>
**B) `docker stop <container>`**

`docker stop` envoie un signal SIGTERM puis SIGKILL pour arrêter proprement le conteneur.
</details>

### Question 6
**Quel port est exposé par défaut par l'image nginx ?**

A) 8080  
B) 443  
C) 80  
D) 3000

<details>
<summary>Réponse</summary>
**C) 80**

Nginx expose par défaut le port 80 pour HTTP.
</details>

### Question 7
**Comment supprimer un conteneur ?**

A) `docker delete <container>`  
B) `docker remove <container>`  
C) `docker rm <container>`  
D) `docker del <container>`

<details>
<summary>Réponse</summary>
**C) `docker rm <container>`**

`docker rm` supprime un ou plusieurs conteneurs (ils doivent être arrêtés d'abord).
</details>

### Question 8
**Quelle commande permet de voir les logs d'un conteneur ?**

A) `docker show logs <container>`  
B) `docker logs <container>`  
C) `docker get logs <container>`  
D) `docker tail <container>`

<details>
<summary>Réponse</summary>
**B) `docker logs <container>`**

`docker logs` affiche les logs (stdout/stderr) d'un conteneur.
</details>

### Question 9
**Comment mapper le port 8080 de l'hôte vers le port 80 du conteneur ?**

A) `-p 80:8080`  
B) `-p 8080:80`  
C) `--port 8080:80`  
D) `--map 8080:80`

<details>
<summary>Réponse</summary>
**B) `-p 8080:80`**

Le format est `-p <port_hôte>:<port_conteneur>`.
</details>

### Question 10
**Que fait la commande `docker run -it ubuntu bash` ?**

A) Démarre Ubuntu en arrière-plan avec bash  
B) Crée une image Ubuntu avec bash  
C) Démarre Ubuntu en mode interactif avec un terminal bash  
D) Télécharge Ubuntu et installe bash

<details>
<summary>Réponse</summary>
**C) Démarre Ubuntu en mode interactif avec un terminal bash**

`-i` (interactive) + `-t` (tty) permet d'interagir avec le conteneur via un terminal.
</details>

---

## 🔧 **NIVEAU INTERMÉDIAIRE** (Questions 11-20)

### Question 11
**Dans un Dockerfile, quelle instruction permet de changer d'utilisateur ?**

A) `SWITCH_USER`  
B) `USER`  
C) `SET_USER`  
D) `CHANGE_USER`

<details>
<summary>Réponse</summary>
**B) `USER`**

L'instruction `USER` définit l'utilisateur pour les instructions suivantes.
</details>

### Question 12
**Quelle est la différence entre COPY et ADD dans un Dockerfile ?**

A) COPY est plus rapide qu'ADD  
B) ADD peut extraire des archives et télécharger des URLs, COPY ne fait que copier  
C) COPY est dépréciée, il faut utiliser ADD  
D) Il n'y a aucune différence

<details>
<summary>Réponse</summary>
**B) ADD peut extraire des archives et télécharger des URLs, COPY ne fait que copier**

ADD a des fonctionnalités supplémentaires mais COPY est recommandé pour la simplicité.
</details>

### Question 13
**Comment créer un volume Docker nommé ?**

A) `docker volume new myvolume`  
B) `docker create volume myvolume`  
C) `docker volume create myvolume`  
D) `docker make volume myvolume`

<details>
<summary>Réponse</summary>
**C) `docker volume create myvolume`**

`docker volume create` crée un volume nommé géré par Docker.
</details>

### Question 14
**Quelle commande permet d'exécuter une commande dans un conteneur en cours d'exécution ?**

A) `docker run <container> <command>`  
B) `docker exec <container> <command>`  
C) `docker attach <container> <command>`  
D) `docker execute <container> <command>`

<details>
<summary>Réponse</summary>
**B) `docker exec <container> <command>`**

`docker exec` exécute une commande dans un conteneur déjà en cours d'exécution.
</details>

### Question 15
**Comment redémarrer automatiquement un conteneur s'il s'arrête ?**

A) `--auto-restart`  
B) `--restart always`  
C) `--auto-start`  
D) `--keep-running`

<details>
<summary>Réponse</summary>
**B) `--restart always`**

L'option `--restart always` redémarre automatiquement le conteneur en cas d'arrêt.
</details>

### Question 16
**Quel réseau Docker permet la communication entre conteneurs par nom ?**

A) host  
B) none  
C) bridge (défaut)  
D) overlay

<details>
<summary>Réponse</summary>
**C) bridge (défaut)**

Le réseau bridge par défaut permet aux conteneurs de communiquer entre eux par nom.
</details>

### Question 17
**Comment limiter la mémoire utilisée par un conteneur à 512MB ?**

A) `--memory 512MB`  
B) `--mem 512m`  
C) `--memory 512m`  
D) `--max-memory 512m`

<details>
<summary>Réponse</summary>
**C) `--memory 512m`**

L'option `--memory` (ou `-m`) limite l'utilisation mémoire du conteneur.
</details>

### Question 18
**Que fait `docker run --rm` ?**

A) Supprime l'image après utilisation  
B) Supprime le conteneur automatiquement après son arrêt  
C) Démarre en mode read-only  
D) Supprime les volumes associés

<details>
<summary>Réponse</summary>
**B) Supprime le conteneur automatiquement après son arrêt**

`--rm` supprime automatiquement le conteneur quand il s'arrête.
</details>

### Question 19
**Comment voir les processus qui s'exécutent dans un conteneur ?**

A) `docker ps <container>`  
B) `docker top <container>`  
C) `docker processes <container>`  
D) `docker show <container>`

<details>
<summary>Réponse</summary>
**B) `docker top <container>`**

`docker top` affiche les processus en cours dans le conteneur spécifié.
</details>

### Question 20
**Dans docker-compose, comment spécifier qu'un service dépend d'un autre ?**

A) `requires:`  
B) `needs:`  
C) `depends_on:`  
D) `waits_for:`

<details>
<summary>Réponse</summary>
**C) `depends_on:`**

`depends_on` définit les dépendances entre services dans docker-compose.
</details>

---

## 🚀 **NIVEAU AVANCÉ** (Questions 21-30)

### Question 21
**Qu'est-ce qu'un multi-stage build ?**

A) Un build qui utilise plusieurs processeurs  
B) Un build qui crée plusieurs images simultanément  
C) Un build qui utilise plusieurs FROM dans un Dockerfile pour optimiser l'image finale  
D) Un build distribué sur plusieurs machines

<details>
<summary>Réponse</summary>
**C) Un build qui utilise plusieurs FROM dans un Dockerfile pour optimiser l'image finale**

Multi-stage build permet d'optimiser la taille en séparant environnement de build et runtime.
</details>

### Question 22
**Comment copier un fichier d'un stage spécifique dans un multi-stage build ?**

A) `COPY --stage=builder /app/file ./`  
B) `COPY --from=builder /app/file ./`  
C) `COPY --source=builder /app/file ./`  
D) `COPY builder:/app/file ./`

<details>
<summary>Réponse</summary>
**B) `COPY --from=builder /app/file ./`**

`--from=<stage>` permet de copier depuis un stage spécifique dans un multi-stage build.
</details>

### Question 23
**Quel driver de réseau permet la communication entre conteneurs sur différents hôtes ?**

A) bridge  
B) host  
C) overlay  
D) macvlan

<details>
<summary>Réponse</summary>
**C) overlay**

Le driver overlay permet la communication multi-hôtes, notamment dans Docker Swarm.
</details>

### Question 24
**Comment démarrer un conteneur avec des capabilities Linux limitées ?**

A) `--cap-drop ALL --cap-add NET_ADMIN`  
B) `--capabilities drop=ALL add=NET_ADMIN`  
C) `--security drop-all add-net-admin`  
D) `--privileges drop=ALL add=NET_ADMIN`

<details>
<summary>Réponse</summary>
**A) `--cap-drop ALL --cap-add NET_ADMIN`**

`--cap-drop` et `--cap-add` gèrent les capabilities Linux pour la sécurité.
</details>

### Question 25
**Quelle commande permet de voir l'historique des couches d'une image ?**

A) `docker layers <image>`  
B) `docker history <image>`  
C) `docker inspect <image>`  
D) `docker show layers <image>`

<details>
<summary>Réponse</summary>
**B) `docker history <image>`**

`docker history` affiche l'historique des couches et des commandes utilisées.
</details>

### Question 26
**Comment utiliser un registre Docker privé ?**

A) `docker login <registry>` puis `docker pull <registry>/<image>`  
B) `docker connect <registry>` puis `docker get <image>`  
C) `docker auth <registry>` puis `docker download <image>`  
D) `docker register <registry>` puis `docker pull <image>`

<details>
<summary>Réponse</summary>
**A) `docker login <registry>` puis `docker pull <registry>/<image>`**

Il faut s'authentifier avec `docker login` puis utiliser l'URL complète du registre.
</details>

### Question 27
**Qu'est-ce qu'un health check dans Docker ?**

A) Une vérification de l'espace disque  
B) Un test périodique pour vérifier si le conteneur fonctionne correctement  
C) Une analyse de sécurité  
D) Un monitoring des performances

<details>
<summary>Réponse</summary>
**B) Un test périodique pour vérifier si le conteneur fonctionne correctement**

Le health check permet à Docker de vérifier automatiquement l'état de l'application.
</details>

### Question 28
**Comment monter un volume en lecture seule ?**

A) `-v /host/path:/container/path:readonly`  
B) `-v /host/path:/container/path:ro`  
C) `-v /host/path:/container/path:read-only`  
D) `-v /host/path:/container/path:r`

<details>
<summary>Réponse</summary>
**B) `-v /host/path:/container/path:ro`**

L'option `:ro` (read-only) monte le volume en lecture seule.
</details>

### Question 29
**Que fait `docker system prune` ?**

A) Supprime tous les conteneurs  
B) Supprime toutes les images  
C) Supprime les ressources Docker inutilisées (conteneurs arrêtés, réseaux, images, cache)  
D) Remet Docker à zéro

<details>
<summary>Réponse</summary>
**C) Supprime les ressources Docker inutilisées (conteneurs arrêtés, réseaux, images, cache)**

`docker system prune` nettoie les ressources Docker non utilisées pour libérer l'espace.
</details>

### Question 30
**Comment passer des secrets de manière sécurisée à un conteneur ?**

A) Variables d'environnement  
B) Arguments de ligne de commande  
C) Docker secrets ou volumes montés  
D) Dans le Dockerfile avec ENV

<details>
<summary>Réponse</summary>
**C) Docker secrets ou volumes montés**

Les secrets ne doivent jamais être dans les variables d'environnement ou le Dockerfile. Utiliser Docker secrets ou monter des fichiers de secrets.
</details>

---

## 📊 **Évaluation**

### Barème de notation :
- **26-30 bonnes réponses** : Expert Docker 🏆
- **21-25 bonnes réponses** : Niveau avancé 🥇
- **16-20 bonnes réponses** : Niveau intermédiaire 🥈
- **11-15 bonnes réponses** : Niveau débutant confirmé 🥉
- **6-10 bonnes réponses** : Débutant 📚
- **0-5 bonnes réponses** : À revoir les bases 📖

### Domaines à approfondir selon vos résultats :

**Questions 1-10 manquées** : Revoir les commandes de base Docker  
**Questions 11-20 manquées** : Approfondir Dockerfile et docker-compose  
**Questions 21-30 manquées** : Étudier les concepts avancés et la sécurité

---

## 🔗 **Ressources pour approfondir**

### Documentation officielle :
- [[Docker Documentation](https://docs.docker.com/)](https://docs.docker.com/)
- [[Docker Hub](https://hub.docker.com/)](https://hub.docker.com/)
- [[Dockerfile Best Practices](https://docs.docker.com/develop/dev-best-practices/)](https://docs.docker.com/develop/dev-best-practices/)

### Formations recommandées :
- Docker Certified Associate (DCA)
- Cours pratiques avec des labs
- Projets personnels avec Docker

### Outils utiles :
- **dive** : Analyser les couches d'images
- **hadolint** : Linter pour Dockerfile
- **trivy** : Scanner de sécurité

---

**Bonne chance pour votre apprentissage Docker ! 🐳**