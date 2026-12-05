# 02 — TEMA 2: PROCESOS DE NEGOCIO (págs. 7-13)

## 2.1 IDEA CENTRAL
- Organización se gestiona por procesos que atraviesan áreas, no por áreas funcionales aisladas.
- BPM = disciplina que modela, ejecuta, monitorea y mejora en ciclo de mejora continua.
- BPMN = notación. BPMS = software que convierte modelo en proceso ejecutable.

## 2.2.1 PROCESO Y PROCESO DE NEGOCIO
- Proceso: ordenamiento específico de actividades en tiempo y lugar, con principio y final, entradas y salidas identificadas.
- Proceso de negocio (Weske) [R]: conjunto de actividades en coordinación en ambiente organizacional y técnico que alcanzan objetivo del negocio. Representa 1 única organización, pero puede interactuar con otras.
- Relación básica: actor ejecuta actividad; actividad usa y genera recursos y logra objetivo.

## 2.2.2 ORIENTACIÓN A PROCESOS vs FUNCIONES

| Orientada a funciones | Orientada a procesos |
|---|---|
| roles/responsabilidades por áreas | roles/responsabilidades por procesos |
| sin visibilidad clara del proceso entre áreas | visibilidad de principio a fin |
| costos por centros de costo de áreas | costos por pasos del proceso: facilita ABM (Activity Based Management) |
| se pierde valor del proceso al priorizar eficiencia de cada área | eficacia sin perder eficiencia; genera valor al cliente |

- Beneficios organización: efectividad, eficiencia, consistencia, prerrequisitos, productividad, ahorro, calidad.
- Beneficios analista: desarrollo más ágil, identificación de errores, mayor abstracción, independencia de plataformas, trazabilidad.

## 2.2.3 ELEMENTOS DE UN PROCESO
- Elementos: mapa y diagrama, actores y propietario, reglas de negocio, indicadores (eficacia, eficiencia, rastros de tiempo), subprocesos.
- Mapa de proceso: representación gráfica de la organización según su funcionamiento.
- Diagrama de proceso: detalle de actividades, eventos, secuencias y resultados.
- BPD (Business Process Diagram), 5 elementos básicos: flujos entrada/salida (eventos y resultados), actividades, secuencias, puntos de decisión, participantes.
- Propietario: persona/área responsable; responsabilidades en varias fases del ciclo de vida.
- Reglas de negocio: cómo opera la organización para cumplir objetivos; se aplican en varios pasos; se definen separadas del proceso.

## 2.2.4 DEFINICIÓN, INSTANCIA Y ARCHIVO [R]
- Definición (diagrama): template del proceso; base para crear instancias.
- Instancia (caso): versión ejecutable, "copia viva" de la definición; caso concreto; se compone de instancias de actividades.
- Archivo: instancias/casos ya finalizados.
- 1 definición → muchas instancias, 1 por caso iniciado.

## 2.2.5 BPM
- BPM (Business Process Management): disciplina con mecanismos para análisis, diseño, implementación y monitoreo de procesos de cualquier organización.
- Parte de que cada producto resulta de un conjunto de actividades. Objetivo: representar proceso + actividades + restricciones de ejecución.

## 2.2.6 CICLO DE VIDA
- Ciclo cerrado de mejora continua, sin punto de finalización.

| Paso | Ciclo clásico (gira alrededor de mejora continua) | Ciclo Weske (gira alrededor de administración) |
|---|---|---|
| 1 | Definición: cometido, describir gráficamente, evaluar antes de implementar | Análisis y diseño: identificar, revisar, validar, representar en modelo |
| 2 | Medida: información de indicadores durante ejecución | Configuración: implementar políticas y reglas de negocio |
| 3 | Análisis: comportamiento según objetivos e indicadores [R] | Promulgación: "publicar" proceso para ejecutar instancias; requiere BPMS |
| 4 | Mejora: mejorar según rendimiento real | Evaluación: evaluar y simular cambios con registros de ejecución |
| 5 | Control: controlar ejecución interviniendo por eficiencia y eficacia | — |

- Weske: 4 fases alrededor de la administración (fase ligada al software que soporta el ciclo).
- Etapas trabajo metodología BPM [R]: 1) procesos identificados (modelización, arquitectura empresarial, independiente del software); 2) automatizados y orquestados (workflow, integración, reglas); 3) monitorizados y bajo control (cuadro de mando, BAM, BI). Ciclo: identificar→automatizar→monitorear→analizar.

