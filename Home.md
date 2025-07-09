# Quiz DevOps - Préparation Test Technique

## 🎯 Instructions
Ce quiz couvre tous les domaines essentiels du DevOps avec des niveaux de difficulté progressifs. Répondez à chaque question avant de consulter la réponse détaillée.

---

## 1. CI/CD (Débutant)

### Question 1.1 - QCM
**Que signifie CI/CD ?**

A) Continuous Integration / Continuous Deployment  
B) Code Integration / Code Deployment  
C) Collaborative Integration / Collaborative Development  
D) Container Integration / Container Deployment

<details>
<summary>Réponse</summary>

**Réponse correcte : A) Continuous Integration / Continuous Deployment**

**Explication :** CI/CD est un acronyme fondamental en DevOps :
- **CI (Continuous Integration)** : Pratique qui consiste à intégrer fréquemment les modifications de code dans un référentiel partagé
- **CD (Continuous Deployment/Delivery)** : Processus automatisé de déploiement des applications vers les environnements de production

Cette approche permet de réduire les risques, d'améliorer la qualité du code et d'accélérer les cycles de développement.
</details>

### Question 1.2 - Ouverte
**Expliquez la différence entre Continuous Delivery et Continuous Deployment.**

<details>
<summary>Réponse</summary>

**Réponse :**

**Continuous Delivery :**
- Automatise le processus jusqu'à la mise en production
- Nécessite une validation manuelle finale avant le déploiement
- L'équipe peut décider quand déployer en production
- Garantit que le code est toujours prêt à être déployé

**Continuous Deployment :**
- Automatise complètement le processus, y compris la mise en production
- Aucune intervention manuelle nécessaire
- Chaque modification validée est automatiquement déployée
- Niveau d'automatisation et de confiance plus élevé

**Métaphore :** Continuous Delivery = "prêt à tirer", Continuous Deployment = "tir automatique"
</details>

---

## 2. Docker (Intermédiaire)

### Question 2.1 - QCM
**Quelle est la différence principale entre une image Docker et un conteneur ?**

A) Il n'y a pas de différence, ce sont des synonymes  
B) Une image est un template, un conteneur est une instance en cours d'exécution  
C) Une image est plus grande qu'un conteneur  
D) Un conteneur ne peut pas être créé sans Dockerfile

<details>
<summary>Réponse</summary>

**Réponse correcte : B) Une image est un template, un conteneur est une instance en cours d'exécution**

**Explication :**
- **Image Docker** : Template immutable contenant le code, les dépendances, et la configuration
- **Conteneur Docker** : Instance exécutable d'une image Docker

**Analogie :** Une image est comme un moule à gâteau, un conteneur est le gâteau produit avec ce moule.

**Commandes clés :**
- `docker images` : Liste les images
- `docker ps` : Liste les conteneurs en cours d'exécution
- `docker run image_name` : Crée et démarre un conteneur à partir d'une image
</details>

### Question 2.2 - Ouverte
**Écrivez un Dockerfile pour une application Python Flask simple avec les bonnes pratiques.**

<details>
<summary>Réponse</summary>

**Réponse :**

```dockerfile
# Utiliser une image de base officielle et légère
FROM python:3.11-slim

# Définir le répertoire de travail
WORKDIR /app

# Créer un utilisateur non-root pour la sécurité
RUN groupadd -r appuser && useradd -r -g appuser appuser

# Copier d'abord les fichiers de dépendances pour optimiser le cache
COPY requirements.txt .

# Installer les dépendances
RUN pip install --no-cache-dir -r requirements.txt

# Copier le code de l'application
COPY . .

# Changer le propriétaire des fichiers
RUN chown -R appuser:appuser /app

# Basculer vers l'utilisateur non-root
USER appuser

# Exposer le port
EXPOSE 5000

# Définir les variables d'environnement
ENV FLASK_APP=app.py
ENV FLASK_ENV=production

# Commande de santé
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:5000/health || exit 1

# Commande par défaut
CMD ["python", "app.py"]
```

**Bonnes pratiques appliquées :**
- Image de base légère (slim)
- Utilisateur non-root
- Optimisation du cache Docker
- Variables d'environnement
- Healthcheck
- Port exposé clairement
</details>

---

## 3. Kubernetes (Avancé)

### Question 3.1 - QCM
**Quel est le rôle du kube-scheduler dans Kubernetes ?**

A) Surveiller la santé des pods  
B) Assigner les pods aux nœuds appropriés  
C) Gérer les secrets et ConfigMaps  
D) Maintenir l'état désiré des déploiements

<details>
<summary>Réponse</summary>

**Réponse correcte : B) Assigner les pods aux nœuds appropriés**

**Explication :**
Le **kube-scheduler** est un composant du plan de contrôle Kubernetes qui :
- Surveille les pods nouvellement créés sans nœud assigné
- Sélectionne le nœud optimal pour chaque pod
- Prend en compte les ressources disponibles, les contraintes, les affinités
- Utilise des algorithmes de scoring pour la sélection

**Autres composants :**
- **kubelet** : Surveille la santé des pods
- **kube-controller-manager** : Maintient l'état désiré
- **etcd** : Stockage des configurations et secrets
</details>

### Question 3.2 - Ouverte
**Expliquez la différence entre un Deployment et un StatefulSet. Quand utiliser chacun ?**

<details>
<summary>Réponse</summary>

**Réponse :**

**Deployment :**
- **Usage** : Applications sans état (stateless)
- **Caractéristiques** :
  - Pods interchangeables
  - Pas de persistance de données
  - Scaling horizontal facile
  - Noms de pods générés aléatoirement
- **Exemples** : API REST, services web, microservices

**StatefulSet :**
- **Usage** : Applications avec état (stateful)
- **Caractéristiques** :
  - Pods avec identité stable
  - Ordre de démarrage/arrêt respecté
  - Stockage persistant
  - Noms de pods prédictibles (pod-0, pod-1, etc.)
- **Exemples** : Bases de données, clusters distribués, applications nécessitant un ordre

**Tableau comparatif :**
```
| Aspect          | Deployment | StatefulSet |
|----------------|------------|-------------|
| Identité       | Temporaire | Stable      |
| Ordre          | Parallèle  | Séquentiel  |
| Stockage       | Éphémère   | Persistant  |
| Réseau         | Service    | Headless    |
```

**Exemple StatefulSet :**
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongodb
spec:
  serviceName: mongodb
  replicas: 3
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
      - name: mongodb
        image: mongo:4.4
        volumeMounts:
        - name: data
          mountPath: /data/db
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```
</details>

---

## 4. Git (Intermédiaire)

### Question 4.1 - QCM
**Quelle commande Git permet de fusionner des commits en un seul avant de les pousser ?**

A) `git merge --squash`  
B) `git rebase -i`  
C) `git commit --amend`  
D) `git cherry-pick`

<details>
<summary>Réponse</summary>

**Réponse correcte : B) `git rebase -i`**

**Explication :**
`git rebase -i` (interactive rebase) permet de :
- Combiner plusieurs commits en un seul (squash)
- Réorganiser l'ordre des commits
- Modifier les messages de commit
- Supprimer des commits

**Exemple d'utilisation :**
```bash
# Rebase interactif des 3 derniers commits
git rebase -i HEAD~3

# Dans l'éditeur, remplacer "pick" par "squash" pour les commits à fusionner
pick abc1234 Premier commit
squash def5678 Deuxième commit
squash ghi9012 Troisième commit
```

**Autres options :**
- `git merge --squash` : Fusionne une branche en un seul commit
- `git commit --amend` : Modifie le dernier commit
- `git cherry-pick` : Applique un commit spécifique
</details>

### Question 4.2 - Ouverte
**Décrivez le workflow Git Flow et ses avantages/inconvénients.**

<details>
<summary>Réponse</summary>

**Réponse :**

**Git Flow - Description :**
Workflow de branches structuré avec des rôles spécifiques :

**Branches principales :**
- **master/main** : Code de production stable
- **develop** : Branche d'intégration pour les nouvelles fonctionnalités

**Branches de support :**
- **feature/** : Développement de nouvelles fonctionnalités
- **release/** : Préparation des versions
- **hotfix/** : Corrections urgentes en production

**Workflow typique :**
```bash
# Créer une feature
git checkout -b feature/nouvelle-fonctionnalite develop

