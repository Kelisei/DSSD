# 13 — APÉNDICE A: COMPARATIVAS TRANSVERSALES Y HOMÓNIMOS (págs. 55-57)

## A.1 TECNOLOGÍAS DE COMUNICACIÓN (completa)

| Tecnología | Qué es | Mensaje | Contrato | Transporte | Interacción |
|---|---|---|---|---|---|
| RPC (→1.2.6) | llamada remota que se ve local | parámetros serializados por stub | — | — | sincrónica; necesita compañero |
| MOM (→1.2.6) | mensajes en colas | cualquier tipo; persistente | — | colas | asincrónica; no necesita compañero |
| SOAP [R] (→4.2.7) | protocolo de mensajes XML, similar a RPC | solo XML | WSDL | HTTP, JMS, FTP, etc. | invoca operaciones |
| REST [R] (→4.2.11) | arquitectura de recursos con URI | XML, JSON, texto | no necesita | HTTP | sin estado; GET, POST, PUT, DELETE |
| GraphQL (→4.2.12) | lenguaje de consulta + entorno de ejecución | campos que pide el cliente | schema tipado | — | 1 endpoint; query, mutation, subscription |
| gRPC (→10.2.2) | framework RPC alto rendimiento | binario (Protobuf) | .proto previo y obligatorio | HTTP/2 | unario y streaming |
| MCP (→10.2.8) | protocolo entre apps IA y datos/herramientas | JSON-RPC 2.0 | descubierto en handshake | stdio o HTTP con SSE | request, response, notification |
- Cuándo conviene: REST → APIs públicas y velocidad bajo estrés; GraphQL → cliente elige campos; gRPC → entre servicios de backend. MOM vs RPC en detalle: 1.3.

## A.2 SIGLAS DE LA GESTIÓN POR PROCESOS

| Sigla | Qué es | Para qué |
|---|---|---|
| BPM (→2.2.5) | disciplina y metodología | gestionar procesos en todo su ciclo de vida |
| BPMN (→2.2.7) | notación estándar (OMG) | diagramar el proceso |
| BPMS (→2.2.8) | software/suite, como Bonita | convertir modelo en proceso ejecutable y gestionarlo |
| BPEL [R] (→12.2.3) | lenguaje de ejecución XML (OASIS) | ejecutar proceso sobre servicios web |
| BAM [R] (→7.2.2) | monitoreo en tiempo real | indicadores clave durante ejecución: el PRESENTE |
| BI [R] (→7.2.4) | análisis de datos históricos | analizar el PASADO |
- BPMN modela y BPEL ejecuta. Data mining mira el FUTURO.

## A.3 MISMO TÉRMINO, DISTINTO SIGNIFICADO (8)

| Término | En un tema | En otro tema |
|---|---|---|
| Orquestación | proceso central coordina servicios web (→12.2.2) | Kubernetes despliega y escala contenedores (→8.2.5) |
| Servicio | pieza funcional de SOA (→4.2.3) | Service de Kubernetes: pods con IP estable (→8.2.9) |
| Trigger | acción SQL ante INSERT/UPDATE/DELETE (→6.2.3) | evento que inicia job de Jenkins (→8.2.3) |
| Cliente | proceso que pide servicios e inicia diálogo (→1.2.3) | intermediario del host MCP, unido a 1 solo servidor (→10.2.9) |
| Deshacer | ROLLBACK de transacción ACID (→6.2.5) | compensación en procesos BPEL de larga duración (→12.2.8) |
| Escalado horizontal | C/S: agregar clientes; vertical, servidor más potente (→1.2.3) | agregar pods con HPA (→8.2.9); natural en NoSQL, complicado en SQL (→6.3) |
| Nodo | máquina que ejecuta pods (→8.2.6) | nodo de cada organización en 4 esquinas (→11.2.9) |
| Instancia | caso de un proceso (→2.2.4) | VM en ejecución en IaaS (→5.2.11) |

## CLAVE PARCIAL:
- A.1: SOAP solo XML; REST XML/JSON/texto; gRPC binario HTTP/2; MCP JSON-RPC 2.0.
- A.2: BPMN modela, BPEL ejecuta, BAM presente, BI pasado, data mining futuro.
- A.3: no confundir servicio SOA vs Service K8s; trigger SQL vs trigger Jenkins; deshacer ACID vs compensación BPEL; nodo K8s vs nodo 4 esquinas; instancia proceso vs VM.