## 2.2.7 BPMN: ELEMENTOS DE LA NOTACIÓN
- BPMN (Business Process Model and Notation): notación estándar de BPM, definida por OMG; semántica específica para diagramar procesos.
- Eventos = acciones a lo largo del flujo:
  - Inicio (inicia instancia): tradicional (default), mensaje, temporizador, señal, múltiple. Solo 1 inicio tradicional por diagrama.
  - Intermedio (hito): mensaje (envía), temporizador (pausa hasta plazo), señal (espera o emite).
  - Fin (termina flujo): básico (termina instancia), mensaje, señal (otro proceso puede recibirla), terminación (finaliza todas las instancias activas). NO hay fin por temporizador.
- Actividades:
  - Tarea: unidad indivisible. Usuario (actor interactúa con sistema), manual (persona sin sistema), automática (script/software independiente).
  - Subproceso: unidad divisible; sucesión de actividades que internamente funciona como proceso.
- Compuertas: evalúan condiciones que cambian flujo.

| Compuerta | Símbolo | Comportamiento |
|---|---|---|
| Exclusiva | rombo con X | 1 sola rama; no más de 1 camino verdadero |
| Inclusiva | rombo con círculo | todas las ramas verdaderas, 1 o más |
| Paralela | rombo con + | dispara varios flujos simultáneos |
- Pools y lanes: quién hace qué y propietario; pool = organización, lane = departamento.

## 2.2.8 BPMS
- BPMS (Business Process Management System): software para representar y coordinar actividades; convierte modelo en proceso ejecutable.
- Suite que gestiona todas las fases del ciclo. Ejemplos: IBM WebSphere, Bonita, Bizagi.
- Componentes: motor de orquestación (secuencia de actividades); análisis y BI (info en tiempo real); motor de reglas (políticas y decisiones); repositorio (componentes/recursos reutilizables); simulación y optimización (comparar diseños); integración (con otros sistemas).
- Aporte: automatiza ciclo de vida; adhiere a estándares (BPMN); ejecuta el modelo con BPEL (→12.2.3); monitorea en tiempo real con BAM (→7.2.2). Servidor de procesos dirige el ESB (→12.2.1).

## 2.2.9 BONITA COMO BPMS [R]
- Capas: 1) aplicaciones de usuario (gestionar tareas, monitorear); 2) API (BAM, usuarios, tareas, procesos); 3) contenedor de servicios (transacciones, historial, identidad, persistencia); 4) motor de ejecución sobre BD.
- Conector: componente NO estándar; extiende comportamiento y semántica; + conectividad con sistemas existentes.
- Conectores predefinidos (ej. REST: 1 definición por método HTTP) mapean respuesta a variables del proceso. Nuevos = clase Java que implementa interfaz Connector.
- API REST: cliente usa REST+JSON sobre HTTP contra Web API del motor; login/endpoints en 9.2.4.

## 2.3 COMPARACIONES
- BPM, BPMN, BPMS, BPEL, BAM y BI frente a frente: tabla A.2 (archivo 13).

## 2.4 CLAVE PARCIAL:
- Proceso de negocio (Weske): representa 1 única organización, que puede interactuar con otras.
- Definición = template; instancia = copia viva/caso; archivo = instancias finalizadas.
- Clásico: 5 fases alrededor de mejora continua, MEJORA ANTES QUE CONTROL. Weske: 4 fases alrededor de administración; promulgación requiere BPMS.
- Reglas de negocio separadas del proceso; las ejecuta motor de reglas del BPMS.
- Compuerta exclusiva: 1 camino; inclusiva: 1 o más; paralela: todos a la vez.
- 1 solo inicio tradicional por diagrama; no existe fin por temporizador. Conectores Bonita NO son estándar BPMN.

## CRUCE AP. C (T2)
- Sigla BPMN: responder Business Process Model and Notation (Bonita 5 dice Management).
- Orden ciclo clásico: responder MEJORA, DESPUÉS CONTROL (Bazán p.20 al revés).
- Elementos BPD: responder CINCO, con secuencias (Bazán p.10 dice cuatro).
