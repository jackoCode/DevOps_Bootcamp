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

## Exercise 7

## Exercise 8
