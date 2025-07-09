# Quiz Git - QCM Complet

## 🎯 Instructions
Ce quiz contient 35 questions QCM sur Git, organisées par domaines et niveaux de difficulté. Choisissez la meilleure réponse pour chaque question.

---

## 🔰 **BASES DE GIT** (Questions 1-8)

### Question 1
**Qu'est-ce que Git ?**

A) Un éditeur de texte  
B) Un système de contrôle de version distribué  
C) Un langage de programmation  
D) Un gestionnaire de base de données

<details>
<summary>Réponse</summary>
**B) Un système de contrôle de version distribué**

Git est un système de contrôle de version distribué créé par Linus Torvalds pour suivre les modifications du code source.
</details>

### Question 2
**Quelle commande permet d'initialiser un nouveau dépôt Git ?**

A) `git create`  
B) `git start`  
C) `git init`  
D) `git new`

<details>
<summary>Réponse</summary>
**C) `git init`**

`git init` crée un nouveau dépôt Git dans le répertoire courant.
</details>

### Question 3
**Comment ajouter un fichier à l'index (staging area) ?**

A) `git add <fichier>`  
B) `git stage <fichier>`  
C) `git index <fichier>`  
D) `git prepare <fichier>`

<details>
<summary>Réponse</summary>
**A) `git add <fichier>`**

`git add` ajoute les modifications d'un fichier à l'index pour le prochain commit.
</details>

### Question 4
**Quelle commande crée un commit avec un message ?**

A) `git commit "message"`  
B) `git commit -m "message"`  
C) `git save -m "message"`  
D) `git record -m "message"`

<details>
<summary>Réponse</summary>
**B) `git commit -m "message"`**

L'option `-m` permet de spécifier le message de commit directement en ligne de commande.
</details>

### Question 5
**Comment voir l'état actuel du dépôt Git ?**

A) `git state`  
B) `git info`  
C) `git status`  
D) `git show`

<details>
<summary>Réponse</summary>
**C) `git status`**

`git status` affiche l'état des fichiers (modifiés, ajoutés, supprimés) et de l'index.
</details>

### Question 6
**Quelle commande affiche l'historique des commits ?**

A) `git history`  
B) `git log`  
C) `git commits`  
D) `git timeline`

<details>
<summary>Réponse</summary>
**B) `git log`**

`git log` affiche l'historique des commits avec leurs messages, auteurs et dates.
</details>

### Question 7
**Comment annuler les modifications non commitées d'un fichier ?**

A) `git reset <fichier>`  
B) `git checkout -- <fichier>`  
C) `git restore <fichier>`  
D) B et C sont corrects

<details>
<summary>Réponse</summary>
**D) B et C sont corrects**

Tant `git checkout -- <fichier>` (ancienne syntaxe) que `git restore <fichier>` (nouvelle syntaxe) annulent les modifications.
</details>

### Question 8
**Qu'est-ce que l'index (staging area) dans Git ?**

A) Un fichier de configuration  
B) Une zone intermédiaire entre le répertoire de travail et le dépôt  
C) Un type de branche  
D) Un serveur distant

<details>
<summary>Réponse</summary>
**B) Une zone intermédiaire entre le répertoire de travail et le dépôt**

L'index stocke les modifications prêtes à être commitées, permettant de préparer le contenu du prochain commit.
</details>

---

## 🌿 **BRANCHES** (Questions 9-16)

### Question 9
**Comment créer une nouvelle branche ?**

A) `git branch <nom>`  
B) `git new branch <nom>`  
C) `git create <nom>`  
D) `git make branch <nom>`

<details>
<summary>Réponse</summary>
**A) `git branch <nom>`**

`git branch <nom>` crée une nouvelle branche à partir du commit courant.
</details>

### Question 10
**Comment basculer vers une branche existante ?**

A) `git change <branche>`  
B) `git switch <branche>`  
C) `git checkout <branche>`  
D) B et C sont corrects

<details>
<summary>Réponse</summary>
**D) B et C sont corrects**

