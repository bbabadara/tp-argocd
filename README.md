# TP guidé : du déploiement manuel au GitOps (Argo CD)

**Objectif** : déployer la même application de deux façons, `kubectl apply` puis Argo CD,
et observer la différence face à un changement dans Git et face à une modification manuelle du cluster.

**Prérequis** : un cluster local (minikube, k3s ou kind), `kubectl`, un compte GitHub, le CLI `argocd`.

## Contenu de l'archive

```
tp-argocd/
├── app/                          # manifests déployés (Deployment + Service nginx)
├── argocd/
│   ├── tp-application.yaml       # Application Argo CD (partie B)
│   └── tp-application-helm.yaml  # Application pour le bonus Helm
├── charts/mon-app/               # chart Helm minimal (bonus)
└── README.md
```

## Étape 0 : préparer le dépôt Git

1. Créez un dépôt GitHub public nommé `tp-argocd`.
2. Poussez-y le contenu de ce dossier :

```bash
cd tp-argocd
git init -b main
git add .
git commit -m "initial commit"
git remote add origin https://github.com/<votre-compte>/tp-argocd.git
git push -u origin main
```

3. Dans `argocd/tp-application.yaml`, remplacez `<votre-compte>` par votre identifiant GitHub.

---

## Partie A : le déploiement manuel (push)

### A1. Déployer avec kubectl

```bash
kubectl create namespace tp-kubectl
kubectl apply -f app/ -n tp-kubectl
kubectl get pods -n tp-kubectl
```

Résultat attendu : **2 pods** `web-...` en `Running`.

### A2. Simuler une modification manuelle

```bash
kubectl scale deployment web --replicas=5 -n tp-kubectl
kubectl get pods -n tp-kubectl
```

Résultat : **5 pods** au lieu de 2. Le dépôt Git dit toujours `replicas: 2`.
Personne n'est averti : c'est la **dérive invisible**.

---

## Partie B : le GitOps avec Argo CD (pull)

### B1. Installer Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Attendre que tous les pods soient prêts
kubectl get pods -n argocd -w
```

### B2. Accéder à l'interface

```bash
# Dans un terminal dédié (laissez-le tourner)
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Mot de passe initial de l'utilisateur admin
argocd admin initial-password -n argocd
```

Ouvrez https://localhost:8080 (utilisateur `admin`), puis connectez le CLI :

```bash
argocd login localhost:8080 --username admin --insecure
```

### B3. Créer l'Application

Vérifiez que `repoURL` pointe bien vers votre dépôt, puis :

```bash
kubectl apply -f argocd/tp-application.yaml
argocd app get tp-web
```

Statut attendu : **OutOfSync** (la synchronisation est manuelle par défaut).

### B4. Synchroniser

```bash
argocd app sync tp-web
argocd app get tp-web
```

Statut attendu : **Synced** et **Healthy**. L'application tourne dans le namespace `tp-argocd`
(créé grâce à `CreateNamespace=true`), avec 2 replicas.

### B5. Changer l'état désiré dans Git

Dans `app/deployment.yaml`, passez `replicas` à **3** et l'image à **nginx:1.27**, puis :

```bash
git commit -am "scale to 3 and bump nginx"
git push

argocd app diff tp-web      # Argo CD voit l'écart
argocd app sync tp-web      # ou attendre le polling (~3 min)
```

Remarquez : aucun `kubectl apply` n'a été lancé, et la CI n'a pas besoin d'accès au cluster.

### B6. Activer l'auto-sync et le self-heal

```bash
argocd app set tp-web --sync-policy automated --auto-prune --self-heal

# Reproduisons la dérive de la partie A
kubectl scale deployment web --replicas=10 -n tp-argocd
kubectl get pods -n tp-argocd -w
```

Résultat : les pods en trop sont supprimés presque immédiatement. Argo CD ramène le cluster à
**3 replicas**, comme décrit dans Git. La dérive est corrigée automatiquement.

> Remarque : `argocd app set` modifie l'Application dans le cluster sans passer par Git, ce qui
> est un écart au principe GitOps. En vrai projet, on ajoute plutôt le bloc `syncPolicy.automated`
> dans `tp-application.yaml` et on le commit.

### B7. Rollback par Git

```bash
git revert HEAD --no-edit
git push
argocd app history tp-web
kubectl get deployment web -n tp-argocd -o jsonpath='{.spec.template.spec.containers[0].image}'
```

L'image est revenue à `nginx:1.25`, et l'historique Git documente précisément qui a changé quoi.

### B8. Bonus : déployer un chart Helm

Le chart minimal est fourni dans `charts/mon-app/`. Supprimez d'abord l'ancienne Application,
puis appliquez la version Helm :

```bash
argocd app delete tp-web --cascade
kubectl apply -f argocd/tp-application-helm.yaml
argocd app sync tp-web
```

Constatez qu'Argo CD exécute `helm template` : `helm list -n tp-argocd` ne montre **aucune release**.
C'est l'objet `Application` qui porte l'historique et le rollback.

---

## Bilan comparatif

| kubectl apply (push) | Argo CD (pull / GitOps) |
|---|---|
| Simple à démarrer | Dérive détectée et corrigée (self-heal) |
| Dérive invisible (5 pods au lieu de 2) | Historique et audit via Git |
| Pas d'historique de déploiement natif | Rollback par `git revert` |
| Accès au cluster nécessaire pour chaque déploiement | Un composant de plus à installer et superviser |

## Nettoyage

```bash
argocd app delete tp-web --cascade
kubectl delete ns tp-kubectl tp-argocd argocd
```
