# 5. Deployments

Un **Deployment** gestiona de forma declarativa los **ReplicaSets** y los **Pods**, permitiendo realizar despliegues controlados, escalado, actualizaciones progresivas (*rolling updates*) y reversiones (*rollbacks*) sin interrumpir el servicio.

## 5.1 Definición y despliegue de un Deployment

Ejemplo de manifiesto en [nginx-deployment.yaml](../ficheros/05_deployments/nginx-deployment.yaml):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deployment-nginx
  labels:
    app: nginx
spec:
  revisionHistoryLimit: 2
  strategy:
    type: RollingUpdate
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        name: contendor-nginx
        ports:
        - name: http
          containerPort: 80
```

| Campo | Descripción |
| --- | --- |
| `revisionHistoryLimit` | Número de ReplicaSets antiguos que se conservan para poder hacer *rollback*. |
| `strategy.type` | Estrategia de actualización del despliegue (`RollingUpdate` por defecto). |
| `replicas` | Número de réplicas de Pods que mantiene el Deployment. |
| `ports.containerPort` | Puerto en el que escucha el contenedor (`80`). |

Para desplegarlo, consultar los recursos generados, revisar los logs y ver el detalle completo del Deployment:

```bash
kubectl apply -f ../ficheros/05_deployments/nginx-deployment.yaml
kubectl get all
```

![Creación del Deployment deployment-nginx y listado de recursos](../img/captura-deployments.png)

```bash
kubectl logs deployments.apps/deployment-nginx
```

![Consulta de logs del Deployment deployment-nginx](../img/captura-deployments-2.png)

```bash
kubectl describe deployments.apps/deployment-nginx
```

![Descripción detallada del Deployment deployment-nginx](../img/captura-deployments-despliegue.png)

## 5.2 Despliegue de MediaWiki e historial de revisiones

En [mediawiki-deployment.yaml](../ficheros/05_deployments/mediawiki-deployment.yaml) se define un Deployment para desplegar `mediawiki:1.38.5`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mediawiki
  labels:
    app: mediawiki
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mediawiki
  template:
    metadata:
      labels:
        app: mediawiki
    spec:
      containers:
      - name: contenedor-mediawiki
        image: mediawiki:1.38.5
        ports:
        - containerPort: 80
```

Desplegamos MediaWiki, comprobamos los recursos y accedemos mediante `port-forward` al puerto `8087`:

```bash
kubectl apply -f ../ficheros/05_deployments/mediawiki-deployment.yaml
kubectl get all
kubectl port-forward deployment.apps/mediawiki 8087:80
```

![Despliegue del Deployment mediawiki y su ReplicaSet](../img/captura-deployment-mediawiki.png)

![Acceso web a MediaWiki 1.38.5 mediante port-forward](../img/captura-deployment-mediawiki-web.png)

Para registrar el motivo del cambio en el historial de revisiones del Deployment y consultarlo:

```bash
kubectl annotate deployments.apps/mediawiki kubernetes.io/change-cause="Primer despliegue. Desplegamos 1.38.5"
kubectl rollout history deployment.apps/mediawiki
```

![Anotación del motivo de cambio y consulta del historial de rollout](../img/captura-deployment-annotate.png)

## 5.3 Operaciones habituales con Deployments

```bash
kubectl get deployments
kubectl describe deployments.apps/<nombre>
kubectl rollout status deployment.apps/<nombre>
kubectl rollout history deployment.apps/<nombre>
kubectl rollout undo deployment.apps/<nombre>
```

| Comando | Descripción |
| --- | --- |
| `kubectl get deployments` | Lista los Deployments activos en el clúster. |
| `kubectl describe deployments.apps/<nombre>` | Muestra la configuración, estrategia de actualización y eventos. |
| `kubectl rollout status deployment.apps/<nombre>` | Consulta el estado de una actualización en curso. |
| `kubectl rollout history deployment.apps/<nombre>` | Muestra el historial de revisiones y sus anotaciones `CHANGE-CAUSE`. |
| `kubectl rollout undo deployment.apps/<nombre>` | Revierte el Deployment a la revisión anterior. |

## Resumen de comandos

```bash
kubectl apply -f ../ficheros/05_deployments/nginx-deployment.yaml
kubectl apply -f ../ficheros/05_deployments/mediawiki-deployment.yaml
kubectl get all
kubectl logs deployments.apps/deployment-nginx
kubectl describe deployments.apps/deployment-nginx
kubectl port-forward deployment.apps/mediawiki 8087:80
kubectl annotate deployments.apps/mediawiki kubernetes.io/change-cause="Primer despliegue. Desplegamos 1.38.5"
kubectl rollout history deployment.apps/mediawiki
```