`git switch` (nouvelle commande) et `git checkout` permettent tous deux de changer de branche.
</details>

### Question 11
**Comment créer une branche et basculer dessus en une seule commande ?**

A) `git checkout -b <branche>`  
B) `git switch -c <branche>`  
C) `git branch -new <branche>`  
D) A et B sont corrects

<details>
<summary>Réponse</summary>
**D) A et B sont corrects**

`git checkout -b` et `git switch -c` créent et basculent vers une nouvelle branche en une commande.
</details>

### Question 12
**Comment lister toutes les branches ?**

A) `git branch`  
B) `git list branches`  
C) `git show branches`  
D) `git branches`

<details>
<summary>Réponse</summary>
**A) `git branch`**

`git branch` sans argument liste toutes les branches locales. `git branch -a` inclut les branches distantes.
</details>

### Question 13
**Comment supprimer une branche locale ?**

A) `git branch -d <branche>`  
B) `git delete <branche>`  
C) `git remove <branche>`  
D) `git branch -rm <branche>`

<details>
<summary>Réponse</summary>
**A) `git branch -d <branche>`**

`git branch -d` supprime une branche locale (protection si non fusionnée). `git branch -D` force la suppression.
</details>

### Question 14
**Qu'est-ce qu'un "fast-forward merge" ?**

A) Une fusion rapide qui crée toujours un commit de merge  
B) Une fusion où la branche cible avance simplement son pointeur  
C) Une fusion qui ignore les conflits  
D) Une fusion automatique

<details>
<summary>Réponse</summary>
**B) Une fusion où la branche cible avance simplement son pointeur**

Un fast-forward se produit quand la branche de destination n'a pas évolué depuis le point de branchement.
</details>

### Question 15
**Comment fusionner une branche dans la branche courante ?**

A) `git merge <branche>`  
B) `git join <branche>`  
C) `git combine <branche>`  
D) `git fusion <branche>`

<details>
<summary>Réponse</summary>
**A) `git merge <branche>`**

`git merge` fusionne la branche spécifiée dans la branche courante.
</details>

### Question 16
**Que fait `git merge --no-ff` ?**

A) Empêche la fusion  
B) Force un commit de merge même en cas de fast-forward possible  
C) Fusionne sans créer de commit  
D) Annule une fusion

<details>
<summary>Réponse</summary>
**B) Force un commit de merge même en cas de fast-forward possible**

`--no-ff` preserve l'historique des branches en créant toujours un commit de merge.
</details>

---

## 🔄 **SYNCHRONISATION ET DÉPÔTS DISTANTS** (Questions 17-24)

### Question 17
**Comment ajouter un dépôt distant ?**

A) `git remote add <nom> <url>`  
B) `git add remote <nom> <url>`  
C) `git connect <nom> <url>`  
D) `git link <nom> <url>`

<details>
<summary>Réponse</summary>
**A) `git remote add <nom> <url>`**

Cette commande ajoute un nouveau dépôt distant avec le nom et l'URL spécifiés.
</details>

### Question 18
**Comment télécharger les dernières modifications depuis origin ?**

A) `git download`  
B) `git fetch origin`  
C) `git pull origin`  
D) B et C sont corrects selon le contexte

<details>
<summary>Réponse</summary>
**D) B et C sont corrects selon le contexte**

`git fetch` télécharge sans fusionner, `git pull` télécharge et fusionne automatiquement.
</details>

### Question 19
**Quelle est la différence entre `git fetch` et `git pull` ?**

A) Aucune différence  
B) `fetch` télécharge seulement, `pull` télécharge et fusionne  
C) `pull` est plus rapide  
D) `fetch` est obsolète

<details>
<summary>Réponse</summary>
**B) `fetch` télécharge seulement, `pull` télécharge et fusionne**

`git fetch` met à jour les références distantes, `git pull` = `git fetch` + `git merge`.
</details>

### Question 20
**Comment envoyer ses commits vers le dépôt distant ?**

