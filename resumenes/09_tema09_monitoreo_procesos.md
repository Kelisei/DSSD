# 09 — TEMA 9: CONSULTAS DE MONITOREO DE PROCESOS (págs. 38-41)

## 9.1 IDEA CENTRAL
- Bonita gratis NO trae monitoreo → app propia consulta al BPMS por API REST y cruza datos con los del negocio para calcular indicadores.

## 9.2.1 PARA QUÉ MONITOREAR
- Monitoreo de procesos: obtener datos de ejecución para inferir resultados sobre instancias EN EJECUCIÓN y casos TERMINADOS (archivo).
- Es etapa 3 de metodología BPM (→2.2.6); BAM, KPI, SMART en 7.2.

## 9.2.2 APLICACIÓN DE MONITOREO SOBRE API REST
- App de monitoreo: app externa que se conecta al BPMS vía API REST; obtiene datos de casos en ejecución y terminados para decisiones.
- Hace falta porque Bonita versión gratuita NO tiene elemento de monitoreo; SÍ tiene API REST para crear, recuperar, actualizar, eliminar objetos del motor.
- Flujo: cliente envía REST+JSON sobre HTTP a Web API → motor por Java, EJB3 o HTTP. App NUNCA accede directo al motor.

## 9.2.3 COMPONENTES QUE SE CONSULTAN (4)
- Usuarios.
- Procesos (definición desplegada).
- Casos (cada instancia, activa o archivada).
- Tareas (cada actividad de un caso).
- Todos por API REST.

## 9.2.4 SESIÓN Y ENDPOINTS
- Primero login: POST /bonita/loginservice (username y password como form data); respuesta genera cookies; JSESSIONID debe enviarse en CADA llamada posterior.
- En código de cátedra: POST y PUT llevan header X-Bonita-API-Token; GET directo.

| Operación | Método | URI |
|---|---|---|
| Listar procesos | GET | API/bpm/process?p=0&c=1000 |
| Obtener un proceso | GET | API/bpm/process/{id} |
| Crear caso (instanciar proceso) | POST | API/bpm/process/{id}/instantiation |
| Crear caso, solo procesos sin contrato | POST | API/bpm/case, con processDefinitionId |
| Leer variable del caso | GET | API/bpm/caseVariable/{caseId}/{variable} |
| Modificar variable del caso | PUT | API/bpm/caseVariable/{caseId}/{variable} |

## 9.2.5 IMPLEMENTACIÓN DE EJEMPLO
- Ejemplo cátedra (PHP): clase Process arma cada pedido; clase Request concentra comunicación HTTP y agrega token en POST y PUT.

## 9.2.6 INDICADORES
- Regla central: cada indicador vincula datos del NEGOCIO (BD de la app) con datos del PROCESO (API Bonita). Ej.: tiempo medio entre alerta inicial y adjudicación efectiva.
- vs BAM integrado (indicadores estándar: promedios de ejecución sobre actividades activas): app propia calcula indicadores del negocio.
- Al definirlos se aplican KPI y SMART (→7.2.5 a 7.2.7).

## 9.3 COMPARACIONES
- BAM integrado vs aplicación propia: 9.2.6.

## 9.4 CLAVE PARCIAL:
- Monitoreo abarca instancias en ejecución y casos terminados, NO solo activos.
- Bonita gratuita NO tiene elemento de monitoreo, pero SÍ API REST: por eso app externa.
- Primero login; después JSESSIONID en cada llamada y, en POST/PUT, header X-Bonita-API-Token.
- Indicador válido cruza datos del negocio con datos del proceso; con uno solo NO alcanza.

## CRUCE AP. C (T9)
- Monitoreo en Bonita: responder T9-4: la figura "Monitor processes"/"BAM BI/KPIs" muestra el producto en general; la versión gratuita NO tiene monitoreo.
