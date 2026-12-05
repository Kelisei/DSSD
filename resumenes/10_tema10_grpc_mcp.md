# 10 — TEMA 10: gRPC Y MCP (págs. 41-46)

## 10.1 IDEA CENTRAL
- gRPC: framework RPC para microservicios en distintos lenguajes; contrato Protocol Buffers, mensajes binarios, HTTP/2.
- MCP (Model Context Protocol): protocolo abierto que estandariza cómo app de IA se conecta con datos/herramientas externas; usa JSON-RPC 2.0.

## 10.2.1 CÓMO FUNCIONA UNA LLAMADA RPC
- RPC: llamar función remota como local (→1.2.6); middleware específico del servicio (→1.2.5).
- Stub: representación local del servidor; cliente interactúa con él; empaqueta datos para red.
- Pasos: stub cliente empaqueta parámetros → biblioteca RPC envía mensaje → stub servidor desempaqueta → servidor ejecuta → resultado vuelve por mismo camino.

## 10.2.2 gRPC: DEFINICIÓN Y CARACTERÍSTICAS
- gRPC: framework RPC open source, alto rendimiento, para microservicios y apps distribuidas; creado por Google (2015); gobernado por CNCF (Cloud Native Computing Foundation).
- Características: Protocol Buffers como IDL + serialización binaria; HTTP/2 (varias solicitudes en 1 conexión TCP, menos latencia); 4 patrones de comunicación (10.2.5); TLS integrado; generación de código cliente (stub) y servidor en varios lenguajes; contratos fuertemente tipados entre sistemas políglotas.
- Limitación: menos adecuado para APIs públicas.

## 10.2.3 PROTOCOL BUFFERS Y ARCHIVO .proto
- Protocol Buffers (Protobuf): mecanismo fuertemente tipado; IDL agnóstico del lenguaje + serialización binaria de datos estructurados.
- .proto: message (análogo struct C) y service con métodos rpc.
- Número de campo (tag): entero único de cada campo; en binario viaja el NÚMERO, no el nombre → mensaje más chico. Tag != valor.
- Cada método recibe 1 solo tipo de mensaje y devuelve 1 solo. stream = flujo; repeated = lista de 0 o más.
- protoc + plugin gRPC genera stub cliente y esqueleto servidor.
- Ejemplo: `rpc ObtenerEstudiante (PeticionLegajo) returns (Estudiante);` unario; `returns (stream Estudiante)` server-streaming; `int32 legajo = 1;` → 1 = tag, NO valor.

## 10.2.4 HTTP/2 Y ENCUADRE DE MENSAJES
- Canal: conexión TCP persistente con servidor sobre HTTP/2; dentro, varios flujos bidireccionales independientes en paralelo.
- Encuadre: encabezado de 5 bytes antes de cada mensaje (1 byte indica si comprimido; 4 bytes = tamaño) para extraerlo sin buscar delimitadores.

## 10.2.5 LOS 4 PATRONES DE COMUNICACIÓN

| Patrón | Cliente envía | Servidor responde |
|---|---|---|
| RPC unario (simple) | 1 petición | 1 respuesta |
| Server-streaming | 1 petición | flujo continuo de respuestas |
| Client-streaming | flujo continuo de peticiones | 1 única respuesta, al final |
| Streaming bidireccional | 1 flujo | 1 flujo; ambos independientes y simultáneos |

## 10.2.6 SERVIDOR Y CLIENTE
- Pueden estar en lenguajes distintos (Go y Java en ejemplo); solo comparten .proto; cliente crea canal y llama al stub.

## 10.2.7 MOTIVACIÓN MCP: LLM, RAG Y LÍMITES
- LLM (Large Language Model): modelo probabilístico entrenado con gigabytes de texto; arquitectura Transformer.
- Límites LLM: conocimiento congelado (estático); ventana de contexto limitada sin memoria persistente; incapacidad de acción (pasivo, solo describe); alucinaciones (coherentes pero falsas).
- RAG (Generación Aumentada por Recuperación): LLM + búsqueda en fuentes externas para info actualizada. Límite: información estática; no interactúa con otros sistemas.

## 10.2.8 PROBLEMA N×M Y ESTÁNDAR MCP
- N×M: sin estándar, conectar N modelos IA con M sistemas exige N×M integraciones manuales.
- Inyectar archivos OpenAPI en instrucciones NO sirve: llenan contexto, suben costo, confunden modelo.
- MCP: protocolo abierto que estandariza comunicación bidireccional entre apps IA y fuentes de datos/herramientas para dar contexto a LLM; reduce a N+M.
- Desarrollado por Anthropic (noviembre 2024). Analogía: puerto USB-C para todo.

