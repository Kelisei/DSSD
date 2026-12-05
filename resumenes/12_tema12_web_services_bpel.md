# 12 — TEMA 12: WEB SERVICES Y BPEL (págs. 50-55)

## 12.1 IDEA CENTRAL
- Con SOA, lógica del proceso deja de estar embebida en cada app: servidor de procesos orquesta servicios independientes por ESB (rutea, convierte, transforma).
- Composición centralizada = orquestación; entre pares = coreografía.
- BPEL = lenguaje XML que ejecuta procesos sobre servicios web.

## 12.2.1 ESB Y SERVIDOR DE PROCESOS [R]
- Apps tradicionales: todos los pasos de transacción dentro de la app, conexiones punto a punto (→1.2.8).
- Con SOA: app de procesos inicia transacción; ESB provee mensajería, transformación de datos, enrutamiento inteligente.
- ESB (Enterprise Service Bus): infraestructura de alta interoperabilidad entre servicios en contexto distribuido. 4 funciones:
  - Ruteo: encamina mensajes entre servicios.
  - Conversión de protocolos: traduce protocolo de transporte entre solicitante y servicio.
  - Transformación: adapta formato de mensajes.
  - Manejo de eventos: gestiona eventos de negocio de fuentes diversas.
- Servidor de procesos (motor de procesos): donde procesos están definidos y gestionados; DIRIGE el ESB.
- Gestiona y orquesta solicitudes, a través del ESB, hacia servicios independientes para completar procesos.
- Usa flujos de procesos para representar interdependencias entre apps.
- Ejemplo de motor: Bonita (→2.2.9).

## 12.2.2 ORQUESTACIÓN Y COREOGRAFÍA
- Orquestación: proceso central toma control de servicios web y coordina ejecución de operaciones. Orquestador conoce detalle de todas las tareas; servicios no se invocan entre sí sin control.
- Se construye en 2 pasos: 1) publicar servicios; 2) orquestarlos.
- Coreografía: NO hay coordinador central; cada servicio sabe cuándo ejecutar y con quién interactuar. Participantes conocen lógica, operaciones, mensajes y cuándo ejecutarse.
- Control "declarativo": solo especifica interacciones permitidas entre pares; proceso definido implícitamente. Corresponde a procesos interorganizacionales (requieren contratos entre partes).
- Qué entender: orquestación → todas las invocaciones salen del coordinador y vuelven a él; coreografía → cada servicio invoca al siguiente.

## 12.2.3 BPEL [R]
- BPEL (Business Process Execution Language): lenguaje XML; soporta tecnología de web services (SOAP, WSDL, UDDI).
- Proceso BPEL determina orden de invocación, con condición, iteración y asignación de variables como cualquier lenguaje, pero orientado a control de procesos.
- Pensado para orquestar, pero también implementa coreografías: 1 proceso por cada par que interactúa, con interacción válida.
- Estándar: WS-BPEL 2.0, mantenido por OASIS; sucesor de BPEL4WS.
- BPEL4People: extensión que incorpora tareas humanas en orquestación.
- BPMN modela y BPEL ejecuta: BPMN se diseñó para ilustrar procesos y mapearlos a lenguajes de ejecución como BPEL (→2.2.7).

## 12.2.4 TIPOS DE PROCESOS BPEL

| Tipo | Qué define | ¿Ejecutable? |
|---|---|---|
| Proceso ejecutable | detalles exactos del proceso de negocio | sí, por motor de ejecución |
| Protocolo de negocio abstracto | solo intercambio de mensajes entre partes, sin detalles internos | no |
- Ejecutable sirve para orquestar; abstracto describe interacciones entre partes, como coreografía.

## 12.2.5 ESTRUCTURA DE UN PROCESO BPEL
- Partes:
  - import: documentos WSDL de todos los servicios usados.
  - partnerLinks: servicios participantes, roles y su partnerLinkType.
  - variables: estado del proceso (mensajes recibidos/enviados); tipo messageType (WSDL), type (simple XML) o element (XML).
  - sequence: lógica del proceso (receive, invoke, assign, etc.).
- Todo proceso tiene al menos 1 partner link cliente (el que lo invoca) y normalmente al menos 1 al que invoca.
- partnerLinkType: relación entre 2 servicios con rol de cada uno; cada rol especifica exactamente 1 portType WSDL. Extensión de WSDL definida por BPEL → se declara en el WSDL.
- partnerLink: elemento BPEL 2.0 declarado en archivo del proceso (.bpel); usa un partnerLinkType.

