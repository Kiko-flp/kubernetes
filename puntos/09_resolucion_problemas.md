# 9. Resolución de problemas en Minikube (Docker y nftables)

Durante la puesta en marcha del clúster con `--driver=docker` en Ubuntu 26.04 surgieron dos problemas encadenados de red que impedían arrancar Minikube y descargar imágenes dentro del clúster.

## 9.1 Error al iniciar Minikube: `iptables: No chain/target/match by that name`

### Síntoma

Al ejecutar `minikube start --driver=docker`, Docker falló al programar la regla DNAT para el contenedor de Minikube y en el segundo intento devolvió un error de direcciones del contenedor:

```text
Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint minikube (...): Unable to enable DNAT rule: (iptables failed: iptables --wait -t nat -A DOCKER -p tcp -d 127.0.0.1 --dport 32768 -j DNAT --to-destination 192.168.49.2:22 ! -i br-e7d20e50ec75: iptables: No chain/target/match by that name.)
...
❌ Saliendo por un error GUEST_PROVISION: error provisioning guest: Failed to start host: container addresses should have 2 values, got 1 values: []
```

### Causa

La cadena `DOCKER` en la tabla `nat` de `iptables` no existía en ese momento (habitual tras recargar un cortafuegos o desajustes en las reglas de red después de arrancar el servicio Docker), dejando el contenedor `minikube` en un estado inconsistente.

### Solución

Reiniciar el servicio de Docker para regenerar sus cadenas de `iptables`, eliminar el perfil dañado de Minikube y volver a crearlo:

```bash
sudo systemctl restart docker
sudo iptables -t nat -L DOCKER
minikube delete
minikube start --driver=docker
```

---

## 9.2 Pods en `Pending` (`NotReady`), `kindnet` en `ImagePullBackOff` y bloqueo en `nftables`

### Síntoma

Tras arrancar Minikube, los Pods desplegados permanecían en estado **`Pending`**:

```text
Warning  FailedScheduling  default-scheduler  0/1 nodes are available: 1 node(s) had untolerated taint(s).
```

Al revisar el nodo y los Pods del sistema (`kube-system`):
- `kubectl get nodes` mostraba el nodo `minikube` en estado **`NotReady`** con el mensaje `container runtime network not ready: NetworkReady=false reason:NetworkPluginNotReady message:Network plugin returns error: cni plugin not initialized`.
- `kubectl get pods -n kube-system` mostraba `kindnet` en **`ImagePullBackOff`** por timeouts al descargar su imagen (`dial tcp ...:443: i/o timeout`).

### Diagnóstico

1. El host tenía salida directa a internet sin proxy (`curl -I https://registry-1.docker.io/v2/` devolvía `HTTP/2 401`), `net.ipv4.ip_forward = 1` y `ufw` estaba inactivo.
2. En `iptables -L DOCKER-FORWARD -n -v` entraban paquetes desde la interfaz puente de Minikube (`br-...`), pero en `iptables -t nat -L POSTROUTING -n -v` llegaban **0 paquetes** al `MASQUERADE`.
3. Al inspeccionar `sudo nft list ruleset`, se detectó una tabla **`table inet filter`** con la cadena **`forward`** vacía y política **`policy drop;`**:

```nft
table inet filter {
    chain forward {
        type filter hook forward priority filter; policy drop;
    }
}
```

Esta política bloqueaba todo el tráfico reenviado desde las interfaces puente de Docker (`docker0` y `br-*`) antes de que saliera a internet.

### Solución

Permitir el tráfico establecido/relacionado y el reenvío desde las interfaces puente de Docker y Minikube en `inet filter forward`:

```bash
sudo nft add rule inet filter forward ct state established,related accept
sudo nft add rule inet filter forward iifname "docker0" accept
sudo nft add rule inet filter forward iifname "br-*" accept
```

### Verificación

Comprobar que los contenedores ya resuelven DNS y tienen salida HTTPS, y que `kindnet` y el nodo pasan a estar operativos:

```bash
docker run --rm alpine wget -T 5 -S --spider https://registry-1.docker.io/v2/
kubectl get pods -n kube-system
kubectl get nodes
```

> **Nota:** Para que el cambio persista tras reiniciar el equipo, estas reglas deben añadirse dentro del bloque `chain forward` en `/etc/nftables.conf`.

## Resumen de comandos

```bash
sudo systemctl restart docker
minikube delete && minikube start --driver=docker
kubectl describe node minikube
kubectl get pods -n kube-system
sudo nft list ruleset
sudo nft add rule inet filter forward ct state established,related accept
sudo nft add rule inet filter forward iifname "docker0" accept
sudo nft add rule inet filter forward iifname "br-*" accept
```