A) `git send`  
B) `git upload`  
C) `git push`  
D) `git sync`

<details>
<summary>Réponse</summary>
**C) `git push`**

`git push` envoie les commits locaux vers le dépôt distant.
</details>

### Question 21
**Comment voir la liste des dépôts distants ?**

A) `git remote`  
B) `git remotes`  
C) `git list remotes`  
D) `git show remotes`

<details>
<summary>Réponse</summary>
**A) `git remote`**

`git remote` liste les dépôts distants. `git remote -v` affiche aussi les URLs.
</details>

### Question 22
**Que fait `git push -u origin main` ?**

A) Pousse et définit la branche upstream  
B) Pousse en mode urgent  
C) Pousse en écrasant tout  
D) Pousse en créant un utilisateur

<details>
<summary>Réponse</summary>
**A) Pousse et définit la branche upstream**

`-u` (ou `--set-upstream`) établit un lien de suivi entre la branche locale et distante.
</details>

### Question 23
**Comment cloner un dépôt distant ?**

A) `git clone <url>`  
B) `git copy <url>`  
C) `git download <url>`  
D) `git get <url>`

<details>
<summary>Réponse</summary>
**A) `git clone <url>`**

`git clone` télécharge une copie complète du dépôt distant.
</details>

### Question 24
**Qu'est-ce qu'une branche "upstream" ?**

A) Une branche supérieure  
B) La branche distante que suit la branche locale  
C) Une branche vers le haut  
D) Une branche principale

<details>
<summary>Réponse</summary>
**B) La branche distante que suit la branche locale**

La branche upstream est la branche distante associée à votre branche locale pour les opérations push/pull.
</details>

---

## 🔧 **COMMANDES AVANCÉES** (Questions 25-35)

### Question 25
**Que fait `git rebase` ?**

A) Supprime une branche  
B) Réapplique les commits d'une branche sur une autre base  
C) Renomme une branche  
D) Copie une branche

<details>
<summary>Réponse</summary>
**B) Réapplique les commits d'une branche sur une autre base**

Rebase déplace ou combine des commits en réécrivant l'historique pour obtenir un historique linéaire.
</details>

### Question 26
**Quelle est la différence principale entre `merge` et `rebase` ?**

A) Merge est plus rapide  
B) Merge preserve l'historique, rebase le réécrit  
C) Rebase crée plus de conflits  
D) Il n'y a pas de différence

<details>
<summary>Réponse</summary>
**B) Merge preserve l'historique, rebase le réécrit**

Merge conserve l'historique des branches, rebase crée un historique linéaire en réécrivant les commits.
</details>

### Question 27
**Comment annuler le dernier commit (en gardant les modifications) ?**

A) `git reset --soft HEAD~1`  
B) `git revert HEAD`  
C) `git undo`  
D) `git cancel`

<details>
<summary>Réponse</summary>
**A) `git reset --soft HEAD~1`**

`--soft` annule le commit mais garde les modifications dans l'index.
</details>

### Question 28
**Que fait `git stash` ?**

A) Supprime les modifications  
B) Sauvegarde temporairement les modifications non commitées  
C) Crée une nouvelle branche  
D) Synchronise avec le distant

<details>
<summary>Réponse</summary>
**B) Sauvegarde temporairement les modifications non commitées**

`git stash` met de côté les modifications en cours pour revenir à un état propre.
</details>

### Question 29
**Comment appliquer les modifications stockées dans le stash ?**

A) `git stash apply`  
B) `git stash pop`  
C) `git stash restore`  
D) A et B sont corrects

<details>
<summary>Réponse</summary>
**D) A et B sont corrects**

`git stash apply` applique sans supprimer du stash, `git stash pop` applique et supprime.
</details>

### Question 30
**Que fait `git cherry-pick` ?**

A) Sélectionne les meilleurs commits  
B) Applique un commit spécifique sur la branche courante  
C) Supprime un commit  
D) Trie les commits par date

<details>
<summary>Réponse</summary>
**B) Applique un commit spécifique sur la branche courante**

