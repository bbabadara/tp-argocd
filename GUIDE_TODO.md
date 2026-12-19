# Guide : déployer le TODO back + front

Deux approches sont présentées :

1. **Partie A** : déploiement manuel avec `kubectl` (push)
2. **Partie B** : GitOps avec Argo CD (pull)

L'application se compose de :
- **MongoDB** (base de données, port 27017)
- **Backend** Node.js/Express (port 8080, se connecte à MongoDB)
- **Frontend** Nginx (port 80, proxy `/api/` vers le backend)
- **Ingress** Nginx pour exposer le frontend sur `todo.local`

Les images Docker sont à construire depuis `../todoApp/` et pousser sur `ghcr.io/bbabadara`.

---

## Prérequis

- Un cluster Kubernetes local (minikube, k3s ou kind)
- `kubectl` configuré
- Docker + compte GitHub Container Registry (`ghcr.io/bbabadara`)
- (Partie B uniquement) CLI `argocd` et Argo CD installé sur le cluster

---

## Partie A : déploiement manuel avec kubectl

### A1. Se connecter au registry GHCR

```bash
echo <votre-token-ghcr> | docker login ghcr.io -u bbabadara --password-stdin
```

### A2. Construire et pousser les images

Depuis le dossier `tp-argocd` (les Dockerfiles sont dans `../todoApp/`) :

```bash
# Backend
docker build -t bbabadara/todo-backend:latest ../todoApp/backend
docker push bbabadara/todo-backend:latest

# Frontend
docker build -t bbabadara/todo-frontend:latest ../todoApp/frontend
docker push bbabadara/todo-frontend:latest
```

### A3. Créer le namespace et appliquer les manifests

```bash
kubectl create namespace tp-todo
kubectl apply -f app/todo/ -n tp-todo
```

Cela déploie dans l'ordre :
1. `mongodb.yaml` — Déployment + Service MongoDB
2. `backend.yaml` — Déployment + Service backend
3. `frontend.yaml` — Déployment + Service frontend
4. `ingress.yaml` — Ingress `todo.local` vers le frontend

### A4. Vérifier que tout est Running

```bash
kubectl get pods -n tp-todo
kubectl get svc -n tp-todo
kubectl get ingress -n tp-todo
```

Résultat attendu : `mongodb`, `backend`, `frontend` en `Running`.

### A5. Tester l'application

**Option 1 : port-forward (sans Ingress)**

```bash
kubectl port-forward svc/frontend -n tp-todo 8080:80
```

Puis ouvrir http://localhost:8080

**Option 2 : Ingress avec hôte todo.local**

Ajoutez à votre fichier `hosts` (en tant qu'administrateur) :

```
# Windows : C:\Windows\System32\drivers\etc\hosts
127.0.0.1 todo.local
```

Puis faites un port-forward du controller Ingress NGINX (selon votre cluster, ex. pour k3s/minikube avec ingress nginx installé) et ouvrez :

```
http://todo.local
```

Le frontend appelle déjà `/api/` et le `nginx.conf` proxie vers `http://backend:8080`.

### A6. Constater la dérive (invisible sans Argo CD)

```bash
kubectl scale deployment backend --replicas=5 -n tp-todo
kubectl get pods -n tp-todo
```

Le cluster a maintenant 5 backend, mais les manifestes Git disent toujours `replicas: 1`. Personne n'est averti : c'est la **dérive invisible**.

---

## Partie B : GitOps avec Argo CD

L'objectif est de gérer la même application via un objet `Application` Argo CD pointant vers le dossier `app/todo/` de ce dépôt Git.

### B1. Installer Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Attendre que les pods Argo CD soient prêts
kubectl get pods -n argocd -w
```

### B2. Accéder à l'interface Argo CD

```bash
# Terminal dédié
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Mot de passe admin
argocd admin initial-password -n argocd
```

Ouvrez https://localhost:8080 (utilisateur `admin`), puis connectez le CLI :

```bash
argocd login localhost:8080 --username admin --insecure
```

### B3. Créer l'Application Argo CD

L'application `tp-todo` est déjà définie dans `argocd/todo-application.yaml` et pointe vers :
- repo : `https://github.com/bbabadara/tp-argocd.git`
- path : `app/todo`
- namespace cible : `tp-todo`

```bash
kubectl apply -f argocd/todo-application.yaml
argocd app get tp-todo
```

Statut attendu : **OutOfSync** (synchronisation manuelle par défaut).

### B4. Synchroniser

```bash
argocd app sync tp-todo
argocd app get tp-todo
```

Statut attendu : **Synced** et **Healthy**. Le namespace `tp-todo` est créé automatiquement grâce à `CreateNamespace=true`.

### B5. Changer l'état désiré dans Git (GitOps)

Modifiez par exemple `replicas: 2` dans `app/todo/backend.yaml`, puis :

```bash
git commit -am "scale backend to 2"
git push

argocd app diff tp-todo      # Argo CD voit l'écart
argocd app sync tp-todo      # ou attendre le polling (~3 min)
```

Aucun `kubectl apply` n'est lancé : Argo CD tire le changement depuis Git.

### B6. Activer l'auto-sync et le self-heal

```bash
argocd app set tp-todo --sync-policy automated --auto-prune --self-heal
```

Reproduisez la dérive :

```bash
kubectl scale deployment backend --replicas=10 -n tp-todo
kubectl get pods -n tp-todo -w
```

Résultat : les pods en trop sont supprimés presque immédiatement. Argo CD ramène le cluster à **2 replicas**, comme décrit dans Git.

> Bonnes pratiques : au lieu de `argocd app set`, ajoutez le bloc `syncPolicy.automated` directement dans `argocd/todo-application.yaml` et committez-le.

### B7. Rollback par Git

```bash
git revert HEAD --no-edit
git push
argocd app history tp-todo
```

L'application revient à l'état précédent automatiquement, et l'historique Git documente précisément qui a changé quoi.

---

## Nettoyage

```bash
argocd app delete tp-todo --cascade   # si Argo CD est installé
kubectl delete namespace tp-todo argocd
```

---

## Arborescence finale (todo)

```
tp-argocd/
├── GUIDE_TODO.md                 # ce guide
├── app/todo/
│   ├── mongodb.yaml              # MongoDB (Déployment + Service)
│   ├── backend.yaml              # Backend Node.js (ghcr.io/bbabadara/todo-backend)
│   ├── frontend.yaml             # Frontend Nginx (ghcr.io/bbabadara/todo-frontend)
│   └── ingress.yaml              # Ingress todo.local → frontend
├── argocd/
│   └── todo-application.yaml     # Application Argo CD tp-todo
└── README.md                     # guide original du TP (nginx simple)
```
