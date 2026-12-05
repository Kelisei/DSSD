# 04 — TEMA 4: SERVICIOS WEB (págs. 15-21)

## 4.1 IDEA CENTRAL
- SOA organiza software como servicios débilmente acoplados e interoperables: proveedor publica en registro, consumidor busca e invoca.
- Web services los implementan sobre Internet (middleware específico del servicio, →1.2.5): SOAP (WSDL+UDDI) y REST. GraphQL = alternativa a REST para pedir datos exactos.

## 4.2.1 SOA
- SOA (Josuttis): arquitectura de servicios de aplicación débilmente acoplados y altamente interoperables.
- SOA (OASIS): paradigma que organiza capacidades distribuidas como servicios, con medio uniforme para publicarlos, descubrirlos y usarlos.
- 3 conceptos técnicos: servicio (pieza funcional: simple = almacenar datos cliente; compuesto = proceso de compra); ESB (infraestructura de alta interoperabilidad en contexto distribuido, →12.2.1); bajo acoplamiento (reducir dependencias; muy difícil de desplegar, mantener y corregir).
- Características: reuso de componentes; interoperabilidad entre apps y tecnologías heterogéneas; flexibilidad para componer, integrar y escalar.

## 4.2.2 PRINCIPIOS DE DISEÑO (8)
- Contrato de servicio estándar: propósito del servicio (WSDL, esquema XML, IDL).
- Bajo acoplamiento: independencia entre prestaciones e implementación.
- Abstracción: ocultar detalles, exponer interfaces mínimas.
- Reusabilidad: servicio independiente del contexto funcional.
- Autonomía: controla su entorno y recursos.
- Falta de estado: gestionar estado puede comprometer disponibilidad.
- Capacidad de ser descubierto: define propósito, capacidad y limitaciones.
- Componibilidad: componer servicios escala complejidad.

## 4.2.3 EL SERVICIO
- Bloque fundamental de SOA; cumple objetivo de negocio predeterminado.
- Interfaz bien definida e independiente de implementación: cliente lo consume sin saber cómo ejecuta.
- Grano grueso; no depende de contexto ni estado de otros; descubrible dinámicamente y componible.
- Transparencia de localización: cliente no sabe dónde está.

## 4.2.4 ACTORES Y MODELO DE INTERACCIÓN [R]
- Proveedor: implementa y publica en registro.
- Registro (service broker/registry): guarda descripciones y permite buscarlas.
- Consumidor: busca en registro y después invoca al proveedor.
- Operaciones: publish (proveedor publica), find (consumidor busca en registro), bind (consumidor se enlaza e invoca) según contrato.
- Ciclo de vida: definir → publicar → ubicar → invocar → despublicar.

## 4.2.5 SERVICIOS WEB
- Servicio web: paradigma de apps interoperables basadas en Internet; middleware con interfaz entre clientes y servidores; clientes acceden a operaciones publicadas.
- SOAP y REST implementan SOA. SOA != nueva versión de web services: SOA define modelo; web services = 1 manera de aplicarlo.
- Ventajas: basta conectividad HTTP; todo en XML (cualquier sistema habla con otro); cliente agrega/orquesta servicios sin depender de tecnología del proveedor.

## 4.2.6 PILA DE PROTOCOLOS
- UDDI encuentra (directorio); WSDL describe; SOAP invoca métodos; XML/XML Schema llevan datos; HTTP, SMTP, TCP, etc. transportan.

## 4.2.7 SOAP
- SOAP (Simple Object Access Protocol): protocolo XML con interfaz de invocación a función distribuida similar a RPC; describe formato de mensajes y a cuáles responde.
- Invoca servicios descriptos en WSDL y codifica parámetros entrada/salida en XML; traduce invocaciones entre lenguajes.
- Solo soporta XML → menos flexible. Transporte: HTTP, JMS (Java Message Service), FTP, etc.

| Parte | ¿Obligatoria? | Contenido |
|---|---|---|
| Sobre (envelope), raíz | Sí | espacio de nombres y estilo de codificación |
| Cabecera (header) | No | servicios sobre carga del cuerpo, ej. firma digital |
| Cuerpo (body) | Sí | información que debe procesar el destino |
| Error (fault), dentro del cuerpo | No | errores: protocolo contempla 4; programador define propios |
- Fault, 4 campos: faultCode (clase de error), faultString (explicación texto), faultActor (quién lo causó; útil si pasa por varios nodos), detail (errores específicos de la app).