Cherry-pick copie un commit depuis une autre branche vers la branche courante.
</details>

### Question 31
**Comment modifier le message du dernier commit ?**

A) `git commit --amend -m "nouveau message"`  
B) `git edit last commit`  
C) `git modify commit`  
D) `git change message`

<details>
<summary>Réponse</summary>
**A) `git commit --amend -m "nouveau message"`**

`--amend` modifie le dernier commit (message et/ou contenu).
</details>

### Question 32
**Que fait `git blame` ?**

A) Trouve les bugs  
B) Affiche qui a modifié chaque ligne d'un fichier  
C) Critique le code  
D) Supprime les erreurs

<details>
<summary>Réponse</summary>
**B) Affiche qui a modifié chaque ligne d'un fichier**

`git blame` montre l'auteur, la date et le commit pour chaque ligne d'un fichier.
</details>

### Question 33
**Comment voir les différences entre deux commits ?**

A) `git diff <commit1> <commit2>`  
B) `git compare <commit1> <commit2>`  
C) `git changes <commit1> <commit2>`  
D) `git delta <commit1> <commit2>`

<details>
<summary>Réponse</summary>
**A) `git diff <commit1> <commit2>`**

`git diff` compare le contenu entre deux commits, branches, ou autres références.
</details>

### Question 34
**Que fait `git bisect` ?**

A) Divise un fichier en deux  
B) Aide à trouver le commit qui a introduit un bug par recherche binaire  
C) Fusionne deux branches  
D) Sépare les commits

<details>
<summary>Réponse</summary>
**B) Aide à trouver le commit qui a introduit un bug par recherche binaire**

Git bisect utilise une recherche binaire pour identifier le commit responsable d'un problème.
</details>

### Question 35
**Comment créer un tag ?**

A) `git tag <nom>`  
B) `git create tag <nom>`  
C) `git make tag <nom>`  
D) `git add tag <nom>`

<details>
<summary>Réponse</summary>
**A) `git tag <nom>`**

`git tag` crée un tag léger. `git tag -a <nom> -m "message"` crée un tag annoté.
</details>

---

## 📊 **Évaluation et Scoring**

### Barème de notation :
- **32-35 bonnes réponses** : Expert Git 🏆
- **28-31 bonnes réponses** : Niveau Avancé 🥇
- **23-27 bonnes réponses** : Niveau Intermédiaire+ 🥈
- **18-22 bonnes réponses** : Niveau Intermédiaire 🥉
- **13-17 bonnes réponses** : Utilisateur régulier 📚
- **8-12 bonnes réponses** : Débutant+ 📖
- **0-7 bonnes réponses** : Débutant 🎯

### Analyse par domaines :

**Questions 1-8 manquées** : Revoir les bases de Git
- Initialisation et configuration
- Cycle commit (add, commit, status)
- Concepts fondamentaux (working directory, staging area, repository)

**Questions 9-16 manquées** : Maîtriser la gestion des branches
- Création et navigation entre branches
- Fusion et stratégies de merge
- Workflows de branches

**Questions 17-24 manquées** : Améliorer la collaboration
- Dépôts distants (GitHub, GitLab, etc.)
- Synchronisation (fetch, pull, push)
- Workflows collaboratifs

**Questions 25-35 manquées** : Développer l'expertise avancée
- Rebase et réécriture d'historique
- Outils de debugging (blame, bisect)
- Commandes avancées (stash, cherry-pick, etc.)

---

## 🎯 **Workflows Git populaires**

### Git Flow
```
main ────────────────────────────────
     ╲                              ╱
develop ──────────────────────────────
        ╲                    ╱
         feature/xyz ────────
```

### GitHub Flow
```
main ────○────○────○────○────
         ╱    ╱    ╱    ╱
    feature branches (courtes)
```

### GitLab Flow
```
main ──────○──────○──────○──────
           ╱      ╱      ╱
production ──────○──────○──────
```

---

