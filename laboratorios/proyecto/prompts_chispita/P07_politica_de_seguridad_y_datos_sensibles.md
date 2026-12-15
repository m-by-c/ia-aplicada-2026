## Modelo y configuración

- Modelo: Claude (Anthropic), con búsqueda web
- Temperatura: por defecto
- Fecha de ejecución: 2026-12-15

## Prompt (versión v1)

```text
# P07 — Política de seguridad y protección de datos

## Objetivo
Obtener la política de seguridad y protección de datos del agente, basada en la base de conocimiento, con la lista de datos sensibles y la razón de cada uno.

[Haz una política de seguridad y protección de datos en base de el knowledge y también pon los datos sensibles por qué etc.]
```

## Resultado obtenido

### Claude

Entregó el documento "Política de seguridad y protección de datos – Chispa Segura" (después renombrado Chispita) con ocho secciones:

- Objetivo y alcance, con el principio de minimización: el agente solo necesita la pregunta y el perfil.
- Marco legal: LFPDPPP 2025 (art. 2, 5, 8, 14, 15, 18, 19 y 21 a 31) y Ley General de los Derechos de Niñas, Niños y Adolescentes (art. 76 y 77).
- Datos que trata el agente y datos que no pide; se quitó la herramienta `registrar_consulta` porque mandaba las preguntas a un servicio público (riesgo de nivel 9 del Laboratorio 13).
- Datos sensibles en tres tablas, con por qué y qué hace el agente: datos sensibles por ley (salud, discapacidad, religión, imágenes), datos personales de alto riesgo (dirección, ubicación, menores, rutinas) y datos de seguridad de inmuebles (planos, códigos de alarma, Programa Interno, claves de API).
- Reglas del agente y controles de la base de conocimiento (Laboratorios 11, 12 y 13).
- Menores de edad, conservación, respuesta a incidentes, derechos ARCO y aviso de privacidad simplificado.

## Verificación

| Afirmación verificable | Fuente primaria | Clasificación |
|---|---|---|
| La nueva LFPDPPP se publicó el 20-03-2025 y entró en vigor el 21-03-2025 | https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf | Correcta |
| La autoridad es la Secretaría Anticorrupción y Buen Gobierno, en lugar del INAI | LFPDPPP 2025, art. 2 fr. XV | Correcta |
| Datos sensibles: los que afectan la esfera más íntima o cuyo mal uso causa discriminación o riesgo grave (origen étnico, salud, genética, creencias, preferencia sexual) | LFPDPPP 2025, art. 2 fr. VI | Correcta |
| Los datos sensibles requieren consentimiento expreso y por escrito | LFPDPPP 2025, art. 8 | Correcta |
| Aviso inmediato al titular si una vulneración afecta de forma significativa sus derechos | LFPDPPP 2025, art. 19 | Correcta |
| Respuesta ARCO en 20 días y ejecución en 15 | LFPDPPP 2025, art. 31 | Correcta |
| Niñas, niños y adolescentes tienen derecho a la intimidad y a la protección de sus datos | Ley General de los Derechos de Niñas, Niños y Adolescentes, art. 76 | Correcta |
| La LFPDPPP no trae reglas propias para menores de edad | Lectura del texto de la LFPDPPP 2025 | Correcta |

Tasa de error de esta respuesta: 0 % (0 de 8 verificadas)

## Evaluación

**Qué funcionó:** La política sale del diseño real del agente y de los riesgos medidos en los laboratorios. Separa datos sensibles por ley de datos delicados en el tema de incendios (ubicación, planos, códigos de alarma). En las pruebas de P04, el caso 7 confirmó que el agente pide no compartir nombre ni dirección.

**Qué falló:** El correo para derechos ARCO quedó genérico en la primera versión. El documento es material académico y no sustituye una revisión legal.

**Qué cambiaré en la siguiente versión:** Agregar el acuerdo de aceptación del usuario (campo obligatorio antes de chatear) y el compromiso de confidencialidad del equipo.

## Historial de versiones

| Versión | Fecha | Cambio realizado | Resultado del cambio |
|---|---|---|---|
| v1 | 2026-12-15 | Versión inicial | Documento de 8 secciones |
| v1.1 | 2026-12-15 | Se agrega gu26ia0022@globaluniversity.edu.mx para derechos ARCO | Aviso completo |

## Datos usados

Cumple la sección 5 de la política de datos del proyecto: sí, porque solo usa leyes públicas y la descripción del agente; no contiene datos personales de terceros.

Confirmo que este prompt cumple la sección 5 de la política de datos del proyecto: sí.