# Développer et commiter
git commit -m "Ajout nouvelle fonctionnalité"

# Fusionner dans develop
git checkout develop
git merge --no-ff feature/nouvelle-fonctionnalite

# Créer une release
git checkout -b release/1.2.0 develop

# Fusionner en master et develop
git checkout master
git merge --no-ff release/1.2.0
git tag -a v1.2.0
```

**Avantages :**
- Structure claire et prévisible
- Séparation des environnements
- Historique lisible
- Adapté aux équipes importantes
- Support des releases planifiées

**Inconvénients :**
- Complexité pour petites équipes
- Branches longues (risque de conflits)
- Overhead administratif
- Moins adapté au déploiement continu
- Courbe d'apprentissage

**Alternatives modernes :**
- **GitHub Flow** : Plus simple, une seule branche principale
- **GitLab Flow** : Compromis entre simplicité et structure
</details>

---

## 5. Terraform (Avancé)

### Question 5.1 - QCM
**Quelle est la différence entre `terraform plan` et `terraform apply` ?**

A) `plan` crée les ressources, `apply` les détruit  
B) `plan` montre les changements prévus, `apply` les applique  
C) `plan` valide la syntaxe, `apply` formate le code  
D) Il n'y a pas de différence

<details>
<summary>Réponse</summary>

**Réponse correcte : B) `plan` montre les changements prévus, `apply` les applique**

**Explication :**

**`terraform plan` :**
- Analyse la configuration et l'état actuel
- Affiche les changements prévus (création, modification, destruction)
- N'applique aucune modification
- Permet de valider avant l'exécution
- Génère un plan d'exécution

**`terraform apply` :**
- Applique les changements définis dans la configuration
- Peut être précédé automatiquement d'un `plan`
- Modifie l'infrastructure réelle
- Met à jour le fichier d'état (terraform.tfstate)

**Workflow recommandé :**
```bash
# 1. Initialiser
terraform init

# 2. Planifier et examiner
terraform plan -out=plan.out

# 3. Appliquer le plan
terraform apply plan.out

# 4. Vérifier l'état
terraform show
```

**Bonnes pratiques :**
- Toujours exécuter `plan` avant `apply`
- Sauvegarder les plans pour reproductibilité
- Utiliser `-out` pour éviter les changements entre plan et apply
</details>

### Question 5.2 - Ouverte
**Expliquez le concept de state lock en Terraform et pourquoi c'est important.**

<details>
<summary>Réponse</summary>

**Réponse :**

**State Lock - Définition :**
Mécanisme qui empêche l'exécution simultanée d'opérations Terraform sur le même état.

**Pourquoi c'est crucial :**
1. **Prévention des conflits** : Évite les modifications simultanées
2. **Intégrité des données** : Protège contre la corruption de l'état
3. **Cohérence** : Garantit une vue cohérente de l'infrastructure
4. **Sécurité** : Évite les conditions de course

**Fonctionnement :**
```bash
# Terraform acquiert automatiquement un lock
terraform plan   # Lock acquis
terraform apply  # Lock maintenu
# Lock libéré automatiquement à la fin
```

**Backends supportant le lock :**
- **S3 + DynamoDB** (AWS)
- **Azure Blob Storage**
- **Google Cloud Storage**
- **Terraform Cloud**

**Configuration exemple (AWS) :**
```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-lock"
  }
}
```

**Table DynamoDB pour le lock :**
```hcl
resource "aws_dynamodb_table" "terraform_lock" {
  name           = "terraform-lock"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

**Gestion manuelle du lock :**
```bash
# Forcer le déverrouillage (utiliser avec précaution)
terraform force-unlock <lock-id>

# Vérifier l'état du lock
terraform show
```

**Cas d'usage critique :**
- Équipes multiples
- Pipelines CI/CD
- Environnements partagés
- Déploiements automatisés
</details>

---

## 6. AWS (Intermédiaire)

### Question 6.1 - QCM
**Quel service AWS est le plus approprié pour une application web avec trafic variable ?**

A) EC2 avec instances fixes  
B) Lambda avec API Gateway  
C) ECS avec Auto Scaling  
D) Lightsail

<details>
<summary>Réponse</summary>

**Réponse correcte : B) Lambda avec API Gateway**

**Explication :**
Pour un trafic variable, **Lambda + API Gateway** offre :

**Avantages :**
- **Scaling automatique** : De 0 à des milliers de requêtes
- **Coût optimisé** : Paiement à l'usage uniquement
- **Pas de gestion serveur** : Serverless
- **Haute disponibilité** : Multi-AZ par défaut

**Comparaison :**
```
| Service     | Scaling | Coût     | Complexité |
|------------|---------|----------|------------|
| Lambda     | Auto    | Variable | Faible     |
| ECS        | Manuel  | Fixe+    | Moyenne    |
| EC2        | Manuel  | Fixe     | Élevée     |
| Lightsail  | Fixe    | Fixe     | Faible     |
```

**Architecture recommandée :**
```
Internet → CloudFront → API Gateway → Lambda → RDS/DynamoDB
```

**Cas d'usage idéaux :**
- APIs REST/GraphQL
- Microservices
- Traitement d'événements
- Applications avec pics de trafic
</details>

### Question 6.2 - Ouverte
**Expliquez la différence entre les types d'instances EC2 et donnez des exemples d'usage.**

<details>
<summary>Réponse</summary>

**Réponse :**

**Types d'instances EC2 :**

**1. General Purpose (T, M, A)**
- **T4g/T3** : Burstable performance
  - Usage : Applications web, microservices
  - Caractéristique : CPU credits système
- **M6i/M5** : Équilibrées
  - Usage : Applications d'entreprise, backends
  - Caractéristique : Ratio CPU/mémoire équilibré

**2. Compute Optimized (C)**
- **C6i/C5** : Haute performance CPU
  - Usage : Calcul scientifique, gaming, HPC
  - Caractéristique : Processeurs haute fréquence

**3. Memory Optimized (R, X, z1d)**
- **R6i/R5** : Mémoire élevée
  - Usage : Bases de données, cache distribué
  - Caractéristique : Ratio mémoire/CPU élevé
- **X1e** : Mémoire très élevée
  - Usage : In-memory databases (SAP HANA)

**4. Storage Optimized (I, D, H)**
- **I4i/I3** : Stockage NVMe haute performance
  - Usage : Bases de données NoSQL, data warehousing
  - Caractéristique : IOPS très élevées

**5. Accelerated Computing (P, G, F)**
- **P4/P3** : GPU pour ML/AI
  - Usage : Machine Learning, HPC
  - Caractéristique : GPU NVIDIA Tesla
- **G4** : GPU pour workstation
  - Usage : Streaming, visualisation

**Tableau de sélection :**
```
| Workload              | Type recommandé | Exemple      |
|----------------------|-----------------|--------------|
| Site web léger       | T3.micro        | Blog         |
| Application web      | M5.large        | E-commerce   |
| Base de données      | R5.xlarge       | MySQL        |
| Calcul intensif      | C5.xlarge       | Simulation   |
| Machine Learning     | P3.2xlarge      | Training     |
| Data Analytics       | I3.large        | Elasticsearch|
```

**Exemples de sizing :**
```bash
# Petite application web
aws ec2 run-instances \
  --image-id ami-12345678 \
  --instance-type t3.micro \
  --key-name mykey

# Base de données production
aws ec2 run-instances \
  --image-id ami-12345678 \
  --instance-type r5.2xlarge \
  --key-name mykey \
  --ebs-optimized
```
</details>

---

## 7. Linux (Débutant)

### Question 7.1 - QCM
**Quelle commande permet de voir les processus en cours d'exécution ?**

A) `ls -la`  
B) `ps aux`  
C) `df -h`  
D) `netstat -an`

<details>
<summary>Réponse</summary>

**Réponse correcte : B) `ps aux`**

**Explication :**
`ps aux` affiche tous les processus avec des informations détaillées :
- **a** : Tous les processus
- **u** : Format orienté utilisateur
- **x** : Processus sans terminal

**Sortie typique :**
```
USER   PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root     1  0.0  0.1  19696  1516 ?        Ss   10:00   0:01 /sbin/init
www     123  2.5  5.2  98765 12345 ?        S    10:05   0:30 nginx: worker
```

