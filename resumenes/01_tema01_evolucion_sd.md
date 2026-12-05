# 01 — MAPA DE LA MATERIA + TEMA 1: EVOLUCIÓN SD

## MAPA
- Hilo: componentes independientes cooperan por red; usuario ve 1 solo sistema.
- Comunicación: middleware oculta red (→1.2.5). Formas: RPC+MOM (T1), SQL (6), SOAP+REST (4), gRPC+MCP (10).
- Servicios→procesos: SOA expone servicios (4); servidor de procesos orquesta por ESB y BPEL ejecuta (12); BPM modela/gestiona en BPMS Bonita (2); BAM monitorea KPI (7); app propia consulta API Bonita (9).
- Infraestructura: cloud (5); Jenkins+Kubernetes (8).
- Entre organizaciones: EDI (11). Trabajo integrador: fases, Scrum, Gantt (3).
- Qué entender [R]: abajo apps existentes; medio ESB con adaptadores; arriba procesos que orquestan servicios y se monitorean.
- Orden lectura 1→12. Flecha (→) = dónde se explica.
- Convenciones: (R)=clase repaso; (aclaración)=no está en material; (→4.2.7)=sección.

## 1.1 IDEA CENTRAL
- Programas enteros en 1 computadora → componentes que cooperan por red; usuario ve 1 sistema.
- Cada etapa resuelve límite de anterior. Hilo común: middleware oculta red y heterogeneidad.

## 1.2.1 QUÉ ES UN SD
- SD (Tanenbaum): colección computadoras independientes; usuarios perciben 1 único sistema coherente. Foco: visión usuario.
- SD (Coulouris): componentes en computadoras conectadas en red se comunican/coordinan SOLO por paso de mensajes. Foco: mecanismo; no memoria compartida.

## 1.2.2 SEIS ETAPAS [R]

| Etapa | Idea central | Límite que deja |
|---|---|---|
| 1. Aplicación monolítica | todo en 1 pieza de código y 1 computadora (años 70) | rigidez |
| 2. Arquitectura distribuida en 2 y N capas | separar cliente/servidor; después capas intermedias | desbalanceo y complejidad |
| 3. Arquitecturas distribuidas con objetos (CORBA) | objetos invocados remoto por bus | mecanismo complejo |
| 4. Integración de aplicaciones | conectar apps existentes | arquitectura accidental |
| 5. SOA | capacidades expuestas como servicios | falta coordinarlos según negocio |
| 6. Procesos de negocio | procesos que orquestan servicios | — |

## 1.2.3 DEL MONOLÍTICO A CLIENTE/SERVIDOR
- Monolítico: 1 pieza resuelve interfaz+acceso datos+lógica; 1 computadora con terminales de caracteres.
- 1er paso: separar componentes: datos con DBMS (DataBase Management System) ~1980; interfaz con GUI ~1990.
- C/S: procesos servidores proveen servicios/recursos; clientes los solicitan. Surge en 90 para aprovechar PC.
- 2 capas: cliente = interfaz + lógica aplicación; servidor = DBMS. Cliente envía SQL, recibe conjunto resultado.
- Características: servicio; recursos compartidos (servidor regula); protocolos asimétricos (muchos a uno, cliente inicia, servidor pasivo); transparencia ubicación; intercambios por mensajes (débil acoplamiento, pregunta-respuesta); encapsulamiento (servidor cambia sin afectar clientes si mantiene interfaz); escalabilidad (horizontal=agregar clientes; vertical=servidor más potente); integridad (datos y servicios centralizados, más fáciles proteger).
- Variantes por lo que administra: file server (archivos en bloques de registros, más primitivo); database server (SQL sueltas, devuelve solo datos pedidos); transaction server (procedimiento remoto agrupa SQL como transacción atómica, 1 pedido/1 respuesta); groupware server (info semiestructurada: texto, imágenes, correo, flujos de tareas); object server (clientes/servidores son objetos, comunican por ORB).
- Ventajas: poder PC a menor costo; procesamiento cerca de datos; facilita GUI; sistemas abiertos; diseño modular.
- Desventajas: desbalanceo → cuellos de botella; desarrollo y herramientas más complejos.
- Seguridad nivel C2: no confiar en SO de red ni en red. 3 servicios: autenticación (soy quien digo ser), autorización (solo uso permitido), auditoría (qué hice).

## 1.2.4 ARQUITECTURA EN N CAPAS
- Capa media entre cliente y datos, plataforma propia, lógica de negocio; 1 o varios servidores.
- Capas: presentación (cliente), lógica negocio (servidores aplicación), acceso datos (servidor BD).
- Resuelve desbalanceo y mejora escalabilidad; + tráfico de red y complejidad de desarrollo.

