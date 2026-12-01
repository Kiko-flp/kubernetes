# 4. ReplicaSets

Un **ReplicaSet** garantiza que un número determinado de réplicas idénticas de un Pod estén ejecutándose en todo momento. Si un Pod falla o se elimina, el ReplicaSet crea uno nuevo automáticamente.

## 4.1 Definición y funcionamiento de un ReplicaSet

Ejemplo de manifiesto en [nginx-rs.yaml.original](../ficheros/04_replicasets/nginx-rs.yaml.original):

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-nginx
spec:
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
          name: contenedor-nginx
```

| Campo | Descripción |
| --- | --- |
| `replicas` | Número de Pods idénticos que debe mantener activos el ReplicaSet. |
| `selector.matchLabels` | Etiquetas que identifican los Pods gestionados por el ReplicaSet. |
| `template` | Plantilla utilizada para crear los nuevos Pods cuando faltan réplicas. |

Para desplegar el ReplicaSet, comprobar los recursos y redirigir el puerto hacia uno de sus Pods:

```bash
kubectl apply -f ../ficheros/04_replicasets/nginx-rs.yaml
kubectl get all
kubectl port-forward pod/replicaset-nginx-mw9jj 8087:80
```

![Creación del ReplicaSet y port-forward hacia uno de sus Pods](../img/captura-replicasets.png)

Para inspeccionar la configuración, selector y estado de las réplicas del ReplicaSet:

```bash
kubectl describe replicasets.apps/replicaset-nginx
```

![Detalles del ReplicaSet con kubectl describe](../img/captura-replicasets-2.png)

Si eliminamos manualmente uno de los Pods gestionados por el ReplicaSet, Kubernetes crea uno nuevo automáticamente para mantener el número de réplicas deseado (`2`):

```bash
kubectl delete pod/replicaset-nginx-zlzrw
kubectl get all
```

![Recreación automática de un Pod eliminado en el ReplicaSet](../img/captura-replicasets-3.png)

## 4.2 Práctica: ReplicaSet personalizado y escalado

En [tarea4.yaml](../ficheros/04_replicasets/tarea4.yaml) se define el ReplicaSet `replicaset-kikomola` con 3 réplicas de la imagen `iesgn/test_web:latest`:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-kikomola
spec:
  replicas: 3
  selector:
    matchLabels:
      app: kikowe
  template:
    metadata:
      labels:
        app: kikowe
    spec:
      containers:
        - image: iesgn/test_web:latest
          name: contenedor-kikomola
```

Desplegamos el manifiesto y comprobamos que se crean los 3 Pods:

```bash
kubectl apply -f ../ficheros/04_replicasets/tarea4.yaml
kubectl get all
```

![Manifiesto tarea4.yaml y despliegue del ReplicaSet replicaset-kikomola](../img/tarea4-1.png)

Redirigimos el puerto local `8087` al puerto `80` de uno de los Pods y verificamos la página web en el navegador:

```bash
kubectl port-forward pod/replicaset-kikomola-bq6js 8087:80
```

![Comprobación en el navegador mediante port-forward](../img/tarea4-2.png)

Eliminamos uno de los Pods y comprobamos que el ReplicaSet vuelve a levantar un nuevo Pod automáticamente:

```bash
kubectl delete pod/replicaset-kikomola-x86k7
kubectl get all
```

![Eliminación y recreación automática de un Pod en replicaset-kikomola](../img/tarea4-3.png)

Escalamos el ReplicaSet a 15 réplicas y finalmente lo eliminamos junto con sus Pods:

```bash
kubectl scale replicaset.apps/replicaset-kikomola --replicas=15
kubectl get all
kubectl delete replicasets.apps/replicaset-kikomola
kubectl get all
```

![Escalado del ReplicaSet a 15 réplicas](../img/tarea4-4.png)

![Eliminación del ReplicaSet replicaset-kikomola](../img/tarea4-5.png)

## Resumen de comandos

```bash
kubectl apply -f ../ficheros/04_replicasets/tarea4.yaml
kubectl get all
kubectl describe replicasets.apps/replicaset-nginx
kubectl port-forward pod/replicaset-kikomola-bq6js 8087:80
kubectl delete pod/replicaset-kikomola-x86k7
kubectl scale replicaset.apps/replicaset-kikomola --replicas=15
kubectl delete replicasets.apps/replicaset-kikomola
```
