# 08 — TEMA 8: KUBERNETES Y JENKINS (págs. 35-38)

## 8.1 IDEA CENTRAL
- Jenkins automatiza ciclo de vida del desarrollo (build, test, despliegue); motor CI/CD de DevOps.
- Kubernetes orquesta contenedores: despliega, escala y administra apps en cluster desde estado deseado declarado.

## 8.2.1 DEVOPS, CI Y CD
- DevOps: integra desarrollo (Dev) y operaciones (Ops) para automatizar entrega de apps.
- CI (Continuous Integration): automatizar y monitorear build y test para asegurar calidad temprano.
- CD (Continuous Delivery): automatizar despliegue a entornos, de desarrollo a producción.

## 8.2.2 JENKINS: QUÉ ES
- Jenkins: servidor de automatización open source, en Java; orquesta cada etapa del ciclo de vida; motor central CI/CD.
- Fortalezas: plugins, multiplataforma.
- Nodos/agentes: máquinas remotas que distribuyen construcciones y ejecutan tareas en paralelo.

## 8.2.3 CONCEPTOS BÁSICOS Y TIPOS DE JOBS
- Job (proyecto): tarea configurable; define pasos, como receta.
- Build: cada ejecución de job, con estado, número, tiempo.
- Workspace: directorio de trabajo del job. Console Output: log detallado del build.
- SCM (Source Code Management): dónde reside código fuente (ej. Git).
- Trigger: evento que inicia job (push a Git, horario).
- Tipos: estilo libre (pasos a mano); pipeline (CI/CD como código); Maven/Gradle (Java); folder (jerarquía de jobs); organization folder (crea jobs por repositorio).
- Vistas: filtran jobs por criterio.

## 8.2.4 PIPELINE COMO CÓDIGO (JENKINSFILE)
- Pipeline: todo CI/CD como código, versionable y reproducible; conviene para tareas complejas/largas que estilo libre no resuelve.
- Jenkinsfile: archivo con código del pipeline, versionado en repositorio. Estructura: pipeline, stages (etapas), steps.
- Step: unidad básica de ejecución; acción específica.
- Parámetros: valores que da el usuario al ejecutar (string, choice, boolean, password, etc.); personalizan build sin cambiar configuración.
- Variables de entorno: las crea Jenkins en cada build (BUILD_NUMBER, JOB_NAME, WORKSPACE); públicas → NUNCA datos sensibles.
- Credenciales: almacenamiento seguro de contraseñas, tokens, claves; pipeline las referencia por ID. Globales (todos los jobs) o de sistema (solo uso interno Jenkins): principio de menor privilegio.

## 8.2.5 KUBERNETES: QUÉ ES
- Kubernetes: open source de orquestación de contenedores; automatiza despliegue, escalamiento y administración; liberado por Google en 2014.
- Configuración declarativa: simplicidad de PaaS + flexibilidad de IaaS (→5.2.5).
- NO compite con Docker: Docker empaqueta y distribuye contenedores; Kubernetes los implementa, administra y escala. Docker = 1 de varios runtimes.

## 8.2.6 CONCEPTOS BASE
- Cluster: recursos administrados como uno solo.
- Nodo: máquina de trabajo virtual o física (antes minion); gestionada por plano de control (antes máster).
- Pod: grupo lógico de contenedores de 1 app + recursos compartidos; efímero.
- Namespace: cluster virtual dentro del físico (ej. 1 por entorno).

## 8.2.7 ARQUITECTURA: PLANO DE CONTROL Y NODOS
- Plano de control (decisiones globales, responde a eventos):
  - kube-apiserver: expone API; frontend del plano.
  - etcd: almacén clave-valor consistente y distribuido; toda la info del cluster.
  - kube-scheduler: asigna nodo a cada pod nuevo.
  - kube-controller-manager: ejecuta controladores.
  - cloud-controller-manager: controladores que interactúan con proveedor cloud.
- Componentes de nodo (mantienen pods funcionando):
  - kubelet: agente que asegura contenedores de cada pod corriendo.
  - kube-proxy: proxy de red; comunica pods dentro y fuera del cluster.
  - Runtime de contenedores: Docker, containerd, cri-o o cualquier CRI (Container Runtime Interface).

## 8.2.8 MODELO DECLARATIVO: OBJETOS Y ESTADO DESEADO
- Objetos: entidades de la API que describen estado deseado (apps, imágenes, réplicas, red); plano de control actúa hasta estado actual = deseado.
- Objetos básicos: Pod, Service, Volume, Namespace. Controladores: ReplicaSet, Deployment, StatefulSet, DaemonSet, Job.
- Archivos YAML; se aplican con kubectl apply.

## 8.2.9 OBJETOS CLAVE: DEPLOYMENT, SERVICE, INGRESS, HPA
- Deployment: forma declarativa de instanciar pods + ReplicaSet; mínimo: nombre, imagen, cantidad pods.
- Service: conjunto lógico de pods + política de acceso; pods efímeros → nombre e IP estable; reparte tráfico.
- Ingress: acceso externo, generalmente HTTP, a servicio interno; lo implementa controlador de Ingress.
- HPA (HorizontalPodAutoscaler): ajusta cantidad de pods de un Deployment según métricas (CPU, memoria, personalizadas).

## 8.2.10 HERRAMIENTAS: KUBECTL Y MICROK8S
- kubectl: CLI para gestionar cluster mediante API.
- MicroK8s: distribución liviana de Kubernetes, de Canonical; propuesta por cátedra.

## 8.3 COMPARACIONES

| Criterio | Jenkins | Docker | Kubernetes |
|---|---|---|---|
| Qué automatiza | build, test, despliegue (CI/CD) | empaquetado en imagen | despliegue, escalamiento, administración en cluster |

Exposición de un Service:

| Service | Alcance | Acceso |
|---|---|---|
| ClusterIP (default) | solo dentro del cluster | IP interna estable |
| NodePort | fuera del cluster, conociendo IP del nodo | IP-del-nodo:puerto estático |
| Ingress | exterior, generalmente HTTP | URL externa con balanceo y SSL/TLS |

## 8.4 CLAVE PARCIAL:
- CI = build y test; CD = despliegue a entornos.
- Parámetros: los da el usuario. Variables de entorno: las crea Jenkins y son públicas. Secretos: en credenciales, por ID.
- Kubernetes NO reemplaza a Docker. "Máster" y "minion" = nombres viejos de plano de control y nodo.
- Deployment = controlador, NO objeto básico. NodePort sale afuera solo con IP del nodo; acceso externo = Ingress.
- Kubernetes orquesta contenedores, NO servicios como BPEL (→A.3).

## CRUCE AP. C (T8)
- NodePort: responder sale afuera SOLO con IP del nodo; acceso externo = Ingress (K8s-27 se contradice al pie).
