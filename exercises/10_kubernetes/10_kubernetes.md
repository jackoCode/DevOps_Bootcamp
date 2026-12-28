# Kubernetes

Repository for this exercise: https://gitlab.com/jackoCodes/10-kubernetes-exercises#

## Exercise 1

```bash
minikube start
```

## Exercise 2

```bash
helm repo add bitnami http://charts.bitnami.com/bitnami
helm install my-release bitnami/mysql -f mysql-chart-values-minikube.yaml
```

## Exercise 3

1. Build Java app with Gradle (make sure build.gradle file is correct).
2. Build Docker image.
3. Create secret for Docker Hub.

```bash
kubectl apply -f db-secret.yaml
kubectl apply -f db-config.yaml
kubectl apply -f java-app.yaml
```

## Exercise 4

```bash
kubectl apply -f phpmyadmin.yaml
```

## Exercise 5

```bash
minikube addons enable ingress
```

## Exercise 6

- Set host name to *my-java-app.com* in the java-app-ingress.yaml file.
- Add *my-java-app.com* to /etc/hosts.
- Create ingress ```kubectl apply -f java-app-ingress.yaml```.
- Run ```minikube tunnel```.

## Exercise 7

```bash
kubectl port-forward svc/phpmyadmin-service 8081:8081
```

## Exercise 8

- ```helm create java-app```
- Create *db-config.yaml, db-secret.yaml, java-app-deployment.yaml, java-app-ingress.yaml, java-app-service.yaml*
- Create new value file *values-override.yaml*
- Set default values in *values.yaml*

**Dry run**
```bash
helm install my-cool-java-app java-app -f java-app/values-override.yaml --dry-run --debug
```

**Install**
```bash
helm install my-cool-java-app java-app -f java-app/values-override.yaml
```