**Alternatives utiles :**
- `htop` : Version interactive et colorée
- `top` : Vue en temps réel
- `pgrep nginx` : Recherche par nom
- `ps -ef` : Format différent

**Autres commandes mentionnées :**
- `ls -la` : Liste les fichiers
- `df -h` : Espace disque
- `netstat -an` : Connexions réseau
</details>

### Question 7.2 - Ouverte
**Expliquez les permissions Linux et donnez un exemple avec chmod.**

<details>
<summary>Réponse</summary>

**Réponse :**

**Système de permissions Linux :**

**Types de permissions :**
- **r (read)** : Lecture (4)
- **w (write)** : Écriture (2)
- **x (execute)** : Exécution (1)

**Cibles des permissions :**
- **u (user)** : Propriétaire
- **g (group)** : Groupe
- **o (others)** : Autres utilisateurs

**Notation octale :**
```
rwx = 4+2+1 = 7
rw- = 4+2+0 = 6
r-x = 4+0+1 = 5
r-- = 4+0+0 = 4
```

**Exemples pratiques :**
```bash
# Voir les permissions
ls -la file.txt
-rw-r--r-- 1 user group 1234 Jan 1 10:00 file.txt

# Donner toutes les permissions au propriétaire
chmod 755 script.sh    # rwxr-xr-x
chmod u+x script.sh    # Alternative symbolique

# Permissions courantes
chmod 644 file.txt     # rw-r--r-- (fichier normal)
chmod 755 script.sh    # rwxr-xr-x (script exécutable)
chmod 600 secret.key   # rw------- (fichier privé)
chmod 777 shared/      # rwxrwxrwx (dossier partagé)

# Modification récursive
chmod -R 755 /var/www/html/
```

**Cas d'usage typiques :**
- **644** : Fichiers de configuration
- **755** : Scripts et exécutables
- **600** : Clés privées, mots de passe
- **777** : Dossiers temporaires (attention sécurité)

**Permissions spéciales :**
- **Sticky bit** : `chmod +t /tmp`
- **SUID** : `chmod u+s /usr/bin/sudo`
- **SGID** : `chmod g+s /shared/folder`
</details>

---

## 8. Réseaux (Intermédiaire)

### Question 8.1 - QCM
**Quel est le port par défaut pour HTTPS ?**

A) 80  
B) 443  
C) 8080  
D) 22

<details>
<summary>Réponse</summary>

**Réponse correcte : B) 443**

**Explication :**
**Port 443** est le port standard pour HTTPS (HTTP Secure) :
- Protocole HTTP chiffré avec TLS/SSL
- Communication sécurisée entre client et serveur
- Certificats SSL/TLS requis

**Ports importants à retenir :**
```
| Service    | Port | Protocole |
|-----------|------|-----------|
| HTTP      | 80   | TCP       |
| HTTPS     | 443  | TCP       |
| SSH       | 22   | TCP       |
| FTP       | 21   | TCP       |
| SMTP      | 25   | TCP       |
| DNS       | 53   | UDP/TCP   |
| MySQL     | 3306 | TCP       |
| PostgreSQL| 5432 | TCP       |
| Redis     | 6379 | TCP       |
| MongoDB   | 27017| TCP       |
```

**Test de connectivité :**
```bash
# Tester HTTPS
curl -I https://example.com
telnet example.com 443

# Vérifier les ports ouverts
nmap -p 443 example.com
netstat -tlnp | grep :443
```
</details>

### Question 8.2 - Ouverte
**Expliquez le concept de Load Balancer et les différents types.**

<details>
<summary>Réponse</summary>

**Réponse :**

**Load Balancer - Définition :**
Dispositif qui distribue le trafic réseau entre plusieurs serveurs pour améliorer les performances et la disponibilité.

**Types de Load Balancers :**

**1. Par couche OSI :**
- **Layer 4 (Transport)** : Répartition basée sur IP/Port
  - Plus rapide, moins de latence
  - Pas d'inspection du contenu
  - Exemple : AWS Network Load Balancer
- **Layer 7 (Application)** : Répartition basée sur le contenu
  - Routage intelligent (URL, headers)
  - Terminaison SSL
  - Exemple : AWS Application Load Balancer

**2. Par algorithme :**
- **Round Robin** : Distribution séquentielle
- **Least Connections** : Serveur avec moins de connexions
- **Weighted Round Robin** : Poids différents par serveur
- **IP Hash** : Basé sur l'IP client (session affinity)

**3. Par déploiement :**
- **Hardware** : Appliances dédiées (F5, Citrix)
- **Software** : Solutions logicielles (HAProxy, Nginx)
- **Cloud** : Services managés (AWS ELB, GCP LB)

**Configuration exemple (HAProxy) :**
```
global
    daemon
    maxconn 2048

defaults
    mode http
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms

frontend web_frontend
    bind *:80
    default_backend web_servers

backend web_servers
    balance roundrobin
    server web1 192.168.1.10:80 check
    server web2 192.168.1.11:80 check
    server web3 192.168.1.12:80 check
```

**Avantages :**
- **Haute disponibilité** : Failover automatique
- **Scalabilité** : Répartition de charge
- **Performance** : Optimisation des connexions
- **Flexibilité** : Routage intelligent

**Cas d'usage :**
- Applications web haute charge
- Microservices
- APIs RESTful
- Bases de données (lecture)
</details>

---

## 9. Sécurité DevOps (Avancé)

### Question 9.1 - QCM
**Qu'est-ce que le principe de "Zero Trust" en sécurité ?**

A) Ne faire confiance à aucun utilisateur  
B) Vérifier chaque accès, même interne  
C) Utiliser uniquement des mots de passe forts  
D) Bloquer tout le trafic externe

<details>
<summary>Réponse</summary>

**Réponse correcte : B) Vérifier chaque accès, même interne**

**Explication :**
**Zero Trust** est un modèle de sécurité basé sur le principe "Never trust, always verify" :

**Principes fondamentaux :**
1. **Vérification continue** : Chaque requête est authentifiée
2. **Principe du moindre privilège** : Accès minimal nécessaire
3. **Micro-segmentation** : Isolation des ressources
4. **Chiffrement bout en bout** : Données toujours chiffrées

**Différence avec le modèle traditionnel :**
```
Traditionnel : Périmètre défensif (château fort)
Zero Trust : Vérification continue (contrôles multiples)
```

**Implémentation DevOps :**
- **Authentification** : Multi-facteurs (MFA)
- **Autorisation** : RBAC/ABAC granulaire
- **Monitoring** : Logs et audit continus
- **Réseau** : Micro-segmentation, VPN

**Exemple d'architecture :**
```
User → MFA → Identity Provider → Policy Engine → Resource
     ↓
  Continuous Monitoring & Verification
```

**Outils Zero Trust :**
- **Okta, Azure AD** : Identity & Access Management
- **Istio, Linkerd** : Service mesh avec mTLS
- **Vault** : Gestion des secrets
- **Falco** : Détection d'anomalies
</details>

### Question 9.2 - Ouverte
**Décrivez les pratiques de sécurité à intégrer dans un pipeline CI/CD.**

<details>
<summary>Réponse</summary>

**Réponse :**

**Sécurité dans le pipeline CI/CD (DevSecOps) :**

**1. Sécurité du Code Source :**
```yaml
# .github/workflows/security.yml
- name: SAST (Static Analysis)
  uses: github/super-linter@v4
  
- name: Secret Scanning
  uses: trufflesecurity/trufflehog@main
  
- name: Dependency Check
  uses: dependency-check/Dependency-Check_Action@main
```

**2. Sécurité des Conteneurs :**
```yaml
- name: Container Scanning
  uses: anchore/scan-action@v3
  with:
    image: "myapp:latest"
    
- name: Trivy Scanner
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: 'myapp:latest'
    format: 'sarif'
```

**3. Sécurité Infrastructure (IaC) :**
```yaml
- name: Terraform Security
  uses: aquasecurity/tfsec-action@v1.0.0
  
- name: CloudFormation Linting
  uses: stelligent/cfn_nag@master
```

**4. Gestion des Secrets :**
```yaml
# Utilisation de secrets sécurisés
- name: Deploy
  env:
    API_KEY: ${{ secrets.API_KEY }}
    DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
  run: |
    # Jamais de secrets en dur dans le code
    helm upgrade app ./chart \
      --set apiKey=$API_KEY \
      --set database.password=$DB_PASSWORD
```

