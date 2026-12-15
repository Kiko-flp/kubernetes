# 6. Servicios e Ingress

Un **Service** actúa como intermediario estable frente a los **Deployments** y sus **Pods** (cuyas IPs son efímeras), permitiendo:
- Exponer aplicaciones tanto internamente dentro del clúster como hacia el exterior.
- Balancear automáticamente el tráfico entre todos los Pods que coincidan con su `selector`.

## 6.1 NodePort

El tipo `NodePort` expone el servicio en un puerto estático de cada nodo del clúster (rango `30000-32767`), redirigiendo las peticiones al `targetPort` de los Pods seleccionados.

Ejemplo con [`nginx-deployment.yaml`](../ficheros/06_servicios/nginx-deployment.yaml) y [`nginx-srv.yaml`](../ficheros/06_servicios/nginx-srv.yaml):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  type: NodePort
  ports:
  - name: service-http
    port: 80
    targetPort: http
  selector:
    app: nginx
```

Despliegue y obtención de la URL de acceso en Minikube:

```bash
kubectl apply -f ../ficheros/06_servicios/nginx-deployment.yaml
kubectl apply -f ../ficheros/06_servicios/nginx-srv.yaml
kubectl get svc nginx
minikube service nginx --url
```

## 6.2 ClusterIP

El tipo `ClusterIP` (valor por defecto) asigna una IP virtual accesible **únicamente desde dentro del clúster**, ideal para bases de datos y servicios internos.

- **`targetPort`**: indica el puerto (o nombre de puerto) del contenedor al que apunta el servicio (`db-port` en `mariadb`).
- **`selector`**: selecciona las etiquetas de los Pods (`app: mariadb`) para realizar el balanceo entre réplicas.

Ejemplo con [`mariadb-deployment.yaml`](../ficheros/06_servicios/mariadb-deployment.yaml) y [`mariadb-srv.yaml`](../ficheros/06_servicios/mariadb-srv.yaml):

```bash
kubectl apply -f ../ficheros/06_servicios/mariadb-deployment.yaml
kubectl apply -f ../ficheros/06_servicios/mariadb-srv.yaml
kubectl get svc mariadb
kubectl describe svc mariadb
```

![Servicio ClusterIP de MariaDB en Kubernetes](../img/captura-servicios-clusterip.png)

## 6.3 Resolución DNS interna y pruebas con `dnsutils`

Cada Service creado en Kubernetes registra automáticamente un nombre DNS interno (`<nombre-servicio>.<namespace>.svc.cluster.local`).

> **Nota:** Si el pod de pruebas `busybox` da problemas de resolución DNS en el clúster, se recomienda utilizar `dnsutils`:

```bash
kubectl exec -it dnsutils -- nslookup mariadb
```

## 6.4 Aplicaciones multicapa e Ingress

En [`ficheros/06_servicios/`](../ficheros/06_servicios/) se incluyen tres escenarios completos que combinan `Deployment`, `ClusterIP`, `NodePort` e `Ingress` (reglas HTTP/HTTPS por nombre de host):

- **Temperaturas** ([`temperaturas/`](../ficheros/06_servicios/temperaturas/)): arquitectura frontend (`3000/TCP`) + backend (`5000/TCP`) con servicios `ClusterIP` e `Ingress`.
- **Guestbook** ([`Tarea 6.2`](../ficheros/06_servicios/Tarea%206.2.-%20Despliegue%20y%20acceso%20de%20la%20aplicacion%20Guestbook/)): despliegue completo de `redis` + `guestbook` conectados mediante `redis-srv.yaml`, `guestbook-srv.yaml` e `ingress.yaml`.
- **Let's Chat (voluntaria)** ([`Tarea 6.3`](../ficheros/06_servicios/Tarea%206.3.-VOLUNTARIA/)): aplicación `letschat` conectada a `mongodb` mediante sus respectivos Services e `Ingress`.

Para habilitar el controlador Ingress en Minikube:

```bash
minikube addons enable ingress
kubectl get ingress
```

## Resumen de comandos

```bash
kubectl apply -f ../ficheros/06_servicios/nginx-deployment.yaml
kubectl apply -f ../ficheros/06_servicios/nginx-srv.yaml
kubectl apply -f ../ficheros/06_servicios/mariadb-deployment.yaml
kubectl apply -f ../ficheros/06_servicios/mariadb-srv.yaml
kubectl get svc,endpoints,ingress
minikube service nginx --url
kubectl exec -it dnsutils -- nslookup mariadb
```