## 4.2.8 SOAP EN JAVA [R]
- Cliente: proxy Java recibe parámetros y arma request SOAP.
- Servidor: extrae parámetros, invoca objeto Java destino (target); retorno vuelve en response SOAP; proxy lo convierte en resultado.
- Formato del mensaje especificado en WSDL.
- Qué entender: proxy oculta SOAP; se llama como método local, igual que stub RPC (→1.2.6).

## 4.2.9 WSDL
- WSDL (Web Service Description Language): describe en XML funcionalidad del servicio; es el contrato.
- 6 elementos: definitions (raíz, nombre y namespaces); types (tipos de datos cliente/servidor); message (nombre y partes: parámetros/retornos); portType (operaciones y patrón de intercambio); binding (cómo se transmiten mensajes); service (dirección de invocación).

## 4.2.10 UDDI
- UDDI (Universal Description, Discovery and Integration): servicio web en sí mismo; registro jerárquico de búsqueda de servicios.
- 2 partes: 1) registro con info de servicios + WSDL de cada uno; 2) documentos WSDL para manipular y buscar en el propio registro.
- No solo SOAP: también CORBA, RMI y páginas web simples.
- Páginas: blancas (datos generales del publicador), amarillas (tipo de negocio: productos y servicios), verdes (info técnica).

## 4.2.11 REST
- REST (Representational State Transfer): arquitectura sobre recursos identificados por URI.
- Interfaz común: solo GET, POST, PUT, DELETE.
- Sin estado: todo lo necesario viaja en la petición.
- Usa códigos HTTP nativos (ej. 404).
- Transmite XML, JSON o texto. No necesita definir interfaz; transporte HTTP.
- Reglas: cada solicitud independiente; verbo HTTP correcto (también PUT/DELETE); nombres de recursos apropiados y respuestas JSON; considerar conectividad; SSL en todas las peticiones; autenticación en cada solicitud (ej. OAuth 2).

## 4.2.12 GRAPHQL
- GraphQL: lenguaje de consulta de datos + entorno de ejecución que analiza, valida y serializa respuestas. Cliente pide qué datos y cómo.
- Motivación: overfetching (trae más datos), underfetching (varias consultas), multiplicación de endpoints.
- 1 único endpoint. Operaciones: query (consulta), mutation (modificación), subscription (suscripción).
- schema define tipos, queries, mutations; resolvers buscan datos en cada fuente (SQL, NoSQL, REST u otro GraphQL).
- + exactamente lo necesario; muchos recursos en 1 petición; tipado fuerte (tipo que no coincide = error); introspección.
- - no elimina cuellos de botella al acceder a muchos campos; limitar tasa es más difícil; caché más compleja (REST cachea URL).
- vs REST: bajo estrés REST responde más rápido. GraphQL conviene si poca memoria, recursos muy relacionados y no se usa toda la data.

## 4.3 COMPARACIONES
- REST, SOAP, GraphQL y demás tecnologías: tabla A.1 (archivo 13).

## 4.4 CLAVE PARCIAL:
- SOA = arquitectura; SOAP y REST = tecnologías que la implementan. SOA != nueva versión de web services.
- Consumidor busca en registro (find) y luego invoca directo al proveedor (bind).
- SOAP: sobre y cuerpo obligatorios; cabecera y error opcionales. Firma digital en cabecera; error dentro del cuerpo.
- WSDL: portType = operaciones; binding = cómo se transmiten; service = dirección.
- UDDI también registra CORBA, RMI y páginas web.
- Servicio = grano grueso. REST acepta XML, JSON o texto; SOAP solo XML.

## CRUCE AP. C (T4)
- Formato mensajes REST: responder XML, JSON y TEXTO (repaso 6 dice solo XML).
- Granularidad servicio: responder GRUESO (libro p.75 dice fino).
- find/bind: responder como slides: find busca en registro; bind invoca.
- Velocidad bajo estrés: responder REST más rápido (gráfico GQL-7 sugiere GraphQL).