**5. Tests de Sécurité Dynamiques (DAST) :**
```yaml
- name: OWASP ZAP Scan
  uses: zaproxy/action-full-scan@v0.4.0
  with:
    target: 'https://staging.myapp.com'
    
- name: Nuclei Scanner
  uses: projectdiscovery/nuclei-action@main
  with:
    target: 'https://staging.myapp.com'
```

**6. Compliance et Audit :**
```yaml
- name: CIS Kubernetes Benchmark
  uses: aquasecurity/kube-bench-action@v0.1.2
  
- name: Generate SBOM
  uses: anchore/sbom-action@v0
  with:
    image: myapp:latest
```

**Pratiques recommandées :**

**Pipeline Security Gates :**
```mermaid
graph LR
    A[Code] --> B[SAST]
    B --> C[Secret Scan]
    C --> D[Build]
    D --> E[Container Scan]
    E --> F[Deploy Staging]
    F --> G[DAST]
    G --> H[Deploy Prod]
```

**Configuration sécurisée :**
```yaml
# Dockerfile sécurisé
FROM node:16-alpine
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001
USER nextjs
COPY --chown=nextjs:nodejs . .
RUN npm ci --only=production
```

**Monitoring de sécurité :**
```yaml
# Falco rules pour Kubernetes
- rule: Sensitive file opened for reading
  desc: Detect sensitive files being opened
  condition: >
    open_read and
    (fd.name startswith /etc/shadow or
     fd.name startswith /etc/passwd)
  output: >
    Sensitive file opened for reading
    (user=%user.name command=%proc.cmdline file=%fd.name)
```

**Checklist DevSecOps :**
- ✅ Analyse statique du code (SAST)
- ✅ Scan des dépendances (SCA)
- ✅ Détection de secrets
- ✅ Scan des images conteneurs
- ✅ Tests de sécurité dynamiques (DAST)
- ✅ Audit d'infrastructure (IaC)
- ✅ Gestion centralisée des secrets
- ✅ Monitoring et alertes
- ✅ Politique de non-régression
- ✅ Formation équipes
</details>

---

## 10. Supervision - Prometheus/Grafana (Avancé)

### Question 10.1 - QCM
**Quel est le format de données utilisé par Prometheus ?**

A) JSON  
B) XML  
C) Métriques au format texte avec timestamps  
D) Base64

<details>
<summary>Réponse</summary>

**Réponse correcte : C) Métriques au format texte avec timestamps**

**Explication :**
Prometheus utilise un **format de métriques simple** :
```
# FORMAT: metric_name{label="value"} value timestamp
http_requests_total{method="GET",status="200"} 1234 1609459200000
cpu_usage_percent{instance="server1",cpu="0"} 45.2 1609459200000
```

**Types de métriques Prometheus :**
1. **Counter** : Valeur qui ne fait qu'augmenter
   ```
   http_requests_total
   errors_total
   ```

2. **Gauge** : Valeur qui peut monter/descendre
   ```
   cpu_usage_percent
   memory_free_bytes
   ```

3. **Histogram** : Distribution de valeurs
   ```
   http_request_duration_seconds_bucket{le="0.1"}
   ```

4. **Summary** : Quantiles calculés côté client
   ```
   http_request_duration_seconds{quantile="0.95"}
   ```

**Endpoint de métriques exemple :**
```
GET /metrics HTTP/1.1
Host: myapp:8080

# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",status="200"} 1234
http_requests_total{method="POST",status="201"} 567
```
</details>

### Question 10.2 - Ouverte
**Créez une configuration Prometheus pour monitorer une application web et expliquez les requêtes PromQL importantes.**

<details>
<summary>Réponse</summary>

**Réponse :**

**Configuration Prometheus (prometheus.yml) :**
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

scrape_configs:
  # Prometheus lui-même
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Application web
  - job_name: 'webapp'
    scrape_interval: 5s
    static_configs:
      - targets: ['webapp:8080']
    metrics_path: /metrics
    
  # Node Exporter (métriques système)
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']
      
  # Service Discovery Kubernetes
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
```

**Requêtes PromQL importantes :**

**1. Métriques de base :**
```promql
# Taux de requêtes par seconde
rate(http_requests_total[5m])

# Taux d'erreurs
rate(http_requests_total{status=~"5.."}[5m]) / 
rate(http_requests_total[5m]) * 100

# Latence P95
histogram_quantile(0.95, 
  rate(http_request_duration_seconds_bucket[5m]))
```

**2. Métriques système :**
```promql
# Utilisation CPU
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Utilisation mémoire
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Espace disque
(1 - (node_filesystem_avail_bytes{mountpoint="/"} / 
node_filesystem_size_bytes{mountpoint="/"})) * 100
```

**3. Alertes :**
```promql
# Service down
up{job="webapp"} == 0

# Taux d'erreur élevé
rate(http_requests_total{status=~"5.."}[5m]) / 
rate(http_requests_total[5m]) > 0.05

# Latence élevée
histogram_quantile(0.95, 
  rate(http_request_duration_seconds_bucket[5m])) > 0.5
```

**Configuration d'alertes (alert_rules.yml) :**
```yaml
groups:
- name: webapp_alerts
  rules:
  - alert: WebAppDown
    expr: up{job="webapp"} == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "WebApp instance is down"
      description: "WebApp {{ $labels.instance }} has been down for more than 1 minute"

  - alert: HighErrorRate
    expr: |
      (
        rate(http_requests_total{status=~"5.."}[5m]) / 
        rate(http_requests_total[5m])
      ) * 100 > 5
    for: 2m
    labels:
      severity: warning
    annotations:
      summary: "High error rate detected"
      description: "Error rate is {{ $value }}% for {{ $labels.instance }}"

  - alert: HighLatency
    expr: |
      histogram_quantile(0.95, 
        rate(http_request_duration_seconds_bucket[5m])) > 0.5
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High latency detected"
      description: "95th percentile latency is {{ $value }}s"
```

**Dashboard Grafana JSON (extrait) :**
```json
{
  "dashboard": {
    "title": "WebApp Monitoring",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_requests_total[5m])",
            "legendFormat": "{{instance}} - {{method}}"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "stat",
        "targets": [
          {
            "expr": "rate(http_requests_total{status=~\"5..\"}[5m]) / rate(http_requests_total[5m]) * 100"
          }
        ],
        "thresholds": [
          {"color": "green", "value": 0},
          {"color": "yellow", "value": 1},
          {"color": "red", "value": 5}
        ]
      }
    ]
  }
}
```

**Métriques custom dans l'application :**
```python
# Python avec prometheus_client
from prometheus_client import Counter, Histogram, Gauge

REQUEST_COUNT = Counter('http_requests_total', 
                       'Total HTTP requests', 
                       ['method', 'status'])
REQUEST_LATENCY = Histogram('http_request_duration_seconds',
                           'HTTP request latency')
ACTIVE_USERS = Gauge('active_users_total', 'Active users')

# Dans votre application
@REQUEST_LATENCY.time()
def handle_request():
    REQUEST_COUNT.labels(method='GET', status='200').inc()
    ACTIVE_USERS.set(get_active_user_count())
```

**Golden Signals (SRE) :**
- **Latency** : Temps de réponse des requêtes
- **Traffic** : Nombre de requêtes par seconde
- **Errors** : Taux de requêtes échouées
- **Saturation** : Utilisation des ressources
</details>

---

## 11. Scripting Bash/Python (Intermédiaire)

### Question 11.1 - QCM
**En Bash, que fait la commande `set -e` ?**

A) Active le mode debug  
B) Arrête le script à la première erreur  
C) Affiche toutes les variables  
D) Active le mode interactif

<details>
<summary>Réponse</summary>

**Réponse correcte : B) Arrête le script à la première erreur**

**Explication :**
`set -e` active le mode "exit on error" :
- Le script s'arrête immédiatement si une commande retourne un code d'erreur non-zéro
- Améliore la robustesse des scripts
- Évite l'exécution continue après une erreur

**Options Bash importantes :**
```bash
#!/bin/bash
set -euo pipefail
# -e : exit on error
# -u : exit on undefined variable
# -o pipefail : exit on pipe failure

