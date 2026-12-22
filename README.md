# Francisco López Pizano

## Kubernetes

> Prácticas y documentación de despliegue de cargas en **Kubernetes** con **Minikube** y `kubectl` (Pods, ReplicaSets, Deployments, Services e Ingress).

### Prerrequisitos

- `minikube` y `kubectl` instalados en el entorno de pruebas.
- Driver de virtualización o contenedores operativo (`docker`, `kvm2` o `virtualbox`).

### Esquema de infraestructura y servicios

**Leyenda:** 🟣 Importante · 🟠 Acceso externo (`NodePort` / `Ingress`) · 🔵 Aislamiento interno (`ClusterIP`)

```text
Clúster Kubernetes (Minikube)
└── 🟣 Plano de control y nodos (kubectl)
    ├── Workloads                                      -> Pods, ReplicaSets y Deployments (nginx, mediawiki, redis, guestbook)
    ├── 🟠 Exposición externa (NodePort / Ingress)     -> Acceso HTTP/HTTPS a frontend y aplicaciones
    └── 🔵 Servicios internos (ClusterIP + DNS)        -> Comunicación privada entre frontend y BBDD (MariaDB / Redis / MongoDB)
```

### Índice de contenido

1. [Introducción](puntos/01_introduccion.md)
2. [Instalación de Minikube y kubectl](puntos/02_instalacion.md)
3. [Pods](puntos/03_pods.md)
4. [ReplicaSets](puntos/04_replicasets.md)
5. [Deployments](puntos/05_deployments.md)
6. [Servicios e Ingress](puntos/06_servicios.md)
7. [Despliegue de la aplicación Temperaturas](puntos/07_despliegue.md)
8. [Despliegue de aplicaciones con Helm](puntos/08_helm.md)
9. [Resolución de problemas en Minikube (Docker y nftables)](puntos/09_resolucion_problemas.md)

### Uso rápido

```bash
# Iniciar clúster local y aplicar un manifiesto de ejemplo
minikube start
kubectl apply -f ficheros/03_pods/pod.yaml
kubectl get pods
```

### Licencia

Este proyecto se distribuye bajo la licencia **GNU General Public License v3.0 (GPL-3.0)**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
