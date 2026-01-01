# TP 33 : Déploiement d'une application Spring Boot sur Kubernetes

## Scénario
Une petite API REST Spring Boot expose un endpoint `/api/hello` qui retourne un message JSON.
**Objectif** : déployer cette API sur Kubernetes et l'exposer via un Service de type NodePort.

## Pré-requis techniques
- Java 17 ou 21 installé
- Maven installé
- Docker installé et en fonctionnement
- Minikube ou autre cluster Kubernetes local (kind, k3d, etc.)
- kubectl configuré pour accéder au cluster

Les exemples ci-dessous utilisent Minikube.

---

## Étape 1 – Création d'un petit projet Spring Boot

### 1. Structure minimale
Le projet Maven est déjà créé avec le groupe `com.example` et l'artifact `demo-k8s`.

### 2. Test local (optionnel)
Dans le dossier du projet :
```bash
mvn spring-boot:run
```

Puis appeler :
```bash
curl http://localhost:8080/api/hello
```

---

## Étape 2 – Création de l'image Docker

### 1. Construction du JAR
```bash
mvn clean package -DskipTests
```

Le JAR se trouve en général dans `target/demo-k8s-0.0.1-SNAPSHOT.jar`.

### 2. Dockerfile
Le fichier `Dockerfile` est déjà créé à la racine du projet.

### 3. Construction de l'image
Donner un nom à l'image, par exemple `demo-k8s:1.0.0` :
```bash
docker build -t demo-k8s:1.0.0 .
```

### 4. Test de l'image en local (optionnel)
```bash
docker run -p 8080:8080 demo-k8s:1.0.0
```

Puis :
```bash
curl http://localhost:8080/api/hello
```

---

## Étape 3 – Préparation de Minikube

### 1. Démarrage du cluster
```bash
minikube start
```

### 2. Utilisation de l'image Docker locale avec Minikube
Avec Minikube, une pratique simple consiste à construire l'image dans l'environnement Docker de Minikube :

**Linux/Mac (bash/zsh)** :
```bash
eval $(minikube docker-env)
docker build -t demo-k8s:1.0.0 .
```

**Windows (PowerShell)** :
```powershell
minikube docker-env | Invoke-Expression
docker build -t demo-k8s:1.0.0 .
```

À partir de ce moment, le cluster peut voir l'image `demo-k8s:1.0.0`.

---

## Étape 4 – Création d'un namespace dédié
Créer un namespace pour ce lab, par exemple `lab-k8s` :
```bash
kubectl create namespace lab-k8s
```

Vérification :
```bash
kubectl get namespaces
```

---

## Étape 5 – Manifest Kubernetes : Deployment

Le fichier `k8s-deployment.yaml` est déjà créé.

### Application du manifest
```bash
kubectl apply -f k8s-deployment.yaml
```

### Vérification des pods
```bash
kubectl get pods -n lab-k8s
kubectl describe deployment demo-k8s-deployment -n lab-k8s
```

**Remarque** : Le Deployment utilise une ConfigMap pour la variable d'environnement `APP_MESSAGE`. Assurez-vous d'appliquer la ConfigMap avant le Deployment (voir Étape 9).

---

## Étape 6 – Manifest Kubernetes : Service (NodePort)

Le fichier `k8s-service.yaml` est déjà créé.

### Application du Service
```bash
kubectl apply -f k8s-service.yaml
```

### Vérification
```bash
kubectl get svc -n lab-k8s
```

---

## Étape 7 – Test d'accès à l'API via Kubernetes

### 1. Récupération de l'IP du node Minikube
```bash
minikube ip
```

Supposons que l'IP retournée soit `192.168.49.2`.

### 2. Appel de l'API
Le service est exposé sur le port 30080 (défini dans le YAML) :
```bash
curl http://192.168.49.2:30080/api/hello
```

Une réponse en JSON est attendue, du type :
```json
{
  "message": "Hello from ConfigMap in Kubernetes",
  "status": "OK"
}
```

---

## Étape 8 – Observation et diagnostic

### 1. Liste des pods et services
```bash
kubectl get pods -n lab-k8s
kubectl get svc -n lab-k8s
```

### 2. Logs d'un pod
Récupérer le nom d'un pod, par exemple `demo-k8s-deployment-XXXXX` :
```bash
kubectl logs demo-k8s-deployment-XXXXX -n lab-k8s
```

### 3. Accès inside cluster (optionnel)
```bash
kubectl run curl-pod -n lab-k8s --image=alpine/curl -it -- sh
```

Dans le pod :
```bash
curl http://demo-k8s-service:8080/api/hello
```

---

## Étape 9 – Variante avec ConfigMap

Le fichier `k8s-configmap.yaml` est déjà créé.

### 1. Application de la ConfigMap
```bash
kubectl apply -f k8s-configmap.yaml
```

### 2. Vérification
Le Deployment est déjà configuré pour lire la ConfigMap via la variable d'environnement `APP_MESSAGE`.

### 3. Utilisation de APP_MESSAGE côté Spring Boot
Le contrôleur `HelloController` est déjà adapté pour utiliser la variable d'environnement `APP_MESSAGE` avec une valeur par défaut.

### 4. Redéploiement
Si vous modifiez la ConfigMap, vous pouvez redémarrer les pods pour prendre en compte les changements :
```bash
kubectl rollout restart deployment demo-k8s-deployment -n lab-k8s
```

---

## Étape 10 – Nettoyage du lab

Pour nettoyer le cluster :
```bash
kubectl delete -f k8s-service.yaml
kubectl delete -f k8s-deployment.yaml
kubectl delete -f k8s-configmap.yaml
kubectl delete namespace lab-k8s
```

Pour arrêter Minikube :
```bash
minikube stop
```

---

## Ordre d'exécution recommandé

1. **Construire le JAR** : `mvn clean package -DskipTests`
2. **Démarrer Minikube** : `minikube start`
3. **Configurer Docker pour Minikube** : `minikube docker-env | Invoke-Expression` (Windows) ou `eval $(minikube docker-env)` (Linux/Mac)
4. **Construire l'image Docker** : `docker build -t demo-k8s:1.0.0 .`
5. **Créer le namespace** : `kubectl create namespace lab-k8s`
6. **Appliquer la ConfigMap** : `kubectl apply -f k8s-configmap.yaml`
7. **Appliquer le Deployment** : `kubectl apply -f k8s-deployment.yaml`
8. **Appliquer le Service** : `kubectl apply -f k8s-service.yaml`
9. **Vérifier les pods** : `kubectl get pods -n lab-k8s`
10. **Tester l'API** : `curl http://$(minikube ip):30080/api/hello`

---

## Structure du projet

```
tp 33/
├── pom.xml
├── Dockerfile
├── k8s-deployment.yaml
├── k8s-service.yaml
├── k8s-configmap.yaml
├── README.md
└── src/
    └── main/
        ├── java/
        │   └── com/
        │       └── example/
        │           └── demok8s/
        │               ├── DemoK8sApplication.java
        │               └── api/
        │                   └── HelloController.java
        └── resources/
            └── application.properties
```

---

## Notes importantes

- Le Deployment est configuré avec 2 réplicas pour la haute disponibilité
- Les probes de readiness et liveness pointent vers `/api/hello` (pas besoin d'Actuator)
- Le Service NodePort expose l'application sur le port 30080
- La ConfigMap permet d'externaliser la configuration du message
- Le contrôleur utilise `@Value` pour injecter la variable d'environnement avec une valeur par défaut