## 📚 **Ressources pour progresser**

### Commandes essentielles à retenir :
```bash
# Configuration
git config --global user.name "Nom"
git config --global user.email "email@example.com"

# Cycle de base
git init
git add .
git commit -m "message"
git status
git log

# Branches
git branch feature-xyz
git checkout feature-xyz
git merge feature-xyz

# Synchronisation
git remote add origin <url>
git push -u origin main
git pull origin main

# Urgences
git stash
git reset --hard HEAD~1
git revert <commit>
```

### Fichiers importants :
- **`.gitignore`** : Ignorer des fichiers/dossiers
- **`.gitattributes`** : Attributs des fichiers
- **`README.md`** : Documentation du projet

### Bonnes pratiques :
1. **Messages de commit clairs** : Utiliser des conventions (Conventional Commits)
2. **Commits atomiques** : Un commit = une modification logique
3. **Branches descriptives** : `feature/user-authentication`, `fix/login-bug`
4. **Pull requests** : Code review obligatoire
5. **Tests avant merge** : CI/CD pour valider les changements

### Outils recommandés :
- **Interface graphique** : GitKraken, SourceTree, GitHub Desktop
- **IDE Integration** : VS Code, IntelliJ IDEA, Vim
- **Hooks** : Pre-commit, pre-push pour automatiser les vérifications

### Formation continue :
- **Pro Git Book** (gratuit en ligne)
- **Git exercises** : learngitbranching.js.org
- **GitHub Learning Lab**
- **Atlassian Git tutorials**

---

## 🔧 **Aide-mémoire Git**

### États des fichiers :
```
Untracked → Staged → Committed
    ↓         ↓         ↓
git add   git commit  git push
```

### Annulation d'actions :
```bash
# Annuler modifications
git restore <file>

# Retirer de staging
git restore --staged <file>

# Annuler commit
git reset HEAD~1        # Garde les modifs
git reset --hard HEAD~1 # Supprime tout

# Annuler push public
git revert <commit>     # Crée un commit inverse
```

### Résolution de conflits :
```bash
# Voir les conflits
git status
git diff

# Marquer comme résolu
git add <file>
git commit

# Outil de merge
git mergetool
```

---

**Félicitations pour avoir terminé ce quiz Git ! 🎉**

*"Git gets easier once you get the basic idea that branches are homeomorphic endofunctors mapping submanifolds of a Hilbert space." - Anonyme (humour de développeur !)*

En réalité, Git devient plus facile avec la pratique. N'hésitez pas à expérimenter dans des dépôts de test !



🎯 Points forts de ce quiz :
📚 Structure progressive :

Bases de Git (8 questions) : Commandes fondamentales, concepts de base
Branches (8 questions) : Création, fusion, gestion des branches
Synchronisation (8 questions) : Dépôts distants, collaboration
Commandes avancées (11 questions) : Rebase, stash, cherry-pick, debugging

💡 Contenu pratique :

Questions sur les cas d'usage réels
Comparaisons entre commandes similaires
Workflows Git populaires (Git Flow, GitHub Flow)
Aide-mémoire avec commandes essentielles

🎓 Valeur pédagogique :

Scoring détaillé : Du débutant à l'expert
Analyse par domaines : Identifier les points faibles
Ressources d'apprentissage : Livres, outils, formations
Bonnes pratiques : Messages de commit, workflows, résolution de conflits

🔧 Aspect pratique :

Commandes avec exemples concrets
États des fichiers expliqués
Stratégies d'annulation
Outils recommandés (GUI, IDE, hooks)

🚀 Utilisations recommandées :

Auto-évaluation : Tester ses connaissances Git
Entretien technique : Questions fréquentes en entretien
Formation équipe : Quiz collectif pour harmoniser les pratiques
Onboarding : Pour les nouveaux développeurs
Révision : Avant un projet collaboratif important

Ce quiz couvre 90% des situations qu'un développeur rencontre quotidiennement avec Git, des commandes de base aux techniques avancées de manipulation d'historique.