# Exemple sans set -e
command_that_fails
echo "Cette ligne s'exécute même si la commande précédente échoue"

# Exemple avec set -e
set -e
command_that_fails
echo "Cette ligne ne s'exécutera jamais si la commande précédente échoue"
```

**Gestion d'erreurs avancée :**
```bash
#!/bin/bash
set -euo pipefail

# Fonction de nettoyage
cleanup() {
    echo "Nettoyage en cours..."
    rm -f /tmp/tempfile
}

# Exécuter cleanup en cas d'erreur
trap cleanup EXIT ERR

# Script principal
echo "Début du script"
some_command || { echo "Erreur dans some_command"; exit 1; }
```

**Alternatives :**
- `set +e` : Désactive exit on error
- `command || true` : Ignore l'erreur pour une commande
- `if ! command; then ... fi` : Gestion conditionnelle
</details>

### Question 11.2 - Ouverte
**Écrivez un script Python qui surveille l'utilisation CPU et envoie une alerte si elle dépasse 80%.**

<details>
<summary>Réponse</summary>

**Réponse :**

**Script Python complet :**
```python
#!/usr/bin/env python3
"""
Script de surveillance CPU avec alertes
Surveille l'utilisation CPU et envoie des alertes si elle dépasse le seuil
"""

import psutil
import smtplib
import logging
import time
import json
import argparse
from email.mime.text import MimeText
from email.mime.multipart import MimeMultipart
from datetime import datetime
from typing import Dict, List

# Configuration du logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('/var/log/cpu_monitor.log'),
        logging.StreamHandler()
    ]
)

class CPUMonitor:
    def __init__(self, config_file: str = 'cpu_monitor.json'):
        """Initialise le moniteur CPU avec la configuration"""
        self.config = self.load_config(config_file)
        self.alert_sent = False
        self.last_alert_time = None
        
    def load_config(self, config_file: str) -> Dict:
        """Charge la configuration depuis un fichier JSON"""
        try:
            with open(config_file, 'r') as f:
                config = json.load(f)
            return config
        except FileNotFoundError:
            # Configuration par défaut
            default_config = {
                "cpu_threshold": 80.0,
                "check_interval": 60,
                "alert_cooldown": 300,
                "email": {
                    "smtp_server": "smtp.gmail.com",
                    "smtp_port": 587,
                    "from_email": "monitor@company.com",
                    "to_email": ["admin@company.com"],
                    "password": "your_password"
                },
                "slack": {
                    "webhook_url": "https://hooks.slack.com/...",
                    "channel": "#alerts"
                }
            }
            with open(config_file, 'w') as f:
                json.dump(default_config, f, indent=2)
            logging.info(f"Configuration par défaut créée: {config_file}")
            return default_config
    
    def get_cpu_usage(self) -> Dict:
        """Récupère les métriques CPU détaillées"""
        # CPU global
        cpu_percent = psutil.cpu_percent(interval=1)
        
        # CPU par core
        cpu_per_core = psutil.cpu_percent(interval=1, percpu=True)
        
        # Informations système
        cpu_count = psutil.cpu_count()
        load_avg = psutil.getloadavg() if hasattr(psutil, 'getloadavg') else (0, 0, 0)
        
        # Processus les plus consommateurs
        top_processes = []
        for proc in psutil.process_iter(['pid', 'name', 'cpu_percent']):
            try:
                proc_info = proc.info
                if proc_info['cpu_percent'] > 0:
                    top_processes.append(proc_info)
            except (psutil.NoSuchProcess, psutil.AccessDenied):
                pass
        
        # Trier par utilisation CPU décroissante
        top_processes.sort(key=lambda x: x['cpu_percent'], reverse=True)
        
        return {
            'timestamp': datetime.now().isoformat(),
            'cpu_percent': cpu_percent,
            'cpu_per_core': cpu_per_core,
            'cpu_count': cpu_count,
            'load_avg': load_avg,
            'top_processes': top_processes[:5]  # Top 5
        }
    
    def should_send_alert(self, cpu_usage: float) -> bool:
        """Détermine s'il faut envoyer une alerte"""
        threshold = self.config['cpu_threshold']
        cooldown = self.config['alert_cooldown']
        
        # Vérifier le seuil
        if cpu_usage < threshold:
            if self.alert_sent:
                logging.info(f"CPU revenu à la normale: {cpu_usage:.1f}%")
                self.alert_sent = False
            return False
        
        # Vérifier le cooldown
        if self.alert_sent and self.last_alert_time:
            time_since_last = time.time() - self.last_alert_time
            if time_since_last < cooldown:
                return False
        
        return True
    
    def send_email_alert(self, cpu_data: Dict):
        """Envoie une alerte par email"""
        try:
            email_config = self.config['email']
            
            # Créer le message
            msg = MimeMultipart()
            msg['From'] = email_config['from_email']
            msg['To'] = ', '.join(email_config['to_email'])
            msg['Subject'] = f"🚨 ALERTE CPU - Utilisation élevée: {cpu_data['cpu_percent']:.1f}%"
            
            # Corps du message
            body = f"""
            ALERTE CPU CRITIQUE
            
            Serveur: {psutil.cpu_count()} cores
            Utilisation CPU: {cpu_data['cpu_percent']:.1f}%
            Seuil configuré: {self.config['cpu_threshold']}%
            Timestamp: {cpu_data['timestamp']}
            
            Load Average: {cpu_data['load_avg']}
            
            Top 5 processus:
            """
            
            for proc in cpu_data['top_processes']:
                body += f"  - PID {proc['pid']}: {proc['name']} ({proc['cpu_percent']:.1f}%)\n"
            
            body += f"""
            
            CPU par core:
            {', '.join([f'Core {i}: {usage:.1f}%' for i, usage in enumerate(cpu_data['cpu_per_core'])])}
            
            Veuillez vérifier le serveur immédiatement.
            """
            
            msg.attach(MimeText(body, 'plain'))
            
            # Envoyer l'email
            server = smtplib.SMTP(email_config['smtp_server'], email_config['smtp_port'])
            server.starttls()
            server.login(email_config['from_email'], email_config['password'])
            server.send_message(msg)
            server.quit()
            
            logging.info("Alerte email envoyée avec succès")
            
        except Exception as e:
            logging.error(f"Erreur envoi email: {e}")
    
    def send_slack_alert(self, cpu_data: Dict):
        """Envoie une alerte sur Slack"""
        try:
            import requests
            
            slack_config = self.config['slack']
            webhook_url = slack_config['webhook_url']
            
            # Message Slack
            message = {
                "channel": slack_config['channel'],
                "username": "CPU Monitor",
                "icon_emoji": ":warning:",
                "attachments": [
                    {
                        "color": "danger",
                        "title": f"🚨 CPU Alert - {cpu_data['cpu_percent']:.1f}%",
                        "fields": [
                            {"title": "CPU Usage", "value": f"{cpu_data['cpu_percent']:.1f}%", "short": True},
                            {"title": "Threshold", "value": f"{self.config['cpu_threshold']}%", "short": True},
                            {"title": "Load Average", "value": f"{cpu_data['load_avg'][0]:.2f}", "short": True},
                            {"title": "Cores", "value": str(cpu_data['cpu_count']), "short": True}
                        ],
                        "footer": "CPU Monitor",
                        "ts": int(time.time())
                    }
                ]
            }
            
            response = requests.post(webhook_url, json=message)
            response.raise_for_status()
            
            logging.info("Alerte Slack envoyée avec succès")
            
        except Exception as e:
            logging.error(f"Erreur envoi Slack: {e}")
    
    def monitor(self):
        """Fonction principale de surveillance"""
        logging.info("Démarrage du moniteur CPU")
        
        while True:
            try:
                # Récupérer les métriques CPU
                cpu_data = self.get_cpu_usage()
                cpu_usage = cpu_data['cpu_percent']
                
                logging.info(f"CPU: {cpu_usage:.1f}% - Load: {cpu_data['load_avg'][0]:.2f}")
                
                # Vérifier s'il faut envoyer une alerte
                if self.should_send_alert(cpu_usage):
                    logging.warning(f"Seuil CPU dépassé: {cpu_usage:.1f}%")
                    
                    # Envoyer les alertes
                    self.send_email_alert(cpu_data)
                    self.send_slack_alert(cpu_data)
                    
                    # Marquer l'alerte comme envoyée
                    self.alert_sent = True
                    self.last_alert_time = time.time()
                
                # Attendre avant la prochaine vérification
                time.sleep(self.config['check_interval'])
                
            except KeyboardInterrupt:
                logging.info("Arrêt du moniteur CPU")
                break
            except Exception as e:
                logging.error(f"Erreur dans la surveillance: {e}")
                time.sleep(30)  # Attendre 30s en cas d'erreur