## 1.2.5 MIDDLEWARE
- Middleware: software desde porción cliente que invoca servicio, pasa por transmisión red, hasta devolución resultado. Objetivo: computadoras independientes = sistema único.
- 2 clases [R]: general (transporte y red); específico del servicio (RPC, SQL, Web Services, MOM).
- Componente corre en cliente y servidor; 3 categorías: SO de red, protocolo de transporte, específico del servicio.
- Niveles arquitectura distribuida: aplicación, SO distribuido, manejo local, sistema de comunicación. Middleware entre aplicaciones y plataforma (SO+hardware).

## 1.2.6 SOCKETS, RPC Y MOM
- Socket: canal entre 2 computadoras sobre TCP, identificado por IP y puerto. Programador resuelve representación datos, errores, direcciones.
- RPC (Remote Procedure Call): middleware específico; llamar procedimiento remoto = llamar subrutina local. Nace 1984. Sincrónico.
- Stub en cada extremo empaqueta/desempaqueta parámetros (→10.2.1).
- Características RPC: pasaje parámetros (sin memoria compartida, por copia, no referencia); binding (vincular cliente-servidor que escucha en ubicación conocida); tratamiento excepciones (red o extremos); transparencia representación datos (marshaling/serialización a formato común).
- RMI: RPC aplicado a objetos, Java.
- MOM: apps comunican poniendo mensajes de cualquier tipo en colas. Oculta red; programas no hablan sincrónicamente.

## 1.2.7 CORBA
- CORBA: estándar OMG (Object Management Group) para interoperar objetos de distintas plataformas y lenguajes.
- IDL: define interfaces = contrato con clientes.
- ORB: bus de objetos; comunica sin importar ubicación.
- Base de web services; comunicación más compleja que RPC y MOM.

## 1.2.8 INTEGRACIÓN DE APLICACIONES
- Punto a punto: cada sistema directo con cada otro → arquitectura accidental: síncrona, grano fino, no escalable, cara de mantener.
- Arquitectura accidental: construida caso por caso, sin diseño de conjunto.
- Adaptadores: cada sistema → adaptador → hub (concentrador); no necesitan mismo lenguaje.
- Bus/mediador: broker (agente mensajes) con reglas, colas, publicador/suscriptor; saca lógica de integración de las apps.
- Los 3 siguen siendo arquitectura accidental → motiva SOA. Comparación en 1.3.

## 1.2.9 SOA Y PROCESOS DE NEGOCIO
- SOA organiza capacidades como servicios (→4.2.1); procesos de negocio los orquestan (→12.2.2). Figura de capas en mapa de materia.

## 1.3 COMPARACIONES
MOM vs RPC:

| Característica | MOM | RPC |
|---|---|---|
| Metáfora | oficina postal | teléfono |
| Relación temporal | asincrónica: distinto tiempo | sincrónica: se esperan |
| Secuencia | sin secuencia fija | servidores antes que clientes |
| Estilo | cola | call/return |
| Datos persistentes | sí | no |
| Compañero disponible | no hace falta | hace falta |
| Balanceo de carga | cola FIFO o prioridades | requiere monitor de TP |
| Soporte transaccional | sí (algunos productos) | no (requiere RPC transaccional) |
| Filtrado de mensajes | sí | no |
| Performance | baja | alta |
| Procesamiento asincrónico | sí (colas y triggers) | limitado (hilos y trucos) |

Integración:

| Criterio | Punto a punto | Adaptadores | Bus o mediador |
|---|---|---|---|
| Centro | ninguno: todos con todos | hub | broker con colas |
| Lógica de integración | en cada conexión | en los adaptadores | en reglas del broker |
| Desventaja | no escalable, mantenimiento caro | complejidad en cada adaptador | reglas difíciles de mantener |

## 1.4 CLAVE PARCIAL:
- "Único sistema coherente" = Tanenbaum; "solo paso de mensajes" = Coulouris.
- Son 6 etapas [R], no 5: la 6.ª es procesos de negocio.
- En C/S inicia siempre el cliente. Escalar horizontal = agregar clientes; vertical = servidor más potente.
- Database server recibe SQL suelto; transaction server, procedimiento remoto que agrupa SQL como transacción.
- "SO distribuido" y "manejo local" son niveles de arquitectura, no categorías del componente middleware.
- RPC nace 1984; integración punto a punto es de grano fino.

## CRUCE AP. C (T1)
- Grano punto a punto: responder FINO (libro p.30 dice grueso).
- Origen RPC: responder 1984 (libro p.21 dice década del 60).
- Etapas: responder SEIS (T1-2 dice cinco; repaso 3 dice seis).
- Escalabilidad: horizontal=agregar clientes; vertical=servidor más potente (libro p.26 y pp.42/57 invertidos).
