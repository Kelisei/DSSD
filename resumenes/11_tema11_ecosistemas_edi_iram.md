# 11 — TEMA 11: ECOSISTEMAS DIGITALES, INTEGRABILIDAD Y NORMALIZACIÓN (págs. 46-50)

## 11.1 IDEA CENTRAL
- Organizaciones = islas; ciudadano peregrina entre ellas en cada trámite.
- EDI (Ecosistema Digital de Integrabilidad): reglas y estándares para compartir datos, co-crear procesos, liberar servicios comunes.
- IRAM 17610 fija requisitos y certificación.

## 11.2.1 PROBLEMA: ORGANIZACIONES AISLADAS
- Experiencia del ciudadano = global: abarca todas las organizaciones de su evento de vida.
- Transformación digital desde el ciudadano, con red sobre datos distribuidos, unifica su peregrinaje.

## 11.2.2 ECOSISTEMA DIGITAL Y EDI [R]
- Ecosistema digital (Dong et al., 2011): tipo generalizado de entorno informático ubicuo compuesto por especies ubicuas, geográficamente dispersas y heterogéneas; servicios publicados reflejan mismas características.
- EDI (Ugalde et al., 2024a): comunidad de organizaciones de 1 mismo ecosistema que (1) respeta mínimas reglas de convivencia digital y (2) aplica estándares y componentes de software para usar y reutilizar servicios comunes.
- Exitoso si aborda necesidades reales de personas y agrega valor.
- Propósito FUERA del borde de las organizaciones: requiere gobernanza colaborativa, equitativa y transversal.
- Acá EDI != Electronic Data Interchange (aclaración).

## 11.2.3 EVOLUCIÓN DEL GOBIERNO
- Gobierno papel: se tramita en oficinas.
- Gobierno digital: deja papel; se tramita en web.
- Gobierno invisible: deja documentos; NO se tramita.
- Gobierno inteligente: deja portales y apps; actúan sirvientes digitales de IA.

## 11.2.4 PRINCIPIOS DEL GOBIERNO INTELIGENTE
- Cada principio suma requisitos al anterior:
  - Una sola vez (Once Only): ciudadano entrega cada dato 1 sola vez; necesita interoperabilidad y fuentes auténticas.
  - Procesos proactivos (push): Estado inicia trámite sin pedido; suma coordinación por eventos de vida.
  - Interfaz abierta: "mi ventanilla única en mi celular", con e-identidad y sirviente IA; suma integración de aplicaciones.
- Fuente auténtica (FA): organismo responsable oficial de un dato; su base es referencia para los demás.

## 11.2.5 HOJA DE RUTA: 3 PILARES Y 4 ETAPAS [R]
- Pilares: (1) compartir datos desde FA; (2) co-crear procesos entre sistemas u organismos; (3) liberar servicios abiertos y extensibles.

| Etapa | Qué ocurre | Pilar y principio |
|---|---|---|
| 1. Sistemas aislados | cada organización habla solo con personas y documentos | ninguno |
| 2. Sistemas conectados | acceso a datos del sistema que los produce | compartir datos (Once Only) |
| 3. Sistemas coordinados | procesos automáticos entre sistemas | co-crear procesos (procesos push) |
| 4. Ecosistema inteligente | servicios digitales innovadores disponibles | liberar servicios (interfaz abierta) |
- Qué entender: cada etapa agrega capa: datos, procesos, servicios.

## 11.2.6 NORMALIZACIÓN
- Estándar: acuerdo basado en mejores prácticas. Públicos: satisfacen necesidad, surgen de consenso de expertos, participan múltiples actores.
- Beneficios: confianza, consistencia, transparencia, interacción, innovación, desarrollo económico sustentable.
- Sistema de normalización: organismos de desarrollo de estándares + organismos de certificación + organismos de acreditación.

## 11.2.7 IRAM 17610-1: MARCO CONCEPTUAL
- IRAM 17610: norma argentina del EDI; parte 1 = requisitos, parte 2 = esquema de certificación. IRAM = Instituto Argentino de Normalización y Certificación.
- Marco en capas: principios, gobernanza, gestión y, en centro, 4 dimensiones de interoperabilidad.
- Requisitos: interoperabilidad organizacional, técnica (X-Road) y gestión.
- Recomendaciones: interoperabilidad legal, semántica y gobernanza.
- Interoperabilidad organizacional, 3 capas: datos (compartidos), procesos (co-creados; orquestación o coreografía, →12.2.2), servicios (liberados).

## 11.2.8 IRAM 17610-2: ESQUEMA DE CERTIFICACIÓN
- Evaluación de conformidad de 1.ª, 2.ª y 3.ª parte: propia organización, un cliente u organismo independiente.
- Validez 3 años; vigilancia a los 12 y 24 meses.
- Alcance acotado por módulos.

## 11.2.9 MODELOS DE INTERCAMBIO: 2, 3 Y 4 ESQUINAS

| Modelo | Cómo se conectan | Infraestructura |
|---|---|---|
| 2 esquinas | directo, punto a punto | malla todos con todos |
| 3 esquinas | mediante tercero central | Service Bus |
| 4 esquinas | cada organización con su nodo; nodos entre sí | Internet abierta |
- EDI propondría 4 esquinas (aclaración: interpretación de figura).

## 11.2.10 ESQUEMAS DE AUTORIZACIÓN (5)
- Van de datos personales a datos abiertos:
  - Titular del dato → sistema: estática o dinámica.
  - Fuente auténtica → sistema: delega en subsistema cliente; estática.
  - Fuente auténtica → proceso: delega en proceso del motor de procesos (→12.2.1) según rol del usuario en la instancia; DINÁMICA.
  - Sistema → otro sistema: estática.
  - Acceso abierto: cualquier usuario o sistema.

## 11.2.11 GOBERNANZA DINÁMICA Y GOBIERNO COMO PLATAFORMA
- Gobernanza dinámica del ecosistema: guiar proceso de transformación digital.
- Gobierno como plataforma: con 3 pilares estandarizados se reutilizan datos, procesos y servicios; surge innovación colectiva.

## 11.2.12 TECNOLOGÍAS EMERGENTES
- Blockchain: mantiene confianza, pero NO puede otorgarla.
- IA: estadísticamente fuerte, fácticamente débil.
- RPA (Robotic Process Automation): reemplaza operación humana, pero restringe cambios de procesos.
- IoT (Internet of Things): sensorización masiva, pero gran volumen de datos generados.

## 11.3 COMPARACIONES
- Ecosistema digital vs EDI: definiciones en 11.2.2; trampa de autores en 11.4.

## 11.4 CLAVE PARCIAL:
- Dong et al. (2011) = ecosistema digital (especies ubicuas); Ugalde et al. (2024a) = EDI (comunidad de organizaciones).
- Once Only → compartir datos; procesos push → co-crear procesos; interfaz abierta → liberar servicios.
- Gobierno digital: se tramita en web. Gobierno invisible: NO se tramita.
- IRAM 17610-1: requisitos en organizacional, técnica y gestión; recomendaciones en legal, semántica y gobernanza.
- Autorización dinámica: fuente auténtica → proceso (y la del titular, que puede ser de ambos tipos); las demás, estáticas.

## CRUCE AP. C (T11)
- Sin contradicciones registradas para T11.