def main():
    """Fonction principale"""
    parser = argparse.ArgumentParser(description='Moniteur CPU avec alertes')
    parser.add_argument('--config', default='cpu_monitor.json', 
                       help='Fichier de configuration JSON')
    parser.add_argument('--test', action='store_true', 
                       help='Mode test - affiche les métriques sans surveiller')
    parser.add_argument('--threshold', type=float, 
                       help='Seuil CPU pour override (ex: 90.0)')
    
    args = parser.parse_args()
    
    # Créer le moniteur
    monitor = CPUMonitor(args.config)
    
    # Override du seuil si spécifié
    if args.threshold:
        monitor.config['cpu_threshold'] = args.threshold
        logging.info(f"Seuil CPU modifié: {args.threshold}%")
    
    if args.test:
        # Mode test - afficher les métriques une fois
        cpu_data = monitor.get_cpu_usage()
        print(json.dumps(cpu_data, indent=2))
    else:
        # Mode surveillance continue
        monitor.monitor()

if __name__ == "__main__":
    main()
```

**Fichier de configuration (cpu_monitor.json) :**
```json
{
  "cpu_threshold": 80.0,
  "check_interval": 60,
  "alert_cooldown": 300,
  "email": {
    "smtp_server": "smtp.gmail.com",
    "smtp_port": 587,
    "from_email": "monitor@company.com",
    "to_email": ["admin@company.com"],
    "password": "your_app_password"
  },
  "slack": {
    "webhook_url": "https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK",
    "channel": "#alerts"
  }
}
```

**Script d'installation (install.sh) :**
```bash
#!/bin/bash
set -euo pipefail

# Installation du moniteur CPU
echo "Installation du moniteur CPU..."

# Installer les dépendances Python
pip3 install psutil requests

# Créer le répertoire de service
sudo mkdir -p /opt/cpu-monitor
sudo cp cpu_monitor.py /opt/cpu-monitor/
sudo cp cpu_monitor.json /opt/cpu-monitor/
sudo chmod +x /opt/cpu-monitor/cpu_monitor.py

# Créer le service systemd
sudo tee /etc/systemd/system/cpu-monitor.service > /dev/null <<EOF
[Unit]
Description=CPU Monitor Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/cpu-monitor
ExecStart=/usr/bin/python3 /opt/cpu-monitor/cpu_monitor.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

# Activer et démarrer le service
sudo systemctl daemon-reload
sudo systemctl enable cpu-monitor
sudo systemctl start cpu-monitor

echo "Moniteur CPU installé et démarré!"
echo "Logs: journalctl -u cpu-monitor -f"
```

**Utilisation :**
```bash
# Test du script
python3 cpu_monitor.py --test

# Lancement avec seuil personnalisé
python3 cpu_monitor.py --threshold 90.0

# Installation comme service
chmod +x install.sh
sudo ./install.sh

# Vérification du service
sudo systemctl status cpu-monitor
journalctl -u cpu-monitor -f
```
</details>

---

## 12. Bonnes Pratiques DevOps (Avancé)

### Question 12.1 - QCM
**Quel est l'objectif principal du "Infrastructure as Code" (IaC) ?**

A) Réduire les coûts serveur  
B) Versioner et automatiser l'infrastructure  
C) Améliorer les performances  
D) Simplifier le code applicatif

<details>
<summary>Réponse</summary>

**Réponse correcte : B) Versioner et automatiser l'infrastructure**

**Explication :**
**Infrastructure as Code (IaC)** permet de :

**Objectifs principaux :**
- **Versioning** : Infrastructure dans Git comme le code
- **Reproductibilité** : Environnements identiques
- **Automatisation** : Déploiement sans intervention manuelle
- **Documentation** : Code auto-documenté
- **Validation** : Tests et revues de code

**Avantages IaC :**
```
Avant IaC → Après IaC
Manual      → Automated
Error-prone → Consistent
Undocumented→ Self-documented
Slow        → Fast
Risky       → Tested
```

**Outils populaires :**
- **Terraform** : Multi-cloud, déclaratif
- **CloudFormation** : AWS natif
- **Ansible** : Configuration management
- **Pulumi** : IaC avec langages de programmation
- **CDK** : Cloud Development Kit

**Exemple Terraform :**
```hcl
# Infrastructure versionée dans Git
resource "aws_instance" "web" {
  count         = var.instance_count
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type
  
  tags = {
    Name        = "web-${count.index}"
    Environment = var.environment
  }
}
```

**Pipeline IaC :**
```yaml
stages:
  - validate    # terraform validate
  - plan        # terraform plan
  - approve     # manuel
  - apply       # terraform apply
```
</details>

### Question 12.2 - Ouverte
**Expliquez les principes CALMS et leur application en DevOps.**

<details>
<summary>Réponse</summary>

**Réponse :**

**CALMS - Les 5 piliers DevOps :**

**C - Culture**
**Définition :** Transformation culturelle vers la collaboration
**Application :**
- **Silos brisés** : Dev + Ops = une équipe
- **Responsabilité partagée** : "You build it, you run it"
- **Apprentissage continu** : Échec = opportunité d'apprentissage
- **Communication** : Transparence et feedback constant

**Exemple pratique :**
```
Avant : Dev → "Ça marche sur ma machine"
Après : Dev + Ops → "Comment on déploie ensemble ?"

Métriques Culture :
- Temps de résolution incidents (MTTR)
- Fréquence de déploiement
- Taux de succès des déploiements
- Satisfaction équipe
```

**A - Automation**
**Définition :** Automatisation de toute la chaîne de valeur
**Application :**
- **CI/CD** : Build, test, deploy automatiques
- **Infrastructure** : IaC, provisioning
- **Testing** : Tests automatisés à tous niveaux
- **Monitoring** : Alertes et réponses automatiques

**Exemple pipeline :**
```yaml
automation_pipeline:
  - code_commit → trigger_build
  - run_tests → quality_gates
  - build_artifact → security_scan
  - deploy_staging → integration_tests
  - deploy_production → monitoring
```

**L - Lean**
**Définition :** Élimination du gaspillage et optimisation des flux
**Application :**
- **Valeur client** : Focus sur ce qui apporte de la valeur
- **Elimination waste** : Attentes, bugs, documentation inutile
- **Flow optimization** : Réduction du lead time
- **Continuous improvement** : Kaizen DevOps

**Métriques Lean :**
```
- Lead Time : Idée → Production
- Cycle Time : Développement → Déploiement  
- Work In Progress (WIP) : Limitation des tâches
- Throughput : Fonctionnalités livrées/sprint
```

**M - Measurement**
**Définition :** Mesure et données pour piloter les décisions
**Application :**
- **Métriques techniques** : Performance, disponibilité
- **Métriques business** : Revenue, conversion
- **Métriques équipe** : Vélocité, satisfaction
- **Monitoring** : Observabilité complète

**Dashboard exemple :**
```
Technical Metrics:
- Uptime: 99.99%
- Response time: <200ms P95
- Error rate: <0.1%
- Deployment frequency: 10x/day

Business Metrics:
- User satisfaction: 4.8/5
- Feature adoption: 75%
- Revenue impact: +15%
- Time to market: -50%

Team Metrics:
- MTTR: <30min
- Deployment success: 99.5%
- Code quality: A grade
- Team happiness: 8.5/10
```

**S - Sharing**
**Définition :** Partage des connaissances et des responsabilités
**Application :**
- **Documentation** : Runbooks, architecture, procedures
- **Knowledge sharing** : Post-mortems, tech talks
- **Open source** : Outils internes partagés
- **Cross-training** : Polyvalence des équipes

**Pratiques de partage :**
```
Daily:
- Stand-ups avec Dev+Ops
- Incident reviews transparents
- Code reviews collaboratifs

Weekly:
- Tech talks internes
- Architecture decision records
- Retrospectives croisées

