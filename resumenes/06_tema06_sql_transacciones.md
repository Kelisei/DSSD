# 06 — TEMA 6: SQL Y TRANSACCIONES (págs. 26-32)

## 6.1 IDEA CENTRAL
- Servidores SQL (relacionales) garantizan integridad y consistencia multiusuario con transacciones y cerramientos; SQL = middleware específico del servicio.
- NoSQL (Not Only SQL) resigna garantías para distribuir grandes volúmenes: escenarios distintos.

## 6.2.1 LENGUAJE SQL Y ROLES
- SQL (Structured Query Language): organizar, gestionar, recuperar datos en BD relacional.
- Roles: consulta interactiva; programación de BD (triggers, stored procedures); definición y administración de datos; bases distribuidas.

## 6.2.2 SERVIDOR SQL: FUNCIONES Y ARQUITECTURA [R]
- Funciones: ejecuta comandos SQL; visión lógica y física; genera planes de ejecución optimizados; recuperación, concurrencia, seguridad, consistencia; controla transacciones y lockeos.
- Por almacenamiento: centralizado o distribuido.
- Por procesamiento: proceso por cliente (cada cliente = proceso/espacio memoria propio); multihilada (1 proceso atiende todo, cada cliente = hilo; scheduler propio independiente del SO; Sybase, SQL Server); híbrida (varios hilos + dispatcher que encola peticiones y balancea carga).

## 6.2.3 SQL PROGRAMADO: SP, TRIGGERS, REGLAS
- Stored procedure (SP): colección sentencias SQL + lógica procedural; objeto guardado en catálogo; acepta parámetros de entrada; se invoca explícito (EXECUTE PROCEDURE); + eficiencia y - tráfico red.
- Trigger: acción definida por usuario, usualmente SP; se invoca automático ante DELETE, INSERT o UPDATE sobre su tabla. before o after cambia orden de verificación de restricciones.
- Regla: caso especial de trigger para chequeos simples.
- Uso típico trigger: auditoría; OLD = fila borrada; NEW = fila insertada.

## 6.2.4 CÓMO Y CUÁNDO SE RESUELVE EL SQL [R]
- Estático: definido en código, compilado al definirlo; si objetos referenciados no existen, no compila.
- Dinámico: creado en ejecución; + flexible, - velocidad.
- Incorporado (embebido): sentencias SQL en código fuente, mezcladas con lenguaje de programación.
- Programado: sentencias almacenadas como objetos de BD (triggers, SP, reglas).
- 2 ejes: estático/dinámico = CUÁNDO se compila; embebido/programado = DÓNDE vive el SQL. Embebido puede ser estático o dinámico (tabla 6.3).

## 6.2.5 TRANSACCIONES
- Transacción: 1 o más sentencias SQL = unidad de trabajo para DBMS; todas deben completarse para consistencia e integridad.
- SQL estándar: COMMIT (confirma), ROLLBACK (deshace todos los cambios, ej. falla).
- No estándar Sybase: BEGIN TRANSACTION, SAVE TRANSACTION (punto de guarda), ROLLBACK TO (vuelve al punto de guarda), COMMIT TRANSACTION.
- Qué entender: ROLLBACK TO B deshace solo lo posterior al punto B; INSERT previo sigue hasta COMMIT.
- ACID (Tanenbaum): Atomic (indivisible, todo o nada); Consistent (no viola invariantes); Isolated (concurrentes no interfieren = ejecutar en serie); Durable (tras COMMIT, cambios permanentes).

## 6.2.6 CONTROL DE CONCURRENCIA [R]
- SQL protege acceso concurrente con control de transacciones, lockeos, protección contra accesos no autorizados.
- Problemas multiusuario:
  - Actualización perdida: 2 apps leen mismo dato y actualizan; 1 pisa a la otra.
  - Datos no cumplimentados: app lee y usa cambios de otra NO confirmados (sin COMMIT).
  - Datos inconsistentes: durante consulta, otra app confirma cambios que afectan los datos consultados.
- Principio de aislamiento (Codd): durante transacción, usuario ve vista consistente sin cambios de otros. Se asegura con cerramiento (lock): restringir a otras transacciones acceso a porción de datos.
- Niveles: base de datos, tabla, fila, columnas. A mayor porción, menos concurrencia; a nivel BD = monousuario.
- Tipos: compartido y exclusivo. ¿Puede B acceder según cierre de A?

| A tiene / B pide | No cerrado | Cierre compartido | Cierre exclusivo |
|---|---|---|---|
| No cerrado | Sí | Sí | Sí |
| Cierre compartido | Sí | Sí | No |
| Cierre exclusivo | Sí | No | No |