## 10.2.9 ARQUITECTURA: HOST, CLIENTE, SERVIDOR
- Host (anfitrión): app de IA donde vive LLM; crea y coordina varios clientes.
- Cliente: intermediario dentro del host; traduce al estándar MCP; gestiona sesión con EXACTAMENTE 1 servidor (1:1).
- Servidor: adaptador liviano (wrapper), local o remoto; expone recursos, herramientas y prompts.
- Qué entender: cada cliente habla con 1 solo servidor; el servidor accede a sistemas reales.

## 10.2.10 HANDSHAKE Y PRIMITIVAS
- Al iniciar sesión: handshake de descubrimiento; servidor informa capacidades.

| Primitiva | Qué es | Ejemplos |
|---|---|---|
| Resources | datos pasivos estilo URI que IA lee (contexto) | logs, tablas |
| Tools | funciones activas parametrizadas que modifican sistemas (efectos secundarios) | POST requests, escrituras SQL |
| Prompts | plantillas/flujos predefinidos en servidor que guían al modelo | templates parametrizados |

## 10.2.11 CAPA DE DATOS Y CAPA DE TRANSPORTE
- MCP separa QUÉ se transmite (datos) de CÓMO (transporte).
- Capa de datos: mensajes con JSON-RPC 2.0 (serialización para llamadas a procedimientos remotos).

| Tipo de mensaje | Identificador | Función |
|---|---|---|
| Request | obligatorio | cliente-servidor; espera respuesta |
| Response | no lo indica la slide | devuelve resultado u objeto de error |
| Notification | no lleva | unidireccional; informa evento sin esperar respuesta |

| Transporte | Cómo funciona | Para qué |
|---|---|---|
| Stdio | stdin/stdout entre subprocesos; síncrono | local, misma máquina |
| Streamable HTTP con SSE (también "SSE/HTTP POST") | POST del cliente; respuesta asíncrona por SSE (Server-Sent Events) | remoto; la nube |

## 10.2.12 TOPOLOGÍAS DISTRIBUIDAS
- Local-Local (stdio); Local-Cloud (SSE/HTTP, servidores SaaS); Cloud-Cloud (todo en contenedores administrados).

## 10.2.13 BENEFICIOS Y SEGURIDAD
- Beneficios: descubrimiento bajo demanda (esquema de herramienta solo cuando hace falta); optimización de tokens; bajo acoplamiento (N+M); densidad semántica.
- Riesgo: inyección de prompts indirecta (XPIA) y ejecución de código malicioso.
- Human-in-the-Loop (HITL): estándar intercepta llamadas críticas a Tools (borrar, enviar, alterar BD) y exige autorización del usuario.
- Roots (raíces de acceso): host limita al servidor a recursos autorizados (menor privilegio).
- Auditoría transparente: JSON-RPC estándar → acciones registradas y auditables.

## 10.3 COMPARACIONES
- gRPC, REST, GraphQL y MCP: tabla A.1 (archivo 13).
- gRPC vs REST (→4.2.11): binario sobre HTTP/2 vs JSON sobre HTTP/1.x; contrato previo obligatorio vs OpenAPI/Swagger (suele agregarse después); streaming nativo vs petición-respuesta. REST más conocido para APIs públicas; gRPC soporte primitivo en navegadores.
- gRPC vs GraphQL (→4.2.12): gRPC = contrato fijo por método; GraphQL = cliente elige campos.

## 10.4 CLAVE PARCIAL:
- Server-streaming: 1 petición, muchas respuestas. Client-streaming: muchas peticiones, 1 respuesta.
- En .proto, número de campo = tag binario, NO valor; cada método recibe 1 mensaje y devuelve 1.
- RAG no alcanza: estático y no actúa. MCP pasa de N×M a N+M.
- 1 host, varios clientes; cada cliente 1 solo servidor (1:1). Resources se leen, Tools actúan, Prompts guían.
- Notification: sin identificador ni respuesta. Siempre JSON-RPC 2.0; solo cambia transporte.
- Seguridad: amenaza = XPIA; HITL confirma Tools críticas; Roots aplica menor privilegio.

## CRUCE AP. C (T10)
- Human-in-the-Loop: responder OBLIGATORIO (MCP-7 dice "suelen"; MCP-12 exige).