## 12.2.6 ACTIVIDADES
- Actividad: cada paso de proceso BPEL; primitivas y estructuradas.
- Primitivas: invoke (invocar servicio; síncrono request-response o asíncrono one-way); receive (esperar solicitud de cliente); reply (respuesta sincrónica a un receive, mismo partnerLink/portType/operación); assign (manipular datos); throw (declarar errores/excepciones); wait (esperar tiempo); terminate (terminar proceso).
- Estructuradas (combinan primitivas): sequence (secuencial); flow (paralelo); switch (selector múltiple; condicional sobre siguiente actividad); while (itera); pick (selecciona camino; como receive puede esperar mensaje; a diferencia de switch, elige por primer evento: mensaje o plazo); scope (delimita alcance de grupo); faulthandler (trata excepciones).

## 12.2.7 EXPOSICIÓN E INVOCACIÓN
- Procesos BPEL se exponen a clientes como servicios web, con su propio WSDL; por eso orquestación "constituye un servicio en sí misma".
- Para comenzar, cliente invoca 1 operación, normalmente única: 1 solo punto de entrada.
- Cada invocación genera nueva instancia (→2.2.4); operaciones de ciclo de vida: suspender, continuar, terminar.
- Puede ser síncrono o asíncrono (12.3). Si usa servicios web asíncronos, normalmente también es asíncrono.

## 12.2.8 BPEL vs LENGUAJES DE PROGRAMACIÓN
- Portable: se ejecuta sobre distintos motores; importante en B2B (Business to Business).
- Diseñado para procesos: ejecuta eficientemente procesos de larga duración (minutos, horas, días).
- Permite "deshacer" actividades previas con manejadores de alcance indicado en el proceso. = LRT (Long-Running Transactions).
- Ese "deshacer" = compensación: revierte lo hecho; NO rollback ACID (6.2.5).

## 12.3 COMPARACIONES
Orquestación vs coreografía:

| Criterio | Orquestación | Coreografía |
|---|---|---|
| Objetivo | componer servicios para proceso dentro de 1 organización | componer servicios para colaboración entre organizaciones |
| Modelo | jerárquico, pregunta-respuesta | peer-to-peer |
| Enfoque | componer servicios y orden de ejecución | definir cómo colaboran múltiples partes para transacción de negocio |
| Fundamento | constituye un servicio en sí misma | define interacción del negocio |
| Control | 1 proceso central coordinador | sin coordinador; cada participante conoce la lógica |

Síncrono vs asíncrono:

| Criterio | Síncrono | Asíncrono |
|---|---|---|
| Cliente | espera bloqueado hasta fin | sigue trabajando; recibe resultado por callback |
| Recepción pedido | receive o pick | receive o pick |
| Devolución resultado | reply | invoke al cliente, que retorna a su port type |
| Interfaz WSDL | mensajes input y output | 2 port types: invocación inicial + respuesta |
| Conviene | resultados en poco tiempo | procesos que consumen mucho tiempo |

## 12.4 CLAVE PARCIAL:
- Servidor de procesos DIRIGE el ESB, no al revés.
- Funciones ESB: ruteo, conversión de protocolos, transformación, manejo de eventos. Portabilidad y seguridad son del libro 2017, NO de las slides.
- Orquestación: centralizada, dentro de 1 organización; constituye servicio en sí misma. Coreografía: peer-to-peer, entre organizaciones.
- BPEL = XML, mantenido por OASIS (BPMN = OMG). BPMN modela; BPEL ejecuta.
- Protocolo de negocio abstracto NO es ejecutable. partnerLinkType va en WSDL; partnerLink en .bpel.
- throw y terminate son primitivas, aunque 1 slide las llama estructuradas. Síncrono devuelve con reply; asíncrono con invoke al cliente.

## CRUCE AP. C (T12)
- throw/terminate: responder PRIMITIVAS (T12-12 y Bazán p.38 dicen estructuradas).
- Condicional: responder SWITCH (código T12-18 usa bpel:if; WS-BPEL 2.0 usa if/exit, aclaración).
- Funciones ESB: responder LAS 4 de las slides (libro p.77 agrega portabilidad y seguridad).