## 6.2.7 SQL COMO MIDDLEWARE
- SQL = middleware específico del servicio (→1.2.5): para servidores de múltiples vendedores, cliente usa middleware específico de cada BD (su API).
- API: llamadas de función para comunicarse con DBMS. Por sentencia: análisis sintáctico, validación contra catálogo, optimización, generación de plan, ejecución.
- API surge porque características procedurales se apartan del estándar. Mecanismos: ESQL (SQL embebido; se sustenta en ISO, sin características procedurales); CLI (Call-Level Interface: llamadas a funciones, alternativas).
- ODBC (Open DataBase Connectivity): CLI de Microsoft; API estándar multivendedor.
- JDBC (Java Database Connectivity): acceso desde Java, independiente de SO y motor.
- Open Client: software propietario de cada base; garantiza conectividad cliente-servidor.

## 6.2.8 TEOREMA CAP Y ACID vs BASE
- CAP: sistema distribuido con datos replicados solo garantiza 2 de 3: Consistency (todos ven mismo dato), Availability (toda petición recibe respuesta), Partition tolerance (funciona si red se parte).
- Qué entender: relacionales clásicas = CA (MySQL, PostgreSQL); NoSQL elige CP (HBase, MongoDB, Redis) o AP (Cassandra, CouchDB, DynamoDB).
- BASE (NoSQL, resigna consistencia inmediata): Basically Available (operativo la mayoría del tiempo); Soft state (réplicas no mutuamente consistentes siempre); Eventually Consistent (consistencia solo después de cierto tiempo).

## 6.2.9 BASES NoSQL

| Tipo | Cómo almacena | Ejemplos |
|---|---|---|
| Clave-valor | info a partir de clave única; tabla enorme bien indexada | Voldemort, DynomiteDB, BigTable (Google) |
| Documental | documentos campo/valor, cada uno con id; acceso por vistas; replicación bidireccional | Lotus Domino, CouchDB, MongoDB |
| Orientada a grafos | grafos dirigidos con relaciones entre nodos, priman sobre nodos; redes sociales | Neo4j (lenguaje Cypher) |
| Familias de columnas | familias de columnas; mapa multidimensional | Cassandra, HBase, Amazon Redshift |
- MongoDB: documentos en BSON (binario de JSON), pertenecen a colección, no obligados a mismo esquema; consultas con objetos JSON. NO tiene transacciones ni joins.

## 6.3 COMPARACIONES
SQL vs NoSQL [R]:

| Criterio | SQL | NoSQL |
|---|---|---|
| Relaciones | combina tablas, relaciona info | no permite o muy limitado |
| Distribución | facilita distribuir BD relacionadas | distribuye grandes cantidades |
| Gestión | de datos y relaciones | no existen esos conceptos |
| Escalado horizontal | complicado | natural |
| Modelo | ACID | BASE |
| Cuándo usar | datos consistentes sin error; info operativa; auditoría | estructuras variables; grandes volúmenes en lectura; eventos |

SP vs embebido estático vs dinámico:

| Criterio | Stored procedure | Embebido estático | Embebido dinámico |
|---|---|---|---|
| Nombre y parámetros E/S | sí | no | no |
| Catalogado | sí | sí | no |
| Lógica procedural | en el objeto | externa | externa |
| Flexibilidad | baja | baja | alta |
| Nivel abstracción | alto | bajo | bajo |
| Estandarización | no | sí | sí |
| Performance | rápida | media | lenta |
| Tráfico | 1 request/reply por varios comandos | 1 request/reply por comando | 1 request/reply por comando |

## 6.4 CLAVE PARCIAL:
- NoSQL = Not Only SQL. Escalado horizontal: complicado en SQL, natural en NoSQL [R].
- SP se invoca explícito y es el más rápido, pero no es estándar; trigger se dispara solo.
- Estático/dinámico = cuándo se compila; embebido/programado = dónde está el SQL.
- COMMIT y ROLLBACK estándar; SAVE TRANSACTION y ROLLBACK TO = extensiones Sybase.
- Datos no cumplimentados: leer lo no confirmado; inconsistentes: otro confirma durante mi consulta. Compartido+compartido = sí; exclusivo con cualquier cierre = no.
- ESQL se apoya en ISO; ODBC = CLI de Microsoft. Cassandra y HBase = familias de columnas.

## CRUCE AP. C (T6)
- Cassandra y HBase: responder FAMILIAS DE COLUMNAS (T6-35 dice clave-valor).
- Clasificación por almacenamiento: responder CENTRALIZADO O DISTRIBUIDO (libro p.85 dice base única/múltiple).
- Transacciones en MongoDB: responder lo de la slide: NO tiene (desde versión 4.0 de 2018 sí, aclaración).