Monthly:
- Post-mortems publics
- Innovation time (20%)
- Knowledge base updates
```

**Application CALMS en pratique :**

**Étape 1 - Assessment actuel :**
```
Culture:     ⭐⭐⭐☆☆ (3/5)
Automation:  ⭐⭐☆☆☆ (2/5)
Lean:        ⭐⭐⭐⭐☆ (4/5)
Measurement: ⭐⭐☆☆☆ (2/5)
Sharing:     ⭐⭐⭐☆☆ (3/5)
```

**Étape 2 - Plan d'amélioration :**
```
Trimestre 1: Culture + Sharing
- Sessions team building Dev/Ops
- Mise en place post-mortems blameless
- Documentation collaborative

Trimestre 2: Automation
- CI/CD pipeline complet
- Infrastructure as Code
- Tests automatisés

Trimestre 3: Measurement
- Monitoring complet (SLOs/SLIs)
- Dashboards business/technique
- Alerting intelligent

Trimestre 4: Lean
- Optimisation flow de développement
- Réduction lead time
- Élimination gaspillages
```

**ROI de CALMS :**
```
Avant CALMS vs Après CALMS:

Deployment frequency:   1/mois    → 10/jour
Lead time:             3 mois     → 2 semaines  
MTTR:                  4 heures   → 30 minutes
Change failure rate:   45%        → 5%
Team satisfaction:     6/10       → 9/10
```

**Challenges communs et solutions :**

**Culture :**
- **Challenge** : Résistance au changement
- **Solution** : Champions DevOps, succès rapides

**Automation :**
- **Challenge** : Legacy systems
- **Solution** : Migration progressive, wrapper APIs

**Lean :**
- **Challenge** : Identification du gaspillage
- **Solution** : Value stream mapping

**Measurement :**
- **Challenge** : Métriques vanity vs actionables
- **Solution** : Focus sur SLOs business-aligned

**Sharing :**
- **Challenge** : Silos organisationnels
- **Solution** : Structures d'équipe cross-fonctionnelles

**Maturité CALMS :**
```
Level 1 - Chaotic:    Aucun CALMS
Level 2 - Reactive:   Culture émergente
Level 3 - Defined:    Automation basique
Level 4 - Managed:    Measurement systematic
Level 5 - Optimized:  CALMS complet + amélioration continue
```
</details>

---

## 🎯 Évaluation Finale

### Question Synthèse - Ouverte
**Vous devez concevoir une architecture DevOps complète pour une startup e-commerce. Décrivez l'architecture, les outils, les pipelines et les bonnes pratiques à mettre en place.**

<details>
<summary>Réponse Détaillée</summary>

**Architecture DevOps E-commerce - Solution Complète**

**1. Architecture Technique :**

```
┌─────────────────────────────────────────────────────────┐
│                    FRONTEND                             │
│  React/Vue.js → CDN (CloudFront) → Load Balancer       │
└─────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                   API GATEWAY                           │
│  Kong/AWS API Gateway → Rate Limiting → Authentication │
└─────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                 MICROSERVICES                           │
│  User Service │ Product Service │ Order Service │ Payment│
│  (K8s Pods)   │   (K8s Pods)    │  (K8s Pods)   │Service│
└─────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────┐
│                   DATABASES                             │
│  PostgreSQL(Users) │ MongoDB(Products) │ Redis(Cache)   │
│  RDS Multi-AZ      │    DocumentDB     │  ElastiCache   │
└─────────────────────────────────────────────────────────┘
```

**2. Stack Technologique :**

**Infrastructure :**
```yaml
Cloud Provider: AWS
Container Orchestration: Amazon EKS
Infrastructure as Code: Terraform
Configuration Management: Helm Charts
Service Mesh: Istio (mTLS, traffic management)
```

**CI/CD Pipeline :**
```yaml
Source Control: GitHub
CI/CD: GitHub Actions + ArgoCD
Artifact Registry: Amazon ECR
Package Manager: Helm
Environment Management: GitOps workflow
```

**Monitoring & Observability :**
```yaml
Metrics: Prometheus + Grafana
Logging: ELK Stack (Elasticsearch, Logstash, Kibana)
Tracing: Jaeger
APM: New Relic / DataDog
Alerting: PagerDuty integration
```

**3. Pipeline CI/CD Détaillé :**

```yaml
# .github/workflows/main.yml
name: E-commerce CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  # Stage 1: Code Quality & Security
  code-quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      # Static Analysis
      - name: SonarQube Scan
        uses: sonarqube-quality-gate-action@master
        
      # Security Scanning
      - name: SAST with Semgrep
        uses: returntocorp/semgrep-action@v1
        
      # Dependency Check
      - name: OWASP Dependency Check
        uses: dependency-check/Dependency-Check_Action@main
        
      # Secret Scanning
      - name: TruffleHog OSS
        uses: trufflesecurity/trufflehog@main

  # Stage 2: Testing
  testing:
    runs-on: ubuntu-latest
    needs: code-quality
    services:
      postgres:
        image: postgres:13
        env:
          POSTGRES_PASSWORD: test
    steps:
      - uses: actions/checkout@v3
      
      # Unit Tests
      - name: Unit Tests
        run: |
          npm install
          npm run test:unit -- --coverage
          
      # Integration Tests
      - name: Integration Tests
        run: npm run test:integration
        
      # E2E Tests
      - name: E2E Tests with Playwright
        run: |
          npx playwright install
          npm run test:e2e

  # Stage 3: Build & Security
  build:
    runs-on: ubuntu-latest
    needs: testing
    steps:
      - uses: actions/checkout@v3
      
      # Build Docker Image
      - name: Build Image
        run: |
          docker build -t $ECR_REGISTRY/ecommerce:$GITHUB_SHA .
          
      # Container Security Scanning
      - name: Scan with Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: $ECR_REGISTRY/ecommerce:$GITHUB_SHA
          
      # Push to Registry
      - name: Push to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REGISTRY
          docker push $ECR_REGISTRY/ecommerce:$GITHUB_SHA

  # Stage 4: Deploy to Staging
  deploy-staging:
    runs-on: ubuntu-latest
    needs: build
    if: github.ref == 'refs/heads/develop'
    steps:
      - name: Deploy to Staging
        run: |
          # Update Helm values
          helm upgrade ecommerce-staging ./charts/ecommerce \
            --set image.tag=$GITHUB_SHA \
            --set environment=staging
            
      # DAST Testing
      - name: OWASP ZAP Scan
        uses: zaproxy/action-full-scan@v0.4.0
        with:
          target: 'https://staging.ecommerce.com'

  # Stage 5: Deploy to Production
  deploy-production:
    runs-on: ubuntu-latest
    needs: deploy-staging
    if: github.ref == 'refs/heads/main'
    environment: production
    steps:
      - name: Blue-Green Deployment
        run: |
          # GitOps approach with ArgoCD
          git clone https://github.com/company/k8s-manifests.git
          cd k8s-manifests
          yq eval '.spec.template.spec.containers[0].image = "'"$ECR_REGISTRY/ecommerce:$GITHUB_SHA"'"' -i production/deployment.yaml
          git add .
          git commit -m "Deploy $GITHUB_SHA to production"
          git push
```

**4. Configuration Kubernetes :**

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ecommerce-api
  namespace: production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: ecommerce-api
  template:
    metadata:
      labels:
        app: ecommerce-api
        version: v1
    spec:
      containers:
      - name: api
        image: 123456789.dkr.ecr.us-east-1.amazonaws.com/ecommerce:latest
        ports:
        - containerPort: 3000
        env:
        - name: DB_HOST
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: host
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5

---
apiVersion: v1
kind: Service
metadata:
  name: ecommerce-api-service
spec:
  selector:
    app: ecommerce-api
  ports:
  - port: 80
    targetPort: 3000
  type: ClusterIP

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ecommerce-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  tls:
  - hosts:
    - api.ecommerce.com
    secretName: ecommerce-tls
  rules:
  - host: api.ecommerce.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ecommerce-api-service
            port:
              number: 80
```

**5. Infrastructure as Code (Terraform) :**

