# 7. Despliegue de la aplicación Temperaturas

En este apartado se documenta el despliegue completo de la aplicación multicapa **Temperaturas** a partir de los manifiestos ubicados en [`ficheros/06_servicios/temperaturas/Solucion/`](../ficheros/06_servicios/temperaturas/Solucion/).

## 7.1 Arquitectura de la aplicación

La aplicación está dividida en dos capas desacopladas mediante Services:

- **Backend (`temperaturas-backend`)**:
  - `Deployment` ([`backend-deployment.yaml`](../ficheros/06_servicios/temperaturas/Solucion/backend-deployment.yaml)) con 1 réplica usando la imagen `iesgn/temperaturas_backend` y el puerto `5000/TCP` (`api-server`).
  - `Service` ([`backend-srv.yaml`](../ficheros/06_servicios/temperaturas/Solucion/backend-srv.yaml)) de tipo **`ClusterIP`**, accesible únicamente dentro del clúster a través del nombre DNS interno `temperaturas-backend:5000`.
- **Frontend (`temperaturas-frontend`)**:
  - `Deployment` ([`frontend-deployment.yaml`](../ficheros/06_servicios/temperaturas/Solucion/frontend-deployment.yaml)) con **3 réplicas** usando la imagen `iesgn/temperaturas_frontend` y el puerto `3000/TCP` (`http-server`).
  - `Service` ([`frontend-srv.yaml`](../ficheros/06_servicios/temperaturas/Solucion/frontend-srv.yaml)) de tipo **`NodePort`**, que expone el puerto `3000` hacia el exterior del clúster.
- **Ingress (`temperaturas`)**:
  - Regla de enrutamiento HTTP ([`ingress.1.yaml`](../ficheros/06_servicios/temperaturas/Solucion/ingress.1.yaml)) para el dominio `www.temperaturas.org` dirigida al servicio `temperaturas-frontend:3000`.

## 7.2 Despliegue de backend y frontend

Aplicamos primero los manifiestos del backend y después los del frontend:

```bash
cd ficheros/06_servicios/temperaturas/Solucion

kubectl apply -f backend-deployment.yaml
kubectl apply -f backend-srv.yaml
kubectl apply -f frontend-deployment.yaml
kubectl apply -f frontend-srv.yaml
```

Comprobamos que todos los Pods, ReplicaSets, Deployments y Services estén activos:

```bash
kubectl get all
```

Si algún Pod queda en estado `Pending`, se puede inspeccionar el motivo con:

```bash
kubectl describe pod <nombre-pod>
kubectl get nodes
```

## 7.3 Exposición con NodePort e Ingress

Para obtener la URL de acceso directo mediante `NodePort` en Minikube:

```bash
minikube service temperaturas-frontend --url
```

Para habilitar y comprobar el acceso mediante `Ingress` con el dominio `www.temperaturas.org`:

```bash
minikube addons enable ingress
kubectl apply -f ingress.1.yaml
kubectl get ingress
```

En el equipo local se puede asociar la IP de Minikube (`minikube ip`) en `/etc/hosts`:

```bash
echo "$(minikube ip) www.temperaturas.org" | sudo tee -a /etc/hosts
```

## Resumen de comandos

```bash
kubectl apply -f ficheros/06_servicios/temperaturas/Solucion/backend-deployment.yaml
kubectl apply -f ficheros/06_servicios/temperaturas/Solucion/backend-srv.yaml
kubectl apply -f ficheros/06_servicios/temperaturas/Solucion/frontend-deployment.yaml
kubectl apply -f ficheros/06_servicios/temperaturas/Solucion/frontend-srv.yaml
kubectl apply -f ficheros/06_servicios/temperaturas/Solucion/ingress.1.yaml
kubectl get all
kubectl get ingress
minikube service temperaturas-frontend --url
```
