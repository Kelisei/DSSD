# 05 — TEMA 5: CLOUD Y SEGURIDAD EN CLOUD (págs. 21-26)

## 5.1 IDEA CENTRAL
- Cloud: acceso ubicuo y bajo demanda a servicios TIC por Internet; ajusta capacidad a demanda variable.
- NIST lo resume en modelo 5-3-4.
- Seguridad se analiza en red, host y aplicación: cloud agrava amenazas existentes, NO las causa.

## 5.2.1 PROBLEMA E IDEA
- Problema: dimensionar servidores para servicios estacionales, eventos masivos, juegos online; capacidad fija → recursos sobran o faltan.
- Aprovisionamiento bajo demanda: consumir lo necesario, pagar por lo consumido (pay-per-use).
- Primeros proveedores: grandes empresas de Internet abren infraestructuras privadas, pago por uso.

## 5.2.2 TECNOLOGÍAS BASE Y VIRTUALIZACIÓN
- Cloud NO es tecnología nueva: paradigma de uso que combina SOA+web services (→4.2.1), grid computing y virtualización.
- Virtualización: capa VMM (Virtual Machine Monitor) entre SO alojado y hardware; varias VM sobre mismos servidores físicos.
- + resource pooling, disponibilidad, despliegue rápido, reconfiguración "en caliente", mejor uso hardware.
- - más difícil de conceptualizar, ligera pérdida de rendimiento.

## 5.2.3 DEFINICIONES Y MODELO 5-3-4
- Cloud (NIST, National Institute of Standards and Technology): modelo de acceso ubicuo, conveniente y bajo demanda por red a conjunto compartido de recursos configurables (redes, servidores, almacenamiento, apps, servicios), aprovisionados/liberados rápido con mínimo esfuerzo de gestión o interacción con proveedor.
- ENISA (European Network and Information Security Agency): modelo de servicio bajo demanda para prestar TI, a menudo con virtualización. 6 atributos: alta abstracción; escalabilidad; prestación casi instantánea; recursos compartidos; pago por uso; gestión programática (ej. API).
- Modelo 5-3-4 (NIST): 5 características esenciales + 3 modelos de servicio + 4 modelos de despliegue.

## 5.2.4 LAS 5 CARACTERÍSTICAS ESENCIALES
- On-demand self-service: consumidor aprovisiona solo y automáticamente.
- Broad network access: mecanismos estándar, clientes heterogéneos.
- Resource pooling: múltiples clientes, modelo multi-tenant.
- Rapid elasticity: aprovisiona/libera rápido, a veces automático.
- Measured service: uso medido, controlado, optimizado; habitualmente pay-per-use.

## 5.2.5 LOS 3 MODELOS DE SERVICIO [R]
- IaaS (Infrastructure as a Service): consumidor aprovisiona cómputo (CPU, almacenamiento, red) y ejecuta su software, incluidos SO; gestiona VM, autoescalado, monitorización, costos.
- PaaS (Platform as a Service): consumidor despliega apps propias/adquiridas con entornos del proveedor, en infraestructura del proveedor. Ofertas: extensiones de SaaS (SalesForce), plataformas propietarias (Google App Engine, Azure), open platform que evita vendor lock-in (CloudFoundry, OpenShift).
- SaaS (Software as a Service): consumidor usa apps del proveedor en infraestructura cloud.
- SaaS +: sin licencias, TI simplificada, actualizaciones automáticas, ubicuidad, integración por APIs. -: dependencia red/vendedor, adaptabilidad, aspectos legales/seguridad, costos (no pymes).
- Cada capa tiene su usuario (tabla 5.3); SaaS puede montarse directo sobre IaaS sin PaaS.

## 5.2.6 SaaS vs ASP Y VARIANTES aaS
- ASP (Application Service Provider): apps bajo demanda, muy similar a SaaS; diferencia = infraestructura del proveedor (tabla 5.3); usuario casi no la percibe.
- Variantes aaS: HaaS (Hardware), BPaaS (Business Process), IDaaS (Identity), EaaS (Entertainment), BDaaS (Bases de datos).

## 5.2.7 LOS 4 MODELOS DE DESPLIEGUE

| Modelo | Uso y propiedad | Rasgo distintivo |
|---|---|---|
| Público | público o empresas; propiedad proveedor | interfaz interna de gestión + otra externa para clientes |
| Privado | exclusivo de 1 organización (sus departamentos); propio (on-premise), alquilado (off-premise) o ambos | gestión flexible y ágil |
| Comunitario | organizaciones con intereses comunes | cada miembro conserva autonomía |
| Híbrido | privado + público | cubre picos con público, transparente |
- Otros: federación de clouds (requiere estándares); cloud brokering (uso conjunto de varios proveedores).

## 5.2.8 ESTÁNDARES
- Se estandarizan: portabilidad, datos, identidad, orquestación, monitorización, SLA (Service Level Agreement).
- IaaS: OVF (Open Virtualization Format: empaquetar/distribuir VM), CIMI (Cloud Infrastructure Management Interface: ciclo de vida recursos IaaS), OCCI (Open Cloud Computing Interface: API REST para IaaS, muy implementada), CDMI (Cloud Data Management Interface: almacenamiento cloud, ISO/IEC 17826:2012).
- PaaS: CAMP (Cloud Application Management for Platforms: crear, ejecutar, monitorizar, parchear apps en cualquier PaaS), TOSCA (Topology and Orchestration Specification for Cloud Applications: topología y ciclo de vida para portar apps).

