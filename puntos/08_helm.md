# 8. Despliegue de aplicaciones con Helm

**Helm** es el gestor de paquetes de Kubernetes. Permite instalar, actualizar y desinstalar aplicaciones complejas empaquetadas en **Charts** (conjuntos de plantillas YAML parametrizables) sin tener que escribir todos los manifiestos manualmente.

## 8.1 Instalación de Helm

Se ha utilizado el script oficial de instalación guardado en [`ficheros/07_helm/get_helm.sh`](../ficheros/07_helm/get_helm.sh):

```bash
curl -fsSL -o ficheros/07_helm/get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 ficheros/07_helm/get_helm.sh
./ficheros/07_helm/get_helm.sh
helm version
```

## 8.2 Añadir el repositorio de Bitnami

Añadimos el repositorio oficial de charts de **Bitnami** y actualizamos el índice local:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm repo list
```

## 8.3 Despliegue de WordPress con Helm

Desplegamos el chart `bitnami/wordpress` (versión del chart `34.2.16`, aplicación WordPress `7.2.0`) bajo el nombre de release **`mi-wordpress`**, configurando el servicio como `NodePort` y definiendo las credenciales de administración para el entorno de pruebas:

```bash
helm install mi-wordpress bitnami/wordpress \
  --set service.type=NodePort \
  --set wordpressUsername=admin \
  --set wordpressPassword=Practica123
```

Este despliegue crea automáticamente:
- El `Deployment` de WordPress (`mi-wordpress`) y su `Service` `NodePort` (`80:30770/TCP`, `443:30951/TCP`).
- El `StatefulSet` de base de datos MariaDB (`mi-wordpress-mariadb`) junto a sus servicios `ClusterIP` y `Headless` en el puerto `3306/TCP`.

## 8.4 Verificación y acceso

Comprobamos el estado de la release y de los recursos generados en el clúster:

```bash
helm list
helm get values mi-wordpress
kubectl get all
```

Obtenemos la URL de acceso en Minikube:

```bash
minikube service mi-wordpress --url
```

En la siguiente captura se muestra WordPress funcionando a través del puerto `NodePort` (`http://192.168.49.2:30770`):

![WordPress desplegado con Helm en Minikube](../img/captura-helm-wordpres.png)

## 8.5 Eliminación de la release

Para desinstalar completamente la aplicación desplegada con Helm:

```bash
helm uninstall mi-wordpress
```

## Resumen de comandos

```bash
chmod 700 ficheros/07_helm/get_helm.sh && ./ficheros/07_helm/get_helm.sh
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install mi-wordpress bitnami/wordpress --set service.type=NodePort --set wordpressUsername=admin --set wordpressPassword=Practica123
helm list
helm get values mi-wordpress
kubectl get all
minikube service mi-wordpress --url
helm uninstall mi-wordpress
```
