# 15 — APÉNDICE C: REGISTRO DE CONTRADICCIONES (págs. 60-62)

Regla: el texto de cada tema dice SOLO la versión a usar. "T1-7" = Slides T1, slide 7.

| Tema | Punto | Qué dicen las fuentes | Qué responder |
|---|---|---|---|
| 1 | Grano integración punto a punto | T1-7: fino. Libro p.30: grueso | FINO |
| 1 | Origen de RPC | T1-24 y Tanenbaum §4.2: 1984. Libro p.21: década del 60 | 1984 |
| 1 | Etapas de la evolución | T1-2: cinco. Repaso 3: seis, con procesos de negocio | SEIS |
| 1 | Escalabilidad | Libro p.26: sumar clientes es "vertical"; pp.42 y 57 al revés | Horizontal: agregar clientes; vertical: servidor más potente |
| 2 | Sigla BPMN | Bonita 5: Business Process Management Notation. Bazán p.15: Business Process Model and Notation | Business Process Model and Notation |
| 2 | Orden ciclo clásico | Figura T2-17: mejora antes que control. Bazán p.20: al revés | MEJORA, DESPUÉS CONTROL |
| 2 | Elementos del BPD | T2-13: cinco, con secuencias. Bazán p.10: cuatro | CINCO |
| 4 | Formato mensajes REST | Repaso 6: solo XML. T4-11 y 12: XML, JSON y texto | XML, JSON y TEXTO |
| 4 | Granularidad del servicio | T4-10: grueso. Libro p.75: fino | GRUESO |
| 4 | Find y bind | Libro pp.75-76: "find" = enlazar; "bind and invoke" = descubrir. T4-15 y Repaso 5: find busca, bind invoca | Lo de las slides: find busca en registro; bind invoca |
| 4 | Velocidad bajo estrés | GQL-7: texto dice REST más rápido; gráfico dice GraphQL | REST, más rápido |
| 5 | Seguridad y modelo de servicio | Repaso 18: en red y host ningún desafío es intrínseco del modelo de servicio. Seg-3 y 14: algunas amenazas son propias | Frase del repaso; según modelo cambia quién es responsable |
| 5 | Seguridad del cloud | Libro p.118: ventaja. Slides Seg: desafío | DESAFÍO |
| 6 | Cassandra y HBase | T6-35: clave-valor. T6-34 y 41: familias de columnas | FAMILIAS DE COLUMNAS |
| 6 | Clasificación por almacenamiento | T6-9: centralizado o distribuido. Libro p.85: base única o múltiple | CENTRALIZADO O DISTRIBUIDO |
| 6 | Transacciones en MongoDB | T6-38: no tiene. Las tiene desde versión 4.0, de 2018 (aclaración) | Lo de la slide: NO tiene |
| 7 | BI y tiempo real | T7-5, T2-20 y 21: BI estudia ejecución en tiempo real. T7-12: BI es pasado; BAM presente | T7-12 [R]; "BI en tiempo real" = BI operacional que converge en BAM |
| 7 | Alcance de la métrica | T7-10: una actividad. T7-13: una instancia del proceso | Métrica: actividad o instancia; KPI: proceso |
| 8 | NodePort | K8s-27: se alcanza desde afuera, pero al pie dice "no tenemos salida al exterior" | Sale afuera solo con IP del nodo; acceso externo = Ingress |
| 9 | Monitoreo en Bonita | Repaso 14: arquitectura muestra "Monitor processes" y "BAM BI/KPIs". T9-4: versión gratuita no tiene monitoreo | T9-4: figura muestra producto en general; gratuita NO tiene monitoreo |
| 10 | Human-in-the-Loop | MCP-7: Tools críticas "suelen" usarlo. MCP-12: estándar lo exige | OBLIGATORIO |
| 12 | throw y terminate | T12-10: primitivas. T12-12 y Bazán p.38: estructuradas | PRIMITIVAS; conocer la otra lista |
| 12 | Condicional | T12-11 y Bazán p.38: switch. Código T12-18: bpel:if | SWITCH (aclaración: switch y terminate son BPEL4WS 1.1; WS-BPEL 2.0 usa if y exit) |
| 12 | Funciones del ESB | T12-3: cuatro, con manejo de eventos. Libro p.77: comunicación, conectividad, transformación, portabilidad y seguridad | LAS 4 DE LAS SLIDES |

## CLAVE PARCIAL:
- Ante duda: responder SIEMPRE la columna "Qué responder", no la fuente que contradice.
- T1: fino / 1984 / seis / horizontal=clientes.
- T2: Model (no Management) / mejora→control / 5 elementos BPD.
- T4: REST XML+JSON+texto / grueso / find busca-bind invoca / REST más rápido.
- T5: desafío, no ventaja / red-host no intrínseco.
- T6: Cassandra-HBase familias de columnas / centralizado-distribuido / MongoDB sin transacciones.
- T7: BI pasado / métrica actividad-instancia, KPI proceso.
- T8: NodePort solo IP nodo / Ingress externo.
- T9: gratuita sin monitoreo.
- T10: HITL obligatorio.
- T12: throw-terminate primitivas / switch / 4 funciones ESB.