## 5.2.9 SEGURIDAD: MARCO GENERAL [R]
- 3 niveles: red, host, aplicación; foco cloud público; aplica a IaaS, PaaS, SaaS.
- En red y host, ningún desafío es intrínseco del modelo de servicio: cloud agrava problemas existentes. Según modelo de servicio cambia quién es responsable.
- Riesgos de red dependen del modelo de despliegue, NO del de servicio.

## 5.2.10 SEGURIDAD A NIVEL DE RED
- Cloud privado no agrega riesgos no considerados. Público cambia topología; revisar 4 aspectos:
  - Confidencialidad e integridad de datos en tránsito: viajan por Internet y red de tercero.
  - Control de acceso propio: recursos expuestos, menos revisión de logs, reuso de IP desincronizado con DNS.
  - Disponibilidad: secuestro de prefijo, ataques DNS, denegación de servicio.
  - Fin del modelo de zonas (intranet/extranet, producción/desarrollo): reemplazado por seguridad de grupos, dominios y virtualización, con menos protección.
- Secuestro de prefijo (prefix hijacking): anunciar en BGP direcciones de sistema autónomo ajeno, por error o ataque.
- Ataques DNS: pierde efectividad split-horizon DNS (distintas respuestas a misma consulta).
- Denegación de servicio: pedidos falsos sobrecargan host; en IaaS amenaza red interna del proveedor.
- Mitigación: cloud privado si se puede pagar + cifrado de datos en tránsito; disponibilidad = lo más difícil.

## 5.2.11 SEGURIDAD A NIVEL DE HOST
- Amenazas nuevas: escapes de VM e hipervisores con control de acceso débil; instancias fugaces difíciles de parchear; miles de nodos con SO homogéneo propagan amenazas.
- SaaS y PaaS: host opaco para cliente, responsabilidad del proveedor; debe dar NDA (Non-Disclosure Agreement) y controles acordes a SysTrust o ISO 27002.
- IaaS: hipervisor lo gestiona proveedor, sin acceso cliente; uno vulnerable expone a todos; suele ser cerrado. Servidor virtual: cliente acceso completo a sus VM, responde por seguridad; administra por puerto 22 (Secure Shell).
- Amenazas IaaS público: robo de claves, contraseñas débiles, servicios vulnerables, falta de firewall, troyanos en imagen de VM.

## 5.2.12 SEGURIDAD A NIVEL DE APLICACIÓN
- Amenazas provienen de aplicaciones web [R].
- XSS (cross-site scripting): agujero típico; tercero inyecta JavaScript (o similar) en páginas que visita el usuario.
- Denegación de sostenibilidad: muchos pedidos a servicios web mezclados con tráfico válido; difícil detectar y encarece pay-per-use.
- En SaaS: proveedor responde por app; cliente por seguridad operacional (usuarios/accesos); usuario final cuida antivirus, parches, navegador.

## 5.3 COMPARACIONES
IaaS vs PaaS vs SaaS [R]:

| Criterio | IaaS | PaaS | SaaS |
|---|---|---|---|
| Ofrece | infraestructura (procesamiento, almacenamiento, comunicaciones) | plataforma de desarrollo | aplicación |
| Usuario típico | administrador del sistema | desarrollador | usuario final |
| Consumidor controla | SO, almacenamiento, apps y a veces red (firewalls) | sus apps y quizás el entorno | solo su configuración personal |
| Ejemplos | Amazon EC2 | Google App Engine, Azure | Gmail |
| Seguridad host | hipervisor: proveedor; VM: cliente | proveedor | proveedor |

ASP vs SaaS:

| Criterio | ASP | SaaS |
|---|---|---|
| Infraestructura | single-tenant: instalación propia por cliente, no compartida | multi-tenant: todos comparten, separación entre clientes |
| Entorno | heterogéneo ("casos especiales") | homogéneo |
| Mantenimiento | más costoso | más barato |
| Escalabilidad | limitada | más fácil |
| Flexibilidad | alta | menor |

## 5.4 CLAVE PARCIAL:
- 5-3-4 es del NIST; ENISA da otra definición, con 6 atributos.
- Pago por uso está dentro de servicio medido; NO es 6.ª característica.
- En ningún modelo el consumidor controla infraestructura subyacente; en IaaS controla del SO para arriba.
- En red y host ningún desafío es intrínseco del modelo de servicio [R]; red depende del modelo de despliegue.
- En IaaS: hipervisor del proveedor, VM del cliente. Seguridad = desafío del cloud, NO ventaja.

## CRUCE AP. C (T5)
- Seguridad y modelo de servicio: responder frase del repaso (ningún desafío red/host intrínseco); según modelo cambia quién es responsable (Seg-3/14 dice algunas amenazas propias).
- Seguridad del cloud: responder DESAFÍO (libro p.118 dice ventaja).