```hcl
# main.tf
provider "aws" {
  region = var.aws_region
}

# EKS Cluster
module "eks" {
  source = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"

  cluster_name    = "ecommerce-cluster"
  cluster_version = "1.24"
  
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  eks_managed_node_groups = {
    general = {
      desired_size = 3
      max_size     = 10
      min_size     = 3

      instance_types = ["t3.medium"]
      
      k8s_labels = {
        Environment = var.environment
        NodeGroup   = "general"
      }
    }
  }
}

# RDS Database
resource "aws_db_instance" "main" {
  identifier = "ecommerce-db"
  
  engine         = "postgres"
  engine_version = "13.7"
  instance_class = "db.t3.micro"
  
  allocated_storage     = 20
  max_allocated_storage = 100
  storage_encrypted     = true
  
  db_name  = "ecommerce"
  username = var.db_username
  password = var.db_password
  
  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
  
  backup_retention_period = 7
  backup_window          = "03:00-04:00"
  maintenance_window     = "sun:04:00-sun:05:00"
  
  skip_final_snapshot = false
  final_snapshot_identifier = "ecommerce-db-final-snapshot"
  
  tags = {
    Name        = "ecommerce-db"
    Environment = var.environment
  }
}

# ElastiCache Redis
resource "aws_elasticache_subnet_group" "main" {
  name       = "ecommerce-cache-subnet"
  subnet_ids = module.vpc.private_subnets
}

resource "aws_elasticache_cluster" "redis" {
  cluster_id           = "ecommerce-redis"
  engine               = "redis"
  node_type            = "cache.t3.micro"
  num_cache_nodes      = 1
  parameter_group_name = "default.redis6.x"
  port                 = 6379
  subnet_group_name    = aws_elasticache_subnet_group.main.name
  security_group_ids   = [aws_security_group.redis.id]
  
  tags = {
    Name        = "ecommerce-redis"
    Environment = var.environment
  }
}
```

**6. Monitoring & Alerting :**

```yaml
# prometheus-values.yaml
prometheus:
  prometheusSpec:
    retention: 15d
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 50Gi

grafana:
  adminPassword: "secure-password"
  dashboardProviders:
    dashboardproviders.yaml:
      apiVersion: 1
      providers:
      - name: 'default'
        orgId: 1
        folder: ''
        type: file
        disableDeletion: false
        options:
          path: /var/lib/grafana/dashboards/default

alertmanager:
  config:
    global:
      resolve_timeout: 5m
    route:
      group_by: ['alertname']
      group_wait: 10s
      group_interval: 10s
      repeat_interval: 1h
      receiver: 'web.hook'
    receivers:
    - name: 'web.hook'
      slack_configs:
      - api_url: 'YOUR_SLACK_WEBHOOK_URL'
        channel: '#alerts'
        title: 'Alert'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
```

**7. Sécurité DevSecOps :**

```yaml
# security-policy.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: security-policies
data:
  network-policy.yaml: |
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
      name: ecommerce-network-policy
    spec:
      podSelector:
        matchLabels:
          app: ecommerce-api
      policyTypes:
      - Ingress
      - Egress
      ingress:
      - from:
        - podSelector:
            matchLabels:
              app: frontend
        ports:
        - protocol: TCP
          port: 3000
      egress:
      - to:
        - podSelector:
            matchLabels:
              app: database
        ports:
        - protocol: TCP
          port: 5432

  pod-security-policy.yaml: |
    apiVersion: policy/v1beta1
    kind: PodSecurityPolicy
    metadata:
      name: ecommerce-psp
    spec:
      privileged: false
      runAsUser:
        rule: MustRunAsNonRoot
      runAsGroup:
        rule: MustRunAs
        ranges:
        - min: 1000
          max: 65535
      fsGroup:
        rule: MustRunAs
        ranges:
        - min: 1000
          max: 65535
      volumes:
      - 'configMap'
      - 'emptyDir'
      - 'projected'
      - 'secret'
      - 'downwardAPI'
      - 'persistentVolumeClaim'
```

**8. Disaster Recovery & Backup :**

```bash
#!/bin/bash
# backup-script.sh

# Database Backup
aws rds create-db-snapshot \
  --db-instance-identifier ecommerce-db \
  --db-snapshot-identifier ecommerce-db-$(date +%Y%m%d-%H%M%S)

# Application Data Backup
kubectl exec -n production deployment/ecommerce-api -- \
  pg_dump -h $DB_HOST -U $DB_USER ecommerce > backup-$(date +%Y%m%d).sql

# Upload to S3
aws s3 cp backup-$(date +%Y%m%d).sql s3://ecommerce-backups/

# Container Registry Backup
docker pull $ECR_REGISTRY/ecommerce:latest
docker tag $ECR_REGISTRY/ecommerce:latest backup-registry/ecommerce:$(date +%Y%m%d)
docker push backup-registry/ecommerce:$(date +%Y%m%d)
```

**9. Métriques et KPIs :**

```
Business Metrics:
- Conversion Rate: >3%
- Page Load Time: <2s
- API Response Time: <200ms P95
- Uptime: 99.9%
- Error Rate: <0.1%

DevOps Metrics:
- Deployment Frequency: 10+/day
- Lead Time: <2 hours
- MTTR: <30 minutes
- Change Failure Rate: <5%
- Recovery Time: <15 minutes

Security Metrics:
- Vulnerabilities: 0 Critical, <5 High
- Security Incidents: 0/month
- Compliance Score: >95%
- Secret Rotation: Monthly
```

**10. Évolution et Roadmap :**

```
Phase 1 (Mois 1-3): Foundation
- Infrastructure de base (EKS, RDS, Redis)
- CI/CD pipeline basique
- Monitoring fondamental

Phase 2 (Mois 4-6): Optimisation
- Service mesh (Istio)
- Advanced monitoring (distributed tracing)
- Auto-scaling (HPA, VPA, Cluster Autoscaler)

Phase 3 (Mois 7-9): Scale
- Multi-region deployment
- CDN optimization
- Database sharding

Phase 4 (Mois 10-12): Innovation
- GitOps complet (ArgoCD)
- Chaos Engineering (Chaos Monkey)
- ML-powered monitoring
```

Cette architecture DevOps complète assure la scalabilité, la sécurité, et la maintenabilité d'une plateforme e-commerce moderne avec les meilleures pratiques de l'industrie.
</details>

---

## 📚 Resources et Bonnes Pratiques

### Liens utiles pour approfondir :
- **CI/CD** : GitLab CI/CD, GitHub Actions, Jenkins Documentation
- **Containers** : Docker Official Documentation, Kubernetes.io
- **Cloud** : AWS Well-Architected Framework, Azure Architecture Center
- **Monitoring** : Prometheus.io, Grafana Labs Documentation
- **Security** : OWASP DevSecOps Guideline, NIST Cybersecurity Framework

### Conseils pour l'entretien :
1. **Pratiquez** : Mettez en place des labs personnels
2. **Expérience** : Préparez des exemples concrets de vos projets
3. **Troubleshooting** : Connaissez les problèmes courants et leurs solutions
4. **Veille** : Restez à jour sur les nouvelles technologies et pratiques
5. **Communication** : Expliquez clairement vos choix techniques

---

**Bonne chance pour votre test technique DevOps ! 🚀**


Points forts de ce quiz :
🎯 Couverture complète :

CI/CD (concepts, pipelines)
Docker (conteneurisation, bonnes pratiques)
Kubernetes (orchestration, objets K8s)
Git (workflows, bonnes pratiques)
Terraform (IaC, state management)
AWS (services, architecture)
Linux (administration, permissions)
Réseaux (concepts fondamentaux)
Sécurité DevOps (DevSecOps, Zero Trust)
Monitoring (Prometheus/Grafana)
Scripting (Bash/Python avec exemples concrets)
Bonnes pratiques (CALMS, IaC)

📈 Progression pédagogique :

Questions débutant → intermédiaire → avancé
QCM pour tester les connaissances
Questions ouvertes pour la compréhension approfondie
Exemples de code pratiques
Réponses détaillées avec explications

💡 Valeur ajoutée :

Scripts Python complets et fonctionnels
Configurations Terraform réelles
Pipelines CI/CD détaillés
Architecture DevOps complète en fin
Bonnes pratiques de l'industrie

Ce quiz vous permettra de :

Évaluer vos connaissances actuelles
Identifier les domaines à approfondir
Pratiquer avec des exemples concrets
Vous préparer efficacement à votre test technique