# 07 — TEMA 7: BAM Y BI (págs. 32-35)

## 7.1 IDEA CENTRAL
- BAM (Business Activity Monitoring): monitoreo de gestión por procesos; recopila, analiza y muestra en tiempo real datos de actividades para decidir rápido y corregir durante ejecución.
- Se apoya en métricas y KPI alineados a estrategia. BI analiza el pasado.

## 7.2.1 MONITOREO DENTRO DE BPM
- BAM, BI y cuadro de mando = etapa 3 de metodología BPM, "procesos monitorizados y bajo control" (→2.2.6); dan info para analizar según indicadores.

## 7.2.2 BAM
- BAM: recopilación, organización, análisis y visualización de datos en tiempo real de actividades ejecutadas en proceso de negocio.
- Bajo BPMS: entrega en tiempo real indicadores clave; soporte de mejora continua; define indicadores estándar basados en promedios de ejecución sobre actividades activas.
- Beneficios: decisión rápida; identificar/resolver problemas durante ejecución; nuevas estrategias; reducir costos de operación; mejorar desempeño.
- También simula en fase de definición: evaluar escenarios, calcular indicadores, detectar cuellos de botella y tiempos de espera.
- Convergencia de 3 tecnologías: inteligencia de negocios operacional + integración de aplicaciones en tiempo real + administración del negocio.

## 7.2.3 COMPONENTES Y FUNCIONALIDAD
- Componentes: eventos del negocio, actividades del negocio, métricas (sobre actividad), KPI (nivel de proceso).
- Funcionalidad: captura instantánea de datos, visualización, notificaciones automáticas, generación de reportes.

## 7.2.4 BI, DATA WAREHOUSE Y DATA MINING [R]
- BI: análisis de datos históricos para apoyar decisiones. Cátedra: PASADO, apoyada en data warehouse y herramientas de análisis.
- Data warehouse (DW): datos orientados a un ámbito, integrados, NO volátiles y variables en el tiempo; ayuda a decisiones.
- Data mining: búsqueda de patrones en grandes volúmenes para anticipar comportamientos. Cátedra: FUTURO.
- Qué entender: BI = ¿qué pasó?; BAM = ¿qué está pasando?; data mining = ¿qué va a pasar? BI y BAM comparten DW y análisis; BAM sobre presente.

## 7.2.5 MÉTRICAS E INDICADORES CLAVE (KPI)
- Métrica: medición operativa; en BAM sobre 1 actividad; mide 1 instancia del proceso. Optimizar procesos exige conocerlos y llevar métricas.
- KPI (Key Performance Indicator): parte clave de objetivo medible (ej. costo de producir pieza); a nivel de proceso; ligado a estrategia: mueve organización a metas.
- Al elaborarlo: decidir qué info mostrar, diseñar métricas y alertas; si KPI cruza umbrales, persona debe actuar.
- Todo proceso se mide en 4 dimensiones: costo, calidad, tiempo, satisfacción del cliente (sincronía con requisitos).

## 7.2.6 DEFINICIÓN DE KPI: SMART
- Specific: qué lograr; acotar qué, por qué, quién, dónde, con qué.
- Measurable: muestra progreso; definir qué alcanzar y cada cuánto medir.
- Attainable: con recursos disponibles.
- Relevant: contribuye al éxito, importante para negocio.
- Time-bound: realizable en tiempo indicado.

## 7.2.7 CRITERIOS DE CALIDAD DE UN KPI
- Selectividad o importancia, simplicidad, representatividad, indagación, comparabilidad, estabilidad, relación costo-efectividad.
- Extra: sencillo y claro; fácil y rápido de elaborar; pertinente y adaptado.

## 7.3 COMPARACIONES
- BI, BAM y data mining: figura 7.2.4 (línea de tiempo pasado/presente/futuro). Siglas de gestión por procesos: tabla A.2 (archivo 13).

## 7.4 CLAVE PARCIAL:
- Línea de tiempo [R]: BI = pasado; BAM = presente; data mining = futuro.
- BAM, BI y cuadro de mando = etapa 3 (monitorización), NO automatización.
- Componentes de BAM (eventos, actividades, métricas, KPI) != funcionalidad (captura, visualización, notificaciones, reportes).
- Métrica sobre 1 actividad; KPI a nivel de proceso y ligado a estrategia.
- BAM no solo monitorea: también simula en fase de definición.
- SMART de cátedra: Attainable y Relevant, NO "realista".

## CRUCE AP. C (T7)
- BI y tiempo real: responder T7-12 [R]: BI = pasado; BAM = presente; "BI en tiempo real" = BI operacional que converge en BAM.
- Alcance de métrica: responder métrica = actividad o instancia; KPI = proceso.
